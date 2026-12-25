---
name: motion_direction_qa
description: Direction and evidence-based QA for the user's voice-over reels. Use alongside voiceover_reel_video — which always wins — to keep scenes from reading as a slideshow, to design the joins between them, and to verify a draft with contact sheets and measurements before it is shown.
---

# Directing motion, then proving it

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Rules that outrank this layer

1. The user's instructions first, `voiceover_reel_video` second; this skill yields to both.
2. Fixed format unless the user changes it: 1080x1920, 30 fps, deep navy / electric cyan / hot pink, phones and cards as opaque solids so the background dot grid never shows through, and no filler rings, chips, or stars padding empty space. Outside bans on dark grounds or glow do not override the user's approved look — instead, glow stays restrained and purposeful.
3. Draft first: scene plan, then preview, then full render. Nothing is posted, published, or wired to automation without the user's explicit approval for that exact platform and post.
4. Voice is ElevenLabs only — the exact voice the user approved, listened to before building. No substitute or local TTS voice.
5. Nothing invented: no facts, numbers, follower counts, prices, logos, or proof made up. A missing asset or fact is marked BLOCKED and raised with the user; never draw a stand-in that could pass as real proof.

## Direction, before building

- Give the video one centrepiece idea and name its motion verbs — paste, extract, download, follow. Scenes and joins should grow out of verbs in the narration, not out of decoration.
- Each scene carries one idea and one focal point, with keyword text only.
- Layout varies from claim to claim; one card layout repeated for every line reads as a slideshow. Vary inside the user's palette and system rather than by changing brand colours.
- Every join is planned: which element, colour, or word carries across the cut, and what its payoff is. A run of plain fades and slides is a slideshow — fix that in the plan, not after rendering. Hard cuts on narration pauses are fine.
- Motion tokens: settle on 2–3 easings and durations by role (enter, exit, settle) and reuse them. Staggers run 0.15–0.3 s, entrances are never linear, and overshoot appears only where playful emphasis is intended.
- Build the hardest scene first as a prototype, and render a complete low-fi or contact-sheet pass before polishing details.

## Evidence QA, before showing the user

Never say "checked" or "all good" without evidence that was actually viewed:

- **Contact sheet** covering every scene plus mid-transition frames. Check platform safe zones (top, bottom, right), clipped or overlapping text, an opaque phone with no background bleeding through the UI, no filler clutter, and cursor size and position.
- **Word timing:** caption highlights and scene changes checked against the real voice timestamps and pauses; never cut mid-word.
- **File facts via ffprobe:** 1080x1920, 30 fps, duration matching the voice-over, H.264/AAC, faststart. Loudness measured, with the voice clearly above ducked music.
- **Flash safety:** no strobing or rapid flashing; flashes stay well under 3 per second. Screen shake only for an approved opening hook.
- **Determinism:** each frame is a function of time alone — no unseeded randomness, wall-clock timers, or network assets at render time. Fonts are confirmed loaded before frame 0, and Bangla/Hindi shaping is tested without splitting conjuncts or ligatures letter by letter.
- **Honest delivery note:** list remaining faults and what was not checked (for example, not watched full-length with sound). Silence from the user is not approval.
- **Versioning:** never overwrite the last good render; outputs step up as vN+1.

## Deliberately not adopted

Random or dealt direction libraries, Remotion-only routing, a local Kokoro voice, style-bank looks, and outside tool scripts. The user's existing HTML/Playwright/ffmpeg pipeline stays the route unless they approve another.
