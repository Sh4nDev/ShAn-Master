---
name: seam-craft
description: Render-correctness doctrine for scene-to-scene seams in HyperFrames launch videos — the prerequisites that make transitions composite correctly on the master timeline. Load when assembling the master timeline / index.html, when a white flash appears at a cut or crossfade seam (especially on dark films), when reasoning about why a transition opacity dip shows through, or when verifying how overlapping scene wrappers blend at render time. Covers the opaque stage-ground (#root background) white-flash guard and how the injector overlaps wrappers, holds final frames, ping-pongs tracks, and stamps lint-clean template code onto the master timeline. Does not contain the per-transition catalog — see the transition registry for individual entries.
metadata:
  internal: true
---

# Seam Craft — what must hold for transitions to render correctly

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This is the render-correctness doctrine underneath PLV scene-to-scene seams: the prerequisites and master-timeline mechanics that make any transition composite properly, whichever specific transition was chosen. The catalog of individual transitions (crossfade, push-slide, zoom-through, cut-the-curve, …) lives in the transition registry; this page is the layer beneath all of them.

The transitions governed here are **Tier-B-ready**: pure transform, opacity and filter applied to the two scene **clip wrappers** (`#el-<sid>`), with no injected overlay DOM and no cooperation needed from the scenes themselves. Overlay families (staggered blocks, blinds, light leak, grid dissolve, page burn) and shader transitions are deferred to later phases.

## The stage ground: guarding against the white flash

Several templates open a window where the two wrappers' summed opacity drops below 1 — the cut-the-curve mid-window cut, zoom-through's 0.15 floor, a plain crossfade's power-curve dip. During that window, whatever sits behind the wrappers shows through. If the assembled `index.html` gives `#root` no opaque background, the renderer composites the dip over its default white page, and every seam flashes white — glaring on dark films, and observed on two Spotify runs before the fix.

So the assembler must paint the stage: `#root { background: var(--canvas-deep, var(--canvas, #000)) }`. `assemble-index.mjs` emits this now; any other consumer of these templates owns the same guarantee.

## How the injector applies a transition

At a `break` boundary between scene _i_ (`from`) and scene _i+1_ (`to`), the injector does four things:

1. Extends the `#el-<from>` wrapper's `data-duration` by `duration_s`, which holds its final frame (verified in the external-slot branch at `core/src/runtime/init.ts:1393-1410`).
2. Pulls the `#el-<to>` wrapper's `data-start` earlier by `duration_s`, creating the overlap window.
3. Reassigns every clip's `data-track-index` as a 0/1 ping-pong so the two overlapping wrappers never share a track — same-track overlap is illegal (`core/src/lint/rules/composition.ts`). The higher track composites on top.
4. Stamps the `gsap_template` into `window.__timelines["main"]` at `T = overlap-start`.

A prototype render (2026-05-31) verified the mechanics: the master-timeline wrapper tween is seeked and rendered without double-seeking the sub-composition's own paused timeline (the runtime drives them independently), the extended wrapper holds scene _i_'s final frame, and the higher-track incoming wrapper composites over and blends with the outgoing one.

## Template placeholders

The injector substitutes these tokens in each `gsap_template` line:

| Token | Meaning |
| --- | --- |
| `__OLD__` | `"#el-<from>"` — outgoing clip wrapper selector (quoted) |
| `__NEW__` | `"#el-<to>"` — incoming clip wrapper selector (quoted) |
| `__T__` | Overlap-start time in seconds, on the master clock |
| `__DUR__` | `duration_s` for this boundary |
| `__DX__` | Horizontal travel for directional types: `-1920` (LEFT) / `1920` (RIGHT) |
| `__DY__` | Vertical travel: `-1080` (UP) / `1080` (DOWN) |
| `__ORIGIN_OUT__` / `__ORIGIN_IN__` | The transformOrigin pair for `squeeze` |

`filter`, `scaleX` and `transformOrigin` are lint-clean on the master timeline: `core/src/lint/rules/gsap.ts` has no per-property whitelist and scopes its checks to `data-composition-id` ranges. The x/y/scale/rotation/opacity whitelist is a scene-worker prompt rule only — it does not bind `index.html`.
