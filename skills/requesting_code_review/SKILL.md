---
name: requesting-code-review
description: Use after finishing a task or a major feature, and before merging, to confirm the work meets its requirements.
---

# Getting Your Work Reviewed

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Send a reviewer subagent over the change so problems surface before they compound. Give that reviewer precisely the context it needs to judge the work — never the history of your session.

The habit to build: **review early, and review often.**

## When to ask

Non-negotiable:

- A major feature is complete
- You are about to merge to main

Worth it even when optional:

- You are stuck and a fresh pair of eyes would help
- Before a refactor, as a baseline check
- After fixing a complicated bug

One exception: if you are executing a plan, superpowers:subagent-driven-development already reviews each task with its own task reviewer, and both it and superpowers:executing-plans finish with a single whole-branch review built on [code-reviewer.md](code-reviewer.md). Follow those review steps instead of adding another review after every task.

## How to run it

**1. Capture the commit range:**

```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or: git merge-base origin/main HEAD
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch the reviewer:** start a `general-purpose` subagent and fill in the template at [code-reviewer.md](code-reviewer.md), replacing:

- `[DESCRIPTION]` — a short summary of what you built
- `[PLAN_OR_REQUIREMENTS]` — what it is supposed to do
- `[BASE_SHA]` — the starting commit
- `[HEAD_SHA]` — the ending commit

**3. Act on what comes back:**

- Critical findings get fixed immediately
- Important findings get fixed before you proceed
- Minor findings get noted for later
- If the reviewer is wrong, push back with your reasoning

## Excuses that do not hold

| Excuse | Why it fails |
|--------|--------------|
| "I'll just review the diff myself" | You are the coordinator; reading the diff inline burns the context you need to keep driving. The reviewer subagent holds the diff and the evaluation in its own context, and only the findings come back to you. |
| "The reviewer needs my whole session history" | Hand over crafted context, never session history. That keeps the reviewer judging the work product rather than your thought process. |

## Red flags

Never skip review because the change looks simple, never wave away Critical findings, never proceed with Important findings unfixed, and never argue with feedback that is technically sound.

When the reviewer genuinely is wrong, push back on technical grounds, show the code or tests that prove your case, and ask for clarification where needed.

Template: [code-reviewer.md](code-reviewer.md)
