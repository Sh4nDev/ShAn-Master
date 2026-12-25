---
name: orbit-card
description: HyperFrames block — one feature card circling a dot sphere on camera motion exported from an approved Blender rig. 1920×1080, 10s, 4 variables.
---

# Orbit Card

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A single feature card sits centred in frame, with a circular cut-out that frames a sphere made of dots. The choreography runs in four beats: the card slides in from the right (0.25–1.80 s), holds with a gentle bob and a slow drift in depth, swings through one full orbit around the sphere's centre (smoothstep easing between 4.97 and 5.97 s), then leaves to the left (7.35–8.55 s). Both the camera path and the card's F-curves come from the approved Blender rig, exported at 30 fps and interpolated at playback; the sphere keeps its own translation and spins at a constant rate. Title, description, accent colour and orbit angle are all variables — 180° or 720° orbits work without touching any keys.

- Composition id: `orbit-card`
- Canvas: 1920×1080, 30 fps
- Length: 10 seconds

## What ships with it

- `orbit-card.html` (3 KB)
- `assets/orbit-motion.js` (59 KB) and `assets/orbit-scene.js` (8 KB)
- `assets/three.core.min.js` (554 KB), `assets/three.module.min.js` (468 KB), `assets/Three-LICENSE.txt` (1 KB)
- `assets/gsap-3.14.2.min.js` (128 KB), `assets/GSAP-NOTICE.txt` (1 KB)
- `assets/archivo-regular.ttf` (108 KB), `assets/archivo-semibold.ttf` (109 KB), `assets/Archivo-LICENSE.txt` (4 KB)

## Installing and mounting

Wherever the commands below say `npx hyperframes`, expand that to `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs"` run from the project folder, with `<SKILLS>` replaced by the absolute path of the installed HyperFrames skills. If that launcher is missing, stop and ask for the skill instead of improvising.

```sh
npx hyperframes add orbit-card
```

Files land in `compositions/orbit-card/` by default. Mount the block from the host `index.html`:

```html
<div
  data-composition-id="orbit-card"
  data-composition-src="compositions/orbit-card/orbit-card.html"
  data-start="0"
  data-duration="10"
  data-track-index="1"
  data-width="1920"
  data-height="1080"
></div>
```

Render with different values by targeting the composition file directly:

```sh
npx hyperframes render 'compositions/orbit-card/orbit-card.html' --variables '{"feature1Title":"Always in sync","feature1Desc":"Changes reach every screen the moment they happen."}'
```

## Variables

Declared on the composition root as `data-composition-variables` (single-quoted attribute, plain JSON) and read at runtime through `window.__hyperframes.getVariables()`.

| id | type | default | meaning / range |
| --- | --- | --- | --- |
| `feature1Title` | string | `"Always in sync"` | Card title, at most 28 characters |
| `feature1Desc` | string | `"Changes reach every screen the moment they happen."` | Card description, at most 110 characters |
| `feature1Accent` | color | `"#4cc9ff"` | Accent colour for the card |
| `cardOrbitDegrees` | number | `360` | Orbit angle in degrees, -36000–36000 step 1 |

## Runtime behaviour

- One paused GSAP timeline registered as `window.__timelines["orbit-card"]`.
- Re-syncs on the `hf-seek` CustomEvent; every frame is a closed-form function of time — seeded PRNG only, no `requestAnimationFrame` loops, no `Date.now`.
- Renderer: GSAP. No external runtime dependencies; everything is served locally.
- Local fonts: `assets/archivo-regular.ttf`, `assets/archivo-semibold.ttf`.

## Rules when editing

1. Keep `data-composition-variables` single-quoted with plain `"` JSON inside; never save it through Studio's Design panel.
2. No `<canvas>` in the static markup — create it at runtime.
3. Every visual state stays a function of `t`; seek-safety is what makes the block renderable.
