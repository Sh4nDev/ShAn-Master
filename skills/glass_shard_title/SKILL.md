---
name: glass-shard-title
description: HyperFrames title block where fogged glass fragments assemble into the headline, then sweep past camera. 1920×1080, 12.16s, 19 tunable variables.
---

# Glass Shard Title

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this block does

The headline never simply fades in. Instead, irregular glass pieces — cut with a Voronoi pattern — travel in from deep in the scene while turning, settle edge-to-edge so their combined silhouette spells the text, hold, and finally rush outward beyond the camera. Each fragment is produced by clipping a slightly jittered blob shape against its own Voronoi cell (Sutherland–Hodgman clipping), which guarantees the assembled pieces fully cover the letterforms with no holes. Fog is evaluated per fragment on both the glass and matcap surfaces, and movement along the z-axis runs on its own timing rather than being locked to the easing curve, so the depth travel stays visible. Set the tile count to 1 when you want one unbroken pane instead of shards.

- Composition id: `glass-shard-title`
- Canvas: 1920×1080, 30 fps
- Length: 12.16 seconds

## What ships with it

- `glass-shard-title.html` (16 KB) — the composition itself
- `assets/glass-main.js` (549 KB) — bundled runtime code
- `assets/ferndale_studio_01_1k.hdr` (1.6 MB) — HDR environment for reflections
- Geist in Regular, SemiBold and Bold (`assets/fonts/Geist-*.ttf`, 65 KB each) plus `Geist-OFL.txt` (4 KB)
- `assets/fonts/cormorant-garamond.woff2` (37 KB) plus `CormorantGaramond-OFL.txt` (4 KB)
- `assets/Three-LICENSE.txt` (1 KB)
- `assets/matcap-1.png` — pulled from the CDN during install rather than shipped

## Installing and mounting

Wherever the commands below say `npx hyperframes`, expand that to `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs"` run from the project folder, with `<SKILLS>` replaced by the absolute path of the installed HyperFrames skills. If that launcher is not present, stop and ask for the skill instead of improvising.

Fetch the block:

```sh
npx hyperframes add glass-shard-title
```

Files land in `compositions/glass-shard-title/` by default. Mount it from the host `index.html`:

```html
<div
  data-composition-id="glass-shard-title"
  data-composition-src="compositions/glass-shard-title/glass-shard-title.html"
  data-start="0"
  data-duration="12.16"
  data-track-index="1"
  data-width="1920"
  data-height="1080"
></div>
```

To render with different values, point the renderer at the composition file itself and pass variables as JSON:

```sh
npx hyperframes render 'compositions/glass-shard-title/glass-shard-title.html' --variables '{"headline":"Designed in glass","tileCount":8}'
```

## Variables

Values are declared on the composition root in `data-composition-variables` — a single-quoted attribute holding plain JSON — and read back at runtime through `window.__hyperframes.getVariables()`.

| id | type | default | meaning / allowed range |
| --- | --- | --- | --- |
| `headline` | string | `"Designed in glass"` | The text, at most 40 characters |
| `tileCount` | number | `8` | How many shards, 1–400 in steps of 1 |
| `roundness` | number | `0.4` | Corner rounding, 0–1 step 0.01 |
| `bevel` | number | `0.35` | Edge bevel amount, 0–1 step 0.01 |
| `meshSmooth` | number | `0.6` | Surface smoothness, 0–1 step 0.01 |
| `flyInTime` | number | `2.3` | Seconds for pieces to arrive, 0.2–6 step 0.05 |
| `flyOutTime` | number | `2.4` | Seconds for pieces to leave, 0.2–6 step 0.05 |
| `stagger` | number | `0.27` | Spread of start times, 0–1 step 0.01 |
| `flyInRotation` | number | `5` | Spin while arriving, 0–60 step 0.1 |
| `flyOutRotation` | number | `6` | Spin while leaving, 0–6 step 0.1 |
| `chaos` | number | `0.25` | Irregularity of shard outlines, 0–1 step 0.01 |
| `padding` | number | `1` | Space kept at the edges, 0–1 step 0.01 |
| `sizeVariance` | number | `0.35` | How much shard sizes differ, 0–1 step 0.01 |
| `gap` | number | `0.03` | Separation between tiles, 0–0.3 step 0.002 |
| `easePow` | number | `10` | Strength of the fly-in position ease, 1–10 step 0.1 |
| `sideDist` | number | `3` | Sideways travel distance, 0–60 step 0.5 |
| `zDist` | number | `-42` | Depth pieces start from (negative = far), -400–0 step 2 |
| `zOut` | number | `14` | Depth pieces exit to (positive = past camera), -400–60 step 2 |
| `fog` | number | `36` | Fog distance; 0 turns fog off, 0–400 step 2 |

## How it behaves at runtime

- A single paused GSAP timeline is exposed as `window.__timelines["glass-shard-title"]`.
- The block listens for the `hf-seek` CustomEvent and re-syncs; what you see at any moment is a closed-form function of time `t`. Randomness comes only from a seeded PRNG — no `requestAnimationFrame` loops, no `Date.now`.
- Rendering stack: bundled three.js 0.181.2, GSAP 3.14.2, Canvas 2D, GLSL shaders, HDR environment, matcap shading, seeded PRNG, d3-delaunay, shadow maps. Expect roughly 350 MB of memory per live instance, so run only one at a time.
- Loaded from CDN at runtime: `https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js` and `https://cdn.jsdelivr.net/npm/d3-delaunay@6.0.4/dist/d3-delaunay.min.js`.
- Local fonts used: `assets/fonts/Geist-Regular.ttf`, `assets/fonts/Geist-SemiBold.ttf`, `assets/fonts/Geist-Bold.ttf`.
- The bundled code (`assets/glass-main.js`) is inlined into the composition; after changing the `.mjs` source, rebuild with esbuild and inline it again.

## Rules when editing

1. `data-composition-variables` must stay single-quoted with plain `"` JSON inside. Never let Studio's Design panel save that attribute.
2. No `<canvas>` in the static markup — create it in code at runtime.
3. Every visual state must remain a pure function of `t`; seek-safety is what makes the block renderable at all.
