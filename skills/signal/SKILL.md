---
name: taste-style-signal
description: Apply the signal direction within Taste Skill when presenting software, audio, or data-driven work.
---

# Presenting software, sound, and data

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Lead with a single visible result rather than a wall of options. Any sample material needs a clear label, and the demo itself should carry its timeline, its controls, and whatever notes a viewer needs — not a separate page.

Keep the picture and the playhead moving together. Never start audio on its own; wait for the visitor to ask. Provide pause, a way back to the beginning, and a still version of the outcome. Before shipping, exercise the awkward cases: gaps in the data, very long names, malformed input, and keyboard operation.

For rhythm or shifting light, use `--light` together with `--start --type --words labels.json` and leave the media flags off. Supply between two and six hex colours, paper colour first. The `spectrum` treatment floods the background; `instrument` lays a sequence out spread apart; `track` stays close on one detail. Prefer WebP assets and defer `light.js`. Examples of `viewport` and `instrument` live in `data-ts-landing` inside opening.html. Put the task itself underneath.

When a standalone background is needed, run `node "<skill>/scripts/gradient.mjs" <hex,hex,hex> --shape prism --at mid-left`, then inspect both crops and confirm the contrast holds up.
