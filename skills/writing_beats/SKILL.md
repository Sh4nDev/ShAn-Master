---
name: writing-beats
description: Writing, exploit phase — turn a fixed pile of raw material into an article one beat at a time, grounding every concept before a beat leans on it.
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What to do

The user hands over (or is about to hand over) a markdown file of raw material. Exploration is finished; this is **exploit**. The pile is fixed, so commit to a route through it and quarry the pile to fill each beat.

If no save location for the article was given, ask once and remember the path.

Then run the piece as a choose-your-own-adventure, beat by beat:

1. **Settle the prerequisites.** Before any beats, agree with the user what the audience already knows on arrival — the concepts **grounded** from the start. Everything else must be grounded by some beat before a later beat may use it.
2. Offer 2–3 candidate **starting beats** drawn from the raw material, each a different entry point. A candidate may lean only on grounded concepts; note which new concepts it would ground. Show them before writing anything to the article file, and let the user pick. Preview which beats that pick unlocks, so the user sees a little way down the path.
3. Write **only the chosen beat** to the article file — a sentence or several paragraphs, whatever that beat naturally is — then stop.
4. Re-read the article file from disk, then offer 2–3 candidate **next beats**: different directions from where the article now stands, each reachable from the current grounded set, each noting what it grounds.
5. Loop steps 3–5 until the article reaches a natural end.

## Grounding

A **concept** must be **grounded** before a beat can lean on it: either the audience arrived knowing it, or an earlier beat introduced it. Reaching for an ungrounded concept loses the reader, and that is the one move the journey cannot make. The unit is the concept itself, not its name — a beat can lean on an idea the reader lacks with no jargon anywhere in sight. Where a concept has a **term**, grounding means landing idea and term together.

Concepts become grounded in exactly two ways:

- **Prerequisite** — grounded before the first beat, brought by the audience, fixed at the start.
- **Introduced** — established by a beat, grounded for every later beat from then on.

So every beat does two jobs: it **requires** concepts already grounded, and it **grounds** new ones. Keep a running list of the grounded set and update it as each beat lands.

This is what shapes the adventure. A candidate beat is reachable only if everything it requires is grounded; choosing a beat that grounds concept X unlocks every beat that was waiting on X. Offered next beats must all be reachable, and must say what each grounds, so the user can see which paths open.

The big lever is the split between prerequisites and in-piece grounding. Demand too much up front and readers without it are shut out; ground too much inside and the early beats drown in definitions. Settle the split while establishing prerequisites, and revisit it whenever a tempting beat needs a concept nothing has grounded: either insert a grounding beat before it, or promote the concept to a prerequisite.

## What counts as a beat

A beat is one move in the journey. It does a single thing — sets a scene, lands a point, asks a question, drops an aside, twists the angle — then stops, leaving the reader somewhere the next beat can pivot from.

Size follows need: one sentence when that is the whole move ("And then nothing happened for three weeks."), a short paragraph when the move needs setup, several paragraphs for a self-contained vignette, argument, or example. A supposed beat needing five paragraphs and three subheadings is really two beats glued together; split it.

## Using the pile, and ending

Material is pulled from the raw pile to populate each beat — paraphrased, split, recombined, or quoted. The pile is a quarry, not a checklist.

The article ends when the journey is complete, not when the pile runs out. Leftover fragments are expected; having more raw material than needed is the point.

## Rhythm

- Append one beat at a time; never write ahead.
- Re-read the article file from disk before every write, and preserve user edits absolutely.
- A substantial user edit to an earlier beat is allowed to change what comes next.
- "Rewrite that beat" or "go back and try a different beat 3" means edit in place and leave the rest alone.
