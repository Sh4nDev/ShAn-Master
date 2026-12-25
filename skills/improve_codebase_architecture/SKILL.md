---
name: improve-codebase-architecture
description: Survey a codebase for chances to deepen its modules, present them as a visual HTML report, then work through the chosen one in a grilling session.
disable-model-invocation: true
---

# Deepening a Codebase's Architecture

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Find where the architecture creates friction, and propose **deepening opportunities**: refactors that turn shallow modules into deep ones, so the code becomes easier to test and easier for an AI to navigate.

Two sources shape this command: the project's own domain model, and a shared design vocabulary.

- Load the `codebase-design` skill for that vocabulary — **module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality** — and its principles: the deletion test, "the interface is the test surface", and "one adapter means a hypothetical seam, two means a real one". Use those exact terms in every suggestion. Do not drift into "component", "service", "API", or "boundary".
- `GLOSSARY.md` supplies the domain language that names good seams, while the ADRs in `docs/adr/` record settled decisions this command should not reopen.

## The process

### 1. Explore first

**Decide the scope before scanning — YAGNI applies.** Deepening pays off by making later changes cheaper, so recently changed areas deserve the most weight. Choose where to look before looking:

- If the user named a direction — a module, a subsystem, a pain point — follow it and skip the inference below.
- Otherwise, walk a good stretch of history with `git log --oneline` to find the hot spots: files and areas that keep recurring. Let those pull your attention first. If change is scattered with no clear hot spot, widen the net.

Before exploring, read the domain glossary (`GLOSSARY.md`) and any ADRs covering the area you will touch.

Then send a sub-agent with a fresh context window to walk the codebase. No rigid heuristics — explore organically and note every point of friction:

- Where must you bounce between many small modules to understand one concept?
- Where is a module **shallow**, its interface nearly as complicated as what sits behind it?
- Where were pure functions extracted purely for testability, while the real bugs live in how they are called — no **locality**?
- Where do tightly coupled modules leak across their seams?
- Which parts are untested, or hard to test through the interface they currently expose?

For anything you suspect is shallow, run the **deletion test**: if it vanished, would complexity concentrate in one place, or merely move elsewhere? "It concentrates" is the signal you want.

### 2. Present the candidates as an HTML report

Write one self-contained HTML file into the OS temp directory, keeping the repo clean. Resolve that directory from `$TMPDIR`, falling back to `/tmp` (or `%TEMP%` on Windows), and name the file `<tmpdir>/architecture-review-<timestamp>.html` so every run gets a fresh one. Open it for the user — `xdg-open <path>` on Linux, `open <path>` on macOS, `start <path>` on Windows — and tell them the absolute path.

Build the report with **Tailwind via CDN** for layout and styling, and **Mermaid via CDN** where a graph, flow, or sequence diagram genuinely communicates the structure. Blend the two approaches: Mermaid when relationships are graph-shaped (call graphs, dependencies, sequences), hand-crafted CSS/SVG when the visual should feel more editorial (mass diagrams, cross-sections, collapse animations). Every candidate gets a **before/after visualisation**. Be visual.

Each candidate becomes a card containing:

- **Files** — the modules and files involved
- **Problem** — why the current shape causes friction
- **Solution** — what would change, in plain English
- **Benefits** — framed through locality and leverage, plus how testing improves
- **Before / After diagram** — side by side, custom-drawn, showing the shallowness and the deepening
- **Recommendation strength** — `Strong`, `Worth exploring`, or `Speculative`, shown as a badge

Close the report with a **Top recommendation** section naming the candidate you would tackle first, and why.

**Language discipline:** domain words come from `GLOSSARY.md`, architecture words from the `codebase-design` skill. If the glossary defines "Order", say "the Order intake module" — not "the FooBarHandler", and not "the Order service".

**When a candidate contradicts an ADR**, surface it only if the friction is serious enough to justify revisiting that decision, and mark it plainly on the card — for example a warning callout reading _"contradicts ADR-0007, but worth reopening because…"_. Do not catalogue every theoretical refactor an ADR happens to forbid.

See [HTML-REPORT.md](HTML-REPORT.md) for the full scaffold, diagram patterns, and styling guidance.

Do not propose interfaces at this stage. Once the file is written, ask the user: "Which of these would you like to explore?"

### 3. The grilling loop

When the user picks a candidate, load two skills: `grilling` and `domain-modeling`. Walk the decision tree together — constraints, dependencies, the shape of the deepened module, what lives behind the seam, which tests survive.

Record side effects inline, as decisions crystallise:

- **The deepened module is named after a concept missing from `GLOSSARY.md`?** Add the term, creating the file lazily if it does not exist yet.
- **A fuzzy term got sharpened mid-conversation?** Update `GLOSSARY.md` on the spot.
- **The user rejected a candidate for a load-bearing reason?** Offer an ADR, framed as: _"Want me to record this as an ADR so future architecture reviews don't re-suggest it?"_ Offer only when a future explorer would genuinely need that reason to avoid re-proposing the same thing. Skip ephemeral reasons ("not worth it right now") and self-evident ones.
- **Alternative interfaces for the deepened module are worth exploring?** Load `codebase-design` and use its design-it-twice pattern with parallel sub-agents.
