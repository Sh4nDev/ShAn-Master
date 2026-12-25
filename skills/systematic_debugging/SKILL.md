---
name: systematic-debugging
description: Use whenever a bug, test failure, or unexpected behaviour appears — before proposing any fix.
---

# Debugging Systematically

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The principle

Find the root cause first, always. A fix aimed at the symptom is a failure, however quickly it makes the red go away.

Breaking the letter of this process breaks its spirit too.

## The iron law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

Until Phase 1 is complete, proposing fixes is not allowed.

## When this applies

Any technical problem at all:

- Failing tests
- Production bugs
- Unexpected behaviour
- Performance problems
- Build failures
- Integration issues

**Especially when:**

- Time pressure makes guessing tempting
- A "just one quick fix" looks obvious
- Several fixes have already been tried
- The previous fix did not work
- You do not fully understand the issue

**Do not skip it because:**

- The issue looks simple — simple bugs have root causes too
- You are in a hurry — rushing guarantees rework
- Someone wants it fixed NOW — systematic beats thrashing for speed

## The four phases

Complete each phase before starting the next.

### Phase 1 — Investigate the root cause

**Before attempting any fix:**

1. **Read the error properly**
   - Do not skim past errors or warnings
   - The exact solution is often inside them
   - Read stack traces in full
   - Note line numbers, file paths, error codes

2. **Reproduce it reliably**
   - Can you trigger it on demand?
   - What are the exact steps?
   - Does it happen every time?
   - Not reproducible → gather more data; do not guess

3. **Check what changed recently**
   - What could have introduced this?
   - Git diff and recent commits
   - New dependencies, config changes
   - Environmental differences

4. **In multi-component systems, gather evidence first**

   When the system has several components (CI → build → signing, API → service → database), instrument the boundaries before proposing anything:

   ```
   For EACH component boundary:
     - Log what data enters the component
     - Log what data leaves it
     - Verify environment/config propagation
     - Check state at each layer

   Run once to see WHERE it breaks
   THEN analyse the evidence to find the failing component
   THEN investigate that component specifically
   ```

   Example, across layers:

   ```bash
   # Layer 1: Workflow
   echo "=== Secrets available in workflow: ==="
   echo "IDENTITY: $([ -n "${IDENTITY:-}" ] && echo SET || echo UNSET)"

   # Layer 2: Build script
   echo "=== Env vars in build script: ==="
   printenv IDENTITY >/dev/null 2>&1 && echo "IDENTITY in environment" || echo "IDENTITY not in environment"

   # Layer 3: Signing script
   echo "=== Keychain state: ==="
   security list-keychains
   security find-identity -v

   # Layer 4: Actual signing
   codesign --sign "$IDENTITY" --verbose=4 "$APP"
   ```

   This pinpoints the failing layer (secrets → workflow ✓, workflow → build ✗).

5. **Trace the data flow**

   When the error sits deep in a call stack, see `root-cause-tracing.md` in this directory for the full backward-tracing technique. The short version:
   - Where does the bad value originate?
   - What called this with a bad value?
   - Keep tracing upward until you reach the source
   - Fix at the source, not at the symptom

### Phase 2 — Analyse the pattern

**Understand the pattern before fixing:**

1. **Find working examples**
   - Similar code in the same codebase that works
   - What resembles the broken thing but functions?

2. **Compare against references**
   - Implementing a known pattern? Read the reference implementation completely
   - No skimming — every line
   - Understand it fully before applying it

3. **List the differences**
   - Working versus broken: what differs?
   - Every difference, however small
   - Never assume "that can't matter"

4. **Understand the dependencies**
   - What other components does this need?
   - Which settings, config, environment?
   - What does it assume?

### Phase 3 — Hypothesis, then test

**Work like a scientist:**

1. **One hypothesis**
   - State it plainly: "I think X is the root cause because Y"
   - Write it down
   - Specific, not vague

2. **Test it minimally**
   - The smallest possible change that tests the hypothesis
   - One variable at a time
   - Never fix several things at once

3. **Verify before moving on**
   - Worked? → Phase 4
   - Did not work? → new hypothesis
   - Do not pile more fixes on top

4. **Admit what you do not know**
   - Say "I don't understand X"
   - Do not pretend
   - Ask for help, research further

### Phase 4 — Implement the fix

**Fix the cause, not the symptom:**

1. **Create a failing test first**
   - The simplest possible reproduction
   - Automated test if possible; a one-off script if there is no framework
   - This must exist before the fix
   - Use the `superpowers:test-driven-development` skill for writing proper failing tests

2. **One fix**
   - Aimed at the identified root cause
   - A single change at a time
   - No "while I'm here" improvements, no bundled refactoring

3. **Verify**
   - Does the test pass now?
   - Did anything else break?
   - Is the issue actually resolved?
   - Use the `superpowers:verification-before-completion` skill before claiming success

4. **If the fix fails**
   - Stop and count your attempts
   - Fewer than 3: back to Phase 1 with the new information
   - **3 or more: stop and question the architecture (step 5)**
   - No Fix #4 without an architectural discussion

5. **Three failed fixes means question the architecture**

   The pattern that signals an architectural problem:
   - Each fix exposes new shared state, coupling, or trouble somewhere else
   - Fixes demand "massive refactoring" to land
   - Each fix creates fresh symptoms elsewhere

   Stop and question the fundamentals:
   - Is this pattern fundamentally sound?
   - Are we persisting through sheer inertia?
   - Refactor the architecture, or keep patching symptoms?

   Discuss with your human partner before more fixes. This is not a failed hypothesis; it is a wrong architecture.

## Red flags — stop and return to process

Catch yourself thinking any of these?

- "Quick fix now, investigate later"
- "Just try changing X and see"
- "Add several changes, run the tests"
- "Skip the test, I'll verify manually"
- "It's probably X, let me fix that"
- "I don't fully understand, but this might work"
- "The pattern says X but I'll adapt it"
- "Here are the main problems: [fixes listed without investigation]"
- Solutions proposed before the data flow was traced
- **"One more fix attempt" after 2+ tries**
- **Each fix revealing a new problem somewhere else**

Every one of these means: **stop, back to Phase 1.** And if 3+ fixes have failed, question the architecture (Phase 4, step 5).

## Signals from your human partner

Watch for these redirections:

- "Is that not happening?" — you assumed instead of verifying
- "Will it show us...?" — evidence gathering was missing
- "Stop guessing" — fixes are being proposed without understanding
- "Ultra-think this" — question fundamentals, not symptoms
- "We're stuck?" (frustrated) — the approach is not working

Any of them: stop, return to Phase 1.

## Excuses that do not hold up

| Excuse | Reality |
|--------|---------|
| "Too simple for process" | Simple issues have root causes too, and the process is fast for simple bugs. |
| "Emergency — no time" | Systematic debugging is faster than guess-and-check thrashing. |
| "Try this first, investigate after" | The first fix sets the pattern; do it right from the start. |
| "Test after confirming the fix" | Untested fixes do not stick; testing first proves it. |
| "Several fixes at once saves time" | You cannot isolate what worked, and you introduce new bugs. |
| "Reference is long; I'll adapt" | Partial understanding guarantees bugs. Read it completely. |
| "I see the problem, fixing it" | Seeing symptoms is not understanding the cause. |
| "One more attempt" (after 2+ failures) | 3+ failures means architecture. Question the pattern instead. |

## Quick reference

| Phase | Key activities | Done when |
|-------|---------------|-----------|
| **1. Root cause** | Read errors, reproduce, check changes, gather evidence | You understand WHAT and WHY |
| **2. Pattern** | Find working examples, compare | Differences identified |
| **3. Hypothesis** | Form a theory, test minimally | Confirmed, or a new hypothesis |
| **4. Implementation** | Create test, fix, verify | Bug resolved, tests pass |

## When there is genuinely "no root cause"

If thorough investigation shows the issue is truly environmental, timing-dependent, or external:

1. You have completed the process
2. Document what you investigated
3. Add appropriate handling (retry, timeout, error message)
4. Add monitoring/logging for future investigation

But be honest: 95% of "no root cause" verdicts are incomplete investigation.

## Supporting techniques

Also in this directory:

- **`root-cause-tracing.md`** — trace bugs backward through the call stack to the original trigger
- **`defense-in-depth.md`** — validation at multiple layers, added after the root cause is found
- **`condition-based-waiting.md`** — condition polling instead of arbitrary timeouts
