---
name: hyperframes-registry
description: Roughly 450 ready-made HyperFrames blocks and components that install as editable source — transitions, overlays, titles, kinetic type, captions, charts, map overlays, 3D, camera moves. Check here before hand-building any named visual (CRT scanlines, glitch, film grain, a chart); also covers hyperframes add and catalog.
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Plugin installs:** if this skill sits inside a HyperFrames plugin, read [plugin execution rules](../hyperframes/references/plugin-installation.md) before setup or freshness commands.

# HyperFrames registry

Starting from a registry item is faster than writing the effect yourself, and usually better. What installs is ordinary source inside your project, so cut it down, restyle it, make it yours.

## Finding and installing

```bash
npx hyperframes catalog --query "<what the beat should do, in English>" --json
npx hyperframes add <name> --json        # prints the written files and the mount snippet
```

- Always query in English, even when the video is not: the catalog is indexed in English, and another script returns `No searchable words in query` — that is a language mismatch, not a catalog gap.
- Search runs locally and sends nothing anywhere. The default `words` tier only finds items that reuse your exact words; `--on-device` ranks by meaning after a one-time download of about 33 MB. Offer that download and let the person decide; never switch it on silently. The `--json` envelope names which tier answered.
- Narrow results with `--type block|component` and `--tag <tag>`. Running `add <tag>` installs every block carrying that tag, dependencies first. `add` needs the network even for an item installed before, while search works offline from the cached manifest.
- If nothing fits, report the gap before hand-building — on either tier. `catalog --query` prints the line pre-filled (`report_gap` in `--json`): `npx hyperframes feedback --search-miss "<query>" --wanted "<the move you needed>" --tier <tier>`. Describe the effect you needed, not an item name you imagined.

Tiers, `dropped` and `unindexed` items, stale indexes and offline behaviour are covered in `references/search.md`.

## What is in there

Blocks are scenes with their own timeline:

| Kind | Examples |
| --- | --- |
| Transitions | `beat-freeze-cut`, `chromatic-radial-split`, `cinematic-zoom` |
| Overlays and lower thirds | `camcorder-hud`, `editorial-flash-overlay`, `lt-clean-bar` |
| Title cards and kinetic type | `canopy-part-title`, `code-slice-hero` |
| Social, chat and UI cards | `ai-chat-reveal`, `chatgpt-exchange` |
| Code, charts, data and maps | `code-diff`, `bar-chart-race`, `data-chart` |
| 3D, shader and backgrounds | `app-showcase`, `aurora`, `blob` |

Components are snippets you merge into your own scene:

| Kind | Examples |
| --- | --- |
| Motion primitives and text effects | `agent-cursor`, `blur-in`, `bottom-up-letters` |
| Caption styles | `caption-clip-wipe`, `caption-editorial-emphasis` |
| Camera moves | `camera-shake`, `camera-scan-gate` |
| Product demo and UI props | `before-after-wipe`, `browser-device-stage` |
| Textures, particles and effects | `ascii-render-pass`, `grain-overlay` |

## Wiring an item in

- **Block:** installs to `compositions/<name>.html`. Mount it with `data-composition-src`, a `data-composition-id` matching the block's own id, `data-start`, and the `data-duration` you need; the snippet `add` prints is your starting point. See `references/wiring-blocks.md`.
- **Component:** installs to `compositions/components/<name>.html`. Copy its markup, `<style>` and script into your scene, and follow its comment block if it hooks into your timeline. See `references/wiring-components.md`.
- Take the largest unit that fits, then edit it. Leave an installed item's ids prefixed exactly as they are, so two items can never collide.
- An item keeps its own variables. Set them per mount with `data-variable-values` on the host (`add --vars '{"title":"…"}'` writes that for you), and point its colour and font variables at your brand's.
- Beat-synced blocks take their hit times from `npx hyperframes beats --json`: use the beat times minus the mount's `data-start`.
- Install paths come from `hyperframes.json` (`references/install-locations.md`).

## Contributing

Authoring a new block or component for an upstream PR: `references/contributing.md`, starter templates in `references/templates.md`, and the quality bar in `references/component-quality-bar.md`.
