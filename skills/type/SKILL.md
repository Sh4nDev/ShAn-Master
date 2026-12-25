---
name: taste-style-type
description: Lettering-first pages and type direction within the Taste approach.
---

# Letting letterforms carry the layout

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Start by setting one sentence at three different sizes and comparing them side by side. Also try breaking the line so the example sits right where the first line ends; that junction often decides the whole composition.

**Logotypes.** Generate a fresh mark with `node "<skill>/scripts/sign.mjs" "Name"`. Adapt a single letter so it hints at the subject rather than decorating every character. Inspect `proof.html` at both wide and narrow widths before committing. The live text belongs in `sign.html`, styled from `sign.css`. Never redraw or replace a mark the client supplied.

**Short names.** A stacked treatment may read better: try `--display stacked` together with `--title`, or force a break through `--words`. Review the result in `proof.html`, and keep the two fitted lines together in `opening.css`.

**Type around an object.** To wrap Latin lettering around a cut-out shape, run `node "<skill>/scripts/poster.mjs" "Title" --image object.webp --alt "description"`; `use.txt` explains the options.

**Material-led names.** When a substance defines the identity, cast the name in it: `node "<skill>/scripts/cast.mjs" "Name" --material wool`. Chrome, lacquer and glass additionally accept `--motion`. Keep real HTML text underneath, and avoid novelty accent fonts.

**Small-screen check.** At 320px and under high zoom, test translated strings, prices, accented characters and menu labels. If space is tight, drop indents before you shrink the type.
