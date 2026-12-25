---
name: slideshow
description: Present a HyperFrames composition live as a deck — slides, stepped reveals, branching hotspots, presenter notes — served for presenting rather than rendered to video, or convert an existing page into that format.
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Plugin installs:** when this skill sits inside a HyperFrames plugin, follow the [plugin execution rules](../hyperframes/references/plugin-installation.md) before running setup or freshness commands.

# Presenting with HyperFrames

A deck here is an ordinary HyperFrames composition with one extra ingredient: a JSON island declaring which scenes act as slides and how navigation flows between them. What you hand over is a running presentation, never an MP4.

## How a deck differs from a video project

- **Slides are top-level scenes.** Each carries `data-composition-id`, `data-start`, `data-duration`, `data-label`, `data-width`, and `data-height`. Nothing wraps them in a master root composition.
- **One JSON island per composition**, placed near the top of `<body>` and written directly in the HTML. The presenter reads the file statically, so generating the island from script will not work.

```html
<script type="application/hyperframes-slideshow+json">
  {
    "slides": [
      { "sceneId": "hook", "notes": "Pause on the number." },
      {
        "sceneId": "problem",
        "fragments": [11.0, 15.0],
        "hotspots": [
          {
            "id": "h1",
            "label": "Where does $40B come from?",
            "target": "market-detail",
            "region": { "x": 55, "y": 60, "w": 40, "h": 20 }
          }
        ]
      }
    ],
    "slideSequences": [
      { "id": "market-detail", "label": "Market sizing", "slides": [{ "sceneId": "mkt-math" }] }
    ]
  }
</script>
```

- `sceneId` matches a scene's `data-composition-id` (alternatively give `startTime`/`endTime`). `notes` are visible only to the presenter. `ttsScript`, `ttsAudioUrl`, and `ttsDurationMs` are reserved names that do nothing yet.
- **Fragment times are absolute**, on the same clock as `data-start`, and must fall inside the slide's `[start, end]` window — they are not offsets from the slide's beginning. Navigation seeks rather than plays, so every hold state has to look correct when jumped to directly. A slide with no fragments simply enters on a rest frame.
- **Branch slides** live only in `slideSequences`, never in the main `slides` list. A hotspot's `target` names a sequence `id`; its `region` is a percentage box, and omitting `region` makes the whole slide the button. Going back returns to whichever slide held the hotspot.
- Audience-readable text needs at least 40px at 1920×1080. Before hand-building a named visual, check the registry first: `npx hyperframes catalog --query "<the visual, in English>" --json` ranks everything without installing anything.

## Converting an existing page

- Preserve the source's appearance, motion, interactions, and media behaviour. Port its widgets, players, and visualisers properly instead of approximating them.
- Scroll-, wheel-, or camera-driven movement becomes a camera move between focal points as slides advance. The page itself must never visibly scroll, and each move stays direct — no reversals the original does not make.
- Screenshots, posts, charts, code, and any image containing readable text are evidence. Keep their aspect ratio with `object-fit: contain` and inspect all four edges for accidental cropping.
- Every copied `<video>` or `<audio>` needs `data-start` and `data-duration`, plus `data-has-audio="true"` when its sound should play, and never `preload="none"`. Custom media controls should read the element's own events and `currentTime`, not run a private timer.
- Stacked hidden slides need `opacity: 0`, `visibility: hidden`, and `pointer-events: none` together; missing any one lets an invisible layer swallow clicks.

## Checking, serving, handing over

- **Do not render a deck to MP4.** Rendering keeps only the first scene and truncates the rest without warning. For stills, run `snapshot --at` per slide.
- Run `npx hyperframes check --json` until clean. Its slideshow rules verify that every `sceneId` resolves, every hotspot `target` exists, fragments sit within their slide, and main-line slides do not overlap.
- Serve with `npx hyperframes present <project-dir>` and pass on the printed URL, with the instruction: "Click Present, or press P, to open the audience tab."
- The project root `index.html` should itself open as a working deck: `<hyperframes-slideshow>` wrapping `<hyperframes-player src="…">`, with the raw composition in a subfolder if that is cleaner. The component already owns Present (P), Prev/Next, the counter, global mute, fullscreen, swipe, hotspots, editable per-deck presenter notes, and stopping media when a slide exits — do not rebuild any of that.
- For screen sharing: in Google Meet, share the audience **tab** so it keeps rendering in the background. In Zoom, drag the audience tab into its own window and share that window; a fully covered window freezes.
- Opening a deck from the bare player bundle, without `present`, needs the workarounds in `references/standalone-harness.md`.
