---
name: video-editing
description: Take an approved script, supplied talking-head or voiceover media, and gathered assets, and finish them into a polished vertical (9:16) short rendered with HyperFrames. The workflow order init→preview→lint→render→verify is fixed; the look is a reusable editorial house style (serif/sans mixed headlines, paper-stage and dark-grid grounds, stacked splits with seam captions, highlight-bar supers, name pills, headline cards, UI-card stacks); hooks are engineered, A-roll/B-roll forms the spine, cuts run non-metronomically down to 0.2s, split screens transition deliberately into full frame, camera moves are eased under explicit anti-jitter rules, captions are kinetic with keyword emphasis, motion graphics (number/spec/poster/callout cards) follow the theme, logos animate, SFX layer under the voice, theming comes from a style pack (styles/<style>/FRAME.md), assets arrive through a manifest, and verification (preview screenshots, ffprobe, frame spot-checks, a render gate script) is mandatory. Builds on hyperframes-helper conventions (GSAP power-eases, glow captions, lint gotchas) and adds the editorial look, camera system, style theming, SFX synthesis, and verification gate. Use when script and media exist and a finished short is needed.
metadata:
  opencode/autoinvoke: true
---

# Editing Vertical Shorts with HyperFrames

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Reach for this skill when the script is approved, the voice or talking-head media is provided, and the assets are gathered — and what is missing is a finished vertical (9:16) short. Your role is main editor, not clip-stitcher. The standard is creator-grade short-form density (the Kallaway / Varun Mayya class), where every beat earns the attention it spends. Uniform one-second cuts, default fonts, linear or jittery transforms, and a stock-template feel are not a deliverable; they are the failure mode.

The default canvas is **9:16 at 1080×1920**. Style packs also describe 16:9 and 1:1 behaviour, so the look can be retargeted, but the pacing and hook grammar here are written for vertical first.

## The workflow order is not negotiable

Hand-authoring `index.html` from nothing breaks live reload and project structure. Always, in this order:

1. **`npx hyperframes init edit`** inside the project's `edit/` folder, producing the scaffold (`index.html`, `meta.json`, `hyperframes.json`, `CLAUDE.md`, `package.json`).
2. **`cd edit`** and build the real edit inside the generated project, adding `fonts/`, `assets/sfx/`, and sub-compositions under `compositions/`.
3. **`npx hyperframes preview`** as a long-running background process. Inspect and screenshot in the browser; confirm pacing, layout, text timing, and animation smoothness before any render.
4. **`npx hyperframes lint`** (or `npm run check`). Fix every error; review the warnings.
5. **`npx hyperframes render`** for the final MP4.
6. **Verify**: `ffprobe` for 9:16 dimensions, duration, and codec; `ffmpeg` frame spot-checks against a contact sheet; and the bundled gate script described below.

API and feature reference comes from the hyperframes docs (`npx hyperframes docs`); the editing standard comes from this skill's references. If HyperFrames tooling is missing or broken, stop and say so rather than hand-authoring a generic edit.

## Requirements

- **HyperFrames**, run via `npx hyperframes` — the rendering engine this standard sits on top of, not a replacement for it.
- **Node.js**, for `npx` and the verification script.
- **ffmpeg / ffprobe** on PATH, for SFX synthesis, audio mixing, and render verification.
- A **style pack** at `styles/<style>/FRAME.md`. This skill ships `vibe-life` as a worked example and `_template` as a starting point; see `styles/README.md`.

## Inputs and project layout

Work from one project folder, roughly:

```
your-project/
├── script.md            # approved script: beats/timestamps, supers, energy cues — THE SPINE
├── voiceover/           # provided voice / talking-head media (the A-roll)
├── avatar/              # optional talking-head media
├── assets/
│   ├── manifest.json    # gathered B-roll, per-beat asset map, rights notes
│   └── ...              # the gathered media
└── edit/                # your output, created by `npx hyperframes init edit`
```

Read the script, the voice/avatar media, and the asset manifest without editing them. Choose the style pack the video will use.

## Outputs

Everything lands under `edit/`:

- The HyperFrames project: `index.html`, `compositions/`, `fonts/`, `assets/sfx/`, `assets/master_audio.*`.
- The final rendered MP4 in 9:16, verified.
- `edit-report.md`, the handoff note: per-beat decisions, assets used with manifest references, SFX/music, preview and render verification notes, and anything flagged for final review. A template is in the appendix.

## Editing grammar — the quality gates

None of the following is a suggestion.

**The house language is the editorial look** (appendix below). Frames are designed pages rather than video with text laid over it: mixed serif-italic and heavy-sans headlines, paper-stage and dark-grid grounds, the stacked split (B-roll above, talking head below) as the default A-roll/B-roll layout, highlight-bar supers with keyword colour emphasis, seam captions, name pills, headline cards, and UI-card stacks. Ten patterns, themed per style pack — build every short from them.

- **Engineered hook, first 1–3 seconds:** text supers on top, a pattern interrupt, then a move into frame, such as a split panel growing to full 9:16. A static talking head is never an opening.
- **A-roll/B-roll spine:** the talking head or voiceover carries the structure; B-roll (clips, screenshots, motion graphics) covers and punctuates it. B-roll cuts over the A-roll's audio, never into silence.
- **Cut granularity:** as fast as **0.2s** when the script's energy demands it, and **never metronomic 1s cuts**. Pacing follows the script, not a metronome.
- **Split screens:** side-by-side and stacked compositions with deliberate transitions into and out of full frame. The stacked split with a seam caption is the workhorse; full-frame B-roll cover is the exception.
- **Face-safe framing:** whenever a person sits inside a panel or crop, bias the crop with `object-position` so the face is centred in the panel's visible area with eyes in the upper third. The default `50% 50%` is almost always wrong for talking-head sources and decapitates people. Camera moves on a person-panel keep the face in frame for the whole move. An off-centre or cropped face fails the gate. Detail: editorial-look §4.
- **Eased camera motion:** zooms and left/right pushes, always eased, never linear, never jittery. The anti-jitter contract is in the camera-moves appendix.
- **Kinetic text and captions:** animated entrances, one accent keyword emphasised, caption supers timed to the voice.
- **Themed motion graphics:** number cards, spec/JSON cards, bounding-box callouts, poster splits, chart builds — designed on the style theme, not generic.
- **Logo and wordmark animation** wherever the script names a brand or product.
- **SFX:** whooshes, clicks, risers, and impacts layered on cuts and graphic hits, subtle and mixed under the voice.
- **Cohesion:** one colour theme, consistent typography, eased curves, nothing default-looking, nothing popping. All of it from the style pack's `FRAME.md`.

## Theming comes before design

Derive the visual identity from the style pack first: colours, type, motion personality, and graphic language all come from `styles/<style>/FRAME.md`, and a different style must produce a visibly different look. The style-theming appendix covers turning `FRAME.md` into a concrete `frame.md` spec — palette tokens, `@font-face` for local fonts, motion personality translated into easing and cut choices. The shipped `vibe-life` example runs a cream/ink/peach/butter palette, Space Grotesk with Instrument Serif italic and JetBrains Mono, paper-cut motion (hard cuts masked by SFX rather than crossfades), one italic-serif accent word per frame in a pill, and flat hard ink shadows. Your own style fills the same roles with its own tokens.

## HyperFrames rules that break renders when broken

1. Every timed element needs `data-start`, `data-duration`, `data-track-index`, **and** `class="clip"` — the framework controls visibility through `clip`.
2. **Never GSAP the `.clip` element itself.** The framework owns its visibility and transform; animate a child wrapper such as `.cam` or `.inner`.
3. Timelines are `gsap.timeline({ paused: true })`, registered on `window.__timelines["main"]`, with the id matching `data-composition-id`.
4. **Deterministic only:** no `Math.random()`, no `Date.now()`, no network fetches, no `repeat: -1`. Renders are frame-sampled and must reproduce exactly.
5. **9:16 means 1080×1920.** Set `#root { container-type: size; }` so `cqw`/`cqh` resolve against the frame (1cqw = 10.8px), and size type and graphics in `cqw`/`cqh`, never `vw`/`vh`.
6. **Adjacent same-track clips must not touch.** Float precision turns `3.2 + 0.35` into `3.5500000000000003`, which overlaps a clip starting at `3.55` and trips `overlapping_clips_same_track`. Leave a gap, or use durations like `0.34`.
7. **Audio:** videos are `muted` with a separate `<audio>` element. Prefer one pre-mixed master track (voice plus SFX combined via ffmpeg `adelay` and `amix`) over many `<audio>` elements, which echo and desync. The master sits on a high, dedicated `data-track-index`.
8. **Density:** `timeline_track_too_dense` is advisory for a short pilot but real at scale. Split scenes into sub-compositions (`data-composition-src="compositions/file.html"`) for production-length edits.

## Step-by-step

1. **Read the script as the spine** and build a beat map: each beat/timestamp mapped to its A-roll segment, B-roll or motion-graphic need, on-screen super, intended cut/camera/transition, and energy. The script's energy sets pacing; do not impose a uniform rhythm.
2. **Theme from the style pack.** Read `styles/<style>/FRAME.md` and produce the concrete spec: palette tokens, local `@font-face` declarations, motion personality, graphic language.
3. **Reconcile asset coverage** against the manifest: which beats gathered media covers, which are `build-in-editor` (yours to build as motion graphics), which are `alternate` swaps. Placeholder or unlicensed media never reaches a final render; flag gaps in the report.
4. **Scaffold** with `npx hyperframes init edit`, then add `fonts/` (local woff2 subsets), `assets/sfx/`, and `compositions/`.
5. **Build beat by beat** in `index.html`, with sub-compositions for length. Apply the grammar: hook, A-roll/B-roll cover, non-metronomic cuts, split screens, eased camera moves, kinetic text, themed graphics, logo animation. Animate child wrappers, never the `.clip`.
6. **Author SFX and master audio.** Synthesise rights-free SFX with ffmpeg (`anoisesrc`/`aevalsrc`/`sine`) or use cleared assets; mix voice and SFX into one master track.
7. **Preview and inspect.** Run preview in the background, open it in the browser, screenshot key beats, and confirm pacing, layout, text timing, and motion smoothness. Fix problems now, not after rendering.
8. **Lint** with `npm run check` or `npx hyperframes lint --verbose`. Fix all errors; review warnings, noting known false positives such as WCAG-contrast warnings sampled at timestamps where a high-contrast card is hidden.
9. **Render** with `npx hyperframes render`.
10. **Verify with the gate script:** `node scripts/verify-render.mjs <path-to-mp4>` asserts 9:16, expected duration, h264/yuv420p, and audio present. Follow with `ffmpeg` frame spot-checks assembled into a contact sheet, eyeballed against the preview.
11. **Write `edit-report.md`**, set the disposition (done / in_review / blocked), and attach the MP4 and contact sheet.

The gate script ships at `scripts/verify-render.mjs` beside this file:

```sh
node scripts/verify-render.mjs path/to/edit/<file>.mp4
node scripts/verify-render.mjs <file>.mp4 --duration 12 --tolerance 0.5
```

## When an asset is missing

1. Check the manifest for `alternate` or `build-in-editor` rows first. Custom motion-graphic beats are yours to build, not a blocker.
2. If the asset is genuinely missing but quick to fetch lawfully and directly, fetch it and record provenance in `edit-report.md`.
3. Otherwise, list the exact beat/timestamp, the asset needed, and the intended edit action in the report, ask the user to supply it, and keep working on beats you can finish. Never render a placeholder you cannot license.

## Verification before handoff

- **Preview screenshots** of representative frames, confirming layout, timing, and motion.
- **ffprobe:** exactly 1080×1920, expected duration within tolerance, `h264`/`yuv420p`, audio stream present — enforced by the gate script.
- **Frame spot-checks:** frames extracted across the timeline into a contact sheet, each required technique rendering on-style and matching the preview.
- **Face check:** in every screenshot and contact-sheet frame containing a person, the whole face is visible and centred in its panel, not cropped by seam, caption, edge, or camera move. Otherwise fail the gate and re-frame.
- **Rights:** no unlicensed or placeholder media in the render; anything needing a final licence check is called out in the report.
- **Design-change log:** every deviation from the style spec or editorial patterns — new layout, changed colours or type, modified motion — recorded in `edit-report.md` under "Design decisions" with its reason. Visual changes are fine; silent ones are not.

## Where the standard came from

This skill researched the hyperframes docs, `github.com/robonuggets/hyperframes-helper`, and reference frames from creator-grade shorts, then extended them. Adopted from hyperframes-helper and HyperFrames: the HTML-source-of-truth model, `data-*` timing attributes with `class="clip"`, paused timelines on `window.__timelines`, GSAP `power2/power3.out` eases, white-glow caption styling, SVG underline emphasis, and the lint gotcha list. Added here: the eased camera-motion system with its anti-jitter contract, 9:16 short-form grammar (engineered hooks, sub-0.2s non-metronomic cutting, split-to-full-frame transitions), the style-theming pipeline from `FRAME.md` to design spec, rights-free SFX synthesis with single-master-track discipline, and the render verification gate. The standard-provenance appendix breaks this down fully.

---

## Appendix — reference library

The authoring source keeps these as separate files under `references/`; they are inlined here so the skill is one self-contained SKILL.md.

### Appendix: the editorial look

Ten named patterns distilled from stills of creator-grade shorts. These are the house layouts; build every short from them, themed with your style pack's tokens. Recipes below map to the shipped `vibe-life` example — substitute your own tokens.

The unifying idea: **frames are designed pages, not video with text on top.** Type is editorial, a heavy grotesque playing against an italic serif. Media sits in cards or panels on a textured ground. Supers are typeset objects — bars, pills, underlines — never bare drop-shadowed text.

#### 1. Editorial headline (mixed serif/sans)

One headline, two voices: heavy sans carries the statement, italic serif carries the twist word, and a hand-drawn underline or highlight lands on the payoff.

```
Claude Just *Changed*        ← serif italic on the verb
SOCIAL MEDIA FOREVER         ← heavy grotesque, tight leading
━━━━━━━━━━━━                 ← accent underline
```

```css
.headline { text-align: center; line-height: 0.95; color: var(--fg); }
.headline .sans  { font: 500 9cqw/0.96 "Space Grotesk"; letter-spacing: -0.32cqw; }
.headline .serif { font: italic 400 9cqw/0.96 "Instrument Serif"; }
.headline .underline {
  display: block; width: 46cqw; height: 0.9cqw; margin: 1.6cqw auto 0;
  background: var(--accent-strong); border-radius: 999px;
  transform-origin: left center;          /* animate scaleX 0→1, power3.out */
}
```

Serif italic goes on one or two words at most — the verb or the twist — never the whole line. The underline draws in with `scaleX` after the words land. Mixed-case serif against caps or title-case sans is the signature.

#### 2. Paper stage (light textured ground)

A full-frame off-white "paper" with a faint grid; media and graphics sit on it as cards. Used for hooks, logo beats, and UI-stack beats.

```css
.paper {
  background:
    linear-gradient(var(--line-faint) 1px, transparent 1px),
    linear-gradient(90deg, var(--line-faint) 1px, transparent 1px),
    var(--bg);                                   /* e.g. #f3ecd9 */
  background-size: 6cqw 6cqw, 6cqw 6cqw, auto;
}
/* --line-faint: color-mix(in srgb, var(--fg) 7%, transparent) */
```

Optional grain: a deterministic SVG `feTurbulence` data-URI at 4–6% opacity with a fixed seed, since renders must stay reproducible. Never a looping video texture.

#### 3. Dark grid interstitial (typographic chapter card)

A full-frame ink wall with a visible grid, a centred mixed-type claim, and one lit accent cell — a typographic pattern interrupt between sections, held 0.6–1.2s.

```css
.grid-wall {
  background:
    linear-gradient(rgba(255,255,255,0.07) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.07) 1px, transparent 1px),
    #121110;
  background-size: 4.5cqw 4.5cqw;
}
.grid-wall .cell {           /* the single accent pixel */
  position: absolute; width: 4.5cqw; height: 4.5cqw;
  background: var(--accent-strong); filter: blur(0.15cqw);
}
```

Type follows pattern 1: small serif-italic line above, heavy sans claim, serif-italic tail below, ragged-right offset. A handful of grid cells may flicker brighter — animate `opacity` on 2–4 cells, staggered and deterministic.

#### 4. Stacked split (the workhorse)

B-roll panel on top (about 52–56cqh), talking-head panel below, caption at the seam. This is the default A-roll/B-roll layout; full-frame B-roll cover is the exception.

```html
<div class="stack">
  <div class="panel top"><video class="fill" ...></video></div>
  <div class="seam-caption">For <em>13 years</em></div>
  <div class="panel bottom"><video class="fill" ...></video></div>
</div>
```

```css
.stack .panel { position: absolute; left: 0; right: 0; overflow: hidden; }
.stack .top    { top: 0;    height: 54cqh; }
.stack .bottom { bottom: 0; height: 46cqh; }
.seam-caption {
  position: absolute; top: 54cqh; left: 0; right: 0; z-index: 2;
  transform: translateY(-50%); text-align: center;
}
```

Moves into and out of full frame are deliberate: a panel grows into the full 9:16 (animate `height`/`y` on the panel wrapper, `power3.inOut`, 0.45–0.6s, whoosh on the move), or the top panel slides off and the bottom takes over. Panels can sit inside a dark grid frame, pattern 3's ground showing at the edges, for a mounted look.

**Face-safe framing, required whenever a person is in a panel.** A panel crops the source, and the default crop (`object-position: 50% 50%`) cuts heads off or shoves the face into a corner. The face must sit centred in the panel's visible area, eyes in the upper third, never cropped by seam, caption, or panel edge.

```css
.panel video.fill { width: 100%; height: 100%; object-fit: cover; }
.panel.bottom video.fill { object-position: 50% 22%; } /* bias crop toward the face */
```

Procedure: find the face's position in the source clip (preview a frame; faces in 9:16 talking-head sources usually sit 20–35% from the top); set `object-position: 50% <face-y>%` per panel so the face lands mid-panel — a 46cqh bottom panel showing a 9:16 source needs that y-bias, and 50% 50% is almost always wrong; if the panel is narrower than full width, bias x toward the face the same way; camera moves on a person-panel keep the face visible for the entire move, end pose included; verify in preview screenshots and again on the contact sheet. An off-centre or cropped face is a gate failure, same severity as jitter.

#### 5. Highlight-bar super

The big super is type inside a solid bar — one or two stacked bars — with the keyword in the accent colour. Black-bar/white-text (newspaper) and accent-bar variants both exist.

```css
.bar-super { text-align: center; }
.bar-super .bar {
  display: inline-block; padding: 0.8cqw 3cqw;
  background: var(--fg); color: var(--bg);              /* ink bar */
  font: 500 7.4cqw/1.18 "Space Grotesk"; letter-spacing: -0.2cqw;
  box-decoration-break: clone; -webkit-box-decoration-break: clone;
}
.bar-super .bar.accent { background: var(--accent-strong); }
.bar-super .kw { color: var(--butter); }               /* keyword pop inside the bar */
```

Two-line bars stagger: the second lands 0.08–0.12s after the first, `y: 30 → 0`, `power3.out`. Numbers take the keyword colour: "**1** out of 3 employees".

#### 6. Name pill / seam pill

A small rounded pill naming who or what is on screen, or carrying the serif accent word at a panel seam. It enters with `scale: 0 → 1, back.out(2)` and a click SFX, sits for the beat, and exits before the panel changes.

#### 7. Headline card (newspaper beat)

A clipping for news or announcement beats: serif headline with an ink highlight bar over the key phrase, photo cut-outs below separated by a jagged divider (a lightning-bolt SVG path), all on the paper stage.

```css
.clipping h1 { font: italic 400 6.4cqw/1.15 "Instrument Serif"; color: var(--fg); }
.clipping h1 mark { background: var(--fg); color: var(--bg); padding: 0 1cqw; }
.clipping .photos { display: grid; grid-template-columns: 1fr 1fr; gap: 0.6cqw; }
```

Animate it as a build: headline types or slides in, the highlight `mark` wipes across (`scaleX`, origin left), photos drop in 0.1s apart with the divider flash.

#### 8. UI-card stack (receipts)

Real screenshots — profiles, posts, dashboards, JSON — presented as a stack of rounded cards with borders and shadows on the paper stage: evidence, typeset. Cards cascade in with y-offset and 0.1–0.14s stagger, `power3.out`, slightly overlapping, alternating cards rotated ±1–2°. One small word super beneath ("connect") in heavy sans.

#### 9. Display word with glow/outline (sparingly)

For a single hype word over B-roll: a small script/serif word above, the big word in heavy caps with an outlined-glow twin behind it (`-webkit-text-stroke` plus soft `text-shadow` in the accent). At most once per short — it is the loudest element in the kit.

#### 10. The seam caption

Captions live at layout seams, between stacked panels, or in the scrim band over the talking head: small serif-italic phrases ("For 13 years", "order sunlight") in the accent or paper colour. One short phrase at a time, timed to the voiceover clause, fading or rising 20–30px in. Never paragraph captions, never full-sentence karaoke captions in this look.

#### How the patterns combine

- **Every frame is grounded** — paper stage, dark grid, or media panel edge to edge. No floating type over raw video without a scrim, bar, or pill.
- **Hook recipe** (patterns 1, 3, 5): editorial headline on paper or over the top panel → stacked split (4) with the talking head entering the bottom panel → seam pill (6) → a panel grows to full frame as the body starts.
- **Section turns** use the dark grid interstitial (3) or a headline card (7), never a bare jump cut between topics.
- **Emphasis ladder**, quiet to loud: seam caption (10) → name pill (6) → highlight bar (5) → editorial headline (1) → glow word (9). Pick the lowest rung that does the job; never stack two loud patterns in one frame.
- **Style mapping is mandatory:** reference-frame red and yellow are roles (accent-strong, emphasis), not colours to copy. Fill the same roles from your own `FRAME.md`.
- All entrances obey the anti-jitter contract; every bar, pill, and card landing gets a click or thock under the voice.

### Appendix: style theming — from FRAME.md to a concrete spec

Before designing anything, turn the style pack's `styles/<style>/FRAME.md` into a usable design spec. A different style must look different; never ship a generic theme.

**Palette → CSS custom properties.** Pull every named colour into tokens on `:root` so all scenes reference one source of truth:

```css
:root {
  --cream: #f4efe6;  --ink: #1a1714;  --peach: #f2a07a;
  --butter: #f5cf6a; --moss: #8a9b6e;  --sky: #8fb3c4;  --plum: #9a7aa0;
}
```

**Typography → local `@font-face`.** Renders must be deterministic and offline, so never rely on a font CDN at render time. Download woff2 subsets into `fonts/` and declare them locally:

```css
@font-face { font-family: "Space Grotesk"; src: url("fonts/spacegrotesk.woff2") format("woff2"); }
@font-face { font-family: "Instrument Serif"; src: url("fonts/instrumentserif.woff2") format("woff2"); font-style: italic; }
@font-face { font-family: "JetBrains Mono"; src: url("fonts/jetbrainsmono.woff2") format("woff2"); }
```

Fetch the latin subset, largest woff2 per family — a suspiciously small file is usually a wrong or partial subset. Map faces to roles: display sans for headlines, italic serif for the accent word, mono for spec/number/code cards.

**Motion personality → easing and cut style.** `FRAME.md` describes how the style moves; translate it. "Paper-cut / calm" becomes hard cuts masked by SFX rather than crossfades, eased `power1.inOut` drifts, and no bouncy `back`/`elastic` on the spine. "Energetic / punchy" becomes faster cuts, `power3.out` arrivals, occasional `back.out` accents. Reconcile a calm personality with short-form energy by keeping transitions on-style (hard cuts) while pacing — cut frequency — carries the energy.

**Graphic language → motion-graphic recipes.** The pack's signature devices become reusable graphics: one italic-serif accent word per frame in an accent pill, flat hard ink shadows (offset solid, never blurred), number/ledger cards on a paper stage.

**The `frame.md` spec.** HyperFrames prefers a lowercase `frame.md` as the per-project design spec. Produce one in `edit/` capturing the token palette, the three font roles, the motion-personality decision, and the graphic devices you will reuse, so every scene stays coherent and the next editor has a single reference.

**Container units.** Set `#root { container-type: size; }` and size in `cqw`/`cqh` (1cqw = 10.8px at 1080 wide) so proportions match between preview and render and spacing scales cleanly. Avoid `vw`/`vh`, which resolve against the viewport rather than the frame.

### Appendix: camera moves and the anti-jitter contract

HyperFrames renders by seeking a paused GSAP timeline to sampled frame times and screenshotting. Motion that looks smooth in live preview can stutter or shimmer in the render if the transform is not GPU-promoted and sub-pixel-stable. This is the biggest visible gap between AI-tool output and creator-grade work, and the camera system here is mandatory.

1. **Never animate the `.clip` element** — the framework owns its visibility and base transform. Put a `.cam` wrapper inside the clip and animate that.

   ```html
   <div class="clip" data-start="5.0" data-duration="2.6" data-track-index="1">
     <div class="cam"> ... scene content ... </div>
   </div>
   ```

2. **GPU-promote the moving layer** so the compositor, not layout, handles the transform. This is what kills jitter:

   ```css
   .cam {
     will-change: transform;
     backface-visibility: hidden;
     transform: translateZ(0);   /* forces its own compositor layer */
   }
   ```

3. **Force 3D on the tween** so GSAP writes `matrix3d`, not `matrix`: `gsap.set(".cam", { force3D: true })`.
4. **Ease, never linear.** Linear camera moves read as robotic. `power1.inOut` for slow drifts, `power2.out`/`power3.out` for arrivals; reserve `expo`/`back` for accents, not the base camera.
5. **Keep magnitudes small.** A push is `scale 1.0 → 1.12` over 2–3s; a pan is `xPercent ±1.5`, not ±20. Big fast moves amplify sampling stutter and read as cheap. Slow, subtle, eased.
6. **Anchor the zoom.** Set `transform-origin` deliberately — centre, or toward the subject — so the zoom pushes into the point of interest rather than the geometric centre by accident.

Patterns: an eased zoom-in push combines scale and slight x drift —

```js
tl.set("#s4 .cam", { force3D: true });
tl.fromTo("#s4 .cam",
  { scale: 1.0, xPercent: -1.5 },
  { scale: 1.12, xPercent: 1.5, duration: 2.6, ease: "power1.inOut" },
  5.0
);
```

A left/right pan animates `xPercent` only, small magnitude, `power1.inOut`, with a tiny `scale: 1.04` so edges never reveal the frame boundary. The split-to-full-frame grow starts a panel at half-frame (`width: 50cqw`) and grows it to `100cqw` with `power3.out` while the sibling slides out — the "character grows into the full 9:16" hook move, masked by a whoosh.

Verify motion in the render, not just the preview: live preview interpolates smoothly, the render samples discrete frames. Extract 3–5 frames across each camera move with `ffmpeg` and check for shimmer on text edges, sub-pixel judder, or a pop at start/end — usually a missing `fromTo` start state, or animating the clip instead of the wrapper.

### Appendix: SFX and audio — synthesis plus one master track

SFX separate creator-grade edits from silent slideshows: whooshes on camera moves, clicks on text entrances, risers into reveals, impacts on graphic hits — all subtle, mixed under the voice. Two problems to solve: rights-free sources, and echo/desync from multiple audio elements.

**Synthesise with ffmpeg** — no licensing, no provenance burden, deterministic. Generate each file into `assets/sfx/`.

Whoosh (cut / camera move), filtered pink noise with a fast envelope:

```sh
ffmpeg -f lavfi -i "anoisesrc=duration=0.45:color=pink:sample_rate=48000:amplitude=0.5" \
  -af "afade=t=in:st=0:d=0.05,afade=t=out:st=0.2:d=0.25,highpass=f=300,lowpass=f=6000" \
  assets/sfx/whoosh.wav
```

Always quote the lavfi argument: an unquoted `*` elsewhere in the command can glob and shift ffmpeg's positional arguments, mis-parsing things like `r=$SR`.

Click (text/UI entrance), a short high sine blip:

```sh
ffmpeg -f lavfi -i "sine=frequency=2200:duration=0.04:sample_rate=48000" \
  -af "afade=t=out:st=0.01:d=0.03" assets/sfx/click.wav
```

A riser is a rising sweep via `aevalsrc`/`sine` with a frequency ramp, about 0.6–1.0s, fading in. An impact is a low sine around 80–120Hz plus a short noise burst with fast decay. Keep all SFX **−18 to −12 dB under the voice**; they punctuate, they do not compete.

**One pre-mixed master track.** Multiple simultaneous `<audio>` elements echo, drift, and desync in the render. Mix voiceover and every SFX into a single track offline, placing each effect at its cut time with `adelay`, then `amix`:

```sh
ffmpeg \
  -i voiceover/vo.wav \
  -i assets/sfx/whoosh.wav -i assets/sfx/click.wav -i assets/sfx/riser.wav -i assets/sfx/impact.wav \
  -filter_complex "\
    [1]adelay=2200|2200,volume=0.5[w]; \
    [2]adelay=3200|3200,volume=0.4[c]; \
    [3]adelay=7000|7000,volume=0.45[r]; \
    [4]adelay=7600|7600,volume=0.6[i]; \
    [0][w][c][r][i]amix=inputs=5:duration=longest:normalize=0[mix]" \
  -map "[mix]" -ar 48000 -ac 2 assets/master_audio.wav
```

`adelay` is milliseconds per channel (`ms|ms` for stereo), and `normalize=0` stops the mixer attenuating the voice. Encode to `.m4a` (AAC) for the render and reference the single file from one `<audio>` element on a dedicated high `data-track-index`:

```sh
ffmpeg -i assets/master_audio.wav -c:a aac -b:a 192k assets/master_audio.m4a
```

```html
<audio class="clip" data-start="0" data-duration="12" data-track-index="9"
       src="assets/master_audio.m4a"></audio>
```

Videos stay `muted`; any audio they carry is pre-mixed into the master too. Keep the master length equal to the composition duration so the gate script's audio and duration checks pass.

### Appendix: edit-report.md template

Write this to `edit/edit-report.md` — the editor-to-reviewer handoff. Fill every section; leave no placeholders.

```markdown
# Edit report — {project}: {title}

**Disposition:** done | in_review | blocked
**Output:** edit/{file}.mp4 — {WxH}, {duration}s, {codec}, audio {present/absent}
**Style:** {style} (theme from styles/{style}/FRAME.md)

## Beat-by-beat edit decisions
| Beat / ts | A-roll | B-roll / MG | Cut & camera | On-screen super | SFX |
|-----------|--------|-------------|--------------|-----------------|-----|
| S1 0–2.2s | VO hook | — | kinetic text in | "..." (accent word) | click |
| ... | | | | | |

## Assets used
- {manifest file} → beat {S#}: {how used in the cut}. status: {gathered/alternate}.
- Built-in-editor MGs: {list} (no stock equivalent — designed on the style theme).
- Self-fetched (if any): {file} ← {source URL}, {tool}, {license}.

## Audio
- Voiceover: {voiceover/file}
- SFX: {list} — synthesized via ffmpeg (rights-free) | cleared asset {provenance}
- Mixed to single master: assets/master_audio.m4a ({duration}s, 48kHz stereo)

## Design decisions
- {any deviation from the style spec or editorial-look patterns: what changed, why.
  "None" if the edit is fully on-pattern.}

## Verification
- Preview: {beats screenshotted; pacing/layout/timing confirmed}
- Face check: {every person-frame shows the whole face centered in its panel — confirmed}
- Lint: {errors fixed}; warnings: {list + which are known false positives and why}
- ffprobe: {WxH} / {codec} / {fps} / {frames} / {duration} / {audio}
- Frame spot-checks: contact sheet at {path}; all required techniques render on-style.
- Gate script: PASS

## Rights flags
- needs-final-review: {assets, if any — confirm a license before publish}
- missing: {NONE in render — listed here if a beat still wants an official file}

## Gaps / next steps
- {anything deferred, any follow-up needed from the user}
```

Keep it readable: decisions and evidence, not narration. If the disposition is blocked, that line and the gaps section must make the blocker and the next action unambiguous.

### Appendix: standard provenance — adopted versus added

Recorded so any reader can tell reused convention from what this skill adds.

Sources researched: the hyperframes docs (`npx hyperframes docs`, the `llms.txt` index), `github.com/robonuggets/hyperframes-helper`, and reference stills from creator-grade shorts in the Kallaway / Varun Mayya class.

Adopted as industry or framework convention: the HTML-source-of-truth composition model with `data-start`/`data-duration`/`data-track-index`/`data-media-start` timing and `class="clip"` for framework visibility control; paused GSAP timelines registered on `window.__timelines["<composition-id>"]` under the deterministic-only constraint (no random/now/fetch/`repeat:-1`); the GSAP easing vocabulary (`power2.out`/`power3.out` arrivals, `power1.inOut` drifts); caption styling with white text and a soft glow/stroke for legibility over any footage, plus the SVG underline as keyword emphasis; and the lint gotcha list, notably the float-precision `overlapping_clips_same_track` trap, muted video with separate `<audio>`, and the self-attribute-selector warning.

Added here, beyond hyperframes-helper: the eased camera-motion system with its anti-jitter contract (`will-change`/`backface-visibility`/`translateZ(0)`/`force3D`, animate the wrapper not the clip, small eased magnitudes, verify in the render) — hyperframes-helper has no camera system at all; 9:16 short-form grammar where hyperframes-helper is 16:9-only, covering vertical-native engineered hooks, split-to-full-frame transitions, and non-metronomic cutting down to 0.2s tied to script energy; the style-theming pipeline from `styles/<style>/FRAME.md` to a concrete `frame.md` spec (palette tokens, local `@font-face` for offline-deterministic renders, motion-personality to easing/cut mapping, graphic devices); rights-free SFX synthesis with single pre-mixed master-track discipline against multi-`<audio>` echo and desync; the render verification gate, `scripts/verify-render.mjs`, with ffprobe assertions (9:16, duration within tolerance, h264/yuv420p, audio present) plus contact-sheet spot-checks, turning "looks fine in preview" into a scriptable acceptance check; and container-unit fidelity via `container-type: size` on `#root` with `cqw`/`cqh` sizing so preview and render match exactly at 1080×1920.
