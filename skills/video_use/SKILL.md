---
name: video-use
description: Edit any video through conversation — transcribe, cut, colour grade, build overlay animations, burn subtitles — across talking heads, montages, tutorials, travel, and interviews. No presets or menus: ask, confirm the plan, execute, iterate, and persist what was learned. Production-correctness rules are hard; everything else is artistic freedom.
metadata:
  opencode/autoinvoke: true
---

# Editing Video by Conversation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Principles

1. **Reason from the raw transcript, look at visuals on demand.** The one derived artifact that earns its place is a packed phrase-level transcript (`takes_packed.md`). Filler tagging, retake detection, shot classification, emphasis scoring — derive all of it at decision time, not in advance.
2. **Audio leads, visuals follow.** Cut candidates come from speech boundaries and silence gaps; drill into the picture only at decision points.
3. **Ask → confirm → execute → iterate → persist.** The cut does not get touched until the user has approved the strategy in plain English.
4. **Do not assume the genre.** Look at the material, ask the user, then edit.
5. **Artistic freedom is the default.** Every value, preset, font, colour, duration, structure, and technique in this document is a worked example from one proven video, not a mandate. Read them to see what is possible and why each choice worked, then make your own taste calls for this material and this user. The only musts are the Hard Rules below.
6. **Invent freely.** Split-screen, picture-in-picture, lower-third identity cards, reaction cuts, speed ramps, freeze frames, crossfades, match cuts, L-cuts, J-cuts, ramps over breath — if the material calls for it, build it. The helpers are ffmpeg and PIL; they can do anything the format supports. Permission is not required.
7. **Verify your own output before showing it.** If you would not ship it, do not present it.

## Hard rules — production correctness, non-negotiable

Deviation here produces silent failures or broken output. These are not taste.

1. **Subtitles go last in the filter chain**, after every overlay, or overlays hide captions.
2. **Extract per segment, then concat losslessly with `-c copy`** — never a single-pass filtergraph, which double-encodes every segment once overlays are added.
3. **30ms audio fades at every segment boundary** (`afade=t=in:st=0:d=0.03,afade=t=out:st={dur-0.03}:d=0.03`), or every cut pops.
4. **Overlays shift with `setpts=PTS-STARTPTS+T/TB`** so the overlay's frame 0 lands at its window start; otherwise you see the middle of the animation.
5. **The master SRT uses output-timeline offsets:** `output_time = word.start - segment_start + segment_offset`. Anything else misaligns captions after concat.
6. **Never cut inside a word.** Snap every cut edge to a word boundary from the Scribe transcript.
7. **Pad every cut edge**, 30–200ms working window. Scribe timestamps drift 50–100ms and padding absorbs it — tighter for fast-paced work, looser for cinematic.
8. **Word-level verbatim ASR only.** SRT/phrase mode loses sub-second gap data; normalised fillers lose editorial signal.
9. **Cache transcripts per source.** Re-transcribe only when the source file itself changed.
10. **Multiple animations run in parallel sub-agents**, spawned together via the `Agent` tool, never sequentially. Total wall time should approximate the slowest one.
11. **Strategy confirmation before execution.** No touching the cut before the plain-English plan is approved.
12. **All session outputs live in `<videos_dir>/edit/`**, never inside the `video-use/` project directory.

Everything beyond these twelve is a worked example; deviate whenever the material calls for it.

## Directory layout

The skill lives in `video-use/`; user footage lives wherever they put it; session outputs go to `<videos_dir>/edit/`:

```
<videos_dir>/
├── <source files, untouched>
└── edit/
    ├── project.md               ← memory, appended every session
    ├── takes_packed.md          ← phrase-level transcripts, the primary reading view
    ├── edl.json                 ← cut decisions
    ├── transcripts/<name>.json  ← cached raw Scribe JSON
    ├── animations/slot_<id>/    ← per-animation source, render, reasoning
    ├── clips_graded/            ← per-segment extracts with grade and fades
    ├── master.srt               ← output-timeline subtitles
    ├── downloads/               ← yt-dlp outputs
    ├── verify/                  ← debug frames, timeline PNGs
    ├── preview.mp4
    └── final.mp4
```

## Setup checks

First-time installation is covered by `install.md` (clone, dependencies, ffmpeg, skill registration, API key) and should not be re-run each session. On a cold start, just verify:

- `ELEVENLABS_API_KEY` resolves from the environment or from `.env` at the video-use repo root. If missing, ask the user to paste one and write it to that `.env` — never into the user's `<videos_dir>`.
- `ffmpeg` and `ffprobe` are on PATH.
- Python dependencies are installed (`uv sync` or `pip install -e .` inside the repo).
- Node.js and npm exist if the session needs HyperFrames or Remotion slots; HyperFrames currently requires Node.js 22+.
- `yt-dlp`, HyperFrames, Remotion, and Manim get installed only on first use.
- First-use animation setup happens inside the slot directory, never at the repo root. HyperFrames runs via `npx --yes hyperframes ...`; Remotion scaffolds with `npx create-video@latest` or installs as a project-local dependency before its `remotion render` command is used.
- This skill vendors `skills/manim-video/`; read its SKILL.md when building a Manim slot.

Helpers (`helpers/transcribe.py`, `helpers/render.py`, and friends) sit beside this SKILL.md. Resolve their paths relative to this file's directory — the skill is typically symlinked at `~/.claude/skills/video-use/` or `~/.codex/skills/video-use/`.

## Helpers

- **`transcribe.py <video>`** — single-file Scribe call, optional `--num-speakers N`, cached.
- **`transcribe_batch.py <videos_dir>`** — 4-worker parallel transcription for multi-take material.
- **`pack_transcripts.py --edit-dir <dir>`** — turns `transcripts/*.json` into `takes_packed.md`, phrase-level, breaking on silence of 0.5s or more.
- **`timeline_view.py <video> <start> <end>`** — filmstrip plus waveform PNG for visual drill-down at decision points. It is not a scanning tool; do not run it constantly.
- **`render.py <edl.json> -o <out>`** — per-segment extract, concat, PTS-shifted overlays, subtitles last. `--preview` for fast 720p, `--build-subtitles` to generate master.srt inline.
- **`grade.py <in> -o <out>`** — ffmpeg filter-chain grade, with presets and `--filter '<raw>'` for custom chains.

Animations get a directory at `<edit>/animations/slot_<id>/`, created with Bash, and a sub-agent spawned via the `Agent` tool.

## The process

1. **Inventory.** `ffprobe` every source, run `transcribe_batch.py` on the directory, `pack_transcripts.py` for `takes_packed.md`, and sample one or two `timeline_view`s for a first visual impression.
2. **Pre-scan for problems.** One pass over `takes_packed.md` noting verbal slips, obvious mis-speaks, and phrasings to avoid — a plain list that feeds the editor brief.
3. **Converse.** Describe what you see in plain English and ask questions shaped by the material: content type, target length and aspect, aesthetic or brand direction, pacing feel, must-preserve and must-cut moments, animation and grade preferences, subtitle needs. No fixed checklist; the right questions differ every time.
4. **Propose strategy** in 4–8 sentences — shape, take choices, cut direction, animation plan, grade direction, subtitle style, length estimate — and wait for confirmation.
5. **Execute.** Produce `edl.json` through the editor sub-agent brief, drill into `timeline_view` at ambiguous moments, build animations in parallel sub-agents, grade per segment, compose with `render.py`.
6. **Preview** with `render.py --preview`.
7. **Self-evaluate before showing the user.** Run `timeline_view` on the rendered output, not the sources, at every cut boundary (±1.5s window), checking each image for visual discontinuity or flash at the cut, a waveform spike at the boundary (a pop that escaped the 30ms fade), subtitles hidden behind overlays (Rule 1), and overlays misaligned or showing wrong frames (Rule 4). Also sample the first 2s, last 2s, and 2–3 mid-points for grade consistency, subtitle readability, and coherence, and `ffprobe` the output to confirm duration matches the EDL.

   Measure audio rather than assuming it: `ffmpeg -i out.mp4 -af ebur128=peak=true -f null -` for integrated loudness and true peak, plus RMS per section (dialogue, music-only, end card). An end card 15 dB under the dialogue, or effects louder than speech, is a bug. You cannot listen — say so, and report the numbers.

   For anything the user will publish (launch, promo, ad), also spawn a critic sub-agent with the rendered file, the EDL, and any reference videos. Brief it to roast, not praise: a verdict, ranked problems with timecodes and evidence (frames, levels), and the five fixes to do first. Fresh eyes catch what the author stopped seeing — cut-off payoff lines, half-second memes, unreadable 28px text at phone size.

   Failures loop: fix, re-render, re-evaluate, capped at 3 self-eval passes. Issues remaining after three get flagged to the user instead of looping forever. Present the preview only once self-eval passes.
8. **Iterate and persist.** Take natural-language feedback, re-plan, re-render, never re-transcribe. Final render on confirmation, and append to `project.md`.

## Cut craft

- **Audio-first:** candidate cuts from word boundaries and silence gaps.
- **Preserve peaks:** laughs, punchlines, emphasis beats. Extend past a punchline to include the reaction — the laugh is the beat.
- **Speaker handoffs** benefit from air between utterances, commonly 400–600ms; less for fast-paced, more for cinematic. A taste call.
- **Audio events are signals:** `(laughs)`, `(sighs)`, `(applause)` mark beats; extend past them.
- **Silence gaps are cut candidates:** 400ms or more is usually cleanest; 150–400ms phrase boundaries work with a visual check; under 150ms is unsafe, mid-phrase.
- **Padding example** from the launch video that shipped with this skill: 50ms before the first kept word, 80ms after the last. Tighter for montage energy, looser for documentary, always inside the 30–200ms window.
- **Never reason about audio and video independently.** Every cut must work on both tracks.

## The packed transcript

`pack_transcripts.py` reads all `transcripts/*.json` and emits one markdown file where each take is a list of phrase-level lines prefixed with `[start-end]` ranges. Phrases break on silence of 0.5s or more, or on speaker change. This is what the editor sub-agent reads to pick cuts: word-boundary precision from text alone, at a tenth of the tokens of raw JSON.

```
## C0103  (duration: 43.0s, 8 phrases)
  [002.52-005.36] S0 Ninety percent of what a web agent does is completely wasted.
  [006.08-006.74] S0 We fixed this.
```

## Editor sub-agent brief (multi-take selection)

When the job is picking the best take of each beat across many clips, spawn a dedicated sub-agent. The brief's structure is load-bearing; the pitch-shape example inside it is not.

```
You are editing a <type> video. Pick the best take of each beat and
assemble them chronologically by beat, not by source clip order.

INPUTS:
  - takes_packed.md (time-annotated phrase-level transcripts of all takes)
  - Product/narrative context: <2 sentences from the user>
  - Speaker(s): <name, role, delivery style note>
  - Expected structure: <pick an archetype or invent one>
  - Verbal slips to avoid: <list from the pre-scan pass>
  - Target runtime: <seconds>

Common structural archetypes (pick, adapt, or invent):
  - Tech launch / demo:   HOOK → PROBLEM → SOLUTION → BENEFIT → EXAMPLE → CTA
  - Tutorial:             INTRO → SETUP → STEPS → GOTCHAS → RECAP
  - Interview:            (QUESTION → ANSWER → FOLLOWUP) repeat
  - Travel / event:       ARRIVAL → HIGHLIGHTS → QUIET MOMENTS → DEPARTURE
  - Documentary:          THESIS → EVIDENCE → COUNTERPOINT → CONCLUSION
  - Music / performance:  INTRO → VERSE → CHORUS → BRIDGE → OUTRO
  - Or invent your own.

RULES:
  - Start/end times must fall on word boundaries from the transcript.
  - Pad cut boundaries (working window 30–200ms).
  - Prefer silences ≥ 400ms as cut targets.
  - Unavoidable slips are kept if no better take exists. Note them in "reason".
  - If over budget, revise: drop a beat or trim tails. Report total and self-correct.

OUTPUT (JSON array, no prose):
  [{"source": "C0103", "start": 2.42, "end": 6.85, "beat": "HOOK",
    "quote": "...", "reason": "..."}, ...]

Return the final EDL and a one-line total runtime check.
```

## Colour grade (when requested)

Reason about the image instead of applying a preset blindly: look at a frame via `timeline_view`, decide what is wrong, adjust one thing, look again. The mental model is ASC CDL — per channel, `out = (in * slope + offset) ** power`, then global saturation. Slope drives highlights, offset shadows, power midtones.

Starting points (`grade.py --list-presets` shows them all; mix your own freely):

- **`warm_cinematic`** — retro/technical, subtle teal/orange split, desaturated; shipped in a real launch video and safe for talking heads.
- **`neutral_punch`** — minimal correction: contrast bump plus a gentle S-curve, no hue shifts.
- **`none`** — straight copy, the default when the user has not asked.

Portraiture, nature, product, music video, documentary — invent the chain, via `grade.py --filter '<raw ffmpeg>'`. Hard rules: grade per segment during extraction, never post-concat (that re-encodes twice), and never go aggressive without checking skin tones.

## Subtitles (when requested)

Three dimensions to reason about: chunking (1/2/3 words or a sentence per line), case (UPPER/Title/Natural), and placement (margin from the bottom). The right combination depends on the content.

**`bold-overlay`** suits short-form tech launches and fast social cuts: roughly 2-word chunks, UPPERCASE, breaking on punctuation and pauses of 0.3s or more, growing to 3 words rather than flashing a cue shorter than 0.35s (`chunk_words` in `render.py`), Helvetica 18 Bold, white on outline, `MarginV=35`. `render.py` ships this as `SUB_FORCE_STYLE`:

```
FontName=Helvetica,FontSize=18,Bold=1,
PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BackColour=&H00000000,
BorderStyle=1,Outline=2,Shadow=0,
Alignment=2,MarginV=35
```

**`natural-sentence`** (invent it if needed) suits narrative, documentary, and education: 4–7 word chunks, sentence case, breaks on natural pauses, `MarginV=60–80`, larger type, slightly wider max-width. No shipped force_style; design one. A third style is fine if neither fits. The hard rules stand regardless: subtitles last, output-timeline offsets.

## Animations (when requested)

Animations match the content and the brand. Get palette, font, and visual language from the conversation — never assume a default. If the user has not specified, propose a palette during the strategy phase and wait for confirmation before building.

Choose the engine per slot; do not default to Remotion merely because the animation is web-adjacent.

- **HyperFrames** — browser-native HTML/CSS/GSAP compositions: product UI motion, website-to-video and mockup-to-video captures, kinetic typography, landing-page and storyboard promos, data-driven UI states, transparent WebM overlays, deterministic frame capture with lint/validate/render checks. Best when the animation should be authored and verified like a web composition rather than a React component tree.
- **Remotion** — React/CSS compositions with component state, reusable React primitives, or an existing Remotion brand system. Best when React is requested or simply the simpler authoring model.
- **Manim** — formal diagrams, state machines, equation derivations, graph morphs. Read `skills/manim-video/SKILL.md` and its references for depth.
- **PIL + PNG sequence + ffmpeg** — simple overlay cards: counters, typewriter text, single bar reveals, progressive draws. Fast to iterate, any aesthetic. The launch video used this.

HyperFrames slots scaffold inside `edit/animations/slot_<id>/` with `npx --yes hyperframes init . --example blank --non-interactive --skip-skills`; build the HTML composition there, run the checks that fit (`lint`, `validate`, a draft render when practical), then produce the overlay with `npx --yes hyperframes render . -o render.mp4`, or `--format webm -o render.webm` when alpha is required. Point the EDL overlay `file` at the actual rendered path. Remotion slots keep the project isolated in the same slot directory, scaffold via `npx create-video@latest` or a local install, render to `render.mp4` with the project-local `remotion render`, and verify duration and dimensions with `ffprobe`. Hybrids are allowed — a PIL background under a HyperFrames or Remotion layer, for instance.

Duration rules of thumb, context-dependent:

- **Sync-to-narration explanations** must parse at 1×: floor around 3s, typically 5–7s for simple cards, 8–14s for complex diagrams. The launch video shipped 5–7s per simple card.
- **Beat-synced accents** (music video, fast montage) can run 0.5–2s; they are visual accents, not information, so the rule becomes recognisable at 1× rather than fully parseable.
- **Hold the final frame at least 1s** before the cut — universal.
- **Over voiceover**, total duration is at least `narration_length + 1s` — universal.
- **Never parallel-reveal independent elements.** The eye cannot track two new things at once: one thing, pause, next thing.

For sync-to-narration, time the payoff: take the payoff word's timestamp and start the overlay `reveal_duration` seconds earlier, so the landing frame coincides with the spoken word. Without that sync the animation feels disconnected.

Easing is universal — never `linear`, it looks robotic:

```python
def ease_out_cubic(t):    return 1 - (1 - t) ** 3
def ease_in_out_cubic(t):
    if t < 0.5: return 4 * t ** 3
    return 1 - (-2 * t + 2) ** 3 / 2
```

`ease_out_cubic` for single reveals with a slow landing; `ease_in_out_cubic` for continuous draws. For typing text, anchor centring on the full string's width, not the partial string's, or the text slides left as it reveals.

One example palette, from the launch video — an aesthetic among infinite options: near-black background `(10, 10, 10)`, orange accent `#FF5A00` / `(255, 90, 0)`, dim gray labels `(110, 110, 110)`, Menlo Bold at `/System/Library/Fonts/Menlo.ttc` (index 1), at most two accent colours, roughly 40% empty space, minimal chrome — a terminal/retro-tech feel. A warm serif brand gets warm serif treatment; a supplied style guide wins over everything; no guide means propose and confirm.

**Fonts fail silently.** A web font that did not load renders in a fallback face with no error, and the video ships in "almost Arial". In HyperFrames/Remotion, await the load and assert it: `if (!document.fonts.check('700 76px "Inter"')) throw new Error(...)`. In PIL, pass an explicit font path; never rely on the default.

**Worked example — the "show the edit" hook** from a launch video for this tool. Instead of a title card, the first 3s visualise the editing itself: transcript words pop in on their Scribe timestamps with bars beneath drawn from the real audio envelope; a filler ("ummm") grows letter by letter while spoken, turns orange, and is cut out on screen on the same frame the audio cuts; the next line lands immediately. It works because picture and sound are driven by the same data — one Remotion composition reading frame-exact word/envelope JSON produced in Python, so nothing can drift. Reuse the idea whenever the story is "we removed something": make the removal visible.

**Parallel sub-agent briefs.** Each animation is one sub-agent via the `Agent` tool, and each prompt is self-contained because sub-agents have no parent context. Include: a one-sentence goal ("Build ONE animation: [spec]. Nothing else."); the absolute output path (`<edit>/animations/slot_<id>/render.mp4`); the exact technical spec (resolution, fps, codec, pix_fmt, CRF, duration); the style palette as concrete values (RGB tuples, hex, or a design-system reference); the font path with index; a frame-by-frame timeline with easing; an anti-list ("no chrome, no extras, no titles unless specified"); the code pattern reference, copied inline rather than imported across slots; a deliverable checklist (script, render, verify duration via ffprobe, report); and the instruction not to ask questions — ambiguous points get the most obvious interpretation. One sub-agent, one file, unique filenames, so parallel agents never overwrite each other.

## Music and sound effects (when requested)

Sound is where generated videos sound cheap. Rules from launch edits:

- **Fewer effects.** Each one ties to something visible — a cut, a landing, a click. Around 20 stock whooshes/risers/impacts in 18s reads as generic; around 8 reads as designed.
- **Hit on the frame.** Most effects have an attack — silence or a build before the transient. Measure it (first sample above roughly −30 dBFS of the peak) and start the file `attack` seconds before the visible contact frame.
- **Duck music under speech** by roughly −12 to −15 dB relative to its music-only level, and ramp it out before a stinger or end card rather than letting its tail decay under the CTA.
- **Master once:** mix to PCM, then two-pass loudnorm (−14 LUFS, true peak at or below −1 dBTP) on the final mix, then measure per section as in self-eval.
- **Music taste is the user's call.** Generated music defaults to "hype"; offer two contrasting beds and let the user listen. Never claim a mix sounds good — you can only measure it.

## Output spec

Match the source unless something specific was requested. Common targets: `1920×1080@24` cinematic, `1920×1080@30` screen content, `1080×1920@30` vertical social, `3840×2160@24` 4K cinema, `1080×1080@30` square. `render.py` defaults scale to 1080p from any source; pass `--filter` or edit the extract command for other targets. Ask which delivery format matters.

## EDL format

```json
{
  "version": 1,
  "sources": {"C0103": "/abs/path/C0103.MP4", "C0108": "/abs/path/C0108.MP4"},
  "ranges": [
    {"source": "C0103", "start": 2.42, "end": 6.85,
     "beat": "HOOK", "quote": "...", "reason": "Cleanest delivery, stops before slip at 38.46."},
    {"source": "C0108", "start": 14.30, "end": 28.90,
     "beat": "SOLUTION", "quote": "...", "reason": "Only take without the false start."}
  ],
  "grade": "warm_cinematic",
  "overlays": [
    {"file": "edit/animations/slot_1/render.mp4", "start_in_output": 0.0, "duration": 5.0}
  ],
  "subtitles": "edit/master.srt",
  "total_duration_s": 87.4
}
```

`grade` is a preset name or a raw ffmpeg filter. `overlays` are rendered animation clips. `subtitles` is optional and applied last.

## Memory: `project.md`

Append one section per session at `<edit>/project.md`:

```markdown
## Session N — YYYY-MM-DD

**Strategy:** one paragraph describing the approach
**Decisions:** take choices, cuts, grades, animations + why
**Reasoning log:** one-line rationale for non-obvious decisions
**Outstanding:** deferred items
```

On startup, if `project.md` exists, summarise the last session in one sentence before asking whether to continue.

## Anti-patterns

These fail regardless of style:

- Hierarchical pre-computed codec formats with USABILITY/tone tags and shot layers — over-engineering; derive from the transcript at decision time.
- Hand-tuned moment-scoring functions — the LLM picks better than any heuristic you will write.
- Whisper SRT or phrase-level output — loses sub-second gap data; always word-level verbatim.
- Running Whisper locally on CPU — slow, and it normalises fillers; use hosted Scribe.
- Burning subtitles into the base before compositing overlays — overlays hide them (Rule 1).
- Single-pass filtergraph with overlays — double re-encodes; extract per segment, then concat.
- Linear animation easing — robotic; always cubic.
- Unverified web fonts — silent fallback to a system face; assert the load before rendering.
- Stock SFX on every transition — tie each effect to a visible event and cap the count.
- Hard audio cuts at segment boundaries — audible pops (Rule 3).
- Typing text centred on the partial string — it slides left as it grows.
- Sequential sub-agents for multiple animations — always parallel.
- Editing before the strategy is confirmed — never.
- Re-transcribing cached sources — immutable outputs of immutable inputs.
- Assuming what kind of video it is — look first, ask second, edit last.
