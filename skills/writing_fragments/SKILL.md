---
name: writing-fragments
description: "Writing, explore phase: mine raw fragments with no structure yet."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What to do

This is pure **explore**: widen what could be written without committing to any structure. Committing is exploit, a separate skill's job. Run a grilling session that produces fragments, interviewing the user relentlessly about whatever they want to write about. Phases, outlines, and article structure are out of scope here.

As fragments emerge from either side of the conversation, append them to a single markdown file. If the user gave no path, ask once where to save it and remember that for the session. Capture fragments from the very first thing the user says, the initial prompt included. The first write puts a single H1 working title at the top — it can change later — and nothing else: no metadata, no table of contents, no date.

## What a fragment is

Any piece of text that might survive into the final article. It must be readable by the author — the author can tell what it means — but it owes a cold reader nothing: no defined terms, no self-contained argument. The bar is "is this a piece of good writing?", not "does this stand alone?"

Fragments are deliberately heterogeneous:

- A sharp sentence worth deploying somewhere, destination unknown.
- A claim with a one-line justification.
- A vignette: something that happened, a code snippet, a scenario, an analogy.
- A half-thought: "something about how X feels like Y, work this out later."
- A quote, a scrap of dialogue, an overheard line.
- A list of related observations that hang together by feel.
- A complaint, a confession, a punchline.
- A **leading word**: a compact metaphor or coinage the whole piece can hang on, one term naming the idea the way *tracer bullets* or *fog of war* names a pattern.

The leading word is the most valuable fragment to land. It is load-bearing: named during explore, it shapes structure, transitions, and title later, paying dividends through the whole exploit phase. When conversation keeps circling one idea, push to coin a word for it.

The model is the novelist's diary: years of unstructured noticings, later mined as raw material. Fragments are noticings.

## File format

```markdown
# Working title

A first fragment lives here.

It can be multiple paragraphs. It can include lists, code, quotes: whatever
shape the fragment naturally takes.

---

A second fragment.

---

> A quoted line that the user wants to keep around.

A reaction to it.

---

- A cluster of related observations
- That hang together by feel
- And want to be near each other
```

Horizontal rules (`\n---\n`) separate fragments. No headings inside the body, no tags, no order beyond the order they were added.

## Rhythm

Append silently, without asking permission for each fragment. Mention additions in passing ("adding that") rather than interrupting with save dialogs.

Re-read the file from disk before every write: the user may have edited, reordered, or deleted fragments between turns, and their changes are preserved. Never overwrite the file — append only, or edit a specific fragment in place when asked. "Cut the last one", "rewrite that one sharper", and "merge those two" are first-class instructions at any moment.
