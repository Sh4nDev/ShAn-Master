---
name: remotion-to-hyperframes
description: Bring existing video code or footage into HyperFrames and check it frame by frame against the original — Remotion first, but also Motion Canvas, Lottie, Three.js, p5.js, canvas or plain HTML/CSS animation, and renders from Manim, After Effects or Blender. Use when porting, converting, migrating or reusing work made in another tool.
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Plugin installs:** if this skill sits inside a HyperFrames plugin, read [plugin execution rules](../hyperframes/references/plugin-installation.md) before setup or freshness commands.

# Importing into HyperFrames

Think of HyperFrames as the container: its tracks, sub-compositions and variables stay editable in Studio no matter what runs inside a clip. Bring each part in at the highest level it can support, and write down which level you used.

| Level | Fits | How it comes in | Still editable in Studio |
| --- | --- | --- | --- |
| Native | Code that can become HTML + GSAP: most Remotion, HTML/CSS/GSAP animation, simple Motion Canvas | Translate it, then verify frame by frame | Every element; variables, catalog and presets all apply |
| Hosted | Code that can draw any requested frame in a browser: canvas, p5.js, Three.js, Lottie, WebGL, other JS animation | Keep the code, drive it from HyperFrames time | Timing, position, exposed parameters |
| Media | Anything that outputs video or frames: Manim, After Effects, Blender, PIL, moviepy | Render to a file and use it as a clip | Cutting, placement, layering — not the pixels inside |

Code that depends on wall-clock time, live physics or the network has only one way in: as media.

## Native: translate, then verify

1. **Lint the source first.** For Remotion, run `python3 <SKILL_DIR>/scripts/lint_source.py <source dir>`. Blockers — `useState`, `useReducer`, `useEffect` with dependencies, async `calculateMetadata`, React UI kits such as MUI, Chakra, Mantine, antd, shadcn, Radix, NextUI — do not translate: host them or refactor them out, never approximate (`references/escape-hatch.md`). Warnings (`@remotion/lambda` config, `delayRender`, `useMemo`, custom hooks) are dropped and noted.
2. **Translate to the `/hyperframes` contract:** one sub-composition per scene, times in seconds (`frame / fps`), asset paths root-relative. The equivalent of each Remotion API is in `references/api-map.md`.
3. **Keep it editable:** the source's props become `data-composition-variables` bound with `data-var-text`, `data-var-src` or `var(--id)`; each `Sequence` becomes a timed clip or a sub-composition; a reused component becomes one sub-composition mounted several times with different `data-variable-values`.
4. **Compare frame by frame:** `npx hyperframes snapshot --at <t,…> --against <original.mp4>` saves the original's frame at each time next to yours. Sample every scene and both sides of every cut, hunting for the single late or recoloured element rather than just the overall picture. For a scored check, `scripts/render_diff.sh <original.mp4> <hf.mp4> <out>` reports SSIM per frame and `scripts/frame_strip.sh` shows which frames diverged (thresholds per complexity tier in `references/eval.md`). Render the Remotion side with `Config.setVideoImageFormat("png")` and `Config.setColorSpace("bt709")`, or the diff ends up measuring the encoders (about 0.05 SSIM).
5. **Record the losses:** anything that did not translate cleanly — dropped volume ramps, approximated presentations, substituted fonts — goes into `TRANSLATION_NOTES.md`.

| Remotion topic | Read |
| --- | --- |
| `Composition`, `defaultProps`, `schema`, `calculateMetadata` | `references/parameters.md` |
| `Sequence`, `Series`, `Loop`, `AbsoluteFill`, `Freeze` | `references/sequencing.md` |
| `useCurrentFrame`, `interpolate`, `spring`, `Easing`, `interpolateColors` | `references/timing.md` |
| `Audio`, `Video`, `Img`, `IFrame`, `staticFile`, `delayRender` | `references/media.md` |
| `TransitionSeries`, `@remotion/transitions` | `references/transitions.md` |
| `@remotion/lottie` | `references/lottie.md` |
| `@remotion/google-fonts`, `Font.loadFont`, `@font-face` | `references/fonts.md` |
| What cannot be ported | `references/limitations.md` |

Before hand-building a named visual the source used, search `npx hyperframes catalog --query "<the visual, in English>" --json` — it ranks the whole registry with nothing installed.

## Hosted

Keep the code and let HyperFrames own the clock: the hosted code draws whatever frame the time it is given demands. The seek protocol and the built-in adapters for Lottie, Three.js, anime.js, WAAPI and CSS animations live in `../hyperframes/references/runtimes.md`. No `requestAnimationFrame` loop or timer as the time source, seeded randomness only, and put `data-duration` on the root when nothing else defines the length.

## Media

A plain clip is all it takes: `<video class="clip" data-has-audio="true" src="assets/x.mp4" ...>`, or `muted` when the file is silent.

## Reporting back

In the final message, list each imported part with its level, what a person can still change in Studio, and how the frame-by-frame comparison came out.
