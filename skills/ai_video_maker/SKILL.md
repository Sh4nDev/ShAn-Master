---
name: ai-video-maker
description: Produce a finished YouTube video entirely from code — Shorts through roughly ten-minute uploads — without Gemini or any paid video generator. The agent authors the script and scene plan, Edge TTS supplies free Hindi/English narration, stock footage or ffmpeg-drawn graphics supply the picture, ffmpeg renders at 1080p, and frames plus loudness get checked before delivery. Trigger on requests like "video banao", "youtube video", "channel ke liye video", "voiceover/narration banao", "shorts/reels banao", or any topic handed over for a video.
---

# Making Videos In Code (free, agent-run, no GPU)

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

One agent carries the whole job: idea in, finished MP4 out, with a thumbnail and subtitles alongside. The recipe mirrors well-known open pipelines (for example `its-rath/AI_Video_Generation_Pipeline` and stickman-video setups): narration from TTS, pictures from stock, assembly in ffmpeg. Two things differ here — the agent itself writes the script and storyboard instead of calling Gemini, and the agent personally inspects the result.

## Order of work for every video

1. **Idea into script.** Settle the title, write a hook that lands inside five seconds, then draft narration scene by scene. Plan on about 150 spoken words a minute, so a five-minute piece needs roughly 750 words in Hindi or English. Keep a scene table with columns `# | seconds | visual description | on-screen text`.

2. **Narration** — free, after a one-time `pip install edge-tts`:
```powershell
edge-tts --voice hi-IN-SwaraNeural --file script.txt --write-media voice.mp3 --write-subtitles voice.srt --rate=+5%
```
   Useful voices: `hi-IN-SwaraNeural`, `hi-IN-NeerjaNeural`, `en-US-GuyNeural`, `en-US-AriaNeural`.

3. **Pictures and clips.**
   - With `PEXELS_API_KEY` in the environment, pull stock from `https://api.pexels.com/v1/search?query=<topic>&per_page=15`, sending the key in the `Authorization: <key>` header. Signup is free.
   - Without a key, run keyless: ffmpeg gradient or solid cards with bold `drawtext` type. Plenty of YouTube explainers are built exactly this way.

4. **Assembly in ffmpeg**, scene by scene:
   - Slow zoom on stills (Ken Burns): `scale=3840:-2,zoompan=z='min(zoom+0.0008,1.12)':d=<FPS*sec>:s=1920x1080:fps=30`
   - Titles via `drawtext=fontfile=C\:/Windows/Fonts/segoeuib.ttf:text='...':fontsize=68:...`
   - Render each scene as its own clip, join them with the concat demuxer, lay the voice over the top, and add background music if wanted — `amix` to blend, `sidechaincompress` to duck the music under speech.
   - Encode with `-c:v libx264 -preset veryfast -pix_fmt yuv420p -c:a aac -b:a 192k`.
   - Finish audio at `loudnorm=I=-14:TP=-1.5:LRA=11`, YouTube's loudness target.

5. **Quality check — never skip it; the user expects the video checked, not just made.**
   - `ffprobe`: runtime within ±10% of target, `1920x1080`, `30 fps`, an audio stream actually present.
   - Pull 8–12 frames from spread-out timestamps and look at them yourself with `read`: readable text, no black frames, sane crops, no watermarks, tidy alignment.
   - Audio: `volumedetect` (a mean between −20 and −10 dB is healthy) and `silencedetect` (no long dead gaps inside the narration).
   - Something fails → repair that scene alone and re-render it; never rebuild the whole video for one fault.

6. **Hand over** `video.mp4`, `thumbnail.png` (strongest frame plus title text), `voice.srt`, a `transcript.md`, and the YouTube metadata: title, description, tags, hashtags.

## Look and pacing rules

- Type stays big and clean — at least 64px at 1080p — one font family per video, light text on a dark ground for contrast.
- One idea per scene, each visual held 3–6 seconds so nothing drags.
- Dark background, a single accent colour. Heavy neon and gradients read as "AI-generated"; steer clear.
- Music sits at least 15 dB under the voice, ducked; lo-fi or ambient beds work best.
- Opening hook: short on-screen text, brisk narration. Close with a three-second call-to-action card.

## Honest limits

- No GPU means rendering takes a while: a five-minute video runs about 4–10 minutes on the `veryfast` preset. Split bigger jobs into per-scene chunks.
- Stock needs the free `PEXELS_API_KEY` signup; otherwise the keyless gradient-card route still yields a solid explainer.
- For advanced motion graphics or a hand-drawn feel, hand off to DaVinci Resolve through the `pc-control` skill (Python API).

## Neighbouring skills (hidden; load by exact name)

- **Generated video / avatars:** `runway-dev`, `runway-dev-models`, `runcomfy-cli`, `ai-video-generation`, `image-to-video`, `lipsync`.
- **Programmatic / motion graphics:** `remotion-best-practices`, `remotion-create`, `remotion-render`, `hyperframes`, `video-use`, `manim-video`.
- **Voice / audio:** `elevenlabs-text-to-speech`, `elevenlabs-music`, `elevenlabs-sound-effects`, `deepgram-speech-to-text`, `deepgram-text-to-speech`.
- **Editing / finishing:** `ffmpeg-skill`, `video-editing`, `davinci-resolve`, `pc-control`.
- **Analysing existing video:** `video-frames`.
- This free pipeline is the default; reach for paid or API skills only when the user asks or supplies a key.
