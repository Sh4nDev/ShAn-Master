---
name: voiceover_reel_video
description: Full guide to designing and building a voice-over reel video. Use when the user asks for a voice-over reel or Short; scene plan first, then design questions, design system, and motion rules.
---

# Designing and Building a Voice-Over Reel Video

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

This is the complete workflow: how the design gets decided, how every scene is planned, and how the final video is built, rendered, mixed, and checked. Saved as SKILL.md, it can be reused for each new reel.

## 1. The job and its rules

- Input: a voice-over audio file plus a script with rough timestamps.
- Output: one MP4 at 1080×1920 (9:16), 30 fps, H.264 video with AAC audio, exactly as long as the voice-over.
- The scene plan is shown first and approved before anything is built.
- One idea per scene; with fast narration scenes run about 1–4 seconds.
- Scene changes sit in the voice-over's pauses, never mid-sentence.
- One visual style, one palette, one mood across every scene.
- On-screen text is reserved for key words and numbers.
- Music stays soft and never covers the voice.

## 2. Deciding the design

The look is not picked first. Five questions get answered, and the design follows.

**What is the video about?** A tech tool such as a downloader gets a clean product look — phones, browser windows, buttons, cards, progress bars. Food or travel would take warm, real-looking colours; finance, calm and serious ones. Topic decides mood.

**Who watches, and where?** Reels and Shorts viewers scroll fast on a small phone screen, so the picture must read in one glance: big shapes, big text, strong contrast, very little small text. Important elements stay clear of the very top and bottom edges, where the app overlays its own buttons and captions.

**How fast is the voice?** Fast narration needs short scenes and a fresh visual beat every second or two; slow narration allows longer scenes and calmer motion. Measure the pauses in the audio first — scene lengths come from them.

**What does each sentence show?** For every phrase, ask what the viewer would see with the sound off. "Paste the link" means a link drops into a box; "extract" means a button is pressed and a loading ring spins. Eye and ear tell the same story at the same moment.

**What did the user ask for?** The user's own words win: their colours, name, handle, profile photo. Missing details get asked about or left generic — facts like follower counts or a bio are never invented. A page that cannot be opened means asking for a screenshot instead of guessing.

## 3. The design system

**Colour tokens.** Background: deep navy, from very dark blue at the top to slightly lighter indigo at the bottom. Main accent: electric cyan. Second accent: hot pink, for emphasis and warnings. Highlight: yellow, sparingly, for sparkles and question marks. Success: green, for ticks and done states. Text: near white on dark surfaces, near black on light ones. Dark ground because bright accents stand out on it, it feels like tech, and it is easy on the eyes on a phone.

**Type.** Big keywords in a heavy display face (Archivo Black), uppercase, with a thick coloured drop shadow. Everything else in a clean sans (DM Sans), mostly bold. Only fonts installed on the rendering machine may be used, and other scripts — Bengali, for example — get tested before being promised on screen.

**Shapes and surfaces.** Phones, browser windows, cards, and chips drawn with HTML, CSS, and SVG icons; rounded corners everywhere, soft large shadows, a faint accent-coloured glow. Real brand logos are not reproduced — platforms appear as coloured name chips in approximate brand colours.

**Background.** Three large blurred colour blobs — blue, cyan, pink — drift slowly, with a dot grid moving behind the content. They sit behind every scene so the whole video feels like one world.

**Text rules.** A few words per scene at most (RUKO, PASTE, EXTRACT, QUALITY, AUDIO, DONE). Text pops in at the scene's start, a moment after the change. Text never sits over busy areas without a shadow or a solid shape behind it.

## 4. Motion rules

- Every scene carries a slow camera move: a gentle zoom of roughly 5–12 percent, sometimes with a small pan.
- Elements pop in with an overshoot curve (ease-out-back) and slide up with a smooth ease-out.
- Scenes open with a short fade and small upward slide, about a quarter of a second; the video ends fading to dark.
- Small actions tell the story: a cursor travels to a button, a ring pulses on the thing to click, text types letter by letter, a bar fills, confetti falls on success.
- Screen shake is allowed only for the opening hook.
- Nothing moves all at once: stagger elements by about 0.15–0.3 seconds so the eye can follow.

## 5. Planning the scenes

1. Measure the voice-over length with ffprobe.
2. Run ffmpeg `silencedetect` and list every pause. Script timestamps are only a guide; real pauses decide scene changes.
3. Split the script into scenes, one idea each — fast narration gives 1–3 second scenes.
4. For each scene record number, start and end time, length, narration words, the visual, and the on-screen keyword or none.
5. Keep the plan in a table or spreadsheet and show it to the user.
6. Ask about optional extras before building: website name or URL, captions, logos, end card.
7. Wait for approval. No rendering before it.

## 6. Building the scenes

- One HTML page holds all scenes; a list of scene start times controls timing.
- A single function, `render(t)`, draws the exact picture for time t in seconds. The same time always gives the same picture, so frames render in any order and in parallel.
- Each scene builds its elements once, then updates them by time since the scene started.
- Shared helpers carry the motion: pop (overshoot), rise (slide up), typeText (letter by letter), sparkles, confetti.
- Icons are inline SVG; phones, browsers, cards, and chips are plain HTML with CSS.
- User images such as a profile photo are cropped to a circle with Pillow and loaded as local files.
- Preview before committing: render a few frames from every scene onto a contact sheet and inspect them. Fix cropped text, overlaps, and wrong zoom before the full render.

## 7. Rendering

- Tools: Playwright with headless Chromium for screenshots, ffmpeg for encoding.
- Each frame is a screenshot of the page at frame/30 seconds, piped as JPEG straight into ffmpeg.
- Encoding: libx264, crf 18, preset veryfast, yuv420p, 30 fps.
- For speed, split frames into two or more equal chunks, render them simultaneously, then join with ffmpeg concat in copy mode — no re-encoding.
- To change one scene, re-render only its frame range and rejoin. Keep chunk boundaries at scene cuts where possible.

## 8. Music and the audio mix

- Music is synthesised in Python with numpy and written as WAV.
- Style: soft lo-fi at 96 BPM — a pad, a bass note per bar, a light arpeggio, a quiet kick on beats one and three, a small hi-hat on the offbeats.
- Chords loop slowly through four, for example A minor, F, C, G.
- Music fades in over about two seconds and out over the last two.
- The voice-over is converted to stereo and used as the sidechain; ffmpeg `sidechaincompress` lowers the music whenever the voice speaks.
- Music volume sits at 0.2 before ducking. Check with `volumedetect` — the voice must be clearly louder.
- A limiter keeps the final mix below clipping.
- The final file uses AAC at 192 kbps with the moov atom at the front (faststart), so it plays immediately on phones.

## 9. Checks before delivery

- Inspect key frames from every scene on a contact sheet.
- Confirm final duration equals voice-over duration to the hundredth of a second.
- Confirm width, height, frame rate, and codecs with ffprobe.
- Confirm music level with `volumedetect`, with and without the voice.
- Re-inspect the end card and every changed scene after each re-render.
- State honestly what was not checked — for example, not watching the whole video in real time, or not checking every cut against the audio by ear.

## 10. Limits to tell the user

- Real brand logos are not reproduced; platforms appear as coloured name chips.
- A page that blocks automated access, such as an Instagram profile, cannot be read. Ask for a screenshot and use only what it shows; never invent follower counts, bios, or names.
- Bengali and other scripts need an installed font that supports them; check before putting them on screen.
- The visuals are programmatic motion graphics — not filmed footage, not AI-generated video clips.
- The music is simple synthesised music; for a branded or richer track, the user can supply a file.

## 11. Quick checklist

1. Measure the audio and find the pauses.
2. Plan the scenes and show the table.
3. Get approval and settle the optional questions.
4. Build the page and preview frames.
5. Render in parallel and join.
6. Make the music and mix with ducking.
7. Verify length, size, levels, and key frames.
8. Deliver the file, saying plainly what was and was not checked.
