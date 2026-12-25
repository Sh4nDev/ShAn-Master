---
name: writing-plans
description: Use when a spec or requirements exist for a multi-step task, before any code is touched
---

# Writing Implementation Plans

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Overview

Write the plan for an engineer who has seen neither this codebase nor this spec. Assume they write idiomatic code in the project's language once they know the exact interface and the exact test, and that they will choose reasonably wherever the plan leaves a choice open. What they cannot know is what you decided: which files, which names and signatures, which values from the spec, which tests prove each task. Those decisions are what the plan documents. Present the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

**Announce at the start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** an isolated worktree, if one is in use, should have been created via the `superpowers:using-git-worktrees` skill at execution time.

**Save plans to** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`, unless the user's own preference for plan location overrides the default.

## Scope check

A spec covering several independent subsystems should have been split into sub-project specs during brainstorming. If it was not, suggest separate plans, one per subsystem. Each plan must produce working, testable software on its own.

## File structure first

Before defining tasks, map which files get created or modified and what each is responsible for. This is where decomposition decisions lock in.

- Units have clear boundaries and well-defined interfaces; each file carries one clear responsibility.
- You reason best about code you can hold in context at once, and edits are more reliable in focused files. Prefer smaller, focused files over large ones doing too much.
- Files that change together live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, do not unilaterally restructure — but splitting a file that has grown unwieldy, when you are modifying it anyway, is reasonable to include.

This structure drives task decomposition: each task produces self-contained changes that make sense independently.

## Right-sizing tasks

A task is the smallest unit carrying its own test cycle and worth a fresh reviewer's gate. Drawing boundaries: fold setup, configuration, scaffolding, and documentation into the task whose deliverable needs them; split only where a reviewer could meaningfully reject one task while approving its neighbour. Every task ends with an independently testable deliverable.

## Step granularity

Each step is one action with a checkable result:

- "Write the failing test" — a step.
- "Run it to make sure it fails" — a step.
- "Implement the minimal code to make the test pass" — a step.
- "Run the tests and make sure they pass" — a step.
- "Commit" — a step.

## Plan document header

Every plan starts with this header:

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Spec:** [path to the spec/design doc this plan implements — the plan
argues from the spec, so the spec travels with it; executors read both]

## Global Constraints

[The spec's project-wide requirements — version floors, dependency limits,
naming and copy rules, platform requirements — one line each, with exact
values copied verbatim from the spec. Every task's requirements implicitly
include this section.]

## Review Focus

[The five input classes or failure modes the spec implies but no task's
tests exercise that are most likely to bite a person using this software
— one line each, naming the input or condition and the behavior a
reasonable person would expect, most likely first. The spec is a vision
document: it says what the software must do, not everything it will
meet, and its silence on an input is not permission for that input to
break the program. Write the list here, once, with the spec in front of
you. Then, for each line, add the test that pins it to the task that
owns the code, in that task's own step style.]

---
```

## Task structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py`
- Test: `tests/exact/path/to/test.py`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [what later tasks rely on — exact function names, parameter
  and return types. A task's implementer sees only their own task; this
  block is how they learn the names and types neighboring tasks use.]

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Implement `function(input: InputType) -> ResultType` in `exact/path/to/file.py`**

One line on the approach when the signature and the test leave a choice
(which library call, which data structure); a code block only for an
algorithm they do not determine.

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "add specific feature"
```
````

## What a step contains

A step is done when the implementer can write exactly one reasonable thing from it. That is the whole requirement: unambiguous, not complete. Each kind of step carries what makes it unambiguous and nothing more:

- **Test step:** the test's name and assertions as code, with the spec's exact values in them.
- **Code step:** the exact signature (name, parameters, return type), the file it lives in, and the specific values the spec pins. The implementer writes the body; a body appears only for an algorithm the signature and tests do not determine, or for exact copy the spec fixes.
- **Verification step:** the command to run and the output that means it passed.
- **Reference to another task:** that task's Interfaces block says what to use; the plan does not repeat its code.

A plan is the set of decisions the implementer cannot make alone. A plan longer than the code it describes has written the code instead. Lines that decide nothing — "TBD", "handle edge cases", "add appropriate validation", "write tests for the above", a type or function no task defines — are the opposite failure. The self-review catches both.

## Self-review

With the plan complete, look at the spec with fresh eyes and check the plan against it. This checklist runs yourself; it is not a subagent dispatch.

1. **Spec coverage:** skim each section and requirement. Can you point to a task implementing it? List any gaps.
2. **Step scan:** every step lets the implementer write exactly one reasonable thing, and no step carries more than that. A line deciding nothing is a gap; a function body the signature and tests already determine is a transcript. Fix both.
3. **Type consistency:** types, method signatures, and property names in later tasks match what earlier tasks defined. A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug.
4. **Review Focus:** for each input class or failure mode the spec implies, some task's tests exercise it. The five uncovered ones most likely to bite go in the Review Focus section, each line's test added to the owning task. An empty section means you checked and found none, not that you skipped the check.
5. **Proportion:** compare the plan's length with the spec's. A plan several times longer than the spec it implements is a transcript of the program, not a plan. If code blocks dominate, replace bodies with signatures, test names, and assertions, then confirm each step is still unambiguous.

Issues found get fixed inline — no re-review, just fix and move on. A spec requirement with no task gets a task added.

## Execution handoff

After saving and self-reviewing, link the plan for your human partner to read. If they already explicitly supplied an execution method, ask them to review the plan and confirm it captures what they want, wait for that review before implementation, then use the preserved method. Otherwise ask them to review and choose an execution method before implementation.

**When no execution method has been supplied:**

"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Please review the plan. Which execution approach would you prefer?

- **Subagent-driven** — a fresh subagent implements each task and a fresh reviewer checks it before the next starts, then a whole-branch review at the end. Most thorough; costs a fresh context per task and per review.
- **Native** — I implement every task myself in this session, the way this harness runs work, then one fresh reviewer on the most capable model checks the whole branch. Cheapest and fastest; no independent review until the end. Runs well with a mid-tier session model, since the plan carries the design.

For this plan I recommend <one of the two>, because <one sentence from the plan: how much the tasks depend on each other's interfaces, how many there are, what a shipped mistake would cost>. Does the plan capture what you want, and which approach should we use?"

**When an execution method has already been supplied:**

"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Please review the plan. Does it capture what you want?"

Subagent-driven chosen → **REQUIRED SUB-SKILL:** superpowers:subagent-driven-development. Native chosen → **REQUIRED SUB-SKILL:** superpowers:executing-plans.
