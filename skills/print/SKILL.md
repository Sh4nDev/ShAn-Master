---
name: taste-style-print
description: Print-direction guidance within Taste Skill, covering posters, publications, and invitations.
---

# Designing for Print

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Think about how the piece physically opens: a programme might carry its date on the cover and the session list inside. Work at true proportions, leave breathing room where pages meet the binding, and avoid invented marks, made-up issue numbers, or decorative grain that serves nothing.

When type has to sit around a cut-out image, use [poster.mjs](../../scripts/poster.mjs) with `--image` to fit the live text, and keep the licence information intact.

A two-colour job can go through [ink.mjs](../../scripts/ink.mjs), either with `--image` or with two separate `--plate` files. In `register`, place ink.html on its own inside .work and link ink.css from it; shift only the ink layer, and keep the wording legible throughout.

Facing spreads and concertina folds use `foldout` together with [paper.css](../../assets/paper/paper.css) and [paper.js](../../assets/paper/paper.js). Hold the proportions steady, set `--ts-paper-stock` and `--ts-page-min` (in pixels), and on narrow phone screens let the copy drop below the artwork. Readers should always be able to open the complete piece.
