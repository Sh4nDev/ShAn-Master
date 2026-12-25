---
name: vercel-optimize
description: "Cost and performance audit for deployed Vercel projects (Next.js, SvelteKit, Nuxt, limited Astro). Gather metrics, usage, config and code-scan signals first, investigate only candidates the data supports, and rank recommendations backed by verified files and version-matched docs. Triggers: bill reduction, expensive/slow routes, caching, Function Invocations, Build Minutes, Fast Data Transfer, Core Web Vitals, Bot Management, Fluid compute, cost breakdown."
metadata:
  opencode/autoinvoke: true
  version: "1.2.0"
---

# Auditing Vercel cost and performance

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This is an observability-first audit: no source file gets opened until `signals.json` exists and a deterministic gate has pointed at a route, file or project setting. When any rule below is unclear, [references/doctrine.md](references/doctrine.md) is the authority.

Principles:

- Production signals lead; recommendations never start from repo-wide grep.
- `scripts/gate-investigations.mjs` decides what earns investigation.
- Scope stays candidate-bound: only files a candidate names, plus route-local imports.
- Citations come solely from `references/docs-library.json`; invalid or version-mismatched ones are stripped.
- Read [references/voice.md](references/voice.md) before writing any customer-facing text.

## Prerequisites

- Vercel CLI v53+ (needs `vercel metrics`, `vercel usage`, `vercel contract`, `vercel api`), authenticated via `vercel login`.
- A linked app directory (`vercel link`). `VERCEL_PROJECT_ID` helps resolve config, but `vercel metrics` still demands directory linkage, and the link/environment must carry the intended org/team/user scope so the collector can derive a CLI-safe `--scope` and keep metrics, usage and contract on one account.
- Node.js 20+.
- Observability Plus, for route-level metric-backed recommendations.

Tokens never appear in shell commands: no `VERCEL_TOKEN=...`, no `--token ...`, no `Authorization: Bearer ...` in anything that might be echoed.

## Framework coverage

Preflight reads `package.json` and sets expectations before metrics fan out:

| Framework | Support | Notes |
|---|---|---|
| Next.js App Router | full | strongest route mapping, scanners, playbooks, citations |
| Next.js Pages Router | full | scoped to Pages Router idioms when detected |
| SvelteKit | full | `src/routes` mapping plus SvelteKit scanner |
| Nuxt | full | route mapping, generic/platform checks, fewer framework recs |
| Astro | limited | route mapping plus generic checks |
| Hono / Remix / unknown | blocked by default | limited platform/code-only audit only with user agreement |

For an unsupported framework, stop and ask, in these terms:

```text
This project uses <framework>. Vercel Optimize supports metric-backed code recommendations for Next.js, SvelteKit, and Nuxt. Astro support is limited. For <framework>, I can still run a limited platform/scanner audit, but route-level Vercel metrics may not map back to source files.

Do you want me to continue with the limited audit, or stop here?
```

Agreement means rerunning collection with `--continue-unsupported-framework`.

## Fresh run directory, every time

Never recycle briefs, sub-agent outputs or reports between audits:

```bash
RUN_DIR="$(mktemp -d -t vercel-optimize-XXXXXX)"
```

## Pipeline

### 1. Collect, scan, merge

Run from the linked app directory (or pass `--cwd` where supported). Stdout JSON and stderr logs stay separate — never merge the streams.

```bash
node scripts/collect-signals.mjs [projectId] > "$RUN_DIR/vercel-signals.json" 2> "$RUN_DIR/collect.stderr"
node -e 'JSON.parse(require("fs").readFileSync(process.argv[1], "utf8"))' "$RUN_DIR/vercel-signals.json"

node scripts/scan-codebase.mjs <repo-root> > "$RUN_DIR/codebase.json"
node scripts/merge-signals.mjs "$RUN_DIR/vercel-signals.json" "$RUN_DIR/codebase.json" --out "$RUN_DIR/signals.json"
```

Schemas, metric IDs and degradation behaviour: [references/data-collection.md](references/data-collection.md). Queries live in [lib/queries.mjs](lib/queries.mjs) and share one 14-day window.

The collector resolves the linked project's owner to `commandScope.cliScope` and confirms that account can read the project before checking Observability Plus; every downstream CLI call reuses that scope. Never run `vercel usage`/`metrics`/`contract` manually unscoped — usage could describe a personal org while route metrics describe the team project.

Ambiguous project or scope means stop and ask. Do not infer intent from the current `vercel whoami` team, and collect nothing until the link, an exact `.vercel/repo.json` match, or `VERCEL_PROJECT_ID` + `VERCEL_ORG_ID` pins the account. For `PROJECT_SCOPE_UNRESOLVED`, `SCOPE_UNRESOLVED` or `PROJECT_SCOPE_MISMATCH`, ask:

```text
I can't safely identify the Vercel project and account for this audit yet.

Please confirm the Vercel project name or ID and the team slug/name, or tell me it's under your personal account. Once confirmed, I'll relink or rerun collection against that exact scope before checking metrics.
```

### 1.1 Blockers before gating

```bash
jq '{frameworkSupportBlocker, observabilityPlus, observabilityPlusUsable, observabilityPlusBlocker, observabilityPlusBlockerDetail}' "$RUN_DIR/signals.json"
```

- `unsupported_framework`: the prompt above.
- `PROJECT_SCOPE_UNRESOLVED` / `SCOPE_UNRESOLVED` / `PROJECT_SCOPE_MISMATCH`: ask as above. Team projects rerun after `vercel link --yes --project <project-name-or-id> --team <team-slug>`; personal ones after linking under the right user or setting both ID env vars.
- `observabilityPlusBlocker === null`: proceed.
- `no_traffic`: warn that route metrics are sparse; continue only if limited output is accepted.
- `payment_required` / `no_oplus_probe`: render [references/observability-plus.md](references/observability-plus.md) verbatim and ask.
- `project_disabled`: enable Observability Plus for the project, or accept a limited audit.
- `daily_quota_exceeded`: quota exhausted — retry after the next UTC midnight reset, or ask about a limited code-only audit.
- `not_linked`: link, then rerun Step 1. With app path and project known: `vercel link --yes --project <project-name-or-id> --cwd <app-dir>` (add `--team <team-id-or-slug>` when known).
- `forbidden` / `project_not_found`: fix auth or team scope; do not pitch Observability Plus.
- `all_failed_other`: show the raw error code and ask about limited code-only mode.

Falling back to code-only silently is forbidden. If the user accepts a limited audit, recollect with `--continue-without-observability`, then scan and merge again.

### 2. Gate the candidates

```bash
node scripts/gate-investigations.mjs "$RUN_DIR/signals.json" > "$RUN_DIR/gate.json"
```

Output: `toLaunch` (code-scope candidates), `platform` (project/account-scope items), `gated` (skipped/covered/disqualified — still reported), and `budget`. Default budget is 6 code-scope candidates with a diversity guardrail; widen with `--max-candidates 12` or `--max-candidates all`. Candidate docs: [references/candidates.md](references/candidates.md).

### 2.1 Scope check with the user, when flagged

```bash
node scripts/budget-summary.mjs "$RUN_DIR/gate.json" --format json > "$RUN_DIR/budget-summary.json"
```

`shouldAsk` false: carry on. True: print `exactChatMessage.body` exactly as returned (no summarising, truncating, reordering or rewriting), then ask `questionText` via `questionPayload` if the host supports structured questions. A different chosen number means rerunning the gate with `--max-candidates <choice>`. The long preview never goes inside the question field.

### 2.2 Deep-dive, then reconcile

```bash
node scripts/deep-dive.mjs "$RUN_DIR/signals.json" "$RUN_DIR/gate.json" --cwd <project-dir> > "$RUN_DIR/investigation-evidence.json"
node scripts/reconcile-candidates.mjs "$RUN_DIR/investigation-evidence.json" \
  --gate "$RUN_DIR/gate.json" \
  --out "$RUN_DIR/reconciled-investigation.json"
```

`--cwd` must be the linked project directory so the deep-dive verifies the same link and reuses `signals.json.commandScope.cliScope` for follow-up metric calls. Reconciliation deterministically demotes disproven candidates to observations — `metric_mismatch`, `error_storm`, `deployment_regression`, `scanner_only_no_metric` — before any source investigation.

### 2.3 Briefs and investigation

```bash
node scripts/prepare-investigation-brief.mjs "$RUN_DIR/signals.json" "$RUN_DIR/reconciled-investigation.json" --list > "$RUN_DIR/briefs-manifest.json"
mkdir -p "$RUN_DIR/briefs" "$RUN_DIR/sub-agent-outputs"
node scripts/prepare-investigation-brief.mjs "$RUN_DIR/signals.json" "$RUN_DIR/reconciled-investigation.json" \
  --group <brief.group> --index <brief.index> --out "$RUN_DIR/briefs/<brief.group>-<brief.index>.md"
```

Generate a brief for every manifest entry — `platform` group included, not just `toLaunch`. Visible worker names come from `briefs-manifest.json.briefs[].label` (e.g. `Low cache-hit route on /docs/llm-digest/[...slug]`), never `toLaunch-7`.

Fan-out: 1–2 briefs inline; 3+ means one sub-agent per brief where the host allows; otherwise inline serially. Each investigator's contract: the brief is the entire prompt; read only brief-listed files plus needed route-local imports; emit one JSON recommendation or one JSON no-change finding per [references/recommendations.md](references/recommendations.md); cite nothing outside the provided subset; recommend no framework feature the detected version lacks. A reach for repo-wide grep means the candidate is malformed — drop or abstain, never widen scope.

### 2.4 Collect results

Raw outputs land in `$RUN_DIR/sub-agent-outputs/`, then:

```bash
node scripts/collect-sub-agent-outputs.mjs \
  --manifest "$RUN_DIR/briefs-manifest.json" \
  --out "$RUN_DIR/recommendations.json" \
  "$RUN_DIR/sub-agent-outputs/"
```

The collector extracts JSON, prepends pre-resolved records, enforces manifest order, and fails on missing, duplicate, unknown or mismatched `candidateRef` values.

### 3. Verify

```bash
node scripts/verify-and-regen.mjs "$RUN_DIR/recommendations.json" \
  --signals "$RUN_DIR/signals.json" \
  --repo-root <project-dir> \
  --out "$RUN_DIR/verify.json"
```

Claims, files, citations and version fit are checked; quality is graded; sanitizers run. Outputs include `verifiedRecommendations`, `withheldRecommendations`, `renderableRecommendations` and a `regenPlan`. Schema and grading rules: [references/recommendations.md](references/recommendations.md); verification rules: [references/verification.md](references/verification.md). For each `regenPlan` entry, rerun the same brief with a `Previous attempt failed these checks` section listing `topFailures`, keeping the new output only if verification improves without gutting citations.

### 4. Render and stop

```bash
node scripts/render-report.mjs "$RUN_DIR/verify.json" "$RUN_DIR/gate.json" "$RUN_DIR/signals.json" \
  --project <name> \
  --out "$RUN_DIR/report.md" \
  --message-out "$RUN_DIR/final-message.json"
```

`--debug-out "$RUN_DIR/debug.json"` is for skill development only. Customer output never exposes `passRate`, `quality`, sanitizer trails, raw sub-agent names or similar internals. Print `final-message.json.body` verbatim and stop — no highlights, counts or extra explanation, because render-time dedupe, platform caps and hard-safety drops can change the visible count. Report structure and impact framing: [references/scoring.md](references/scoring.md).

## What a recommendation must contain

- A traceable origin: launched candidate, platform candidate, pre-resolved observation, or verified traffic-independent scanner finding.
- Observed metric evidence from `signals.json` or `evidence.deepDive`.
- Verified files with line numbers, when code is involved.
- At least one allowed citation matching the detected framework/version.
- Precise observed performance numbers; cost expressed as magnitude phrases only, never customer-facing `$N` savings.
- No duration-reduction advice for Vercel Workflow runtime endpoints (`/.well-known/workflow/v1/*`) — generated orchestration routes for durable step/flow execution, hard-gated before investigation. Workflow advice must name the boundary changed (enqueue durable work and return a run ID instead of awaiting completion; fix stream replay/closure/locks; cut verified excess Workflow Steps/Storage) and never infer savings from endpoint wall-clock.
- For streaming/SSE/resumable-chat and other intentionally long-lived routes, wall-clock duration alone is not a problem: require avoidable pre-first-byte work, high active CPU, duplicate invocations, or post-response work movable out of the user-visible path.
- Caching advice names a specific cache policy. Unsafe responses stay dynamic unless evidence proves otherwise: auth-sensitive paths, errors, fallbacks, missing content, invalid requests, geo/device-varying output, unversioned dynamic URLs.
- Never "verify X is on" for facts already in `signals.project` (Fluid compute status, memory tier, regions, in-function concurrency, timeout).

## Scanner findings

Supplementary only. Drop `COLD-PATH` or `NO-ROUTE-MAPPING` findings unless `metadata.trafficIndependent === true`. Traffic-independent examples: middleware matcher, source maps, React Compiler config, build settings. Route-local cache/data-fetch patterns need route-level traffic evidence. See [references/scanner-patterns.md](references/scanner-patterns.md).

## Customer-facing vocabulary

Use: `recommendations ready`, `observations from investigation`, `investigated, no change recommended`, `not investigated in this run`.
Avoid: `sub-agent`, `abstention`, `passRate`, `quality score`, `gate`, `LLM`.

## Failure wording (use as-is, no sales copy)

**No traffic in 14 days:** "This project has no meaningful traffic in the last 14 days, so route-level metrics are sparse. I can still check traffic-independent scanner findings and project settings, but I cannot rank route fixes until traffic accumulates."

**Route metrics unavailable:** the verbatim choice template in [references/observability-plus.md](references/observability-plus.md) — enable Observability Plus and rerun, or accept a limited code-only run. Never fall back silently.

**Not linked:** "This worktree is not linked to a Vercel project. Run `vercel link --yes --project <project-name-or-id> --cwd <app-dir>` and rerun the audit. If the team is known, add `--team <team-id-or-slug>`."

**Most route mappings failed:** "The route inventory matched fewer than half of the routes we saw in observability. This is common in monorepos with custom routing. I've surfaced what I can match; the rest appear in the "Not investigated in this run" section."
