---
name: taste-image-direction
description: Arrange local photographs into an editorial sequence for a place, project, or product, for the many cases where crop, scale, and the relationship between frames say more than a uniform gallery grid.
---

# Directing a set of photographs

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Photographs are composed into a page, not dropped into it. The underlying moves live in `references/craft.md` under Photographs, each demonstrated as a before-and-after pair: `assets/craft/pairs/photo-hero.html`, `photo-set.html`, `photo-menu.html`, `photo-product.html`, `photo-project.html`, `photo-portraits.html`, `photo-fact.html`, and `photo-grade.html`. Open the pair that matches your situation before starting.

## The sequence

1. **Read every picture first.** Open each file and note, in one line: the subject in three words, where it sits in the frame, where the quiet area is (sky, wall, dark slope, empty table), and what the image actually proves. A library photograph may stand in for a reference, a material, or a process — never for the client's own room, product, or people.
2. **Let one picture carry the section.** The lead image fills its section edge to edge, or at least 60% of it, cropped by the frame on two sides. A thin strip across the top is not a lead, and neither is a rounded box at 40% width sitting beside the heading. A product stands on its own surface at the section's full height.
3. **Crop around the subject.** Set `object-position` on every image so the subject lands on a third and remains whole. Within a set, the same kind of thing appears at the same size in every frame.
4. **Put words where the picture is quiet.** Live type goes over the least detailed part of the crop, with line breaks that stop short of the subject. No flat veil across the whole image: if small text must cross a bright patch, lay a single gradient of 120–160px, fading from 50–60% to nothing, under that text only. No quiet area means recropping, or moving the words beside the picture.
5. **Compose sets as one group.** Three to six pictures take three sizes — roughly four, two, and one in area — on a single grid with one gutter and shared outer lines. Grade them into one light with `scripts/photos.mjs grade` (fetch runs it), then confirm whites and darks agree across the set. Beside a whole room, building, or dish, place a second picture three to four times closer, overlapping the large one's edge (`data-overlap` marks it), with the facts as a table. Portraits in a series share frame, scale, tone, and baseline.
6. **Bind each picture to a fact.** The road next to the directions; the drink on its own menu row. Annotate one or two facts directly on the thing itself with a ring and a hairline leader. If an image could be swapped without any text changing, it is decoration — remove it.
7. **Recrop for the phone.** Use `picture` with a source under 700px: a 3:4 or 4:5 frame, the smaller file plus the large one at 2x, and its own position. Quiet areas move when the crop changes, so find them again. The subject stays free of text, labels stay on their objects, and lead and detail stay clearly different in size. Motion is transform or opacity on the kit's `--dur` and `--ease`, and still under reduced motion.

## Building it

Plain `<img>` elements in ratio-reserved boxes, intrinsic `width` and `height` taken from the file, `object-fit: cover`, and the page's own grid, spacing, ink, and type tokens. When colour is itself the evidence — a material, a finish — keep it true.

Three layout shapes recur:

- **Stagger:** three to five editorial pictures in two or three ratios sharing a top line, each caption following its picture by 12px. Comparable goods, by contrast, share one ratio.
- **Near:** one to three photographs inset 8px from the viewport and 8px apart, heading and action resting on a quiet corner of each crop.
- **Edge:** words stay on the wrap while the image runs to one screen edge; reverse sides when the pattern repeats.

For claims about reach, fit, size, or movement, apply the shot test: name the two reference points that let the eye judge the claim and keep both inside the frame. For an accessory, show the part the buyer receives and how it connects to its host.

While real photographs are still outstanding, a slot holds a library image of the same subject (`scripts/photos.mjs pick` or `search`) or the section is built type-led. Never a grey box, never a drawing — the page is photographic. The file still to be shot is named in the build report, never on the page itself.

## Reject on sight

A photographic strip posing as a hero; equal boxes for pictures that are not goods being compared; a subject cropped through its centre; a small photograph marooned in a grey panel; several colour casts side by side; a veil over the entire picture; an inset hiding the very reason for the main picture; a stock interior or face passed off as the client's own.

## Deliver and check

Deliver a figure or section with scoped CSS and local images. Alt text describes the visible subject and is empty for a decorative repeat. Text assets stay below 60 KB, and a credits line names author and licence, with "adapted" after any graded picture. `example/` contains a studio layout with the shot brief for each slot.

Run `node check.mjs path/to/index.html` for local paths, alt attributes, and intrinsic dimensions. Then render at 1440 and 390 at device pixel ratio 2, crop each picture to itself, and set it beside the finished half of its pair: is the subject whole, is the type on quiet ground, do the whites agree, is one picture unmistakably the largest? Finally, remove any picture whose absence changes nothing.
