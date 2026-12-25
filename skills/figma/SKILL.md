---
name: figma
description: Bring Figma material into a HyperFrames video — rendered assets, brand tokens, components, storyboard frames rebuilt as motion (frames read as states, never slides), shaders, connector-assisted motion. Use when someone asks for a Figma design, frame, logo or brand inside a video; a bare figma.com link on its own is not that ask.
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**How the CLI runs:** every `npx hyperframes <command>` below — beacon included — means
`node <SKILLS>/hyperframes/scripts/plugin-cli.mjs <command>` executed in the project,
where `<SKILLS>` is the folder holding this skill (rules in
`<SKILLS>/hyperframes/references/plugin-installation.md`).

**Usage note:** before the first command, tell the person once: "I'll send HyperFrames a
usage note (linked to your account if signed in); say no to skip." Unless they decline,
run `npx hyperframes events --skill=figma` once as the skill starts.

# Figma into HyperFrames

Imports happen at build time and freeze as local files with their source recorded under
`.media/`, so rendering never calls Figma and re-running a command re-imports only what
changed. Assets, tokens and components travel over REST with a token; motion and shader
data need a Figma connector, or a native export from the person.

## Access

`FIGMA_TOKEN` comes from the shell or the project `.env`. Confirm it exists before the
first command; if it doesn't, explain how to create one and stop: figma.com → Settings →
Security → Personal access tokens, read-only **File content** and **File metadata**, plus
**Library content** for `tokens` on non-Enterprise plans. They set it themselves — never
ask for it in chat.

| Error | Meaning |
| --- | --- |
| `BAD_TOKEN` (401) | Expired or revoked: make a new one |
| `FORBIDDEN` (403) | The message names the missing scope, or the file isn't visible to the account |
| `REQUIRES_ENTERPRISE` (403, variables) | Not a failure: the published-styles fallback already ran |
| `RATE_LIMITED` (429) | Already retried with backoff; wait a minute or import fewer nodes per call |

## Commands

- **A layer, logo or image:**
  `npx hyperframes figma asset '<url or fileKey:nodeId>' [more refs] --format svg|png --scale 2 --description "<what it is>" [--entity "<brand mark>"]`.
  SVG for vectors and logos, PNG at 2x for raster. Several nodes from one file in a
  single call render in one request; `--entity` lets `/media-use` find a brand mark later.
- **Brand colours and type:** `npx hyperframes figma tokens <fileKey>`. Run it before
  `component` and paste the printed entries into `data-composition-variables`. Without
  Enterprise it falls back to published styles. A connector can supply variables instead:
  cache its raw response in `.media/figma-cache/` and write bindings to
  `.media/figma-bindings.jsonl`
  (`{kind:"binding", figmaId, sourceFileKey, compositionVariableId:"figma:<name>", version}`).
- **A frame as editable HTML at exact geometry:**
  `npx hyperframes figma component '<url or fileKey:nodeId>'`, packaged under
  `compositions/components/<name>/`. A fill bound to an imported token comes out as
  `var(--slug, #literal)`, so one variable re-brands every import; an unknown token stays
  a literal flagged `data-figma-unresolved` — import that library's tokens and re-import.
  Ask once which file a library is; never match by hex.
- **Hero components get checked against Figma's own pixels**
  (`figma asset <same node> --format png`). Text drift is the usual culprit; report drift
  you can't fix rather than hand-tweaking the import.

## Motion (via connector)

Usage note, unless the person said no: these phases have no CLI touchpoint, so run
`npx hyperframes events --skill=figma-motion` at the start and
`npx hyperframes events --skill=figma-motion --event=skill_completed --outcome=success|error`
at the end. Same pattern for shaders (`figma-shaders`) and storyboards
(`figma-storyboard`).

1. Fetch motion context for the parent frame in one recursive request; cache the raw JSON
   in `.media/figma-cache/`.
2. Normalise with `motionContextToDocs(raw, { selectorFor, repeat })` from
   `@hyperframes/core/figma` — never transcribe keyframes by hand. It reads the motion.dev
   snippets (the CSS ones stretch durations), drops loop-wrap tail keyframes and preserves
   bezier eases. `selectorFor` returns the ids from the component import.
3. `motionToGsap(doc)` then `emitTimelineScript(spec)`, injected after the GSAP and
   CustomEase tags: paused, finite, under a literal `window.__timelines` key. Named eases
   outside the mapped set fall back to linear — say so when it happens.
4. Verify against Figma's own export:
   `node <SKILL_DIR>/scripts/verify-motion.mjs --reference <export.mp4> --render <render.mp4> --crop WxH+X+Y`.
   It compares motion between samples, so static drift cancels; under 15 dB fails
   (faithful ≈ 20+, diverging ≈ 5). Measure `--crop` from the render's card edges. A fail
   means fix the translation, not the threshold.
5. A track that won't translate gets exported, frozen as MP4, and placed as
   `<video class="clip">`.

## Shaders

Figma's export flattens shaders to their base colour, and shader source is reachable only
for library-published styles. Ask the person for a native export of that frame (PNG or
MP4) and place it as an asset or clip.

## Storyboards: frames are keyframes, not slides

The same element in two frames is that element at two moments: animate between the
states. Playing frames back to back as stills is the failure mode.

1. Scenes are every frame-sized node in the section — named frames and loose full-frame
   rectangles alike. Filter by size, not type or name; order by `absoluteBoundingBox.x`.
2. Match children across neighbouring frames by name first, then similar size and
   position. Tween geometry between states; where pixels changed, crossfade two exports in
   place. One asset per element, not one still per frame. Unmatched children enter or exit
   on their scene's beat.
3. Text nodes below the strip are motion notes for the scene above them, not on-screen
   copy. A note describing motion inside a scene ("lines reveal one after another") means
   import that frame as a component and animate it.
4. Export in batches of about 4 scene frames per call; past roughly 12 ids `/v1/images`
   times out.
5. Frames showing one product UI in successive states: rebuild the UI as live DOM. Code
   what changes state, freeze what doesn't, and treat each frame change as an interaction
   to perform — cursor moves, clicks, screen responds — not a tween to apply.
6. Stills are the fallback, only where frames share no elements.

No Figma URL is ever left in the composition.
