---
name: taste-mascot
description: Invent an original SVG brand character, plus a handful of poses, for pages where a host or guide figure genuinely recurs.
---

# Designing a mascot

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Decide whether one belongs at all

A mascot earns its place by doing a job on the page: greeting visitors when a café opens, say, or carrying news that a review has landed in a developer tool. Leave the idea alone when the client already has a recognised character, when the page's job is presenting documentary evidence, or when a security warning needs undivided attention.

## Find the idea in the trade

Fuse one recognisable object from the business with one living gesture. A pour-over kettle, for instance, can turn into a wren once its spout reads as a beak and its handle as a tail. Sketch the outer contour first, in a single ink, and test it with the face covered — the concept should still be obvious from silhouette alone.

## Set the construction rules

- Work on a square grid, with two or three colours taken from the page and one consistent edge treatment (no outlines anywhere, for example).
- Give every colour three steps — base, light, shade — all lit from the same direction.
- Fix where the feet meet the ground and where each limb pivots before drawing details.
- Borrow the page's own palette, display typeface, spacing, and corner-radius tokens. Working standalone, sample those roles from existing headings, surfaces, and controls.
- Judge the silhouette at 32 CSS pixels before an eye is even drawn.

## Build one rig, several poses

Assemble a small SVG parts sheet from named groups joined by local `<use>` references, so three to five poses share the same head, body, and limbs. When several SVGs sit on one page, prefix part and pose IDs with something page-specific to avoid collisions. The resting pose lives in the markup; moving parts pivot at their joints. Poses must differ in outline, not just in one limb — folded wings narrow the body, a walking foot leaves the ground. Compare poses at the size of the smaller on-page return, and keep the signature feature (an opening, a wing spread) readable even when folded. A control inside the illustration may let visitors switch poses, timed with the kit's state timing; under reduced motion the chosen pose simply stays still.

## Craft pass

Before placement, work through the Characters and mascots material in `references/craft.md` and set your result beside `assets/craft/pairs/mascot.html`. The points that matter most:

- **One shape family:** pick a base shape and derive every part as a smaller echo of it.
- **A face legible at 48px:** around five marks, each eye at least 6% of the body's width; render at 48 and 24 px next to the large version to prove it.
- **Weight, not waving:** lean the body 5–10 degrees, squash or stretch 5–15%, lift it off the ground. Moving a single arm on an upright body is not a pose.
- **A single rig:** body, markings, feet, and faces each defined once and reused.
- **Light and contact:** one soft highlight, plus a ground shadow that tightens while airborne and spreads at rest.

## Placement

Introduce the large pose interacting with something the business actually uses — the house blend bag, a real review request — then bring the character back later. For a requested mascot, plan distinct poses for the hero, for a section where it reacts to that section's content, and for the close or footer. At a 1440px viewport the hero pose stands at least 280px tall and fills most of its panel; returns are at least 96px. Let it stand on a floor or break across an edge, and tag every placement with `data-mascot`. A simplified outline can double as the favicon. Keep the character away from payment flows, dangerous actions, and dense data, and resist turning every list item into another creature. On a loud, lively page (see `references/expressive.md`) it may act out each section it appears in — tapping, waiting, celebrating.

## What to reject

A soft blob wearing a stock smile; accessories stuck onto a generic animal; poses with no family resemblance; one flat fill with no sense of light; an upright body with a single arm moved; a small figure lost inside a big panel; strokes that vanish at 32px; an endless bounce.

## Deliverables and checks

Hand over a self-contained `favicon.svg`, a `poses.svg` sheet holding three to five `pose-*` groups, and the character as inline SVG or a local sprite with a short placement example. Meaningful scenes get `<svg role="img" aria-label="…">`; repeated decorative poses get `aria-hidden="true"` when nearby text already explains the moment. Keep each SVG under 60 KB and switch to the simplified silhouette below 32px.

Run `node check.mjs <page-folder>` — it verifies file sizes, pose count, local part references, SVG labels, and the favicon link. Then eyeball the hero and the return on a phone, on both light and dark grounds, and at 32px; read the page with motion disabled; and repeat the covered-face silhouette test. `example/index.html` shows one complete application: a single rig in three poses — waving in the hero, cheering where the day wraps up, resting in the footer.
