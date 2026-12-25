---
name: taste-illustrate
description: Draw a product, its output, or a game's world for a drawn page (game, mascot app, illustrated brand) when suitable artwork doesn't exist. Never on a photographic page.
---

# Illustrating a drawn page

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This is only for drawn pages — a game world, a mascot app, an illustrated brand — marked
`data-drawn`. A photographic page takes no drawing beside its photographs and none in a
photograph's place (house rule 6); missing client photos mean showing the product's UI,
type-led sections, or a library photograph of the right subject (`references/photos.md`).
The pairs for product views, devices, charts and type-led heroes remain the standard on
every page.

1. **Name the job first:** what must a viewer recognise, and what single question should
   the image answer? If supplied product photography, official game art or a real
   interface already answers it, use that. And skip speculative drawing entirely when the
   reader needs an exact record — a person, a site, a defect, a measurement.
2. **Commit to one visual language for the page.** A second drawing answers the next
   question — the tools for the repair, then the complete bicycle for the sale. Flat cut
   shapes suit worlds of overlapping land, water and figures; single-weight linework suits
   assembly and attachment; a coarse pixel grid suits a game or sampled sensor output;
   isometric blocks suit spatial relationships where the sides matter. Write down the
   viewpoint, the edge rule and the light direction. Draw in the project's palette and
   frame the art with its spacing, radius and display tokens; working alone, sample those
   from existing headings, controls and surfaces.
3. **Devices get drawn to scale.** Use real dimensions or a supplied drawing, sized
   against a familiar object in the same plane; unknown dimensions become a stated
   assumption in the build notes. Front view for output, three-quarter for depth. Pick the
   two or three features that identify the item — a clamp, a lens, a connector — and draw
   contact at the correct edge. Screen and lens facing opposite ways? Add an aligned rear
   detail or a small side section. Label the view at its smallest use size, mirror the
   attachment position when the product turns over, and in section draw both contact
   surfaces against the host. Output shown must be readable and belong to one named
   subject, with illustrative output labelled as a sample.
4. **Worlds get three depths:** a landmark, something the player can steer or touch, and a
   navigable route between them. Build four to eight reusable parts in one shared
   coordinate system, SVG part IDs kept distinct from section anchors. Mass the land and
   water first, then let the parts supply scale — ripples clustered under a hull, trees
   along a ridge, wear at the landing — and leave the rest quiet. Night needs an
   observable consequence, like the lantern lighting the channel.
5. **Reuse the hero's parts** for one section crop and a composed 1200 × 630 share master,
   clear space kept between the share title and the nearest shape, any sample label still
   legible in the exported card. Choose the phone crop separately. Check all four edges
   for blank bands and keep both ends of the action visible. One meaningful state change
   is allowed — day/night, a thermal palette. On a lively page the same parts may cross a
   section edge or step as a sprite strip (`references/expressive.md`,
   `assets/expressive`). Controls are native with text labels. Art arrives finished in
   HTML; movement animates transform or opacity via `--dur` and `--ease` (fallback 180ms,
   ease-out), with a still supplied under reduced motion.

**Reject** one flat fill per shape with no light, an object stranded at a third of its
frame, a single line weight for everything, mixed clip-art styles, gadgets floating
unconnected near a phone, scenery with no sign of play, a colour change that hides the
subject, or noisy texture papering over empty geometry.

6. **Finish against the craft material** — `references/craft.md` plus the pair matching
   your kind in `assets/craft/pairs/`: `camera.html` hardware, `bun.html` food,
   `quay.html` place, `floor-plan.html` plan, `route-map.html` map, `iso-object.html`
   isometric blocks, `shop-front.html` front, `game-hero.html` pixel art, `callout.html`
   named parts. Objects: **Silhouette first**, **One light, three tones**, **Highlight,
   core, contact**, **Gradient along the form**, **Material cues**, **Detail at three
   scales**. Scenes: **Layers with overlap**, **Atmospheric depth**, **Palette of five**,
   **Crop by the frame**. Line drawing: **Line weight by role**, **Direct labels**. The
   subject fills at least 60% of its frame or breaks out of it. Render at 2x, crop, set
   it beside the pair's finished half, list what's cheaper, fix, look again — three rounds.

**Deliver** accessible SVG in hero and section, a self-contained share master, and any
small CSS needed: `<svg role="img" aria-label="…">` or `<img alt="…">`, decorative crops
hidden from assistive technology when the caption covers them. Export the SVG master to a
supported raster format for social previews. Every form gets three tones from one light
and a contact shadow where it meets a surface. Source assets stay under 60 KB each.

**Check** with `node check.mjs <page-folder>` — IDs, inline labels, part references, and
the size and viewBox of the self-contained `share.svg` master. At desktop and phone size,
point to the subject, its identifying feature and its action; inspect every state and the
share crop. `example/index.html` is the worked result.

## A game with no trailer

Draw the still first. A small canvas scene may play one action and its consequence by
itself, with a pause control and click or keyboard input to take over — but the still
remains for reduced motion and no-script.

On a drawn page where a physical product has no photograph, draw the object itself in the
hero before showing its companion app; on a photographic page, show the companion UI and
output instead and list the product shots under "Client must supply". Mark the bought part
with `data-subject` inside its named figure, and at 390×844 confirm the actual item and
its connection are still visible.
