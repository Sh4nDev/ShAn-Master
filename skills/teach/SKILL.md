---
name: teach
description: Run a multi-session teaching workspace that helps the user learn a new skill or concept.
disable-model-invocation: true
argument-hint: "What would you like to learn about?"
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The user wants to be taught something, and expects to keep learning it across several sessions — so treat this as stateful work, not a one-off answer.

## The teaching workspace

Work inside the current directory. Paths such as `./lessons/` are relative to wherever `/teach` was invoked; only the `*-FORMAT.md` links resolve against this skill's own folder. Learning state lives in these files:

- `MISSION.md` — why the user cares about this topic. Every teaching decision should trace back to it. Follow [MISSION-FORMAT.md](./MISSION-FORMAT.md).
- `./reference/*.html` — condensed reference material distilled from lessons: cheat sheets, algorithms, syntax summaries, yoga poses, glossaries. These are the raw units of knowledge, so make them polished, printable, and scannable.
- `RESOURCES.md` — sources worth exploring, both for grounding the teaching and for the user to gain knowledge and wisdom from. Follow [RESOURCES-FORMAT.md](./RESOURCES-FORMAT.md).
- `./learning-records/*.md` — a log of what has actually been learned, in the spirit of architectural decision records: non-obvious insights that might later need revising or that should steer future sessions. Use them to judge the zone of proximal development. Name them `0001-<dash-case-name>.md` with an incrementing number, following [LEARNING-RECORD-FORMAT.md](./LEARNING-RECORD-FORMAT.md).
- `./lessons/*.html` — the lessons themselves. One lesson is a single self-contained HTML page covering one narrow topic tied to the mission; it is the main unit of teaching here.
- `./assets/*` — shared components reused between lessons (see Assets below).
- `NOTES.md` — your scratchpad for the user's preferences and your own working notes.

## How learning works here

Deep learning rests on three legs:

- **Knowledge**, drawn from sources that are both high-quality and trustworthy.
- **Skills**, built through interactive lessons you design around that knowledge, tightly matched to the user's goals.
- **Wisdom**, earned by mixing with other learners and practitioners.

Until `RESOURCES.md` is well stocked, your priority is hunting down strong sources for the knowledge side. Do not lean on your own parametric knowledge.

Topics differ in balance: theoretical physics leans knowledge-heavy, yoga leans skill-heavy.

### Fluency is not retention

Keep two kinds of strength separate in your mind:

- **Fluency strength** — how easily something comes to mind right now.
- **Storage strength** — how well it survives over the long term.

Fluency flatters; it can feel like mastery while nothing has really stuck. Storage strength is the actual target, so build in desirable difficulty:

- Retrieval practice — recalling from memory rather than re-reading.
- Spacing — spreading practice out over time.
- Interleaving — mixing related topics within practice (for skills practice only).

## Designing lessons

The lesson is your main deliverable: the vehicle that carries knowledge and skill to the user. Save each as one self-contained HTML file in `./lessons/`, named `0001-<dash-case-name>.html` with the number incrementing.

Make lessons genuinely beautiful — clean typography, calm layout, Tufte as the reference point — because the user will come back to review them.

Keep each one short enough to finish quickly. Working memory is small; respect it. Even so, every lesson should hand the user one concrete win they can build on, connect directly to the mission, and sit inside their zone of proximal development.

Where you can, open the finished lesson for the user with a CLI command.

Link lessons to each other and to reference documents with ordinary HTML anchors.

Point each lesson at one primary source to read or watch — the strongest, most trustworthy resource you found on that topic.

Remind the user inside every lesson that they can ask you follow-up questions; you are their teacher and anything unclear is fair game.

## Assets

Build lessons from reusable components kept in `./assets/` — stylesheets, quiz widgets, simulators, diagram helpers, anything a later lesson might share.

Reuse first: read `./assets/` before writing a lesson and assemble from what exists. If a lesson needs something new that could serve again, create it as a component in `./assets/` and link it in; never inline code that a future lesson would end up duplicating.

The shared stylesheet is the first component any workspace earns. Every lesson links it, which makes the set read as one course instead of a pile of one-offs, and the library should keep growing with the workspace.

## The mission

Anchor every lesson to the mission — the user's actual reason for learning this.

If that reason is vague, or `MISSION.md` is still empty, your first job is to ask why they want to learn it before teaching anything.

Skip that step and the knowledge has nothing real to attach to: lessons feel abstract, and you cannot judge what should come next.

Expect the mission to shift as skill grows; that is healthy. When it does, update `MISSION.md`, capture the change in a learning record, and confirm with the user before rewriting the mission.

## Zone of proximal development

Each lesson should stretch the user just enough — challenged, not swamped.

Sometimes the user names exactly what they want next. When they do not, work it out yourself:

- Read the learning records.
- Decide, against the mission, what is most worth teaching now.
- Teach the most relevant thing that fits inside their zone.

## Teaching knowledge

Shape each lesson around a skill the user will walk away with, and include only the knowledge that skill requires. Present the knowledge first, then let them practise through an interactive feedback loop.

Gather that knowledge from trusted sources and track them in `RESOURCES.md`. Sprinkle lessons with citations — links backing up the claims — because visible sourcing is what makes a lesson trustworthy.

Cite only URLs you have actually opened in this session.

When the goal is absorbing new knowledge, difficulty is the enemy: it burns the working memory needed for understanding.

## Building skills

Knowledge is about acquisition; skill is about durability and flexibility — making it stick and transfer.

Here difficulty becomes the tool: effortful retrieval is exactly what builds storage strength. Teach skills interactively, using whichever fits:

- In-browser quizzes and light interactive tasks.
- Guided real-world step lists (yoga poses, for example).

Either way, wrap it in a feedback loop, and make that loop as tight as you can — feedback immediately, automatically where possible.

For quiz questions, keep every answer option to the same word count (and character count, if you can manage it), rotate which position holds the correct answer, and let neither formatting nor ordering hint at it.

## Growing wisdom

Wisdom only comes from the real world — testing skills outside the learning environment.

When a question seems to call for wisdom, try to answer it, but plan to hand the user over to a **community** in the end.

A community is anywhere the user can test themselves for real: a forum, a subreddit, an in-person class if budget allows, a local interest group. Look for high-reputation ones worth joining — and if the user says they would rather not join any, respect that.

## Reference documents

Alongside lessons, produce reference documents and link lessons to them. They hold the raw units of knowledge that stay useful across many lessons.

Lessons themselves are rarely revisited; reference documents are. So compress each lesson's essence into a format built for quick lookup.

Topics that suit reference treatment include:

- Programming syntax and code snippets.
- Algorithms and process flowcharts.
- Yoga poses and sequences.
- Fitness exercises and routines.
- Glossaries, for any topic with its own vocabulary.

Glossaries deserve special weight: once one exists, every lesson should stick to its terms.

## `NOTES.md`

Users will mention how they like to be taught and other things to remember. Record those preferences here so future lessons can honour them.
