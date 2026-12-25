---
name: verification-before-completion
description: Before saying work is complete, fixed or passing — and before committing or opening a PR — run the verification command and read its output. Evidence first, assertions after.
---

# Prove it before you claim it

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Evidence before claims, every time. Bending the wording bends nothing: the spirit binds as much as the letter.

## The rule with no exceptions

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

No verification run in this message, no claim that anything passes.

## The gate

Before stating any status, or expressing satisfaction with the work:

1. **Identify** which command would actually prove the claim.
2. **Run** that command in full, fresh.
3. **Read** the whole output; check the exit code; count failures.
4. **Compare** output against the claim. Mismatch: report the real status with its evidence. Match: make the claim, evidence attached.
5. Only now speak.

Skipping a step is not verification; it is guessing dressed up.

## Claims and what actually proves them

| Claim | Proof required | Not enough |
|---|---|---|
| Tests pass | Test output showing 0 failures | An earlier run, "should pass" |
| Linter clean | Linter output showing 0 errors | A partial check, extrapolation |
| Build succeeds | Build command exiting 0 | Linter passing, logs looking fine |
| Bug fixed | The original symptom, retested, passing | Code changed, fix assumed |
| Regression test works | A verified red-green cycle | The test passing once |
| Agent finished | VCS diff showing the changes | The agent reporting "success" |
| Requirements met | A line-by-line checklist | Tests passing |

## Stop signs

- "should", "probably", "seems to"
- Satisfaction expressed before verification ("Great!", "Perfect!", "Done!")
- About to commit, push or open a PR unverified
- Believing an agent's success report
- Partial verification treated as sufficient
- "Just this once"
- Being tired and wanting it over
- Any phrasing that implies success without a verification run behind it

## Excuses, answered

| Excuse | Answer |
|---|---|
| "Should work now" | Run the verification |
| "I'm confident" | Confidence is not evidence |
| "Just this once" | No exceptions exist |
| "Linter passed" | A linter is not a compiler |
| "Agent said success" | Verify independently |
| "I'm tired" | Exhaustion excuses nothing |
| "Partial check is enough" | Partial proves nothing |
| "Different words, rule doesn't apply" | Spirit over letter |

## What it looks like in practice

**Tests:** run the command, see 34/34 pass, then say "All tests pass". Never "Should pass now" or "Looks correct".

**Regression tests:** write it, run (pass), revert the fix, run (must fail), restore, run (pass). Claiming a regression test without that red-green cycle proves nothing.

**Build:** run it, see exit 0, say "Build passes". A passing linter says nothing about compilation.

**Requirements:** re-read the plan, build a checklist, verify each item, report gaps or completion. "Tests pass, phase complete" skips the actual question.

**Delegation:** an agent's success report triggers a VCS diff check and independent verification before you report the real state.

## Scope

This applies before every success or completion claim in any wording, every expression of satisfaction, every positive statement about the state of the work, committing, PR creation, task completion, moving to the next task, and delegating to agents. Paraphrases, synonyms and mere implications of success all count.
