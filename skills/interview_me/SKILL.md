---
name: interview-me
description: Draw out what the user actually wants, rather than what they think they should want, through a one-question-at-a-time interview that runs until confidence in the underlying intent reaches roughly 95%. Use when an ask is underspecified ("build me X" with no "for whom" or "why now"), when the user invokes it directly ("interview me", "grill me", "are we sure?", "stress-test my thinking"), or when you catch yourself silently filling in ambiguous requirements before any plan, spec, or code exists.
---

# Interview Me

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Why this exists

What people ask for and what they actually want diverge. "A dashboard" gets asked for because that is what one asks for, not because a dashboard solves the problem; "make it faster" arrives with no number to hit.

The gap is cheapest to find before any plan, spec, or code exists. Once building starts, switching costs become real, the wrong thing gets rationalised into a "good enough" thing, and the misfit locks in.

This skill closes the gap before it costs anything. The other Define-phase skills presume you already roughly know the want: `idea-refine` generates variations from an idea, `spec-driven-development` writes requirements down, `doubt-driven-development` stress-tests a plan once drafted. Interview-me sits before all of them: one question at a time, your best guess attached, until you can predict what the user will say before they say it.

## When it applies

- The ask lacks at least one of: **who** the user is, **why** they want it, what **success** looks like, what the binding **constraint** is.
- The request is conventional rather than specific ("build me X", "make it faster") and the convention can't be unpacked without guessing.
- You are tempted to start from assumptions you haven't surfaced.
- Two reasonable values are in tension (simplicity vs. flexibility, cost vs. speed) and the user hasn't said which one they are optimising for.
- The user invokes it explicitly: "interview me", "grill me", "before we start, are we sure?", "stress-test my thinking".

**When it doesn't:**

- The ask is unambiguous and self-contained ("rename this variable", "fix this typo").
- The user has explicitly asked for speed over verification.
- Pure information requests ("how does X work?", "what does this code do?").
- Mechanical operations: renames, formats, file moves.
- Confidence is already ≥95% — re-read the stop condition below before assuming it isn't.

## Loading constraints

A live, responsive user is required. **Never invoke this in non-interactive contexts** — CI pipelines, scheduled runs, `/loop`, autonomous-loop. In one of those, with an underspecified ask, flag it as a blocker for the user instead of guessing.

## The process

### Step 1: hypothesise, with a confidence number

Before asking anything, write your current best read of the want in **one sentence**, with an honest confidence number (0–100%):

```
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and "dashboard" was the convention that came to mind.
CONFIDENCE: ~30% — missing: who it's for, what "metrics" means in context, and what success looks like
```

The number forces honesty: a high number you can't back by predicting the user's reactions to your next three questions is a wrong number. Start at the confidence you can defend.

Below ~70%, append a brief reason on the same line — what remains unresolved or missing. That tells the user exactly what the interview must surface, and stops the number being a vague signal.

### Step 2: one question at a time, guess attached

Format:

```
Q: <one focused question>
GUESS: <your hypothesis for the answer, with the reasoning that produced it>
```

Then wait for the reaction before the next question.

**Why one at a time rather than a batch:**

- Hypotheses buried in a list can't be reacted to.
- Batches invite skim-reading and surface answers.
- The third question often depends on the first answer; asking all at once locks in the wrong framing.
- Careful thinking is finite energy; spend it one question at a time.

**Why the guess is attached:**

- Reacting to a wrong guess is faster than generating an answer from scratch.
- It commits you to a hypothesis you can be visibly wrong about, which keeps you honest.
- It surfaces *your* assumptions — the very thing the interview exists to expose.

The risk is a polite user agreeing to be agreeable. Counter it by being visibly willing to be wrong, and occasionally guessing in a direction you expect pushback on.

### Step 3: listen for "want vs. should want"

The most dangerous answers sound like what a thoughtful answer *should* sound like, rather than what the user actually wants. Watch for:

- best-practice talk without specifics ("I want it to be scalable", "clean architecture");
- deference to convention ("the way most apps do it", "the standard approach");
- phrases like "I should probably…", "I think I'm supposed to…", "good engineering practice says…";
- buzzwords as goals — "modern", "scalable", "robust" standing in for a specific outcome.

On hearing those, ask:

> *"If you didn't have to justify this to anyone, what would you actually want?"*

That one question often does more work than the previous five.

### Step 4: restate intent in the user's own words

At high confidence, write back what you now think the user wants. Keep it tight (5–8 lines), use their language where possible, and structure it for line-by-line confirmation or correction:

```
Here's what I now think you want:

- Outcome:      <one line>
- User:         <one line — who benefits>
- Why now:      <one line — what changed>
- Success:      <one line — how we know it worked>
- Constraint:   <one line — the binding limit>
- Out of scope: <one line — what we're explicitly not doing>

Yes / no / refine?
```

"Out of scope" is non-negotiable: half of misalignment is silent disagreement about what is *not* being built.

### Step 5: confirm — an explicit yes, not "whatever you think"

The gate is an explicit "yes". These are **not** yes:

- "Whatever you think is best." → Delegation, meaning the user lacks 95% confidence too. Re-ask with two concrete options framed as a choice.
- "Sounds good." → Ambiguous. Ask: "Anything you'd refine?" Silence isn't confirmation.
- "Sure, let's go." → Often a polite exit, not endorsement. Same follow-up.
- Silence followed by "okay let's start." → The user gave up on the interview rather than converging. Stop and ask whether something was missed.

Corrections get folded in and restated. Loop until an explicit yes arrives.

### Step 6: terminal turn and stop rule (critical)

On explicit confirmation of the statement of intent:

1. **Deliver the confirmed Statement of Intent.**
2. **Offer downstream paths** — saving it to `docs/intent/[topic].md`, drafting a spec with `spec-driven-development`, or moving to task planning after the spec.
3. **Stop the turn immediately.** No tool invocations, no downstream work started this turn. Control returns to the user, who chooses the next step.

### The 95% confidence stop

You are done when this can be answered yes:

> *Can I predict the user's reaction to the next three questions I would ask?*

Yes means shared understanding: stop interviewing and produce the restate. No means another question.

It is a checkable test, not a vibe, and it has a floor: several rounds in, still unable to predict, is information about the ask rather than a reason to keep grinding. Stop and tell the user: "I've asked X questions and I still can't predict your reactions. Something foundational is missing. Want to step back?"

## Output

The deliverable is a **confirmed statement of intent**: the Step 4 restate with an explicit yes from Step 5. Specs, plans, and task lists are downstream consumers of the intent produced here.

Where the intent should persist — a multi-session project, a handoff to another collaborator — offer to save it to `docs/intent/[topic].md`, and save only on confirmation.

## Example

A short before-and-after.

**Without `interview-me`:**

```
User:  build me a dashboard for our metrics
Agent: <starts proposing chart libraries and layouts>
```

Assumed without being stated: who it's for, what metrics, what "for our team" means, what success looks like. Every assumption is a place the user can later say "that's not what I meant."

**With `interview-me`:**

```
User: build me a dashboard for our metrics

Agent:
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and "dashboard" came to mind because that's the conventional answer.
CONFIDENCE: ~30% — missing: who it's for, what "metrics" are, and what success looks like

Q:     When you say "how are we doing?", who's asking — you alone, the engineering team in standup, or up the chain (e.g., your manager, an exec, a board)?
GUESS: engineering team in standup, because "we" usually scopes that way and standups are where this question gets asked. If it's for execs the metrics and the framing change a lot.

User: It's actually for me. I keep losing track of which experiments are running and what their early signal looks like.

Agent:
Updated read: not a team dashboard at all. It's a personal experiment tracker. Confidence: ~60% — still missing: what "early signal" means and what done looks like.

Q:     Is the gap that you don't know which experiments exist, or that you can't see their results in one place?
GUESS: the second one. You have a list of experiments somewhere, but their results live in five different tools, and reconciling them by hand is what you're tired of.

User: First one actually. I literally don't have a list. They're spread across different docs.

Agent: <continues>
```

Two questions in, the real ask is not "a dashboard" but "a list" — a different artifact, scope, and body of work. The dashboard would have been wrong.

## How it sits with other skills

- **`idea-refine`** — downstream. Confirmed intent of "I want X but I don't know how to scope it" hands off there for variations against the now-explicit intent.
- **`spec-driven-development`** — downstream. Concrete intent ("I want X for Y users with Z success criteria") hands off there to be written down.
- **`planning-and-task-breakdown`** — two hops downstream, after the spec.
- **`doubt-driven-development`** — the opposite end of the timeline: interview-me extracts intent pre-decision, doubt-driven reviews artifacts post-decision. Both catch divergence, at different moments.
- **`source-driven-development`** — orthogonal. Interview-me clarifies the want; SDD verifies framework facts. They don't compete.

## Rationalisations to watch for

| Rationalization | Reality |
|---|---|
| "The ask is clear enough" | If you can't write the user's desired outcome in one sentence right now, the ask isn't clear. Run Step 1 before deciding. |
| "Asking too many questions wastes their time" | Time wasted by 4–6 targeted questions is small. Time wasted by building the wrong thing is enormous, and the user is the one bearing that cost. |
| "I'll figure it out as I build" | Switching costs after code exists are 10x what they are now. Discovery during implementation is rework. |
| "They said 'whatever you think,' so I should just decide" | "Whatever you think" is delegation, not decision. Re-ask with two concrete options as a choice. |
| "I should give them several options to pick from" | Options work when the user knows what they want and is choosing between trade-offs. They don't know what they want yet. Listing options widens the search; asking narrows it. |
| "If I attach my guess, I'm leading them" | Leading is the point. Reacting is faster than generating from scratch. The risk is sycophancy, not leading; mitigate by being visibly willing to be wrong. |
| "We've talked enough, I get it" | Test it: can you predict their reaction to the next three questions? If not, you don't get it yet. |
| "The user said yes, we're done" | If the yes followed a vague restate or an open-ended "sounds good," the yes is hollow. Restate concretely and re-confirm. |

## Red flags

- Three or more questions in one message: batching, not interviewing.
- A question with no hypothesis attached: surveying, not committing.
- "Whatever you think is best" accepted as a terminal answer.
- A spec, plan, or task list produced before the restate is explicitly confirmed.
- Tools invoked, or downstream work started, immediately on confirmation instead of the turn stopping.
- Questions framed as "what would be best practice?" rather than "what do you actually want?"
- A sophistication-signalling answer ("scalable", "clean", "modern") accepted without probing whether it is what they actually want.
- Three or more rounds with no visible rise in confidence: the wrong questions are being asked — step back and reframe.
- A confidence number below ~70% with no reason attached: the user can't help close a gap they can't see.
- The intent doc saved before confirmation, implying a yes never given.
- The "Out of scope" line skipped in the restate — silent disagreement about non-goals is half of misalignment.

## Verification

After applying interview-me:

- [ ] An explicit hypothesis with a confidence number was stated in the first turn.
- [ ] Every confidence number below ~70% carried a one-line reason (what's still unresolved or missing).
- [ ] Questions came one at a time, each with the agent's guess attached.
- [ ] At least one "what would you actually want if you didn't have to justify it?" probe ran when the user gave a sophistication- or convention-signalling answer.
- [ ] A concrete restate (Outcome / User / Why now / Success / Constraint / Out of scope) was written back.
- [ ] The user confirmed with an explicit yes — not "whatever you think", not "sounds good", not silence.
- [ ] At the stop point, reactions to the next three questions were predictable.
- [ ] On explicit confirmation, the turn stopped immediately, with no tools invoked and no downstream work started.
- [ ] Any handoff downstream (`idea-refine`, `spec-driven-development`) was framed by the confirmed intent, not the original underspecified ask.
