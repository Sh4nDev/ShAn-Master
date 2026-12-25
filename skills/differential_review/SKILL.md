---
name: differential-review
description: "Security-focused review of a code change against its baseline: depth adapts to codebase size, git blame supplies context, blast radius is counted in callers, test coverage of the modified code is checked, and findings land in a markdown report. Use when reviewing a PR, commit, or diff for vulnerabilities, checking whether a change revives a previously fixed bug, asking what else a change could break, or finding modified code no test covers."
allowed-tools: Read Write Grep Glob Bash
---

# Differential Security Review

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Reviewing a PR, commit, or diff through a security lens — what changed, what it touches, and what it might quietly reopen.

## Principles

1. **Risk first** — auth, crypto, value transfer, and external calls get the attention before anything else.
2. **Evidence, not vibes** — every finding stands on git history, line numbers, and a concrete attack scenario.
3. **Adaptive depth** — effort scales with codebase size (SMALL / MEDIUM / LARGE).
4. **Honest limits** — state coverage boundaries and confidence explicitly.
5. **A file at the end** — always produce the comprehensive markdown report; chat-only findings evaporate.

## Excuses that don't hold

| Rationalization | Why it's wrong | What to do instead |
|-----------------|----------------|--------------------|
| "Small PR, quick review" | Heartbleed was 2 lines | Classify by risk, not size |
| "I know this codebase" | Familiarity breeds blind spots | Build explicit baseline context |
| "Git history takes too long" | History is where regressions hide | Never skip Phase 1 |
| "Blast radius is obvious" | You'll miss transitive callers | Calculate it quantitatively |
| "No tests = not my problem" | Missing tests raise the risk rating | Flag it in the report, elevate severity |
| "Just a refactor, no security impact" | Refactors break invariants | Treat as HIGH until proven LOW |
| "I'll explain verbally" | No artifact = findings lost | Always write the report |

## Quick reference

### Depth by codebase size

| Size | Strategy | Approach |
|------|----------|----------|
| SMALL (<20 files) | DEEP | Read all dependencies, full git blame |
| MEDIUM (20–200) | FOCUSED | 1-hop dependencies, priority files |
| LARGE (200+) | SURGICAL | Critical paths only |

### What sets the risk level

| Level | Triggers |
|-------|----------|
| HIGH | Auth, crypto, external calls, value transfer, validation removal |
| MEDIUM | Business logic, state changes, new public APIs |
| LOW | Comments, tests, UI, logging |

## Workflow at a glance

```
Pre-Analysis → Phase 0: Triage → Phase 1: Code Analysis → Phase 2: Test Coverage
    ↓              ↓                    ↓                        ↓
Phase 3: Blast Radius → Phase 4: Deep Context → Phase 5: Adversarial → Phase 6: Report
```

## Where to read next

```
Starting a review?
├─ Need the detailed phase-by-phase methodology?
│  └─ methodology.md — Pre-Analysis + Phases 0–4 (triage, code analysis,
│     test coverage, blast radius)
├─ Analyzing a HIGH RISK change?
│  ├─ adversarial.md — Phase 5: attacker modeling, exploit scenarios,
│  │  exploitability rating
│  └─ Or delegate to the differential-review:adversarial-modeler agent
│     for autonomous attacker modeling with concrete exploit scenarios
├─ Writing the final report?
│  └─ reporting.md — Phase 6: structure, templates, formatting
├─ Hunting a specific vulnerability pattern?
│  └─ patterns.md — regressions, reentrancy, access control, overflow, …
└─ Quick triage only?
   └─ Use the Quick Reference above and skip the detailed docs
```

## The adversarial-modeler agent

**`differential-review:adversarial-modeler`** takes the attacker's seat on HIGH RISK changes and builds exploit scenarios, following the 5-step adversarial methodology (attacker model, attack vectors, exploitability rating, exploit scenario, baseline cross-reference) and emitting structured vulnerability reports. Delegate Phase 5 work on high-risk changes to it, passing that full namespaced name as `subagent_type` — a bare `adversarial-modeler` is unregistered and the dispatch fails at runtime.

## Quality checklist

Before delivering:

- [ ] Every changed file analyzed
- [ ] Git blame run on removed security code
- [ ] Blast radius calculated for HIGH risk changes
- [ ] Attack scenarios concrete, not generic
- [ ] Findings cite specific line numbers and commits
- [ ] Report file generated
- [ ] User notified with a summary

## Working with sibling skills

- **audit-context-building** — builds the baseline context in Pre-Analysis and the deep context for HIGH RISK changes in Phase 4.
- **issue-writer** — turns findings into formal audit reports: `issue-writer --input DIFFERENTIAL_REVIEW_REPORT.md --format audit-report`.

## What reviews look like at each scale

**Quick triage (small PR).** 5 files, 2 of them HIGH RISK. Classify each file (2 HIGH, 3 LOW), focus on the HIGH pair, git-blame the removed code, write a minimal report. Around 30 minutes.

**Standard review (medium codebase).** 80 files, 12 HIGH RISK changes. FOCUSED strategy per methodology.md: full workflow on HIGH RISK files, surface scan on MEDIUM, LOW skipped, complete report with all sections. Around 3–4 hours.

**Deep audit (large, critical change).** 450 files, an auth system rewrite. SURGICAL strategy plus audit-context-building for the baseline, deep analysis on the auth changes only, blast radius, adversarial modeling, comprehensive report. Around 6–8 hours.

## When this skill is the wrong tool

- **Greenfield code** — no baseline exists to diff against
- **Documentation-only changes** — no security impact
- **Formatting/linting** — cosmetic
- **The user explicitly wants a quick summary only** — they accept the risk

Use ordinary code review for those.

## Red flags — stop and investigate

- Code removed that came from "security", "CVE", or "fix" commits
- Access-control modifiers stripped (`onlyOwner` gone, `internal` → `external`)
- Validation removed with nothing replacing it
- External calls added without checks
- High blast radius (50+ callers) combined with a HIGH risk change

Any of these demands adversarial analysis even during quick triage.

## Habits that make reviews good

Do: start with git blame on removed code; calculate blast radius early so you can prioritize; write concrete attack scenarios; cite line numbers and commits; be honest about coverage limits; always generate the output file.

Don't: skip git history; file generic findings without evidence; claim full analysis when you were time-limited; forget test coverage; miss a high blast radius; deliver the report only in chat.

## Supporting documents

- **[methodology.md](methodology.md)** — the detailed phase-by-phase workflow (Phases 0–4)
- **[adversarial.md](adversarial.md)** — attacker modeling and exploit scenarios (Phase 5)
- **[reporting.md](reporting.md)** — report structure and formatting (Phase 6)
- **[patterns.md](patterns.md)** — common vulnerability patterns

First time here? Start with [methodology.md](methodology.md) for the complete workflow. Experienced users can navigate from this page's Quick Reference and decision tree.
