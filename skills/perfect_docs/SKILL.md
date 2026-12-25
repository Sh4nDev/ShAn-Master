---
name: perfect-docs
description: "What a library's documentation site should look like when it is finished: quick starts, Learn, Guides, and Reference; exactly one home for every fact; concepts taught in learning-graph order; every code example verified against the source; every export covered; thorough cross-linking; redirects whenever a URL moves. Use when writing, restructuring, or auditing a docs site, deciding where a piece of documentation belongs, or adding a check that keeps the docs honest about the code."
---

# Documentation, Done Properly

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Treat what follows as the target state. Audit a docs site against it and every gap becomes a finding; every change should move the site closer. The target is independent of language and of docs tooling. Where an **automated check** is specified, this skill states what it must guarantee and the project chooses the tool that enforces it.

## Shared vocabulary

Use these terms exactly, each with this single meaning.

- **Learn**: the reader's first pass through the library. It starts from the problems the library solves, then teaches each **concept** in **learning-graph** order.
- **Quick start**: the shortest route from installation to working code, for one **mode** of use.
- **Mode**: one distinct way of using the library — a CLI versus a library API, or one framework among several supported.
- **Guide**: a single task, titled the way a developer would search for it.
- **Reference**: one hand-written **entry** for each public export.
- **Concept**: an idea a reader must grasp to use the library. Its **home** is a heading inside Learn.
- **Learning graph**: concepts as nodes; an edge runs from A to B when B only makes sense once A is understood. It contains no cycles.
- **Forward mention**: referring to a concept before its home appears in reading order — effectively a cycle in the learning graph.
- **Home**: the single place a fact lives. Everywhere else links to it.
- **Entry**: the Reference heading for one export, anchored by the export's own name.
- **Aside**: a collapsible block in Learn holding depth a first-time reader may skip.
- **Fold**: the lines of a code example that stay hidden until expanded.

Prefer **concept** over "topic" or "idea", and **entry** over "API doc".

## Three sections, three kinds of fact

| Section   | Owns                                                       | Links out to                              |
| --------- | ---------------------------------------------------------- | ----------------------------------------- |
| Learn     | what each concept is, why it exists, the order to learn it | Reference, whenever an export is mentioned |
| Guides    | the steps and decisions inside one task                    | Learn for concepts, Reference for exports |
| Reference | what each export does                                      | Learn, for the concept behind it          |

Each fact has exactly one home. Any other page needing it links there, adding at most a one-line gloss. A behaviour change then becomes a single edit, and the site cannot end up contradicting itself.

Every mode of use gets its own quick start, placed first in the navigation, ahead of Learn. A quick start follows the shape of a Guide (see [`guides.md`](guides.md)): it ends in working, checked code and teaches nothing itself, so concepts link to their homes in Learn and exports link to their entries.

Completeness applies to the quick starts, Learn, and Reference: every mode has a quick start, every concept has a home, every public export has an entry. Guides are valuable extras, but completeness never depends on them.

## Topic files

Open the relevant file when the work touches its area.

- [`learn.md`](learn.md) — turning the learning graph into a reading order; breadth versus depth; the problem-first arc; asides.
- [`guides.md`](guides.md) — picking Guide topics and shaping a Guide.
- [`reference.md`](reference.md) — the shape of an entry, and the coverage check.
- [`examples.md`](examples.md) — concise examples, folds, and the examples check.
- [`links.md`](links.md) — cross-link rules, the link check, the URL list, and redirects.
- [`style.md`](style.md) — prose style, glossary terms, and the style review.

## Checks that run automatically

Each of these runs in CI and fails the build when violated.

1. **Examples** — every code block is verified by the project's compiler or type checker against the current source. See [`examples.md`](examples.md).
2. **Coverage** — every public export has an entry, and every entry corresponds to a real public export. See [`reference.md`](reference.md).
3. **Cross-links** — every export mentioned in Learn or Guides links to its entry, and every entry links back to Learn. See [`links.md`](links.md).
4. **Links** — every internal link and anchor resolves. See [`links.md`](links.md).
5. **Redirects** — any page or anchor leaving the URL list gains a redirect or alias. See [`links.md`](links.md).

Judgements no check can make — reading order, the problem each section opens with, the quality of the prose — belong to the **style review** described in [`style.md`](style.md).
