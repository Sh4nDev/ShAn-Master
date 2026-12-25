---
name: next-bundle-optimizer
description: >
  Audit what a Next.js route makes the browser load up front, and shrink it.
  Use for slow route startup, oversized client bundles, duplicated browser
  dependencies, or features that could wait until the user interacts.
metadata:
  opencode/autoinvoke: true
---

# Trimming the Next.js Client Bundle

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## 1. Fix the scope before touching anything

Default to the whole app: every route, plus shared client dependencies. Narrow that only when the user names a route, a dependency, a feature, or some other subset. Then choose the mode. **Audit** is the default — produce analyzer artifacts and report candidates, leaving application source, dependencies, and lockfiles exactly as they are. **Fix** mode needs an explicit request to change the app. Before altering visible behaviour, timing, compatibility, or a trust boundary, ask.

Two neighbouring jobs belong to other skills. For a route's static App Shell, use [`next-cache-components-optimizer`](https://github.com/vercel/next.js/tree/canary/skills/next-cache-components-optimizer), installing it first if it is missing (`npx skills add https://github.com/vercel/next.js/tree/canary/skills/next-cache-components-optimizer`). For navigation prefetching, use [`next-partial-prefetching-optimizer`](https://github.com/vercel/next.js/tree/canary/skills/next-partial-prefetching-optimizer), likewise installing first if needed (`npx skills add https://github.com/vercel/next.js/tree/canary/skills/next-partial-prefetching-optimizer`).

**Done when:** scope (whole app or the user's subset), mode, and intended behaviour are written down. A request to capture or export data is audit mode; it is not permission to fix anything.

## 2. Capture a baseline and export it

Work from the app directory, using its own package manager. Check `next analyze --help` for capture options and `next analyze export --help` for replay options in the installed CLI. Either reuse a saved snapshot you have selected, or capture a fresh one under a distinctive name; then export it through gzip at the default compression level. Keep the before and after `.jsonl.gz` files separate.

**Sandbox warning:** if the agent's sandbox forbids binding TCP ports — Codex's does — the `next analyze --output` capture **must** run outside the sandbox. Do not attempt it inside, even though `--output` never serves the analyzer UI.

The pipeline, in Bash:

```bash
set -o pipefail
# Capture only when a new baseline is needed
pnpm exec next analyze --output --snapshot 'audit-before-unique-1'
pnpm exec next analyze export --snapshot 'audit-before-unique-1' | gzip > /tmp/analyze-app-before.jsonl.gz
```

`--output` builds and saves the binary/UI artifacts without serving anything. `next analyze export` replays a saved snapshot without building; stdout carries one typed JSON record per line and errors go to stderr. Leave `--route` off for whole-app analysis and add it for a user-specified route — bearing in mind the route filter retains the whole-app module graph, so the scoping happens in the next step.

With a custom `distDir`, replay needs `--dist-dir <configured-directory>` (relative or absolute): capture loads the app config, replay does not. `--snapshot <name>` picks a retained snapshot by name; omitting it selects the newest. Capture invents a unique timestamp name when none is given, and **replaces** an existing capture when an explicit name is reused — so give before and after distinct names (spaces are allowed) to preserve both baselines. For interactive exploration, capture without `--output` to serve the UI; `next build --analyze` also produces replayable data.

**Done when:** the chosen capture is identified, the export succeeded, and the baseline file, snapshot name, and analysis scope are recorded. Check the whole pipeline's exit status before processing the compressed file: `pipefail` stops gzip from masking a failed export. Export validates one route at a time, so a failure can leave a partial archive that `gzip -t` still accepts. If export or gzip fails, discard the output.

## 3. Read the evidence properly

Resolve the schema from the app's **installed Next.js**, through its Node launcher:

```bash
pnpm exec node -p "require.resolve('next/analyze/graph-v1.schema.json')"
```

Its descriptions define record meanings, joins, attribution, and coverage — read them. Stream the dump with `gzip -dc /tmp/analyze-app-before.jsonl.gz` into a line-oriented analysis script instead of loading it all into context. Use the schema to interpret client and server contributions across every route in scope, and to choose the metric you will judge by.

**Done when:** the baseline's route-attributed client/server contributions and the chosen metric are identified. Treat all of this as **build evidence**: claims about actual browser requests, timing, or transfer savings require separate, runtime evidence.

## 4. Make the case for each candidate

Inspect the real project source and the exact importers. Rank client-output contributions — across the whole app, or within the user's scope — by attributed size, repetition, likely runtime cost, whether they are needed before interaction, and correctness risk.

### The community → min-cut pass

For a broad audit hunting opportunities across several features, or facing a long contributor list, follow the initial ranking with **community detection → target selection → directed min-cut → source validation**. Read [Graph methods](references/graph-methods.md) before building any graph or running solvers.

1. Rank the detected communities by scoped client-output attribution and inspect their inbound importers.
2. Pick large communities — or optional feature regions inside them — that could plausibly wait for interaction. Record why each chosen region is optional under the route's render conditions.
3. Run directed min-cuts from the verified client roots to those targets, looking for small sets of importer changes that could detach them.
4. Validate the cut edges against source and behaviour constraints. Account for every investigated target as a candidate, a rejected cut, or an evidence gap.

For a narrow audit of one named dependency or feature, direct importer reasoning is enough when it fully accounts for the relevant paths and the proposed boundary; record why the paired pass would add no useful target discovery. If graph evidence or tooling blocks the pass, record the blocker and limit the conclusions to match.

### Graph-evidence checklist

Complete this for every candidate before proposing an edit. Mark inapplicable items with the reason; give missing evidence an explicit gap.

- **Scope** — the affected routes, snapshot, render conditions, client/server output class, exact target identities, and metric. For reachability claims, name every selected client root, applicable client references included.
- **Coverage** — summarise relevant unsupported outputs and absent group triggers, and what they do to the claim. When completeness is uncertain, scope conclusions to the known subgraph.
- **Attribution** — count each selected output contribution exactly once. Record how repeated records were handled, keep source paths distinct from module identities, explain any mapping used for solver weights, and preserve unknown weights as gaps.
- **Reachability** — for a lazy boundary, examine **all** synchronous root-to-target paths, alternate importers, and cycles, including a target that is itself a root. Record which paths the proposed boundary severs and which remain reachable. Verify async and erased type-only imports against the source.
- **Source checks** — inspect import triggers, mount-time preloading, module side effects, and shared routes. Record the conditions under which an async import actually executes. The graph establishes indexed reachability; only an after snapshot verifies emitted outputs and attribution changes.
- **Method** — record the chosen method, its parameters, and why it fits this candidate.

For lazy interaction features, duplicate packages, server-rendered display work, or other attributed assets, read the matching section of [Fix patterns](references/fix-patterns.md) before proposing an edit.

**Done when:** the paired pass and the disposition of its targets are recorded — or the narrow-scope skip reason or blocker is explicit. Every candidate has a completed checklist, its exact source and importer, a proposed edit, and named behaviour checks. Label heuristics as heuristics, and qualify any conclusion an evidence gap touches. Reporting (step 6) is what completes **audit** mode.

## 5. Verify one change at a time — fix mode only

Make a single small, cohesive change. Capture and export an after snapshot under a new name, then compare the **same analysis scope, output class, and metric** against the baseline. For whole-app analysis, account for changes across all routes, shared dependencies included. Run the relevant behaviour tests and type-checking; when verifying the edit in the running app, use [`next-dev-loop`](https://github.com/vercel/next.js/tree/canary/skills/next-dev-loop), installing it first if unavailable (`npx skills add https://github.com/vercel/next.js/tree/canary/skills/next-dev-loop`).

**Done when:** the change is kept only if the scoped metric improves *and* the intended behaviour passes its checks. A change failing either condition gets reverted. If checks are blocked, report the unverified edit and the blocker rather than accepting it. Record the accepted after snapshot as the new baseline before attempting another edit.

## 6. Report, then stop

An audit report lists candidates; a fix report lists accepted edits plus any reverted or unverified attempts. Include snapshot names, scoped attribution and deltas, exact source and importer, behaviour-check results, and blockers. For a graph cut, add its route and render conditions, roots, target, and unknowns. Keep source facts, build evidence, heuristics, and separately observed runtime facts clearly distinguished.

**Done when:** every scoped candidate or attempted edit is accounted for, backed by evidence or by a stated gap.
