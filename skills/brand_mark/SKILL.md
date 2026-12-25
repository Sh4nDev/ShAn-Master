---
name: taste-brand-mark
description: Build a single-colour logo, wordmark, lockups and favicon for a client who has no identity yet.
---

# Designing a brand mark

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

1. **First decide whether a symbol is even warranted.** If the client already has an
   identity, use it. Don't generate speculative alternatives for an established brand, and
   if a symbol would add no recognisable idea, a clean wordmark on its own is enough.
2. **Anchor the idea in something observable** — one feature of the trade or the name,
   turned into a shape with an opening, joint or edge you can explain in a single sentence.
   An interiors studio, for instance, might take the recess of a window seat: the same
   lines give you the outer wall and the space held inside it. Throw away the first
   generic answer — the stock house, the initial in a square, the waveform, the warning
   triangle.
3. **Draw it in one colour on a 16- or 32-unit grid.** One to three filled paths, with
   negative space doing the work of openings. Commit to a single corner treatment, and
   trace where the empty space travels. At 16 CSS pixels the identifying opening needs
   roughly two pixels of width. Measure diagonal cuts perpendicular to their sides, and
   let a horizontal opening exaggerate its clearance. Delete any isolated island of ink
   that collapses into a dot, and check that two terminals plus a bowl haven't accidentally
   formed a face. Judge it at real size first; refine the large outline afterwards. Inline
   marks use `currentColor`; page ink tokens cover light and dark grounds. No gradients,
   shadows, hairlines, or patches painted in the background colour.
4. **Set the name as live, selectable text** in the page's `--font-display`, tracking tuned
   to the actual letters. Measure the gap from the mark's visible edge and align to the
   word's optical centre. Produce both the horizontal lockup and the mark on its own,
   using the project's type, spacing and corner tokens; standalone, inherit the existing
   heading family, header spacing and foreground colours.
5. **Place it with restraint:** the horizontal lockup on the nav home link, repeated once
   in the footer. Sanity-check it on a drawing stamp, a browser tab or a report header.
   Compact surfaces and the favicon get the solo mark. The logo never animates, works
   without JavaScript, keeps clear space around itself, and the name stays on one line in
   the smallest header.

A finished mark is flat — one colour, no simulated light — and its polish is optical:
round, square and tall forms fitted to their own keylines so they read as the same size,
one consistent stroke, one corner style. Icons sitting beside it follow
`assets/craft/pairs/icons.html` and the **Line weight by role** section of
`references/craft.md`: shared grid, shared stroke, shared corner radius, accent used as a
tone beneath the lines.

**Reject** a symbol that only makes sense with a caption explaining it, a miniature
drawing of a whole building, several decorative cuts competing with each other, a mark
that swallows the name, or a wordmark squeezed to fit mobile.

**Deliver** `mark.svg`, a standalone `favicon.svg` that handles light and dark, and the
lockup markup. A visible name next to it labels the home link, so the inline mark takes
`aria-hidden="true"`; a mark-only home link needs its own accessible name, e.g.
`aria-label="Studio home"`. Keep every source asset under 60 KB.

**Check** by running `node check.mjs <page-folder>` — it verifies both SVGs, the single
paint in the master, local references, the favicon link, and the linked marks in nav and
footer. Then look with your own eyes: the real favicon file and standalone mark at 16px on
both grounds, the lockup in the phone nav and footer. Squint at the negative space.
Compare spacing and optical weight against the actual letters. `example/index.html` shows
an applied pair of lockups.
