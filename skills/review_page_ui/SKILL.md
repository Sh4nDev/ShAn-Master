---
name: building-the-review-page
description: Build or modify the standalone review page (scripts/_review.py, `npx ffmpeg-skill review`) — the editor-style screen where a person examines a render project and its result, then composes an instruction for their agent. Covers the fixed constraints (one offline HTML file, nothing executed, no new dependency, not a contract tool), the 16:10 three-column layout, the numbering every element carries (S, C, T, A, M, R, P, #), the instruction composer, options read from the contract, playback and waveforms, the interface checklist, and verifying a change in a real browser. Use when adding a panel, control, or field to the review page, changing its HTML/CSS/JS, or reviewing such a change.
---

# Building the review page

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The review page serves someone fluent in Premiere or DaVinci who directs an agent. It shows what was planned beside what was measured, and turns clicks into an instruction the agent can act on. It is not an editor: nothing on it alters media.

## Constraints that do not move

- **One HTML file, fully offline.** No network requests, no CDN, no web fonts. Images, the output video, and stills are local files sitting beside the page.
- **The page executes nothing.** It writes text — an instruction, an edited project JSON. Rendering again is `render.py`, started by the person or their agent.
- **No new dependencies.** Plain HTML, CSS, and JavaScript; no framework, no build step. Third-party editor kits such as Remotion or Editframe are excluded for exactly this reason.
- **Standalone only (#633).** It is not a contract tool and is not listed by the MCP server.
- **Shipped Python stays small** — its size is reported on every PR. Markup, CSS, and JS live in `scripts/_review.html`; `_review.py` only measures and inserts one JSON document where the template marks `/*DATA*/`. Anything new the page shows is derived in the template's script from that document; Python changes only when something new must be measured.
- **The page measures nothing itself.** A row is green only where the run's own `ok` is true or `check.py` reported PASS. A missing value reads "not measured".
- **Every write is guarded.** The page, each still, and the marker all pass through `write_new()` and `is_input()` in `_review.py`: staged beside the target, replaced by name, and refused when the target is an input, whether matched by name or by file identity. Any new output file uses the same two calls.

## Layout: one 16:10 screen, three columns

At 1440×900 and 1920×1080 the page itself never scrolls; a panel with more rows than fit scrolls internally.

| Column | Top | Bottom |
| --- | --- | --- |
| Left | Sources: one card per file with its probe facts | Work steps: every tool that ran, in order |
| Centre | Viewer: Source / Program / side by side, safe-area overlay, transport | Timeline: ruler, V, T, and A tracks with the waveform, markers, ranges, playhead, zoom |
| Right | Inspector: the selected item's values and options, measured against target, and what a person must confirm | Instruction composer, always visible |

The header carries the project, the output, the PASS and to-check counts, the language switch, and Save project. Beneath it, a single strip holds every measured row: to-check items first, then what a person must confirm, then the passes.

Below 1440×860 the whole screen scales down to fit; it never reflows into a phone layout, because it is a tool for a computer.

Not yet built — do not describe them as present: a loudness meter, a switch between this run and the previous one, and a proxy for files the browser cannot play.

## Every element carries a number

People point at things by number, and the agent reads the same numbers back.

| Prefix | Meaning |
| --- | --- |
| `S1` | a source file |
| `C1` | a clip on the video track |
| `T1` | a caption cue |
| `A1` | an audio track |
| `M1` | a marker: a position to look at, from `check.py` or set by the person |
| `R1` | a range the person marked with In and Out |
| `P1` | a measured property against its target |
| `#1` | a work step: one tool run, in execution order |

Numbers are stable within a single page build. A work step shows the tool, one line describing what it did, and the measured before and after (`372.4 s → 60.0 s`), taken from that step's result document and never recomputed by the page.

## The instruction composer

- Clicking any numbered element selects it and adds a row for it.
- Each row has one free-text field: what should change.
- Choosing an option in the inspector, or editing a caption's text there, writes the row's text automatically.
- The page assembles a single instruction: the project file, one line per row (`- C2 (clip 2): out to 05:28.0`), and the legend of prefixes. Copy places it on the clipboard, and the text remains visible so it can also be copied by hand.

## Options come from the contract

The choices offered for a work step are that tool's real flags, read from `python3 scripts/_contract.py --json` — never a hand-maintained list. The default shown is the contract's default. An option enters the instruction only once the person sets it, and a flag the tool does not have is never offered.

## Playback and waveforms

- **The waveform** is a single image of the output's audio (`showwavespic`), written into the stills folder through the same guarded call as a still.
- **After a render,** the output plays in a `<video>` element. The playhead follows `currentTime`, clicking the ruler seeks, and markers and ranges read the same clock.
- **Before a render** there is no output and the page says so. A rough play-through of the sources in order is labelled as rough — no captions, no loudness pass.
- **Formats the browser cannot decode** (ProRes, some HEVC, MKV) fall back to the output's six stills, and the page says that too.
- Keys: Space plays, J K L shuttle, I and O set the range, M drops a marker. Every key action also has a button.

## Interface checklist

Written against the Web Interface Guidelines (github.com/vercel-labs/web-interface-guidelines); check the current list when reviewing.

- Actions are `<button>` elements; icon-only buttons carry `aria-label` and a `title`; decorative SVG is `aria-hidden`.
- Every input has a label, and a checkbox with its label forms one target.
- Everything pressable shows a visible `:focus-visible` ring, and hover looks visibly different from rest.
- Numbers that change in place — timecode, meters — use tabular figures.
- Long text truncates or wraps; flex children holding text get `min-width: 0`.
- Status changes without a click, such as "Copied", are announced with `aria-live="polite"`.
- Motion stops under `prefers-reduced-motion`, and nothing autoplays.
- States differ by more than hue: PASS is a filled green pill, to-check an outlined white pill, unverified grey.
- Green means measured and passed, per the project's design rule; it is never spent on decoration.

Before a visual change is pushed, audit the page against the signs and passes of unslop (github.com/heydamir/unslop, by Damir Sokolovsky, CC BY 4.0) — spacing, colour, icons, copy, type, layout, details, motion. What the page takes from it:

- Every gap, padding, and control height sits on a 4px grid, with 2px allowed only for a hairline. No one-off values.
- One accent (the key green), three text roles, no gradient on surfaces, no glow, no coloured shadow, no emoji, no looping or bouncy motion.
- Short strings carry no trailing period and no exclamation mark, and there are no hype words.

Where unslop differs from the project's own design system, the project wins: weights 700 and 800, pill-shaped controls, and the uppercase section label belong to the brand (`site/index.html`) and stay.

Colours, type, and spacing come from the project's design tokens, with `site/index.html` as the reference implementation: ink ground, one key green, Manrope with its Japanese fallbacks, and monospace for commands and measured values.

## Verifying a change

1. Build the page from a real project and a real `render.py --json` result: a tall one with captions and an export preset, a wide one, and one with no `--result`.
2. Open it with the pre-installed Playwright at 1440×900 and at 1920×1080, screenshot each, and actually look at them.
3. Assert in the same script: no horizontal scroll, no element outside the viewport, an accessible name on every button, and that clicking `C1` adds a `C1` row which the copied text contains.
4. Run the review-page test in `tests/test_orchestration.py`. A new write path earns a case there with both a hard-linked and a symlinked target.

Saying the page "looks right" requires the screenshot. Without one, say plainly that the look was not checked.
