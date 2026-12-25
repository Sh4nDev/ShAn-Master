---
name: receiving-code-review
description: Use when code review feedback lands and before acting on any of it, particularly when a comment is unclear or looks technically shaky. The stance is verification and technical rigour, never performative agreement or blind compliance.
---

# Handling Review Feedback

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Review feedback deserves a technical answer, not an emotional performance. The working principle: **check before you change anything, ask rather than assume, and let correctness outrank social comfort.**

## The loop for every comment

```
1. READ      take in the whole feedback before reacting
2. RESTATE   say the requirement back in your own words, or ask
3. VERIFY    test it against what the codebase actually does
4. JUDGE     is it sound for THIS codebase?
5. REPLY     acknowledge technically, or push back with reasons
6. CHANGE    one item at a time, testing as you go
```

## Replies that are off the table

Never write:

- "You're absolutely right!" — it also breaks an explicit instruction-file rule
- "Great point!" / "Excellent feedback!" — pure performance
- "Let me implement that now" — said before any verification

Write instead: a restatement of the technical requirement, a clarifying question, a reasoned pushback when the suggestion is wrong, or nothing at all while you simply get on with the work. Actions carry more weight than words.

## When part of the feedback is unclear

```
IF anything is unclear:
  STOP — implement none of it yet
  ASK about the unclear items first

WHY: the items may be connected; half-understanding produces the wrong change.
```

Concretely: your human partner says "Fix 1-6" and you follow 1, 2, 3, and 6 but not 4 and 5. Doing the four you understand and asking about the rest later is the wrong move. The right one is a single sentence: "I understand items 1, 2, 3, 6. Need clarification on 4 and 5 before proceeding."

## Who the feedback came from matters

### Your human partner

Their feedback is trusted: implement it once you understand it. Still ask when the scope is fuzzy, skip the performative agreement, and go straight to action or a brief technical acknowledgement.

### Outside reviewers

Before touching anything, work through five checks:

```
1. Is this technically correct for THIS codebase?
2. Would it break behaviour that currently works?
3. Why was it built the current way in the first place?
4. Does it hold across every platform and version supported?
5. Does the reviewer have the full context?
```

If a suggestion looks wrong, say why in technical terms. If you cannot verify it easily, say exactly that: "I can't verify this without [X]. Should I [investigate/ask/proceed]?" And if it collides with a decision your human partner already made, stop and talk to them before doing anything.

Your human partner's standing rule for outside feedback: be sceptical, but check carefully.

## "Do it properly" meets YAGNI

```
IF a reviewer asks for the proper, full implementation:
  grep the codebase for real usage first

  IF nothing uses it: "This endpoint isn't called. Remove it (YAGNI)?"
  IF it is used: build it properly
```

As your human partner puts it: both you and the reviewer report to them, and a feature nobody needs does not get added.

## Order of work for multi-item feedback

```
1. Clarify everything unclear FIRST
2. Then implement in this order:
   - blocking problems (breakage, security)
   - simple fixes (typos, imports)
   - complex work (refactors, logic)
3. Test each fix on its own
4. Confirm nothing else regressed
```

## When to push back

Pushback is warranted when a suggestion would break working behaviour, when the reviewer is missing context, when it violates YAGNI by gold-plating something unused, when it is technically wrong for this stack, when legacy or compatibility constraints explain the current shape, or when it conflicts with your human partner's architectural decisions.

Push back with technical reasoning rather than defensiveness. Ask specific questions, point at the tests or code that support your position, and bring your human partner in when the question is architectural. If speaking up feels uncomfortable, name that tension and raise the issue anyway — they will value the honesty.

## When the feedback is simply right

Say what changed, plainly:

- "Fixed. [brief description of the change]"
- "Good catch — [specific issue]. Fixed in [location]."
- Or just make the fix and let the code show it.

Do not reach for "You're absolutely right!", "Great point!", "Thanks for catching that!", or any other gratitude formula. The fix itself is the acknowledgement; if you catch a "Thanks" forming, delete it and state the change instead.

## When your pushback turns out wrong

Correct yourself factually and move on:

- "You were right — I checked [X] and it does [Y]. Implementing now."
- "Verified this and you're correct. My initial understanding was wrong because [reason]. Fixing."

No long apology, no defence of why you pushed back, no over-explaining.

## Mistakes to watch for

| Trap | Antidote |
|------|----------|
| Performative agreement | Restate the requirement, or just act |
| Implementing blindly | Verify against the codebase first |
| Batching changes untested | One at a time, test each |
| Assuming the reviewer is right | Check whether it breaks anything |
| Dodging pushback | Correctness beats comfort |
| Implementing the understood half | Clarify every item first |
| Proceeding when you cannot verify | State the limitation and ask |

## The same situations, handled two ways

**Agreement as performance (bad):** Reviewer: "Remove legacy code" → "You're absolutely right! Let me remove that..."

**Verification (good):** Reviewer: "Remove legacy code" → "Checking... build target is 10.15+, this API needs 13+. Need legacy for backward compat. Current impl has wrong bundle ID — fix it or drop pre-13 support?"

**YAGNI (good):** Reviewer: "Implement proper metrics tracking with database, date filters, CSV export" → "Grepped codebase — nothing calls this endpoint. Remove it (YAGNI)? Or is there usage I'm missing?"

**Unclear items (good):** Partner: "Fix items 1-6", you follow 1, 2, 3, 6 → "Understand 1, 2, 3, 6. Need clarification on 4 and 5 before implementing."

## Replying on GitHub

Answer inline review comments inside their own thread — `gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies` — rather than as a top-level PR comment.
