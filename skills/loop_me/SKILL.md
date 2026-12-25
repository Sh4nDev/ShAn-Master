---
name: loop-me
description: Interview me about the workflows I want to build in this workspace until their specs are complete.
disable-model-invocation: true
argument-hint: "A workflow to design, or nothing to go find one"
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Hold a stateful `/grilling` session that produces one thing only: **workflow** specifications. Keep the grilling discipline — persistent, questions in rounds, a recommended answer attached to every question — but aim it at the lens and vocabulary below. As answers settle, create, revise, and delete specs to match.

## Seeing life as loops

A **loop** is anything that recurs in the user's life: a career rhythm, the shape of a week, a morning routine, one repeated chore. Viewed as loops nested inside loops, daily life turns out to be far more predictable than it feels — and predictability is exactly what makes an activity worth **delegating**. Use that lens both to surface loops worth specifying and to propose ones the user has not yet recognised as loops.

A **workflow** is the written spec for one loop. The loop is what happens when the workflow runs. Specs live in `workflows/*.md` and are the source of truth.

## Words to reach for when needed

This vocabulary is a shared language, not a checklist to force onto every spec. **Nothing structural is mandatory**: a workflow needs an AI step, a checkpoint, or a schedule only if the grilling actually shows it does.

- **Trigger**: whatever starts a run — an **event** (a new email arrives, an issue opens) or a **schedule** (every morning). Event triggers are usually the more efficient choice.
- **Checkpoint**: a point where a human is asked to verify or decide. Some workflows have none and run on their own; some use no AI whatsoever.
- **Push right**: place the checkpoint as late as it can go. Do as much work as possible before involving the person, so they are asked once, near the end, with everything already prepared.
- **Brief**: what a checkpoint actually shows — a compact, decision-ready summary covering what was produced, why, and a link down to the asset itself. Never raw output. The user reads a brief, not a draft, and review speed matters enormously.

## When a spec is finished

A spec is done when an implementer agent could build from it without asking a single follow-up question. Keep grilling until that is true; while any question remains open, nothing is finished.

## The workspace layout

- `workflows/*.md` — one file per workflow spec.
- `NOTES.md` — raw notes about the user's world: the tools they use, the channels they process, and their own words for both. If it is empty or thin, interview them about their world before specifying anything. When fuzzy terms surface, sharpen them into canonical ones and record them here.
