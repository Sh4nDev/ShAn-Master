---
name: fp-check
description: "Work through a suspected security bug methodically to weed out false positives, ending in a documented TRUE POSITIVE or FALSE POSITIVE verdict for each. Use it when asked whether a particular finding is real, exploitable or a false alarm, or to verify a suspected vulnerability — not for hunting new bugs."
allowed-tools: Read Grep Glob LSP Bash Task Write Edit AskUserQuestion TaskCreate TaskUpdate TaskList TaskGet
---

# Checking for False Positives

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Reach for this when

- "Is this bug real?" / "is this a true positive?"
- "Is this a false positive?" / "verify this finding"
- "Check if this vulnerability is exploitable"
- Any request to verify or validate one specific suspected bug

## Leave it alone when

- The job is finding bugs ("find bugs", "security analysis", "audit code")
- It is a general review for style, performance or maintainability
- The work is feature development, refactoring or anything non-security
- The user explicitly wants a quick scan with no verification

## Excuses to refuse

Catch yourself thinking any of these and STOP.

| Excuse | Why it fails | What to do instead |
|---|---|---|
| "Rapid analysis of remaining bugs" | Every bug gets full verification | Go back to the task list; take the next bug through all phases |
| "This pattern looks dangerous, so it's a vulnerability" | Pattern-spotting is not analysis | Trace the data flow completely before concluding anything |
| "Skipping full verification for efficiency" | Partial analysis is not allowed | Run every step of the chosen verification path |
| "The code looks unsafe, reporting without tracing data flow" | Unsafe-looking code may be validated upstream | Trace the whole path from source to sink |
| "Similar code was vulnerable elsewhere" | Validation, callers and protections differ per context | Verify this exact instance on its own |
| "This is clearly critical" | LLMs lean toward seeing bugs and inflating severity | Finish the devil's-advocate review; prove it with evidence |

---

## Step 0: Pin down the claim and its context

Before analysing anything, restate the bug in your own words. If you cannot do that clearly, ask the user. Half of all false positives die here — the claim stops making sense once stated precisely.

Write down:

- **The exact claim** — e.g. "heap buffer overflow in `parse_header()` when `content_length` exceeds 4096"
- **The alleged root cause** — e.g. "missing bounds check before `memcpy` at line 142"
- **The supposed trigger** — e.g. "attacker sends an HTTP request with an oversized Content-Length header"
- **The claimed impact** — e.g. "remote code execution via controlled heap corruption"
- **The threat model** — what privilege does this code run at? Is it sandboxed? What can the attacker already do before triggering it? ("unauthenticated remote attacker" vs "privileged local user"; "inside the Chrome renderer sandbox" vs "root, no sandbox")
- **The bug class** — classify it and consult [bug-class-verification.md]({baseDir}/references/bug-class-verification.md) for class-specific requirements on top of the generic phases below
- **Execution context** — when and how normal execution reaches this path
- **Callers** — what calls this code, and what constraints do they impose on its input?
- **Architectural context** — is this one layer of a larger security system?
- **History** — recent changes, known issues, earlier security reviews of this area

## Choosing a path: standard or deep

After Step 0, pick one.

### Standard verification

Use it when ALL of these hold:

- The claim is clear and specific, not vague
- One component only — the bug path crosses no component boundary
- A well-understood bug class (buffer overflow, SQL injection, XSS, integer overflow…)
- No concurrency or async in the trigger
- Data flows straightforwardly from source to sink

Follow [standard-verification.md]({baseDir}/references/standard-verification.md). No task tracking: work the linear checklist in order, documenting findings as you go.

### Deep verification

Use it when ANY of these hold:

- The claim is ambiguous and reads several ways
- The path crosses components (data through 3+ modules or services)
- Race conditions, TOCTOU or concurrency in the trigger
- A logic bug with no clear spec to verify against
- Standard verification proved inconclusive or escalated
- The user explicitly asks for full verification

Follow [deep-verification.md]({baseDir}/references/deep-verification.md). Track each phase as a task with explicit dependencies and run the phases through the plugin's analysis agents.

### Default

Start standard. It carries two built-in escalation checkpoints that route to deep when the linear checklist is outgrown.

## Verifying several bugs at once

1. Run Step 0 for every bug first — restating claims collapses obvious false positives on the spot.
2. Route each bug independently; some will be standard, others deep.
3. Clear the standard-routed bugs before the deep ones.
4. Once all are verified, look for **exploit chains** — findings that failed gate review alone may combine into a viable attack.

## Final summary

After ALL suspected bugs are processed, report:

1. **Counts** — X TRUE POSITIVES, Y FALSE POSITIVES
2. **TRUE POSITIVE list** — each with a brief description of the vulnerability
3. **FALSE POSITIVE list** — each with a brief reason for rejection

## References

- [Standard Verification]({baseDir}/references/standard-verification.md) — the linear single-pass checklist for straightforward bugs
- [Deep Verification]({baseDir}/references/deep-verification.md) — full task-based orchestration for complex bugs
- [Gate Reviews]({baseDir}/references/gate-reviews.md) — six mandatory gates and the verdict format
- [Bug-Class Verification]({baseDir}/references/bug-class-verification.md) — requirements per class: memory corruption, logic bugs, race conditions, integer issues, crypto, injection, info disclosure, DoS, deserialization
- [False Positive Patterns]({baseDir}/references/false-positive-patterns.md) — a 13-item checklist and red flags for common false-positive shapes
- [Evidence Templates]({baseDir}/references/evidence-templates.md) — templates for data flow, mathematical proofs, attacker control and devil's-advocate reviews
