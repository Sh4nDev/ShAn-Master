---
name: taste-style-photographic
description: Compose photographic and film-led layouts that hold up on narrow phones and wide desktops alike.
---

# Working with photography and film

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Let the picture lead

A subject looking toward something needs room in that direction; do not box the gaze against an edge. As a starting composition, try the headline sitting low in one corner, then try it midway up the side opposite the subject, and let any links travel with whichever placement wins.

## Protect what matters in the crop

When a crop must respect a subject, mark the region to preserve as percentages — left, top, right, bottom — and test the result:

`node "<skill>/scripts/layout.mjs" shot.jpg --keep 35,20,61,73 --title "Your words"`

Look over the generated `pairs.jpg` before committing. The `--help` output covers protecting several subjects at once and handling menus.

If the subject has a clean, readable outline, `node "<skill>/scripts/aperture.mjs" shot.jpg --largest` can try cutting it out. Abandon the cutout the moment its edge turns ragged; a honest rectangle beats a torn silhouette.

## Checks before shipping

- Design the phone crop deliberately rather than letting the desktop frame shrink; faces, hands, the product, and any credit line must survive it.
- Give people a way to see the complete work, not only the cropped version.
- Keep text off busy detail, and verify both resolution and contrast in the region where type actually lands.
- Carry one recognisable detail across the different views so they feel like the same piece.
- Never distort a photograph's proportions to fill a box.
- Provide a still frame for loading states and for people who prefer reduced motion.
