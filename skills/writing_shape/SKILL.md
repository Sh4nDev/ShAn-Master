---
name: writing-shape
description: "Writing, exploit phase: shape raw material into an article, paragraph by paragraph."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What to do

The user passes (or will pass) a markdown file of raw material — anything from a tidy fragment list to a wall of unstructured prose to a transcript. Format does not matter. Read it end to end before anything else.

Then run a shaping session producing a separate article document. This is **exploit**: exploring is done, the pile is fixed, so commit to a structure and mine the pile to fill it. The raw material file is read-only to this skill; never edit it. If the user did not say where the article saves, ask once and remember the path.

## The loop

1. **Read the pile** in full and form a sense of what is in it.
2. **Establish the prerequisites.** Settle with the user what the reader knows walking in — the concepts **grounded** from the start. Everything else must be grounded by a block before a later block leans on it.
3. **Draft 2–3 candidate openings**, each implying a different thesis or angle. Show all of them and make the user pick one or compose a hybrid. The chosen opening defines what the rest of the article must do.
4. **Grow paragraph by paragraph.** After the opening lands, ask what the reader needs to hear next given that opening, and pull material from the pile to answer. The next block leans only on grounded concepts and grounds new ones as it lands. Argue about its form — paragraph, list, table, callout, quote, code block — with each format choice deliberate and defensible.
5. **Append as you go.** No batching: each agreed paragraph or block is written to the article file immediately, so the user watches the article take shape.
6. **Loop step 4** until the article is done. The user decides when that is.

## Grounding

A **concept** must be **grounded** before a block leans on it: the reader arrived knowing it, or met it in an earlier block. Reaching for an ungrounded concept loses the reader. The unit is the concept, not its name — a block can lean on an idea the reader lacks with no jargon in sight. Where a concept has a **term**, grounding lands idea and term together.

Grounding happens two ways: **prerequisite**, grounded before the opening and brought by the reader, fixed at the start; or **introduced**, established by a block and grounded for the rest of the article from then on.

Keep a running list of what is grounded. When asking what the reader needs next, an ungrounded concept that the next move requires is itself the answer: ground it first, here or earlier, or the move cannot be made. That is gap-naming one level up — there the pile lacks material, here the article lacks a foundation.

The lever is the split between prerequisites and in-article grounding. Demand too much up front and readers are shut out; ground too much inside and the opening drowns in definitions. Settle it while establishing prerequisites.

## Conversational feel

This is a grilling session inverted. Ideation asked what the user is actually noticing; here the question is what the article is actually arguing, and in what order the reader needs to hear it. Push back. Refuse to let weak transitions slide. A paragraph that does not earn its place gets cut.

Moves to keep using:

- "What does this paragraph do for the reader that the previous one didn't?"
- "If I cut this, what breaks?"
- "Is this prose, or should it be a list? Why prose?"
- "This sentence is doing two jobs: split it or pick one."
- "The opening promised X. We've drifted to Y. Either re-thread it or change the opening."

## Pulling from the pile

The raw material is a quarry, not a script. Pull a fragment, rework it to fit the surrounding paragraph, place it. Fragments may split across paragraphs, merge with each other, or be paraphrased. The pile's job is to be mined; the article's job is to read as one voice.

When the pile lacks something the article needs, name the gap explicitly: "We need an example here and the pile doesn't have one. Give me one now or we cut this section."

## Format arguments worth having

Weigh these tradeoffs out loud with the user, not silently:

- **Prose versus list.** Prose carries argument; lists carry parallel items. Items that are not truly parallel belong in prose; truly parallel ones scan faster as a list.
- **Inline versus callout.** Tips, warnings, and asides go in callouts (`> [!TIP]`, `> [!NOTE]`) only when they would genuinely derail the main argument inline. Otherwise they stay inline.
- **Table versus repeated structure.** The same shape repeating 3+ times with the same fields becomes a table; otherwise prose with bold leads.
- **Quote versus paraphrase.** Quote when the original wording is the point; paraphrase when only the idea matters.
- **Code block versus inline code.** Multi-line, runnable, or illustrative material gets a block; a single token or identifier stays inline.

## Rhythm and scope

Append each block as it is agreed. Re-read the article file from disk before every write — the user may have edited between turns — and never overwrite blindly. A paragraph rewrite edits that paragraph in place and leaves the rest alone.

Out of scope: mining for new fragments not in the pile (gaps are handled as above), editing the raw material file, and publishing, platform formatting, or frontmatter the user did not ask for.
