---
name: canopy-part-title
description: A HyperFrames title block where leaves sweep across and part to uncover the headline. 1920×1080, 12 seconds, 11 variables.
---

# Canopy Part Title

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Textured leaves in a dense canopy rush through the frame at shallow depth of field, then split apart to expose the first headline. A second wave, lifted in depth, carries the second headline past the camera. A few leaves remain resting on the type, stirring in a light breeze. Font, weight, size, letter spacing, how many leaves sweep and stay, sweep speed and that leftover breeze are all adjustable variables.

Composition id: `canopy-part-title`. Runtime 12 s at 30 fps, frame 1920×1080.

## Files

- `canopy-part-title.html` (57 KB)
- `assets/leaf-surface-color.webp` (64 KB)
- `assets/leaf-surface-normal.webp` (136 KB)

## Installing and rendering

Wherever a command says `npx hyperframes`, expand it in the project directory to `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs"`, with `<SKILLS>` replaced by the absolute path of your installed HyperFrames skills. If that launcher is absent, ask for the skill rather than pressing on.

`npx hyperframes add canopy-part-title` installs the block; the files above land under `compositions/canopy-part-title/` by default. Mount it from the host `index.html`:

```html
<div
  data-composition-id="canopy-part-title"
  data-composition-src="compositions/canopy-part-title/canopy-part-title.html"
  data-start="0"
  data-duration="12"
  data-track-index="1"
  data-width="1920"
  data-height="1080"
></div>
```

To render with your own values, aim at the composition file itself:

```sh
npx hyperframes render 'compositions/canopy-part-title/canopy-part-title.html' --variables '{"headline1":"Understory","headline2":"Move slowly"}'
```

## Variables

Values are read at runtime through `window.__hyperframes.getVariables()` and declared on the composition root in `data-composition-variables` — a single-quoted attribute holding plain JSON.

| id               | type   | default         | label / range                            |
| ---------------- | ------ | --------------- | ---------------------------------------- |
| `headline1`      | string | `"Understory"`  | Headline 1                               |
| `headline2`      | string | `"Move slowly"` | Headline 2                               |
| `font`           | string | `"Helvetica"`   | Headline font                            |
| `fontWeight`     | number | `900`           | Font weight 100–900 step 100             |
| `fontSize`       | number | `1`             | Font size (1 = auto-fit) 0.3–2 step 0.01 |
| `letterSpacing`  | number | `0.01`          | Letter spacing (em) -0.2–1 step 0.01     |
| `background`     | color  | `"#020805"`     | Background                               |
| `leafCount`      | number | `170`           | Leaves per sweep 40–320 step 1           |
| `stayCount`      | number | `5`             | Leaves left behind 0–20 step 1           |
| `sweepSpeed`     | number | `1`             | Sweep speed 0.3–3 step 0.05              |
| `retainedBreeze` | number | `1`             | Retained leaf breeze 0–2 step 0.05       |

## Runtime contract

- A single paused GSAP timeline, registered as `window.__timelines["canopy-part-title"]`.
- The `hf-seek` CustomEvent triggers a re-sync; each frame is a closed-form function of time — seeded PRNG only, no rAF loops, no Date.now.
- Stack: three.js 0.170.0, GSAP 3.14.2, Canvas 2D, post-processing, seeded PRNG, shadow maps. Allow roughly 350 MB per live instance and run one at a time.
- External runtime dependencies: `https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js`, `https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js`, `https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/postprocessing/EffectComposer.js`, `https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/postprocessing/RenderPass.js`, `https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/postprocessing/BokehPass.js`.
- Web font from Google Fonts: Gelasio.

## Editing rules

1. `data-composition-variables` stays a single-quoted attribute with plain `"` JSON; never save it through Studio's Design panel.
2. No `<canvas>` in static markup — create it at runtime.
3. Every visual state must remain a function of t; seek-safety is what makes the block renderable.
