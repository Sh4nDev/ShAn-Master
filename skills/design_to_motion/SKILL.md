---
name: design-to-motion
description: "Turn a static design — Figma frame, dashboard, card set, app screen, UI on a photo background — into a pixel-exact HTML replica that loads in from empty, then has every visual act out what it does (chart being read, list receiving items, prompt being typed) in a seamless loop, exported as an MP4 for X, a website GIF and an 800×500 GIF. Use whenever someone asks to animate a design, Figma link, screenshot, UI cards, dashboard or hero image; wants a loading/appear animation, showcase loop, motion mockup, or a video/GIF of a design — even just 'animate this'. Also for landing-page bento and feature cards pairing text with a visual, and product/dashboard mockups. Consult before exporting layers, choosing what moves, building the intro, writing story loops, or encoding video/GIFs."
---

# Design to motion

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A showcase animation is not a redesign: the viewer sees **the exact design**, and sees
that **it is alive**.

**Exact frame → empty state → smooth load → every visual acts out its story → seamless repeat.**

Three parts. **Part A** rebuilds the design until the finished frame is indistinguishable
from the source. **Part B** is the motion system. **Part C** records and exports. A
before B, and nothing encodes before the A7 and B9 checks pass. A and B apply in both
contexts below; C is for the showcase, or a website only when exports are asked for.

## Scope

Any request to animate a static design: Figma frames, UI cards, dashboards, app screens,
marketing heroes, product mockups, designs on photo backgrounds. Conflicts with a
framework default resolve in this file's favour; conflicts with the user's explicit prompt
resolve in the user's.

**Not for** interaction motion inside a shipping product (hovers, menus, toasts) — that's
a product motion skill, e.g. [emilkowalski/skills](https://github.com/emilkowalski/skills).
**Companion:** `landing-page-design`, when the animation lives on a landing page.

## Two contexts

Decide first; it changes what animates, how motion starts and ends, and what's delivered.

| | **Showcase** | **Website** |
|---|---|---|
| Typical request | "Animate this design", a bare Figma link | Building/editing a landing page or site, or one is named |
| What animates | The whole frame | Only qualifying sections (table below) |
| Start | Page load, from empty | Section scrolls into view, once |
| After the intro | Stories, dissolve, cycle repeats (B5) | Stories forever; no dissolve, no cycle |
| Text | Exported layers, pixel exact | Live HTML in the site's font (SEO, accessibility); only visuals are exported images/SVG |
| Deliverables | Page plus MP4 for X, website GIF, 800×500 GIF (Part C) | Animated sections in the site's code; exports only when asked |

Unstated? Look at where you're working: inside a site's codebase → website; design only,
no site → showcase. Still unclear → ask once.

### Website: which sections get which motion

Scan section by section. This skill applies only where a section has a visual part, plus
the hero. Other text sections never get it.

| Section | Treatment |
|---|---|
| **Hero (always)**, visual or not: header, headline, subtext, buttons, proof line | Hero appear (below) on page load; any hero visual then follows its own row |
| Bento/feature cards: text plus a visual (chart, list, flow, calendar, prompt, player) | Card intro on scroll (B2 `card` kind, text included), then a story loop per card visual (B4). The main landing-page use |
| Product/dashboard mockup (app hero shot, product screenshot) | Loading intro on scroll: surfaces stay, contents load (A5). Then **ask** about stories after loading; never add unasked |
| Logo rows, integrations | Marquee, or a gentle light-up story |
| Text-only: headline blocks, testimonials, FAQ, pricing, CTA, footer | Not this skill; the page's normal scroll reveal (e.g. `landing-page-design` B7) |

**The hero appear** — every website, every time, text-only hero included:

- **Opens plain:** first frame is page background alone (plus an app frame mockup's static
  joined surfaces, if present). No text, header or buttons yet.
- **Really small:** each element rises 6px, resolving 2px blur to sharp with an opacity
  fade. No long slides, scaling or bouncing — the page settling, not a show.
- **Fast, reading order:** header, badge, headline line by line, subtext, buttons, proof
  line, 50–70ms apart; whole text appear done within ~1.2s.
- **On load, once:** never on scroll, never replaying on scroll-back.
- Hero visuals (floating cards, mockup) start their own intro after the headline, per their row.

Website rules:

- **`IntersectionObserver` triggers:** below the hero, intros start at ~30% visibility,
  play once, never a scroll listener.
- **Stories pause off screen:** clock stops when the section leaves, resumes on return.
- **Stagger by reading order within the section**, never page-wide.
- **The site's system is respected:** its components, tokens, radii, fonts; fidelity (A7)
  compared section by section.
- `prefers-reduced-motion: reduce` → final state, no stories.

---

# PART A — Fidelity

## A1. Intake

Gather before building; ask only what's missing, in one batch.

- **Context:** showcase or website. Decided first.
- **Source:** Figma link with node id best; screenshot/flat image works with every layer
  rebuilt from pixels (A2).
- **Layout:** decided from the tree (A5) — **app frame** (joined surfaces: sidebar + body)
  or **separate cards** (bento, card set, widgets). They load differently.
- **Background:** photo or texture behind the UI? Assume it stays exactly as designed.
- **Visuals:** which parts act out a story after load (B4)? Assume every chart, list,
  stack, calendar, flow, prompt, photo, media control, status indicator.
- **Deliverables:** showcase defaults to all three (MP4 for X, website GIF, 800×500 GIF);
  website means sections in site code, exports only when asked.
- **Camera:** assume no zoom, no pan (B7).

Can't answer? Reasonable assumption, stated in one line, continue. First design of a
session: live page shown before exports are recorded, so direction corrects cheaply.

## A2. Source of truth

**Figma** via REST API with a personal access token:

- Token read from a secure store (environment variable, OS keychain); never printed,
  echoed, pasted into chat or committed.
- `GET /v1/files/:key/nodes?ids=:node&geometry=paths` — tree, bounds, fills, effects, radii.
- `GET /v1/images/:key?ids=:node&format=png&scale=2` — the **reference frame** the finished
  still must match (A7).
- Frame's absolute origin noted; every layer position is `absolute bounds − origin`.
- API image URLs sit on a CDN that sometimes resets connections: retry downloads, check
  each PNG's size before use.

### Screenshot or flat image

No layers, no exact values, nothing behind the visible. Workable, but every element is
rebuilt or lifted from pixels. A3's table is Figma-only; this section replaces it. A4–A7
and Part B apply as usual.

**Ask once, then continue:** in the intake batch — a Figma link if one exists (better
result), the highest-resolution export available (2x/3x PNG, uncropped, not JPEG), and
for designs on a photo, the original background image. None available → continue with what's there.

**Set the stage.** Pixel ratio first: image width divided by common frame widths (1440,
1280, 1920, 390), picking the whole ratio, checked against text (UI body usually
14–18px). Stage = image size ÷ ratio, in CSS pixels. The screenshot is the A7 reference,
resized to 2x of the stage if at another scale.

**Measure in screenshot pixels.** Pixel `i` spans `i` to `i + 1`, centre `i + 0.5`;
confusing them puts round shapes half a pixel off. At 2x many positions land on half CSS
pixels — keep them. Elements then showing one device pixel off means Chrome is snapping:
lay the stage out in screenshot pixels, scale by `1 / ratio`, and scale every motion
distance by the same ratio.

**How each element is made**, first fitting row wins:

| Element | Method |
|---|---|
| Surfaces, cards, pills, buttons, inputs, dividers, bars, skeleton lines, progress tracks | **Rebuild in CSS.** Fills sampled as the median of a flat patch, never one pixel; radii from the corner curve, borders from the edge profile. **Gradients:** a pixel row sampled every 10–20px along the gradient, each sample a stop (multi-stop/uneven fades come out right); variation across the other axis layers a second gradient. **Shadows:** candidates rendered, pixel profile across the edge compared with the reference, blur/offset/opacity searched until error stops dropping |
| Text, website | Live HTML in the site's font, as always |
| Text, showcase | Font identified — ask, or match by eye against common UI faces (Inter, SF Pro, Geist, Manrope, DM Sans, Satoshi, Plus Jakarta Sans). Retyped in HTML, overlaid on the reference at 2x. Close = each line's width within 1%, every baseline within one screenshot pixel; PSNR can't judge text (right font still scores low). Close matches stay — sharp, can type/count. Otherwise lifted from pixels (next row) |
| Text, icons, glyphs on flat/gradient surfaces | **Lifted** as a transparent layer by un-blending against the rebuilt surface colour. Single colour: `alpha = (bg − px) / (bg − fg)` per pixel on the highest-contrast channel, storing `fg` with that alpha; edges sit seam-free on the CSS surface. In practice un-blend against a render of the rebuilt surfaces, not a guessed colour. `fg` estimated once per text group (heading, paragraph, link), not per box. Boxes kept a few pixels clear of container edges and other elements, or they merge. Multi-colour pixels (two-tone icon, colour fringes) fall back to colour-to-alpha against the surface |
| Simple icons | Redrawn as SVG when the set is recognisable (Lucide, Phosphor, Heroicons, Material) — sharp at any scale; otherwise lifted |
| Lines and connectors | Centerline traced from pixels (stroke middle per column/row), drawn as SVG strokes; they draw on (B4) without the mask trick |
| Charts | Bars as CSS at measured heights; lines/areas as SVG paths traced per column. Animatable |
| Photos, avatars, logos, illustrations | **Cropped** from the screenshot, masked to container radius — the only rectangular crops |
| Text, badges, icons over a photo | Stay inside the photo crop, move only with it; listed as not separable |

**Hidden stays hidden.** Whatever sits under another element — card behind card, list
behind dropdown, background behind panel — doesn't exist in the image and is never invented silently.

- **Flat/gradient backgrounds** rebuild in CSS; the empty state is exact.
- **Photo backgrounds** need the original image wherever cards rise in (A5), since the
  empty state shows what's behind them. Without it, the user hears before building and
  chooses: areas behind cards filled in (inpainted = guessed), or app-frame treatment
  (surfaces stay, contents load). Never filled in silently.
- **Element overlaps:** motion chosen to never reveal a hidden area; a story needing one
  (card sliding off another) means the lower element rebuilt fully in CSS — nothing guessed.
- **Hidden parts shaping visible ones** (line passing under a card, tint edge running
  underneath): simplest geometry joining the visible ends (straight run, same arc radius),
  listed as guessed.

**Resolution.** Lifted layers/crops are only as sharp as the screenshot: record at no
higher scale than the screenshot's ratio where cropped pixels dominate the frame, or
rebuild more in CSS/SVG. A 1x screenshot means a softer result than a Figma build — said up front.

**Story limits.** Lifted text types and deletes (B4) but can't count; counters need live
text in a matching font, else that visual gets a different story.

**Before animating, the user gets a short list:** rebuilt in CSS/SVG; lifted or cropped;
not separable; guessed (font, pixel ratio, hidden areas). Fidelity is never faked by
animating the screenshot as one block or moving crops carrying their old background.

## A3. Layer export

Figma sources only; screenshots use A2's table.

Every moving element exported as its own PNG at **3x** via `/v1/images`, batched 20–25 ids
per call.

| Case | Placement |
|---|---|
| PNG size equals `absoluteRenderBounds` (text always) | At the render bounds |
| PNG larger than render bounds (parent clipped it), effects overhanging evenly | `x = bbox.x − (pngW − bbox.w) / 2`; `renderBounds.y` if the top wasn't clipped, else derived from effect radius and offset |
| Uneven overhang (arrowhead line, one square cap) | Bounds of `strokeGeometry`/`fillGeometry` from the `geometry=paths` response, not the formula |
| Rotated vectors, large layer blur (soft colour blobs) | `use_absolute_bounds=true`, placed at the bounding box; PSNR offset search against the reference only if that region scores under ~45 dB; blobs may store at 1x invisibly |
| Zero-height/width stroked vectors | `use_absolute_bounds=true` returns null; export without it |
| Mask group, blurred content | Anchored on the unclipped edge (usually mask bottom plus its stroke) |
| Arcs, donuts, partial ellipses | `use_absolute_bounds=true` |
| Patterns/overlays far larger than their surface | `use_absolute_bounds=true`, cropped to the surface rectangle |
| Instance children (`I12:34;56:78`) | Often null; export the parent instance |
| Lines that draw on, dashed or not | Figma outlines strokes to filled shapes — no centerline. Write the centerline, use it as a mask over the exported PNG (below) |
| Photo baked into a larger layer | Photo node also exported alone; baked photo covered by a skeleton, separate photo layer on top for the `photo` resolve; at rest it equals the reference |

Exactness rules:

- **Showcase text stays an exported layer**, never retyped in HTML (fonts, kerning, line
  metrics won't match). Website text is live HTML. Screenshots follow A2's text rows.
- **Figma's z order kept** — static layers may sit between animated ones as the tree has them.
- **Frame strokes usually draw above children:** card stroke as a separate overlay above
  clipped content, confirmed against the reference (an inner glow can tint the stroke in
  Figma's render).
- **Containers with independently moving children** are rebuilt in CSS from node data —
  fills, corner radii, inside strokes (`individualStrokeWeights` included), effects —
  because the API exports a frame with its children baked in. Children then export separately.
- **Shadow mapping:** Figma drop shadow blur `R` = CSS `box-shadow` blur `R` on one
  element, or `filter: drop-shadow()` blur ~`R / 2` on a group; same Gaussian either way,
  verified against the reference.
- **Group shadow = union shadow.** Joined surfaces (app frame) sit in one static container
  with `filter: drop-shadow()`; per-element `box-shadow` would darken neighbours at
  overlaps. Separate cards carry their shadow inside their `card` unit, moving with the card.
- **Hidden layers skipped** (`visible: false`), stray layers under opaque shapes too.

**Drawing a line on:** corner points and arc radii read from the `strokeGeometry` outline;
centerline halfway across the stroke, rounded corner's centerline radius = outline inner
radius + half the stroke. UI connectors are mostly straight runs and arcs, so paths stay short:

```html
<svg class="ly" viewBox="0 0 1440 990" style="left:0;top:0;width:1440px;height:990px">
  <mask id="draw1">
    <path d="M193 832 V700 A45 45 0 0 1 238 655 H380" fill="none" stroke="#fff" stroke-width="8"
          pathLength="1" stroke-dasharray="1" stroke-dashoffset="1"/>
  </mask>
  <image href="data:image/png;base64,..." x="192" y="653" width="190" height="181" mask="url(#draw1)"/>
</svg>
```

`stroke-dashoffset` animates 1 → 0 on the JS clock; `pathLength="1"` removes length
measuring; the wide mask stroke covers antialiasing. Travelling pulses read positions via
`getPointAtLength` on the same path.

## A4. Background (sacred)

A photo or texture behind the UI is part of the design, not decoration — often the whole
canvas outside the app frame.

- **Never changes:** not in intro, loop, dissolve or zoom; never moves, blurs, scales,
  fades or recolours.
- **Every variant keeps it** — "loading only" and "no zoom" versions are the same design
  on the same background; the photo is never dropped for simplicity.
- **Original image exported, not a render:** `GET /v1/files/:key/images` returns raw image
  fills; the fill's scale mode and `imageTransform` become CSS — stretch fill with a
  transform means `background-size` = frame size ÷ transform scale, `background-position`
  = negative offset.
- **Verified:** background region of the still against the reference, aiming above 45 dB
  PSNR; crop/offset errors show instantly.
- **Frosted panels see the photo:** a `backdrop-filter: blur()` surface is its own element,
  a sibling above the background, never inside an ancestor with `filter` or `opacity`
  below 1; headless Chrome renders it only with `transform: translateZ(0)` and a `z-index`.
- **Can't reproduce it → say so before building** (no image access, generated texture,
  missing fill): tell the user, ask, never silently swap in flat colour.
- Photos stored as high-quality JPEG or WebP, not PNG.

## A5. Layout: app frame or separate cards

The decision changes the empty state and what moves.

**App frame (joined surfaces)** — dashboard/app screen from two or more joined surfaces
(sidebar + body, often overlapping a few pixels). Only this layout gets static surfaces.

- **Surfaces exist in the empty state:** in place, fully opaque, still from frame one;
  never fading, sliding, scaling or blurring in. Only their contents load.
- **Figma stacking kept where they meet:** body above the sidebar's content clip, so
  sidebar content never draws over the body and the body never slides over the sidebar.
- Cards inside the body are content and load like any element.

**Separate cards (bento, card sets, widgets)** — apart, with gaps; **not** joined surfaces.

- **Cards themselves load in:** rising with blur (B2 `card` kind), reading-order stagger,
  contents following inside.
- Empty state is the background alone.

**Both:** each container clips its contents to its exact shape, per-corner radii included
— nothing overflows onto neighbours or background. Image-shaped surfaces (cover header,
full-bleed card image) get a placeholder in the image's average colour, the photo loading
into it. Nested content (trays, toolbars, inner panels) loads like any element.

Clip pattern keeping stage coordinates valid inside the clip; for separate cards the
card's unit wraps its clip so card and contents move together:

```html
<div class="clip" style="left:113px;top:138px;width:305px;height:907px;border-radius:16px 0 0 16px">
  <div class="cin" style="left:-113px;top:-138px"><!-- units in stage coordinates --></div>
</div>
```

```css
.clip { position: absolute; overflow: hidden; isolation: isolate; }
.cin  { position: absolute; width: var(--stage-w); height: var(--stage-h); }
```

## A6. Page architecture (showcase)

Websites build inside site code per the website rules; clock, units and modes still apply
per section.

- One self-contained HTML file: fixed-size stage at the frame's exact size, scaled to the
  viewport; images inline base64, deduplicated on repeats; decode awaited on `<img>` only
  (CSS gradients aren't images).
- **Modes:** `?still` exact frame, no motion (also reduced motion); `?loop` repeats the
  cycle like exports; `?capture` disables `requestAnimationFrame`, exposing
  `window.__start()`, `window.__tick(dt)` and loop time `window.__lt` for the recorder (C1).
- **Units:** every animated element wrapped in a full-stage layer `.u` carrying delay
  `--d`; intro via CSS transitions keyed on `.stage.in`. A unit covers the stage, so
  percentages in its `clip-path`/`transform-origin` refer to the stage, not the element —
  pixel values computed from the element's rectangle instead.
- **Static layers stay composited:** clips and stroke overlays get
  `transform: translateZ(0)` so antialiasing doesn't shift when nearby transitions start;
  otherwise 1px edges flicker each cycle.
- **One JS clock** (`requestAnimationFrame`) drives everything time-based — masks, sweeps,
  stories, accents — from loop time, never wall clock, keeping capture deterministic; in
  `?capture` it advances only via `__tick`.
- Default behaviour: wait for image decode, intro once (on scroll into view if lower on a
  longer page), stories keep running.

## A7. Verify the still

`?still` rendered at 2x against the reference, before any motion work.

- PSNR whole-frame and per container, after light blur (`gblur sigma≈1.2`) so sub-pixel
  antialiasing doesn't dominate: above 35 dB overall, above 30 dB per container.
  Text-heavy containers sit near 30 dB (3x layers resampled to 2x); a lower one retests at
  `sigma≈2.5`, where text edges stop counting and structure remains.
- A blurred, amplified difference image inspected for structural errors: glow too high,
  wrong stacking, missing stroke, shifted shadow.
- **Screenshot sources also score surfaces alone:** lifted layers carry surface colour in
  their boxes, hiding rebuilt-surface errors and inflating scores. Lifted/cropped regions
  masked out, the rest scored to the same thresholds.
- **Sub-pixel offsets not chased:** 2x measuring can't resolve under half a pixel and
  "corrections" overshoot. Structure fixed, not antialiasing.

---

# PART B — Motion system

Every timing, distance and curve comes from **Make it yours**; ad hoc values are never invented.

## B1. Start empty

Every page load and export opens on the **empty state**. Empty becomes loaded; the finished
frame never opens the show.

- **App frame:** background plus static joined surfaces, nothing else.
- **Separate cards:** background alone.

## B2. Loading choreography

Appearances are smooth, slow, soft: elements **rise from below, resolving blur to sharp**,
staggered.

| Kind | For | From |
|---|---|---|
| `card` | Separate cards whole, shadow included | `translateY(24px)`, `scale(0.985)`, `blur(6px)`, opacity 0 |
| `up` | Text, headers, values, rows | `translateY(10px)`, `blur(4px)`, opacity 0 |
| `down` | Top toolbars, top bars | `translateY(-8px)`, `blur(4px)` |
| `left` | Sidebar items, list rows, labels | `translateX(-10px)`, `blur(4px)` |
| `pop` | Icons, badges, avatars, buttons, dots | `scale(0.82–0.88)` from own centre, `blur(4px)` |
| `photo` | Images | Skeleton shimmer first, then `blur(14px) saturate(0.6)` to sharp (baked-in photos: A3) |
| `wipe` | Bars, fills, highlights | Left-to-right `clip-path` reveal in pixels on the full-stage unit (A6): right inset from `stageW − x` (zero width, no sliver) to `stageW − (x + w)` (fully shown); top/bottom insets fixed at `y` and `stageH − (y + h)` |
| `line` / `grow` | Rules, ticks, timelines | `scaleX(0)` / `scaleY(0)` from the start edge |
| `donut` | Rings, gauges | Conic mask sweeping clockwise from 12 o'clock |
| `tray` / `rise` | Sheets, trays, folders | Slide up 40px from inside the container's bottom edge, clipped by it |
| `fade` | Layers under another layer | Opacity only |

- **Order:** containers in reading order, 80–90ms apart — app frame: regions inside static
  surfaces; separate cards: the cards, each ~0.15s before its contents. Inside a
  container: header, labels, values, visuals. Group items stagger 30–80ms.
- **Objects never `scale(0)`** — only lines and bars grow from zero, because they draw.
- **Covered layers arrive last, leave first:** anything hidden under another layer at rest
  (calendar weeks under a meeting tray) appears after its cover lands and exits faster in
  the dissolve, never ghosting through.
- **Skeletons match the real shape**, sitting 1px inside it — no halo around the loaded image.
- Full-frame intro totals ~2–2.5s.

## B3. Bars fill like progress

- Data bars, meters and highlights fill left to right: `clip-path` wipe, in-out curve,
  0.7–1.1s.
- **No loading lines added:** no progress line on a card/surface top edge, no bar or rule
  absent from the design. Only shapes in the design animate.

## B4. Story loops (the main act)

The intro is the opening; the main act is every visual **acting out what it does**, looping:
a lead list receiving leads, a chart being read, a calendar finding an open slot, a prompt
being typed. "Animate the visuals" means this. A frame that loads in and sits with a few
pulses isn't finished.

**Story written first:** one sentence per visual before building ("a new lead lands on top
and the older ones settle back"), from this table or invented in the same spirit.

| Visual | Story |
|---|---|
| Stack of items (leads, notifications, files) | New item lands on top with blur, others step back a slot, last one leaves |
| Line/area chart | Scrubber glides across, dots ride curves, tooltip value counts; or line redraws, marker pops, numbers count up with it |
| Bar chart, equalizer, cell grid | Bars breathe like a live feed, settle back to design heights; dot and tooltip ride the active bar |
| Donut, gauge | Segments ease outward one at a time and back; or ring sweeps clockwise again |
| Table, list | Cursor inspects rows one by one, row highlights, preview loads; or soft highlight steps down rows |
| Calendar, scheduler | Highlight searches for an open slot, event glides in, then back |
| Flow, connectors, pipeline | Pulses travel connectors in flow direction, nodes/avatars lighting as pulses pass; dashed lines march |
| AI, prompt, form | Prompt deletes and retypes, chips evaluate one by one, result appears with blur |
| Counters, KPIs | Numbers count up with the chart driving them |
| Profile, long content | Content scrolls slowly inside its clip, then returns |
| Logo row | Continuous marquee moving exactly one full set per loop — seamless |
| Media player | Playback handle and progress advance, play button pulses |

**Story rules:**

- **Exact design at both ends:** each story leaves the frame, acts, returns; at rest the
  frame equals `?still`.
- **The design's own elements** — cards, rows, bars, dots, chips, tooltips. Helpers
  (cursor, duplicate stack items, extra pulses) match the design's style and hide in `?still`.
- **Text changes only when that's the point:** counters, typing, tooltip values; all other
  text still.
  - **Typing** reveals the exported text layer glyph by glyph, never a smooth wipe. Glyph
    boundaries come from empty alpha columns in the text PNG; touching pairs (`tt`, `/w`,
    `fi`) leave none, so step count is compared with character count and wide runs split
    at their faintest column until they match. Reveal steps one glyph every 45–70ms; a
    caret at the edge blinks once a second while idle. Deleting runs the steps backwards,
    slightly faster.
  - **Counters** need live text in the design's font at exact size and weight, landing on
    the design's exact text at rest.
- **Obvious, not busy:** every story card shows clear action every 1–2 seconds; beats (a
  pulse leaves, a node lights, an arrow fires) supply the rhythm. Animation not obvious
  within two seconds means stories are too timid ("make more movement"). Calm screens
  (document dashboards) may rest after load if the user prefers — ask once.
- **Text-only cards get no story** in a showcase: rise with the card, then rest. Not every
  card moves; every visual does.
- **Readable at the smallest export:** stories visible in the 800×500 GIF; elements under
  ~4px there (pulse dot, thin line) get enlarged within the design's style, a halo, or a
  bigger story.
- **Cards offset:** never in unison; story shifts make attention travel in reading order.
- **One story per card, 3–8 seconds; short stories may repeat** within a cycle (twice in
  the 8.6s story phase is common), a second run varying a beat. Every run ends at rest
  before the dissolve.
- Stories are eased keyframe tracks on the JS clock (A6), keeping capture deterministic:

```js
// [[time, value], ...] eased per segment; values numbers or arrays
function track(keys, t, ease = easeInOut) {
  if (t <= keys[0][0]) return keys[0][1];
  for (let i = 1; i < keys.length; i++) {
    const [t1, v1] = keys[i], [t0, v0] = keys[i - 1];
    if (t <= t1) {
      const k = ease(Math.min(1, (t - t0) / (t1 - t0 || 1)));
      return Array.isArray(v0) ? v0.map((v, j) => v + (v1[j] - v) * k) : v0 + (v1 - v0) * k;
    }
  }
  return keys[keys.length - 1][1];
}
// a slot scrubbing along a curve, returning to its design position
slot.style.transform = `translate(${track([[0, [0, 0]], [1.2, [46, -18]], [2.6, [46, -18]], [3.8, [0, 0]]], t).join('px,')}px)`;
```

**Accents** layer over stories, never replace them:

| Accent | For | Values |
|---|---|---|
| Pulse ring | Status dots, live indicators, play buttons | 1.8–2.2s period, ring scale 1 → 2.6, opacity 0.55 → 0 |
| Heartbeat | Hearts, likes, sparkles | +20% over 0.35s, every 3s |
| Gentle bob | Floating objects (folders, devices, cards in cards) | ±2.6px, 2.8s sine |
| Sheen sweep | Photos, bars, buttons | Band 38% of element width, peaking 34% white, 1.5s pass every 3.4s; invisible on light grey — refill story instead |
| Skeleton glimmer | Placeholder lines in the design | 2.4s shimmer |

Stories and accents start once the intro lands (~2.4s). Stories begin from the exact
design, needing no fade; accents and added helpers fade in over 0.6s.

## B5. The loop cycle (showcase)

Websites have no cycle: intro once on scroll, stories until the section leaves the viewport.

| Phase | Default timing |
|---|---|
| Build in | 0 → 2.4s |
| Stories | 2.4 → 11.0s |
| Dissolve | 11.0 → 11.6s (opacity 0.5s) |
| Empty beat | 11.6 → 12.0s |

- **Story phase holds at least one full story per card** — cycle lengthened rather than a
  story cut; every card back at rest when the dissolve starts.
- **Live page tells stories forever** after its intro; only `?loop` and exports dissolve
  and restart.
- **Dissolve returns to the empty state (B1):** app frame contents only, joined surfaces
  staying; separate cards dissolve too; background never dissolves.
- **Everything resets:** a transition-disabling class resets CSS for one frame, but every
  JS-driven value (masks, tracks, helpers, typed text, pulses) also returns to empty, or
  it ghosts through the empty beat. Cycle end frame equals cycle start frame.

## B6. Easing and duration

Default `ease` and `linear` never appear on entrances.

| Token | Curve | Use |
|---|---|---|
| `--e` | `cubic-bezier(0.16, 1, 0.3, 1)` | Entrance transforms (1.05s) |
| `--e2` | `cubic-bezier(0.33, 1, 0.68, 1)` | Opacity and blur (0.7–0.8s) |
| `--io` | `cubic-bezier(0.65, 0, 0.35, 1)` | Wipes, fills, sweeps, camera moves |
| linear | `linear` | Constant motion only (shimmer, playback) |

Showcase timing is deliberately slower than product UI; "under 300ms" rules don't apply —
slow and smooth is the brief.

## B7. Camera

- **No zoom, no pan** by default; the user asks for it.
- When asked: only the app frame scales toward the items, background never moves (A4),
  moves use `--io`, frame back at rest before the dissolve.

## B8. Performance and accessibility

- Only `transform`, `opacity`, `filter`, `clip-path` animate — never `top`, `left`,
  `width`, `height`.
- Animated blur ≤ 14px; static `backdrop-filter` fine.
- `prefers-reduced-motion: reduce` renders the still frame.
- CSS transitions for the intro; JS clock only for time-based effects.

## B9. Motion checks

Run on recorded frames (C1) before encoding.

- **Overflow check** against containers' real shapes, rounded corners included: a mask
  rendered from the page itself (containers as solid white shapes with exact radii on
  black, shadow areas included), grown 2px to skip antialiasing, only black pixels
  compared. Comparison `?still` renders at capture device scale factor, not A7's 2x.
  - **App frame:** pixels outside the joined surfaces identical to the empty first frame
    in every cycle frame (PSNR `inf`).
  - **Separate cards:** during stories, pixels outside cards (and shadows) identical to
    `?still` — no story, helper or content escapes its card. Intro frames excluded (card
    rise moves pixels there); the contact sheet must show contents moving with their card,
    never ahead of or outside it.
- **Seam check:** export window's first frame equals the frame one cycle later.
- **Empty beat check:** every empty-beat frame equals the pre-`__start` frame — catching
  unreset JS state the seam check can't (both its frames sit at loop time 0).
- **Rest check:** last pre-dissolve frame equals the landed frame (intro end, before the
  first story) at PSNR `inf`, proving every story returned to the design; against `?still`
  at capture scale it should be very close (above ~38 dB) but may differ slightly (Chrome
  rasterises transitioned elements a touch differently). Structural difference = bug.
- **Contact sheet:** frames tiled at key moments (empty, mid-intro, landed, story points,
  mid-dissolve, end), inspected for overflow, ghosting, pops, timid stories.

---

# PART C — Recording and export

## C1. Deterministic capture

Never real-time screen recording: a fake clock stepped, every frame screenshotted. Loop
smoothness and a clean seam hinge on three details, all in the snippet.

```js
await page.clock.install({ time: 0 });
await page.goto(url + '?capture', { waitUntil: 'load' });
await page.evaluate(() => document.fonts.ready);
await page.clock.pauseAt(10000);
const loopTime = [];
for (let i = 0; i < frames; i++) {
  // 1. whole milliseconds averaging exactly 1000/60 (17, 17, 16, ...); runFor(1000 / 60) drifts
  const dt = Math.round((i + 1) * 1000 / 60) - Math.round(i * 1000 / 60);
  await page.clock.runFor(dt);
  loopTime.push(await page.evaluate(([i, PRE, dt]) => {
    if (i === PRE) window.__start();          // 2. start inside the same evaluate as the seek
    if (i >= PRE) window.__tick(dt / 1000);   // 3. page clock advances here, never via rAF
    const now = performance.now();
    for (const a of document.getAnimations()) {  // CSS transitions follow the fake clock
      a.__m ??= window.__mark;                    // each keeps its creation mark
      a.pause(); a.currentTime = Math.max(0, now - a.__m);
    }
    return i >= PRE ? window.__lt : 0;
  }, [i, PRE, dt]));
  await page.screenshot({ path: `${out}/${String(i).padStart(5, '0')}.png` });
}
```

Page side, in `?capture`:

- `__start()` adds the `in` class; every stage state-class change (`in`, `out`, reset)
  sets `window.__mark = performance.now()`, so transitions seek from their creation moment;
  delays (`--d`) count inside `currentTime`.
- `__tick(dt)` advances loop time, runs cycle phases (B5), draws stories and accents, sets
  `window.__lt`.
- Endless loops (shimmer, marquee) run on the JS clock, not infinite CSS keyframes the
  seek would restart.

`PRE` is a few settling frames (~15) recorded before the start; `loopTime` saved beside
the frames.

- Viewport = frame size; `deviceScaleFactor = min(1920 / W, 1200 / H)` puts the long side
  at the X limit. Screenshots round to whole pixels, possibly one pixel odd (1745×1200 for
  a 1440×990 frame); the MP4 even-dimension crop handles it (expect 1744×1200).
- **Export window** starts at frame `PRE − 1` (loop time 0, empty state), spanning exactly
  `cycle × 60` frames; at least 10 frames recorded past it for the seam check.

## C2. Formats

| File | Spec |
|---|---|
| `<name>-x.mp4` | H.264, `yuv420p`, 60fps, CRF 14–15, preset slow, `+faststart`, max 1920×1200, even dimensions |
| `<name>-loop.gif` | 960px wide, 15–20fps, ~2–3MB, for the website |
| `<name>-800x500.gif` | Always delivered. Wide empty borders (most card/bento frames): crop to content at exactly 1.6:1, ~40 CSS px margin on the tighter axis, other axis growing to the ratio. Content filling the frame: fit and pad with page background colour. Photo background: always crop, no flat band beside the photo. 20fps, 12fps if heavy |

```bash
ffmpeg -start_number $A -framerate 60 -i frames/%05d.png -frames:v $N \
  -vf "crop=trunc(iw/2)*2:trunc(ih/2)*2" -c:v libx264 -preset slow -crf 15 \
  -pix_fmt yuv420p -movflags +faststart name-x.mp4

ffmpeg -start_number $A -framerate 60 -i frames/%05d.png -filter_complex \
  "trim=end_frame=$N,fps=20,scale=960:-2:flags=lanczos,split[a][b];\
   [a]palettegen=max_colors=192:stats_mode=diff[p];\
   [b][p]paletteuse=dither=bayer:bayer_scale=4:diff_mode=rectangle" -loop 0 name-loop.gif
```

800×500 GIF: `scale=800:500:force_original_aspect_ratio=decrease,pad=800:500:(ow-iw)/2:(oh-ih)/2:color=<page bg>`
added before `split`.

- Bayer dithering kept whenever a photo is in frame; without it, photos band.
- Heavy GIFs lose frame rate or colours before size.

---

# Output format

Before building, stated in a few lines:

1. **Context** — showcase, or website with each section's treatment (intro + stories,
   intro only, nothing)
2. **Layout** — app frame (which joined surfaces stay static) or separate cards (which
   rise in), plus clip shapes
3. **Background** — kept exactly, or what can't be reproduced
4. **Choreography** — load order, kind per element group
5. **Stories** — one sentence per visual, plus accents
6. **Cycle** — total length and phases

After building, reported:

- Still-frame fidelity (overall and worst-surface PSNR)
- Overflow and seam check results
- The three files: size, dimensions, frame rate, duration
- Anything not reproduced exactly, named plainly

---

# Make it yours

Every motion and export value lives here; editing this section retunes the whole skill.

| Value | Default |
|---|---|
| Rise distance | 10px (`up`), 8px (`down`), 10px (`left`) |
| Entrance blur | 4px, photos 14px |
| Pop start scale | 0.82–0.88 |
| Transform duration | 1.05s with `--e` |
| Opacity/blur duration | 0.7–0.8s with `--e2` |
| Wipe duration | 0.7s, slow bars 1.1s, with `--io` |
| Card rise | 24px, `scale(0.985)`, `blur(6px)`, 0.9s transform `--e`, 0.6s opacity |
| Hero appear (website) | 6px rise, 2px blur, 0.8s transform `--e`, 0.6s opacity, 50–70ms stagger, done ~1.2s |
| Container stagger | 80–90ms |
| Tray/folder rise | 40px |
| Typing | One glyph every 45–70ms, caret blink 1s |
| Item stagger | 30–80ms |
| Story start | 2.4s |
| Story length | 3–8s per card, offset between cards |
| Cycle | 12s (dissolve 11.0s, reset 11.6s), longer if a story needs it |
| MP4 | 60fps, CRF 15, max 1920×1200 |
| Website GIF | 960px wide, 20fps |
| Small GIF | 800×500, 20fps |

---

# Quick checklist

**Fidelity**
- [ ] Reference frame rendered from the source
- [ ] Every moving element its own exported layer, text included
- [ ] Screenshot source: pixel ratio found; elements rebuilt, lifted or cropped (A2);
  hidden areas never invented silently; list shown before animating
- [ ] Figma z order kept, strokes above children, group shadow on the union
- [ ] Background the original image, positioned by its transform, PSNR-verified
- [ ] Every variant keeps the background; frosted panels blur the photo behind them
- [ ] Still frame matches the reference, no structural differences

**Context and layout**
- [ ] Context decided: showcase, or website with sections mapped (text-only untouched)
- [ ] Website hero: opens plain, small hero appear once on load
- [ ] Website mockups: stories after the loading intro only with permission
- [ ] Layout identified: app frame joined surfaces, or separate cards
- [ ] App frame: surfaces present, opaque, still in the empty state, Figma stacking kept
- [ ] Separate cards: cards rise themselves, empty state background alone
- [ ] Each container clips contents with exact radii
- [ ] Overflow check passes for the layout type

**Motion**
- [ ] Exports and page load start empty
- [ ] Rise + blur-to-sharp intro, reading-order stagger
- [ ] Bars fill like progress; no added loading lines or non-design shapes
- [ ] Every visual acts out a story, exact design at both ends; text-only cards rest
- [ ] Stories visible in the 800×500 GIF
- [ ] Stories obvious, offset between cards; only counters/typing change text
- [ ] Covered layers arrive last, leave first
- [ ] No zoom/pan unless asked; background never moves
- [ ] Dissolve back to empty, background untouched
- [ ] Seam, empty-beat and rest checks pass

**Export**
- [ ] Deterministic capture: whole-millisecond steps averaging 1000/60, start and tick
  inside the seek, no real-time recording
- [ ] `<name>-x.mp4`, `<name>-loop.gif`, `<name>-800x500.gif` delivered
- [ ] Token never printed or committed
