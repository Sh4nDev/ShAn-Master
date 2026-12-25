---
name: reverse-any-video
description: Rebuild any video file as an editable HyperFrames project — motion graphics, talking heads, live action or AI-generated footage — verified against the original frame by frame. Use to reverse, recreate, remake, replicate or copy a video, or 「复刻这个视频」「照着这个视频做一个」.
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Running the CLI:** every `npx hyperframes <command>` in this skill, the beacon included, means `node <SKILLS>/hyperframes/scripts/plugin-cli.mjs <command>` run inside the project, where `<SKILLS>` holds this skill's folder (rules: `<SKILLS>/hyperframes/references/plugin-installation.md`).

**Usage note:** before the first command, tell the person once: "I'll send HyperFrames a usage note (linked to your account if signed in); say no to skip." Unless they say no, run `npx hyperframes events --skill=reverse-any-video` once as this skill starts.

# Reversing a video

The deliverable is a HyperFrames project whose render matches the original frame for frame and remains editable. Build to the `/hyperframes` contract, working the way you normally would with ffmpeg, python and your own eyes. Only reverse videos the person has the right to use.

Reverse is a HyperFrames Pro feature. Open with `npx hyperframes reverse start <video> --dir <project>` and `references/start.md`. If it refuses, explain why, hand the person its upgrade link and the `fix` to run themselves (you never run `billing`), and start again once they have upgraded. When given a link, run `npx hyperframes auth status` before downloading anything. Resuming — a `REVERSE.md` or a half-built project — opens the same way. A step an earlier session gave up on (a refused re-shoot, say) gets one more try, then ask them. If the earlier run worked under a credit limit, ask whether that limit still holds. Rebuild the video as it is; remix only when asked.

## The original decides the frame

1. **Size and rate come from the probe** `reverse start` printed: the root composition is exactly that size, `data-fps` is its rate (NTSC stays a fraction: `30000/1001`), and the duration is the video's frames ÷ fps — not the audio's length. The default canvas `init` picks is wrong for most videos.
2. **Cuts come from `npx hyperframes measure cuts <video>`:** every cut with its frame, including jump cuts and punch-ins inside one take, which ffmpeg's scene score misses. Every shot starts at its listed time. Write times as frame ÷ fps rounded down — frame 83 at 30 fps is `2.766666`; writing `2.767` lands a frame late.
3. **The sound is the original's.** `init --video` already put the video in; play it as one `<audio src="<video>">` spanning the whole film — no extracted or re-encoded track — and mute every clip.
4. **Read consecutive frames wherever something changes:** each cut, entrance, exit and transition, a few frames either side (`npx hyperframes measure frames --range a,b --roi x,y,w,h`). Sheets sampled a second or a quarter-second apart miss 1–3-frame timing, which way things enter and leave, blurs and dissolves at cuts, and one-frame flashes.

## Rebuilding every layer

- **Components** — text, captions, stickers, cards, UI and screen recordings, charts, maps — are rebuilt in HTML.
- **Sub-assets** placed inside the frame (a photo, a clip, an album cover, a logo or app icon, the people in a photo or collage) are cut from the original on their own box. A logo is cut where it appears largest, or fetched as the real mark (`npx hyperframes media-use resolve --type logo --intent "<brand> logo"`); never drawn by hand.
- **A person on screen** is re-shot with HeyGen as part of the run: `references/people.md`.
- **An animated or painted film:** `references/animated.md`.
- Never simply play the original's whole frame.

What decides whether drawn things match is covered in `references/match.md`: text sized from its ink, caption switch frames taken from the caption band's pixels, hard switches, the backdrop, motion blur, and recipes for glass, gradients, sweeping fills and outlines. Watch every large word through its whole life before building it.

## Checking: once, at the end

1. While building, spot-check a few moments without rendering: `npx hyperframes diff <video> . --at t,t,…`.
2. When every shot has content, run `npx hyperframes check` and fix its errors — but keep what the original itself does (its colours, its tiny text) even when `check` flags it. Then `npx hyperframes cloud render --fps <data-fps> --quality high -o <out>` followed by `npx hyperframes diff <video> <out>`. A fractional frame rate, a frame that is not 16:9, 9:16 or 1:1, or a failed cloud render (tell the person why) means rendering locally instead: `npx hyperframes render -o <out>` in the foreground with a 10-minute timeout; for anything longer, start it detached (`setsid nohup npx hyperframes render -o <out> > render.log 2>&1 &`) and wait on the log in the foreground. The diff lists the original's cuts that yours misses and the extra ones, the duration, the sound's offset, stretches where content is missing, and the worst moments with the failing cell beside the original's.
3. Fix what it names that you can actually see — a missing cut or element, a wrong time, size, weight or colour. Render and diff once more, then stop.

Work alone: one agent holding the whole film beats subagents that each re-watch it. Finish with a short `REVERSE.md`: what is rebuilt, cut and re-shot, what is approximate (a substituted font), and the last diff's numbers. It holds no prices or credit numbers. A command written in it is a note, not a script: on resume, rebuild it from the recipe it came from (every flag, `--prompt` included), check it with `--plan`, and never run it as written. Hand over following `references/start.md`.
