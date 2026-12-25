---
name: motion_morph_broll
description: A single-shape morphing technique for the user's voice-over reels and B-roll cutaways. Use it alongside voiceover_reel_video — which always takes precedence — when a phone, card, or UI element should transform continuously between states on spoken words rather than cutting between static cards.
---

# Morphing B-roll for the user's reels

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Rules that outrank this technique

1. The user's own instructions come first, and `voiceover_reel_video` comes second; anything here yields to both.
2. The format is fixed unless the user changes it: 1080x1920 at **30 fps**, deep navy with electric cyan and hot pink, and the user's handle (<your-handle>) wherever a handle appears. Phones and cards are opaque solids — the background dot grid must never show through them — and empty space stays empty rather than being padded with rings, chips, or stars.
3. Draft before building: show the user a clip-by-clip plan table (in/out points, the narration line, what morphs on which word, the treatment, and why) and build only after they approve it. Posting needs their explicit approval for that exact platform and post.
4. Voice work is ElevenLabs only, in the exact approved voice, and it gets listened to before use.
5. Nothing invented: no made-up numbers, quotes, prices, or results. Illustrative UI takes its labels from the script; real figures appear only when the user provides them.

## How the morph works

- **One shape, no cuts.** Each clip centres on a single phone, card, or pill that persists throughout, changing size, corner radius, and colour between states while its contents swap through a brief blur/fade. This replaces jumping from card to card.
- **A cursor drives it.** A normal-sized cursor, always inside the frame, travels with human-feeling easing, pulses on clicks, and drags where needed. Every change lands on the spoken word or beat that names it; clip-local timing is word time minus the clip's in-point.
- **Restraint in the physics.** Springs may overshoot very slightly; leading and trailing edges can run on marginally different springs so indicators stretch as they move. No bouncy easing, particles, glows on UI chrome, mixed icon stroke weights, or dead air.
- **Text gets its own timing.** Words inside a morphing container enter and exit on their own schedule so old and new copy never overlap. Review mid-morph frames on a contact sheet, not only the settled states, before rendering in full.
- **Choose a treatment per clip, with a reason.** Options: a full-frame cutaway when the line describes something worth seeing (never in the first hook second, never over personal lines); a panel placed in genuinely empty space (never covering the user, the character, or the hero element); or nothing at all. One idea per clip, paced to the speech, one change per beat.
- **Hand over honestly.** Deliver a preview plus a timing list, and say plainly which parts are illustrative.

## Deliberately not adopted

No setup scripts, browser installs, object-separation models, or other downloads, and no execution-policy bypasses — nothing of that kind runs without the user's explicit approval naming the download, its size, and its purpose. The fixed palette, fonts, and 30 fps above stand regardless of any outside defaults.
