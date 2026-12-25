---
name: gha-security-review
description: 'Security review of GitHub Actions workflows for exploitation vulnerabilities. Use when asked to "review GitHub Actions", "audit workflows", "check CI security", "GHA security", or "workflow security review", or to review .github/workflows/ for pwn requests, expression injection, credential theft, and supply-chain attacks. Exploitation-focused, with concrete PoC scenarios.'
allowed-tools: Read Grep Glob Bash Task
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

<!--
Attack patterns and real-world examples sourced from the HackerBot Claw campaign analysis
by StepSecurity (2025): https://www.stepsecurity.io/blog/hackerbot-claw-github-actions-exploitation
-->

# GitHub Actions Security Review

Hunt exploitable vulnerabilities in GitHub Actions workflows. Every finding MUST carry a concrete exploitation scenario — if you can't build the attack, don't report it. The patterns here come from real GitHub Actions exploits, not generic CI/CD theory.

## Scope

Review the workflows provided (file, diff, or repo), researching the codebase as needed to trace complete attack paths before reporting.

**Files to review:**

- `.github/workflows/*.yml` — all workflow definitions
- `action.yml` / `action.yaml` — composite actions in the repo
- `.github/actions/*/action.yml` — local reusable actions
- Config files workflows load: `CLAUDE.md`, `AGENTS.md`, `Makefile`, shell scripts under `.github/`

**Out of scope:** workflows in other repositories (note the dependency only) and GitHub App installation permissions (note if relevant).

## Threat model

Report only what an **external attacker** — someone **without** write access — can exploit. That attacker can open PRs from forks, create issues, and post comments; they cannot push branches, trigger `workflow_dispatch`, or run manual workflows.

So **don't flag** anything needing write access:

- `workflow_dispatch` input injection
- expression injection in `push`-only workflows on protected branches
- `workflow_call` input injection where every caller is internal
- secrets in `workflow_dispatch`/`schedule`-only workflows

## Confidence bar

HIGH and MEDIUM confidence only; theoretical issues don't get reported.

| Confidence | Criteria | Action |
|---|---|---|
| **HIGH** | Full attack path traced, exploitability confirmed | Report with exploitation scenario and fix |
| **MEDIUM** | Attack path partially confirmed, one uncertain link | Report as needs verification |
| **LOW** | Theoretical, or mitigated elsewhere | Do not report |

Every HIGH finding needs all five elements:

1. **Entry point** — how the attacker gets in (fork PR, issue comment, branch name…)
2. **Payload** — what they send (actual code/YAML/input)
3. **Execution mechanism** — how the payload runs (expression expansion, checkout + script…)
4. **Impact** — what they gain (token theft, code execution, repo write access)
5. **PoC sketch** — concrete steps the attacker would follow

Can't construct all five? It drops to MEDIUM (needs verification).

## Step 1: Classify triggers, load references

For each workflow, identify its triggers and load the matching reference — selectively, only what's relevant:

| Trigger / pattern | Reference |
|---|---|
| `pull_request_target` | `references/pwn-request.md` |
| `issue_comment` with command parsing | `references/comment-triggered-commands.md` |
| `${{ }}` in `run:` blocks | `references/expression-injection.md` |
| PATs / deploy keys / elevated credentials | `references/credential-escalation.md` |
| Checkout of PR code + config file loading | `references/ai-prompt-injection-via-ci.md` |
| Third-party actions (especially unpinned) | `references/supply-chain.md` |
| `permissions:` block or secrets usage | `references/permissions-and-secrets.md` |
| Self-hosted runners, cache/artifact usage | `references/runner-infrastructure.md` |
| Any confirmed finding | `references/real-world-attacks.md` |

## Step 2: Check each vulnerability class

**Check 1 — Pwn request.** Does the workflow use `pull_request_target` AND check out fork code? Look for `actions/checkout` with `ref:` pointing at the PR head, local actions (`./.github/actions/`) that would come from the fork, and any `run:` step executing code from the checked-out PR.

**Check 2 — Expression injection.** Are `${{ }}` expressions inside `run:` blocks of externally triggerable workflows? Map every `${{ }}` in every `run:` step; confirm the value is attacker-controlled (PR title, branch name, comment body — not numeric IDs, SHAs, or repository names); confirm it sits in `run:`, not `if:`, `with:`, or job-level `env:`.

**Check 3 — Unauthorized command execution.** Does an `issue_comment`-triggered workflow run commands without authorization? Is there an `author_association` check? Can any GitHub user trigger the command? Does the handler also use injectable expressions?

**Check 4 — Credential escalation.** Are elevated credentials (PATs, deploy keys) reachable by untrusted code? What's each secret's blast radius? Could a compromised workflow steal long-lived tokens?

**Check 5 — Config file poisoning.** Does the workflow load configuration from PR-supplied files — AI agent instructions (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`), build configuration (`Makefile`, shell scripts)?

**Check 6 — Supply chain.** Are **third-party** actions pinned to full SHAs? Pin third-party/external actions and reusable workflows only. Do **not** flag first-party `actions/*` or `github/*` on version tags, nor same-repo/vendored (`./.github/actions/...`) actions as pinning issues. Report only when the job holds secrets, OIDC, a write token, or release/deploy/package/signing power — unprivileged read-only CI is not a finding.

**Check 7 — Permissions and secrets.** Are workflow permissions minimal and secrets properly scoped?

**Check 8 — Runner infrastructure.** Are self-hosted runners, caches, and artifacts used securely?

## Safe patterns — do not flag

Check whether the pattern is actually safe before reporting:

| Pattern | Why it's safe |
|---|---|
| `pull_request_target` WITHOUT checking out fork code | Attacker code never executes |
| `${{ github.event.pull_request.number }}` in `run:` | Numeric only — not injectable |
| `${{ github.repository }}` / `github.repository_owner` | Controlled by the repo owner |
| `${{ secrets.* }}` | Not an expression-injection vector |
| `${{ }}` in `if:` conditions | Evaluated by the Actions runtime, not the shell |
| `${{ }}` in `with:` inputs | Passed as string parameters, not shell-evaluated |
| Third-party actions pinned to full SHA | Immutable reference |
| First-party `actions/*` / `github/*` on version tags | Outside third-party pinning policy |
| Same-repo / vendored local actions | Not third-party supply chain (review pwn-request separately) |
| `pull_request` trigger (not `_target`) | Runs in fork context with a read-only token |
| Any expression in `workflow_dispatch`/`schedule`/`push` to protected branches | Needs write access — outside the threat model |

The key distinction: `${{ }}` is dangerous in `run:` blocks (shell expansion) but safe in `if:`, `with:`, and job/step-level `env:` (Actions runtime evaluation).

## Step 3: Validate before reporting

Read the actual workflow YAML and trace the complete attack path:

1. **Read the full workflow** — grep output alone isn't enough.
2. **Trace the trigger** — confirm the event and any `if:` conditions gating execution.
3. **Trace the expression/checkout** — confirm it's in a `run:` block or genuinely references fork code.
4. **Confirm attacker control** — the value maps to something an external attacker sets.
5. **Check existing mitigations** — env-var wrapping, author_association checks, restricted permissions, SHA pinning.

Any broken link → MEDIUM (needs verification) or drop the finding. **No check produced a finding? Report zero findings. Never invent issues.**

## Step 4: Report

````markdown
## GitHub Actions Security Review

### Findings

#### [GHA-001] [Title] (Severity: Critical/High/Medium)
- **Workflow**: `.github/workflows/release.yml:15`
- **Trigger**: `pull_request_target`
- **Confidence**: HIGH — confirmed through attack path tracing
- **Exploitation Scenario**:
  1. [Step-by-step attack]
- **Impact**: [What attacker gains]
- **Fix**: [Code that fixes the issue]

### Needs Verification
[MEDIUM confidence items, with what to verify]

### Reviewed and Cleared
[Workflows reviewed and confirmed safe]
````

No findings: "No exploitable vulnerabilities identified. All workflows reviewed and cleared."
