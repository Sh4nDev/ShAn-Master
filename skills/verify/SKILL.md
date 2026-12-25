---
name: verifying-finished-media
description: Before calling a change to an ffmpeg-skill tool finished, render the same video with the old and new code, let check.py locate the differences, view both with look.py, and feed the tool hostile input. A wrong picture or thinner audio still returns completed and verified true, and whoever called the tool never sees the file. Use after touching anything under scripts/ — above all shared steps in scripts/_common/ — and whenever passing tests are about to be the only proof a video is right.
---

# Checking finished media by actually looking

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The most dangerous failure here is silent: a tool writes a wrong video yet answers `completed` with `verified: true`, and the calling agent never sees the file, so nobody catches it. Green tests do not exclude this. Two deliberate faults planted in `scripts/_common/decision.py` prove the point — picture sitting 4 px too low between its bars, and audio at 128k instead of 192k — and `fit.py` reported `completed` and `verified: true` for both.

So before declaring a change done: produce the file, compare it, look at it. Everything below uses tools already on `main`, with `fit.py` as the example; substitute the tool you changed and the options your change affects. For a bug fix, use the same kind of video the report described.

## 1. Same input, old code and new code

```sh
git fetch origin main
git worktree add --detach /tmp/v/main origin/main
ffmpeg -v error -i demos/footage/ai_talk_en.mp4 -t 3 -c copy /tmp/v/clip.mp4
python3 /tmp/v/main/scripts/fit.py /tmp/v/clip.mp4 --aspect 9:16 --fit pad -o /tmp/v/before.mp4
python3 scripts/fit.py /tmp/v/clip.mp4 --aspect 9:16 --fit pad -o /tmp/v/now.mp4
```

If your branch trails `main`, use `$(git merge-base origin/main HEAD)` in place of `origin/main`; otherwise other people's merges show up as your changes.

## 2. Did only the intended thing change?

```sh
python3 scripts/check.py /tmp/v/now.mp4 --compare /tmp/v/before.mp4 --expect-changed none --expect-audio-changed none
```

- `none` asserts nothing should differ. When something should, give the span in seconds, e.g. `--expect-changed 1-2`.
- A FAIL on `change_scope` or `audio_change_scope` means an unintended change crept in.
- When nothing should have changed, PASS alone is insufficient, because both checks tolerate small differences. Demand `similarity` reading `SSIM 1.0000` and `PSNR identical`, and `audio_change_scope` reading `largest unchanged window None dB`. Any number there is a real, small change: the 128k audio above passed at `-27.2 dB`, and audio merely 1 dB quieter passed at `-19.1 dB`.

## 3. Look at both

```sh
python3 scripts/look.py /tmp/v/before.mp4 --compare /tmp/v/now.mp4 --at 1 -o /tmp/v/sheet.png
```

Before on the left, after on the right. Open the image and state in words what changed and whether that matches your intent.

## 4. Neighbours you did not touch

A change under `scripts/_common/` can shift picture or sound in tools nobody was thinking about. Repeat steps 1–3 for the other consumers — at minimum fit, cut, caption, audio and export.

## 5. Hostile input

```sh
python3 tests/edge_values.py --only fit
```

That feeds every numeric option 0, -1 and a very large value (`.claude/skills/edge-probe/SKILL.md` explains how to read the rows). Then, by hand:

- video with no audio; audio with no picture; odd width or height
- an empty file; a file truncated mid-stream
- a filename containing spaces and Japanese characters
- a timestamp beyond the end of the video
- an output path that already exists; output identical to input

Passing means it either works, or refuses while saying what to do instead. A traceback, a hang, or a modified input file is a failure.

## 6. Report, then clean up

The report lists the commands run, what the comparison said, and what you saw in the picture. Any step skipped is written as "not done" — not silently omitted.

```sh
git worktree remove --force /tmp/v/main
rm -r /tmp/v
```

Leave those files behind and the next run trips over them.
