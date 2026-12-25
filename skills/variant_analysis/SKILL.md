---
name: variant-analysis
description: After one bug is found, hunt down its siblings — every other place the same root cause shows up across the codebase. Use right after a vulnerability, logic bug, or bad pattern surfaces in a specific file, including casual phrasings like "are there others like this?" or "is this the same bug?". Also covers generalising a known instance into a CodeQL or Semgrep query for the whole pattern family, and triaging look-alike candidates against a known root cause. Not for first-time discovery with no bug in hand.
---

# Hunting Bug Variants

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

One bug in hand usually means more of the same root cause elsewhere, and the siblings rarely sit in the module where the first one turned up. This skill is the systematic sweep for them.

## Reach for it when

- A vulnerability is confirmed and similar instances need finding.
- A CodeQL or Semgrep query for a security pattern is being built or refined.
- A systematic audit follows an initial discovery.
- One root cause needs tracing through the different code paths where it can manifest.

## Leave it alone when

- Nothing has been found yet — that is initial discovery, which belongs to audit-context-building or a domain-specific audit.
- The review is general, with no known pattern to search for.
- The deliverable is fix recommendations — that is issue-writer's job.
- The code itself is still unfamiliar — build audit context first.

## The five steps

Read each step's reference when you arrive at that step, not all up front.

**1. Understand the original.** Extract the root cause — why the code is wrong, not merely what it does — and list the directions a variant could hide in: related identifiers, other manifestations of the same mistake, data-type edge cases.
→ [references/root-cause.md](references/root-cause.md)

**2. Match it exactly.** Write a pattern that hits only the known instance and confirm it actually hits. A pattern matching nothing means the bug is misunderstood, and every search built on it would be calibrated against the wrong code.

**3–4. Widen one element at a time.** Climb from the exact match toward the full pattern family, running the search and reading every match after each single change. When more than half the matches are noise, stop widening.
→ [references/searching.md](references/searching.md) — the abstraction ladder, tool selection, false-positive filters.

**5. Triage.** Decide which candidates are real, and attach a severity to each verdict.
→ [references/triage.md](references/triage.md)

**Then write it up**, including the patterns that failed and a CI rule that prevents regression.
→ [references/reporting.md](references/reporting.md)

## Running it as a workflow

The plugin ships `/variant-analysis:variants`, which runs the five steps across parallel subagents — one per expansion axis, looping until a sweep stops turning up anything new. Each stage reads the reference matching its job.

Choose the workflow when the codebase is large or the root cause has many manifestations. Work the steps directly when the search is narrow or you want a say in each generalisation.

## How these hunts usually fail

1. **Scope too narrow** — searching only the module the original bug lived in.
2. **Pattern too specific** — keying on one attribute and missing the family around it.
3. **One manifestation only** — chasing a single expression of the root cause.
4. **Happy-path testing** — never trying null, empty, and boundary cases.
5. **Generalising too fast** — abstracting several elements at once, so noise cannot be blamed on any one of them.

The first three are addressed in root-cause.md and searching.md; the fourth in triage.md.

## Resources

- **CodeQL** (`resources/codeql/`): `python.ql`, `javascript.ql`, `java.ql`, `go.ql`, `cpp.ql`
- **Semgrep** (`resources/semgrep/`): `python.yaml`, `javascript.yaml`, `java.yaml`, `go.yaml`, `cpp.yaml`
- **Report template**: `resources/variant-report-template.md`
