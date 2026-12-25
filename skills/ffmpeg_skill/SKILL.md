---
name: ffmpeg-skill
description: 'Edit video and audio locally with FFmpeg from plain-language requests: cut, trim, join, resize/reframe (9:16, 1:1), change speed, captions and subtitles (SRT/ASS, animated, karaoke), logos and text overlays, lower-thirds and titles, silence removal, multicam and external-mic sync, loudness normalisation, HDR/Dolby Vision to SDR, LUTs, background music with ducking, platform exports (YouTube, Reels, TikTok, X), compliance checks, scene detection and highlight reels, contact sheets for inspecting results, and whole-edit project files. Use it whenever a video or audio file (mp4, mov, mkv, wav, m4a), footage, a clip, captions, subtitles, a reel or short, YouTube/Instagram/TikTok delivery, LUFS, sync, transcoding or ffmpeg is mentioned, or something must become "60 seconds", "vertical", "louder" or "captioned" — even if "edit" is never said. Python 3.10+ standard library only (3.9 deprecated), no cloud, no API keys.'
metadata:
  opencode/autoinvoke: true
---

# ffmpeg-skill

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The scripts sit in `scripts/` beside this file; run them as `python3 <skill-dir>/scripts/<name>.py`, with delivery templates in `templates/`. This file alone is enough to do a job: the table below routes the request, and `--help` on the script you are about to run is the cheapest complete flag list. A reference file costs as much as this one, so open one only for a question you actually have — `references/scripts.md` (every flag of all 42 scripts), `references/devices.md` (iPhone HDR, GoPro, DJI, screen recordings, Zoom), `references/gotchas.md` (the long form of the one-line rules at the end). Over MCP, `tools/list` shows only the core 12 by default; the other 30 from this table remain callable by name through `tools/call`, described by `contract --json`; set `FFMPEG_SKILL_MCP_FULL=1` for all 42.

Flags shared by every script: `--dry-run`; `--json` (output path, its probe, the commands run); `--json-brief` (status/output/verified plus a `summary` — prefer it on writing steps); `--fast` (preview quality); `--progress` (percent/ETA); `--timeout SECONDS` (`kind: timeout`, default 1800); `--overwrite` (step 7); `--plan FILE` (a dry run that `render.py FILE` executes later, refusing if an input changed). Re-encoding tools additionally take `--hw` (Apple Silicon GPU for big files; `FFMPEG_SKILL_HW=1` makes it the default, not for export), `--codec h264|hevc|av1|prores` and `--quality N`. Unset, SDR encodes x264 (`cut.py --keep-hevc` keeps an HEVC source HEVC) and HDR x265 Main10; `prores` needs `-o NAME.mov`, and `h264` refuses HDR (run `color.py --to-sdr` first).

Under `--dry-run`, writing tools run nothing. Measuring tools (`probe`, `check`, `sync`, `multicam`, `scenes`, `cropdetect`, `report`, `silence`, `loudness`, `stabilize`, and `overlay` for a multi-line `--text` on FFmpeg 8.0–8.1.0) may still invoke ffmpeg/ffprobe while skipping artifacts and side files (`--edl`, `--sheet`, a generated `.ass`); `verify` ignores the flag. Per tool, see `contract --json` `dry_run`.

## Workflow, in order

0. **Environment, only on failure.** Never open a job with `doctor`: a broken machine surfaces as `kind: missing_tool` or an ffmpeg error naming the filter or encoder. Run `python3 <skill-dir>/scripts/_contract.py doctor` (or `npx ffmpeg-skill doctor`) after such a failure, or when asked what the machine can do; read `ok`/`usable` and report the missing capability. The `contract --json` tool schema serves a *planning* agent, not this workflow.
1. **Probe what you plan from.** Run `probe.py` on each input you plan from — duration, fps, resolution, codecs, channels, `variable_frame_rate_suspected` — and whenever the user asks about a file. No separate probe before every edit: each writing tool's `--json` already carries its input and a probe of the output. Plan from real numbers, never assumptions.
2. **Prefer lossless.** Where a request needs no re-encode — plain keyframe cuts, remuxing, audio-only changes — do not re-encode. `cut.py` and `loudness.py` stream-copy video by default; `--accurate` on `cut.py` is only for frame-exact cuts.
3. **Plan with `--dry-run --json`, then execute.** For any number in the plan, trust `--json` over a dry run's summary line (a dimension there can be a placeholder). Use it before long encodes and to report facts. Never aim `-o` at a file you did not create in this job unless the user asked for it replaced; pass `--overwrite` only then.
4. **Chain sensibly.** A delivery request with no other editing is one template run (`render.py --template NAME INPUT`), not a hand-built chain. Otherwise: colour (HDR→SDR / LUT) → cut → join → silence → fit → caption/overlay → sync → audio → loudness → export. Frame changes come before captions so text is sized for the final frame. Re-encode as rarely as possible: intermediates at CRF 18, `export.py` last. **Three or more steps means `render.py` with a project.json.**
5. **Check the deliverable.** Before reporting, run `check.py OUTPUT --platform X` for the named destination (a template run already does). Format rows — codec, pixel format, size, true peak, colour tags, VFR — are safe to fix. Judgement rows change content: duration (cutting loses material), aspect (cropping loses edges), fps (dropping motion), loudness (ambience must not be boosted). Fix those only when the request implies the answer; otherwise state the choice and its cost. Mention WARNs; do not chase them.
6. **Verify the output.** Confirm duration, resolution, fps and audio match the request, from the writing tool's `--json`/`--json-brief` probe or `probe.py`, and report those numbers ("final.mp4: 59.98 s, 1080x1920, 30 fps, AAC stereo"). A step counts as done only when the script exited 0 and the output probes as expected; a non-zero exit, a missing or empty file, or a probe contradicting the request is a failure, reported with the script's error message.
7. **Keep the user's originals.** Never overwrite the source; write new files beside the input or where asked. An existing output path is refused (`kind: input`); `--overwrite` is the one way to say "yes, replace it".
8. **Look at the picture.** Whenever the picture changed — captions, overlays, graphics, crop/pad, resize, colour, transitions, a `join.py` scaling a clip to the first clip's frame, `color.py --to-sdr` — run `look.py OUTPUT --tiles 3x2` (or `--at T` for one frame; 4x3 for whole-clip layout) and view the PNG. The job is not finished until `Look:` names that PNG; a probe cannot see a caption on a face. Audio-only jobs report `Look: not needed`. What to look for splits as `check.py`'s rows do in step 5:
   - **Mechanical — this skill verifies and reports it:** the specified text or logo at the specified position, subtitles at the specified timestamps, even dimensions. Letterboxing from `fit.py --fit pad` is that mode's *correct* result, never a defect.
   - **Judgement — report it, never silently pass or fail:** a subject or face cut off, text over a face, washed-out colours, a transition landing. These require deciding what the subject *is*, which is the calling agent's call; say what you see in one line and let them judge.
   With no vision capability, write `Look: PATH (pixels not inspected; agent has no image view)` — never claim a picture was inspected when it was not, and do not stall for a capability that is absent.

## Before running anything: ask versus assume

Ask a short question only when the answer materially changes the output and the request does not imply it. When several things are open at once — a vague "make it for social media" leaves destination, aspect, length and captions open — do not ask one per turn: propose one bundle with your defaults and let the user change any part ("Reels: 9:16 padded, 60 s, -14 LUFS, no captions — OK?"). One question, one answer, then the run. Never ask what `probe.py` can tell you.

- **Destination** settles aspect, length limit, loudness and codec; "for Reels" answers all four and names a template. No destination and a plain cut or caption: keep the source format and say so. "Export", "post" or "deliver" means ask where.
- **Duration** ("make it 60 s") with no method: speed up for changes up to 1.5×, trim otherwise, and say which. Ask when the content is a talk — trimming loses words — and the change is large.
- **Captions** with no text source: `--transcribe` if a local engine exists, else ask for the text or a timed file. Never invent dialogue.
- **Fonts and brand:** a mentioned brand, colours or "our font" means asking for or creating `brand.json` once and reusing it.
- **CJK / non-Latin text:** let the tool pick the font by script (`--font` turns that off); `--lang ja|ko` for Han-only text. `doctor --json` `.fonts.scripts` says what renders here. Tofu is a failed job.
- **Crop position** for `--fit crop`: centre by default, but where the request or source names an off-centre subject ("keep the product on the right", someone visibly off-centre in the sheet), use `--crop-x`/`--crop-y` (0=left/top, 1=right/bottom) instead of guessing centre, or ask which edge to keep.
- Anything else — transition type, caption style: pick the conventional default, say what you picked, offer the alternative in one line.

## What this skill decides, and what it does not

This skill cuts, joins, measures, syncs, exports and checks files. It executes an edit; it does not decide one. These belong to the human, the calling agent or another skill:

- **Which cut is right, whether a deliverable is approvable** — this skill measures and reports (`check.py`'s PASS/WARN/FAIL, `cut.py`'s duration error); the user or production agent decides what ships.
- **What makes a highlight interesting** — `scenes.py --highlights` ranks by a measured proxy (audio energy, duration): candidates, not a verdict.
- **Thumbnail or cover composition** — a design decision, not measurement.
- **What a video is *about*** — no vision here beyond `look.py` contact sheets, which are for the calling agent's eyes, not this skill's interpretation.
- **What looks good** — "apply this LUT" or "correct exposure by +0.3 stops" (`color.py`) is mechanical; "grade this scene to look cinematic" belongs to a colour-grading skill ([`color-grading-skill`](https://github.com/kajisho5/color-grading-skill)) that decides parameters, then calls `color.py`.
- **Caption wording** — cue text is burned as written. Too long for the frame means a smaller size, `--max-lines`, or the user's own edit; never rewrite, shorten or paraphrase it, even when asked to "make it fit" — say so and offer `--max-lines 1` at a smaller size.
- **Picking an unnamed subject or region** — "crop to x=200,y=0" is mechanical once the box is known; "crop to keep the speaker in frame" requires deciding *what* the speaker is, a judgement for the calling agent from a `look.py` sheet.

The line: identical input plus identical explicit parameters always yielding the same verifiable output belongs here; anything resting on taste, understanding, or what looks or sounds good belongs to whoever makes that judgement.

If a request needs an FFmpeg feature none of the 42 scripts expose, say so and name the closest built-in option. Never guess a raw `ffmpeg`/`ffprobe` invocation outside `scripts/*.py` — it bypasses every guarantee this skill makes, so it is never a fallback.

## Request → script

This table and `doctor --json`'s `tools` list are the source of truth for what exists: name only a script seen in one of them (there is no `doctor.py`, no `trim.py`, no `subtitle.py`).

Timestamp flags (`--start`, `--end`, `--at`, `--from`, `--duration`, `--offset`, and times in cue and chapter files) accept seconds, `mm:ss(.fff)`, `hh:mm:ss(.fff)` or SMPTE `hh:mm:ss:ff` with `@fps` (`00:01:02:15@29.97`) — paste an NLE cue sheet as-is. Length flags (`--min-silence`, `--margin`, `--fade`) are plain seconds.

| User says | Do |
|-----------|----|
| "cut from 1:20 to 2:05", "trim the first 10 s" | `cut.py input.mp4 --start 1:20 --end 2:05` |
| "keep only these parts", "remove the middle" | `cut.py input.mp4 --segments 0-1:00,1:30-2:00` |
| "make it exactly 60 seconds" | `fit.py input.mp4 --duration 60` (speed) or `--method trim` |
| "cut this and make it HEVC / AV1 / ProRes" (output codec named) | `cut.py input.mp4 --start 0:10 --end 0:40 --codec hevc` (ProRes needs `-o NAME.mov`) |
| "cut out the pauses", "jump cuts" | `silence.py input.mp4 [--threshold -40 --min-silence 0.8]` |
| "cut the ums and uhs", "remove the filler words" | `silence.py input.mp4 --filler --words words.json` (measured word timings; `--transcribe` makes them) |
| "don't cut inside a sentence, just the real pauses" | `silence.py input.mp4 --speech-aware` — a breath under `--min-silence` inside a sentence is kept, only sentence-boundary pauses cut; composes with `--filler` into one list |
| "a 60 s highlight from this hour" | `scenes.py long.mp4 --highlights 6 --target 60 --edl picks.txt` → `cut.py --segments` |
| "cut on the beat", "edit it to the music" | `scenes.py track.mp4 --beats --json > beats.json`, then `cut.py input.mp4 --segments ... --snap beats --snap-source beats.json` (`--snap-source` carries the measured grid over) |
| "speed up here, slow-mo there" (known segments) | `speedramp.py action.mp4 --segment 0-3:1.0 --segment 3-4:0.25 --segment 4-8:2.0` |
| "hold on this frame", "freeze the last frame" | `freeze.py clip.mp4 --hold 2` |
| "smooth slow motion", "half speed but fluid" | `fit.py input.mp4 --duration 2x --smooth interpolate` (slow) or `--smooth blend` |
| "reverse this clip" | `reverse.py input.mp4` |
| "loop this clip to fill 30 seconds" | `loop.py bg_loop.mp4 --duration 30` |
| "make it vertical / 9:16 / square" | `fit.py input.mp4 --aspect 9:16 --fit pad` (or `--fit crop`; `--pad-fill blur` for blurred bars) |
| "resize to a height/width" | `fit.py input.mp4 --height 1080` (or `--width`, or both for an exact frame) |
| "crop to this exact box" (known x/y/w/h) | `crop.py input.mp4 --x 100 --y 0 --width 1080 --height 1920` |
| "blurred background instead of black bars" | `fit.py input.mp4 --aspect 9:16 --fit blur` (whole picture kept, borders a blurred, darkened copy) |
| "rotate 90 degrees", "mirror it" | `fit.py input.mp4 --rotate 90` / `fit.py input.mp4 --flip h` |
| "the horizon is tilted" (known degrees) | `straighten.py tilted.mp4 --degrees -2.5` |
| "flat view out of this 360 video" (known yaw/pitch/fov) | `sphere.py insta360.mp4 --yaw 90 --pitch 0 --h-fov 100 --v-fov 70` |
| "this old footage is interlaced" | `deinterlace.py input.mp4` |
| "it's grainy/noisy, clean it up" | `denoise.py input.mp4 --strength medium` |
| "blur/pixelate this face/plate" (known box) | `redact.py input.mp4 --x 820 --y 140 --width 240 --height 240 --mode pixelate` |
| "remove this fixed logo" (known box) | `redact.py input.mp4 --x 40 --y 20 --width 180 --height 60 --mode delogo` |
| "stabilize this shaky footage" | `stabilize.py input.mp4` |
| "are there black bars on this?" | `cropdetect.py input.mp4` |
| "iPhone Dolby Vision clip looks wrong" | `color.py clip.mov --to-sdr` or `--strip-dovi` (keep HDR, drop the DV layer) |
| "the colours look washed out / iPhone HDR" | `color.py input.mov --to-sdr` (probe shows `hdr: true`) |
| "apply this LUT", "convert the S-Log footage" | `color.py input.mp4 --lut grade.cube [--lut-strength 0.7]` |
| "the colours are tagged wrong" | `color.py input.mp4 --retag bt709` (stream copy; re-encodes only if the copy can't carry it — see `reencoded`) |
| "brighten it / punch up contrast / fix white balance" | `color.py input.mp4 --correct --exposure 0.3 --contrast 1.1 --saturation 1.05 --temperature 5600 --tint -0.05` |
| "add subtitles from this SRT", "burn in captions" | `caption.py input.mp4 --srt subs.srt` |
| "caption it with these lines" (text with times) | `caption.py input.mp4 --text cues.txt` |
| "keep the subtitles toggleable", "mux in an SRT" | `caption.py input.mp4 --srt subs.srt --mode mux`; repeat `--srt file:lang` for several languages, `.mkv` for more than two |
| "the captions are tiny / three lines on a Short", "don't chop the sentence" | `caption.py` shrinks the size until the cue fits `--max-lines` before splitting it (`--fit-size off` keeps `--size` and splits instead, `--min-size` the floor). Keep the template's `--max-lines` (2 on a vertical) and let the size drop; raising it to dodge a shrink stacks two words per line. A word still wider than the column at the floor is sliced at the edge (hyphen preferred), never rewritten, automatic; `broken_inside_word` in the JSON counts it |
| "transcribe it and caption it" | `caption.py input.mp4 --transcribe --animate pop --karaoke` (Parakeet/whisper; else `--text`) |
| "TikTok-style captions with the words popping" | `caption.py input.mp4 --text cues.txt --animate pop --karaoke` |
| "our logo top-right", "a watermark" | `overlay.py input.mp4 --image logo.png --position top-right --scale 200` |
| "a title for the first 4 seconds" | `overlay.py input.mp4 --text "Title" --position top --start 0 --end 4 --fade 0.4` |
| "webcam clip in the corner", "picture-in-picture" | `overlay.py input.mp4 --video webcam.mp4 --position bottom-right --scale 480` |
| "remove the green screen" | `overlay.py bg.mp4 --video greenscreen.mp4 --chromakey 0x00ff00` |
| "a lower third with my name", "countdown intro", "progress bar" | `graphics.py input.mp4 --template lower-third --name "..." --title "..." --start 2 --end 8` |
| "a sticker", "a hook card for the first 3 s", "meme text" | `graphics.py input.mp4 --template sticker --text "NEW" --platform tiktok` / `--template hook --title "..." --duration 3` / `--template meme --top "..." --bottom "..."` |
| "use our brand fonts/colours/logo" | `--brand brand.json` on caption/overlay/graphics, or `"brand"` in project.json |
| "sync the lav mic", "line up two cameras" | `sync.py camera.mp4 mic.wav --replace-audio` / `sync.py camA.mp4 camB.mp4 --trim-second`; a third+ recorder is another positional (`sync.py ref.mp4 mic.wav cam2.mp4`), one offsets JSON |
| "fix the audio levels", "normalise to -14 LUFS" | `loudness.py input.mp4` (`-I -16 --tp -1.5` podcast, `-I -23` broadcast; `--lra N` for the range) |
| "clean up the audio", "remove the hiss" | `audio.py input.mp4 --voice` (speech; `--voice light\|medium\|strong`) or `--denoise` |
| "add background music under the talking" | `audio.py input.mp4 --music bed.mp3 --duck --fade-out 3` (`--effects sfx.wav` adds a third bed, never ducked; project levels: `audio.stems`) |
| "make the music duck harder / come back faster" | add `--duck-amount 18 --duck-threshold -30 --duck-release 250` (`--duck-attack` too) |
| "the mix sounds narrow", "wider stereo" | `audio.py band.wav --stereo-widen 0.5` (needs a real stereo source; 5.1 needs `--downmix`) |
| "convert the 5.1 to stereo" | `audio.py input.mov --downmix` |
| "swap in the narration track" | `audio.py input.mp4 --replace narration.wav` |
| "pull the audio out", "give me the sound as WAV" | `audio.py input.mp4 -o input.wav` (an audio extension drops the picture; `--audio-stream 1` picks a track) |
| "compress the voice", "limit the peaks", "gate the room noise" | `audio.py input.mp4 --compress --comp-threshold -20 --comp-ratio 4` / `--limit --limit-ceiling -1` / `--gate --gate-threshold -45` |
| "the audio drifts out of sync over the hour" | `sync.py camera.mp4 recorder.wav --fix-drift --replace-audio` |
| "turn this podcast into a video", "audiogram" | `render.py --template audiogram ep.m4a --image cover.png` — waveform over a still or colour plate; nothing is fetched |
| "make this a TikTok / Reel / Short / YouTube / X / LinkedIn / podcast" | `render.py --template tiktok\|reels\|shorts\|youtube-shorts\|youtube\|x\|linkedin\|facebook\|podcast input.mp4 [--cues cues.txt] [--title "..."]` — frame, captions, loudness, export, check in one command (`--list-templates`; `--write-project` to edit first) |
| "post it everywhere", "one edit for every platform" | `render.py --template all input.mp4 --cues cues.txt` (or a comma list) → one file per destination plus `<name>_pack.md` (`report.py --pack` renders the HTML) |
| "export for YouTube / Reels / X", "a ProRes master" | `export.py input.mp4 --preset youtube\|reels\|tiktok\|shorts\|linkedin\|facebook\|x\|prores\|h265` (`--normalize` hits the loudness spec in the same call; `youtube-hdr` keeps HDR, `youtube-av1` writes AV1) |
| "make a GIF preview" | `export.py input.mp4 --preset gif` |
| "a small proxy / cheap preview file" | `proxy.py input.mp4 [--width 640 --no-audio]` — not a delivery preset (that is `export.py`) |
| "is this OK to upload?" | `check.py final.mp4 --platform reels` |
| "a podcast episode with chapters" | `loudness.py ep.wav -I -16 --tp -1.5` → `metadata.py ep.m4a --chapters chapters.txt` → `check.py ep.m4a --platform podcast` (chapters and channels rows) |
| "send me a summary of what you did" | `report.py --before raw.mov --after final.mp4 --platform youtube -o report.html` |
| "turn this image into a clip", "title card" | `insert.py title.png --duration 3` |
| "slow zoom on a photo", "Ken Burns" | `insert.py photo.jpg --duration 6 --zoom in --pan right --width 1920 --height 1080` |
| "make a blank/colour background clip" | `background.py -o bg.mp4 --duration 3 --width 1920 --height 1080 --color 0x101010` |
| "turn these numbered frames into a video" | `sequence.py --dir frames --pattern "frame_%04d.png" --fps 24` |
| "waveform/spectrum video for this track" | `waveform.py podcast.wav -o waveform.mp4` |
| "add black at the start" | `pad.py clip.mp4 --start 1.5` |
| "cut to the product shot 0:12-0:16", "B-roll over this bit" | `broll.py talk.mp4 --insert product.mp4 --at 12 --end 16` (repeat `--insert/--at`; `--audio b\|mix`) |
| "add chapters", "chapter markers for YouTube" | `metadata.py episode.mp4 --chapters chapters.txt` (`TIME TITLE` per line; streams copied; in a project: `"chapters"`). `--auto-chapters` proposes them from measured pauses/scene cuts (`Chapter N`) |
| "set the title / artist / comment" | `metadata.py episode.mp4 --title "Episode 12" --artist "Studio"` |
| "put these videos in a 4x2 grid" | `grid.py t1.mp4 ... t8.mp4 --cols 4 --rows 2` |
| "stitch these clips", "add a crossfade" | `join.py a.mp4 b.mp4 c.mp4 --transition fade --duration 0.5` (TTS: `--list parts.txt`, `--on-missing skip`, `--on-silent fail`) |
| "several changes to one edit", 3+ steps | `render.py --init project.json`, edit, `render.py project.json` |
| "I changed one stage, don't redo the rest" | `render.py project.json --cache DIR` — identical stages reused (`--from STAGE` starts there) |
| "open it in Premiere / Resolve / Final Cut" | `render.py project.json --export-timeline edit.fcpxml\|.edl\|.otio` — renders nothing; read `not_exported`; no project? `--write-project` |
| "do this to every file in the folder", "use all the cores" | `batch.py FOLDER --recipe batch.json --jobs auto` (steps or a render project; cached) |
| "three cameras, cut between them" | `multicam.py camA.mp4 camB.mp4 camC.mp4 --switch "0-20:0,20-40:1,40-60:2"` (manual) or `--switch energy` (`--min-shot`); `--edl` = cut list; editor: `--write-project p.json` → `--export-timeline` |
| "what's in this file", "how long is it" | `probe.py input.mp4` |
| "show me what it looks like", "are the captions readable" | `look.py output.mp4 --tiles 3x2`, then view the PNG |
| "what would you run?", "don't render yet" | any script with `--dry-run` |
| "which shots are static vs moving", "volume peaks per second", "is this speech or music" | `scenes.py input.mp4 --shots` (static/pan/motion per shot, measured flow) / `--audio-peaks` (dBFS list) / `--speech` (a speech-vs-music ratio, not a classification) — combine, or alone |
| "where does the subject move, so I can crop it myself" | `cropdetect.py input.mp4 --motion-centre` — motion centroid per second, report-only; the calling agent picks the crop |
| "does it look like Log / S-Log?" | `probe.py clip.mp4 --analyze` (`looks_like_log`) then `color.py --lut` |
| "test the tool on my real files" | `verify.py ~/Footage --report verify.md` |
| "show me progress", "quick preview first" | any encoding script with `--progress` and/or `--fast` |
| "it's a phone video with variable frame rate" | nothing extra: re-encodes conform VFR to constant fps; `fit.py --fps 30` picks the rate |

## Audio-only files

Audio is a first-class input. `probe`, `cut`, `silence`, `loudness`, `audio`, `sync`, `check --platform podcast` and `render --template podcast` accept WAV, FLAC, MP3, M4A/AAC, OGG and Opus, with the output extension picking the format. Scripts needing a picture (`fit`, `caption`, `overlay`, `graphics`, `color`, `export`, `scenes`, `look`) refuse audio with "input has no video stream" — do not force a video wrapper. Recipes: `references/gotchas.md#audio-only-files`.

## Report format

Reply in the language the request is written in; subtitles in another language are still reported in the request's language. Keep the labels (`Done:`, `Steps:`, `Check:`, `Look:`, `Notes:`) in English and everything else in the user's language. Never drift because a job was short or failed — not even for a one-line "file does not exist". A mid-conversation switch follows the user's latest message.

Finish every job in this shape, numbers from `--json` or `probe.py`/`check.py`, not memory:

```
Done: final.mp4 — 59.98 s, 1080x1920, 30 fps, H.264, AAC stereo, -14.1 LUFS
Steps: cut 0:12-1:12 (lossless) -> fit 9:16 crop -> captions (pop, karaoke) -> loudness -14 -> export reels
Check: reels — all 12 checks pass (verified: true)
Look: final_sheet.png (captions inside the safe area, logo top-right)
Notes: source was VFR, conformed to 30 fps; audio was mono, made stereo
```

The same five lines for a Japanese request:

```
Done: final.mp4 — 59.98 秒、1080x1920、30 fps、H.264、AAC ステレオ、-14.1 LUFS
Steps: 0:12-1:12 をカット（無劣化）-> 9:16 にクロップ -> 字幕（ポップ、カラオケ）-> ラウドネス -14 -> Reels 書き出し
Check: reels — 12 項目すべて合格（verified: true）
Look: final_sheet.png（字幕はセーフエリア内、ロゴは右上）
Notes: 元は VFR だったので 30 fps に揃えた。音声はモノラルだったのでステレオにした
```

Keep it to those five lines plus anything the user must decide. Never report success without the output probe; never describe a fix you did not run.

When a step fails, `Done:` becomes `Failed:` and the rest stays honest:

```
Failed: color.py --lut grade.cube exited 1 — ffmpeg: "Unable to parse LUT file" (the .cube is not a valid LUT)
Steps: probe -> color (failed); nothing written
Check: nothing to verify
Look: not needed
Notes: send a valid .cube, or say if you want the clip left as is
```

Those filler lines are sentences, not labels: the same report in Japanese ends `Check: 検証するものなし` / `Look: 不要`.

A refusal uses the same shape: `Failed:` names what was refused and why, `Steps:` lists what did run, `Look: not needed`. A partial result is `Done:` with the shortfall in `Notes:`; a refusal that still delivers something is `Failed:` — never a third label like `Done (partially):`. Quote a failure's `error.hint` in `Notes:`.

A failure's `--json` is `status: failed` plus `error.kind` and `error.message`; quote the message, never paraphrase it.

## Things that look right but are wrong

One line each; open the linked `references/gotchas.md` section when the job sits in that area.

- HDR (iPhone, HDR10) pushed through an SDR path goes flat; the scripts preserve HDR. `hdr: true` is a real PQ/HLG/DV signal; `bt2020_or_hdr: true` also covers BT.2020 SDR. → [#hdr-and-colour](references/gotchas.md#hdr-and-colour)
- Log footage (S-Log/V-Log/C-Log) is tagged SDR and looks grey: `probe.py --analyze`, then `color.py --lut` first. → [#log-footage](references/gotchas.md#log-footage)
- A `-c copy` cut can start on a wrong or frozen frame; `cut.py` re-encodes past a 0.5 s snap, so respect it; `--edit-list` hides an .mp4's pre-roll. → [#keyframe-cuts](references/gotchas.md#keyframe-cuts)
- VFR phone and screen clips: re-encodes go CFR; `cut.py` re-encodes (`--vfr-guard sampled` limits that to measured VFR); odd rates take `fit.py --fps`. → [#variable-frame-rate](references/gotchas.md#variable-frame-rate)
- Sync/multicam `confidence` under 0.3, or a huge offset, is suspect — check every camera. These align audio, never lip sync. → [#sync-multicam-and-drift](references/gotchas.md#sync-multicam-and-drift)
- "Normalised" audio can still clip, so check true peak; ambience at -40 LUFS or below must never be raised to a speech target. → [#loudness-and-ambience](references/gotchas.md#loudness-and-ambience)
- Captions burned before a crop or resize land off-frame; burned small then upscaled by `export.py`, they come out soft. → [#captions-fonts-and-text-order](references/gotchas.md#captions-fonts-and-text-order)
- Colour emoji need `--emoji-assets DIR` (a PNG per glyph); without it they render monochrome, and that is reported. → [#emoji](references/gotchas.md#emoji)
- Non-Latin text picks a font by script (`graphics.py` shapes Devanagari, Bengali, Tamil and Thai via libass; drawtext cannot); no font means a failed job. → [#fonts-by-script](references/gotchas.md#fonts-by-script)
- `--fit crop` from 16:9 to 9:16 throws away 70% of the width; "60 seconds" by speed and by trim are different answers — say which, and why. → [#reframing-fps-and-duration](references/gotchas.md#reframing-fps-and-duration)
- TikTok and Reels cover the bottom fifth and right column with their own UI; templates keep text out of those zones, and `look.py --safe tiktok` shows them. → [#platform-safe-zones](references/gotchas.md#platform-safe-zones)
- `scenes.py --highlights` ranks by loudness (or duration), never meaning: check the sheet before trusting its picks. → [#highlights](references/gotchas.md#highlights)
- CPU re-encodes use x264 `medium`; chain 3+ steps in one `render.py` project. → [#chaining-and-speed](references/gotchas.md#chaining-and-speed)
