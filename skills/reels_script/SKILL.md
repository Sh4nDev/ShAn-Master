---
name: reels-script
description: >-
  Writes an Instagram Reels script — native, sound-off-first short video shaped for
  Instagram's discovery engine, built on a 3-second hook, watch-through, and sends
  (DM shares). Use when asked for a "Reels script", "Instagram Reel", "make a Reel",
  "Reel hook", "trial reel", or short-form video for Instagram specifically. Reads
  brand-profile and voice first, writes the muted version before the spoken one,
  structures for watch-through plus sends, places IG-search keywords, chooses original
  vs trending audio (trending audio is added natively in-app, not via WoopSocial),
  briefs the cover frame, and outputs a production doc (shot · on-screen text ·
  spoken · audio · timing) with a Veo prompt pack for faceless/b-roll shots. Generic
  scripting craft lives in short-form-video-script; TikTok goes to tiktok-script,
  Shorts to youtube-shorts; the caption goes to caption-writer, publishing to
  instagram-reels-publishing, scheduling to scheduling-and-queue.
metadata:
  version: 1.0.0
license: MIT
---

# Reels Script

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Reels are how Instagram finds people new audiences: most Reel reach comes from non-followers, and how viewers respond decides it — not follower count. But a Reel is not a TikTok wearing a different logo:

1. **The hook window is about 3 seconds.** Those seconds decide whether a Reel gets pushed wider or throttled, so layer the hook: verbal + on-screen text + visual.
2. **Watch-through and sends rule.** Watch time is the top signal, and sends-per-reach (DM shares) count roughly 3–5× more than likes for reaching new people. Script for both.
3. **Write the muted version first.** Most Reel viewers watch on mute; if the on-screen text does not carry the story, the script fails before audio ever matters.
4. **Eligibility gates come before ranking:** original content, no TikTok/CapCut watermarks, has audio, under the length cap, clear niche. A watermarked reupload is throttled at the gate.
5. **The Reel also lives on the grid.** Plan the cover frame — it cannot be edited after publishing.

Full mechanics: `references/reels-mechanics.md`.

## Before writing

Load `brand-profile.md` and `voice.md`. Voice carries into the spoken script, the on-screen text and the caption, and so do the guardrails and compliance rules.

## 1. Lock concept, goal and length tier

- **One idea** — a Reel does one thing.
- **Goal** — reach, sends, saves, follows or comments; it shapes the close and CTA.
- **Length tier** — roughly 15–35s is the reach sweet spot; up to ~90s for tutorials or storytelling that earns it; up to ~3 minutes stays recommendation-eligible. Let the idea pick the length and never pad. See `references/reels-mechanics.md`.

## 2. Decide the audio — and write sound-off anyway

**Original audio** (your own voice) suits most founder/brand content. A **trending audio** works where it genuinely fits, but Instagram's licensed library is native-only: the script names the audio direction and the human adds the track in-app, because WoopSocial cannot attach trending audio. Either way the Reel must work on mute. For live trend research, use `trend-jacking`. See `references/formats-and-audio.md`.

## 3. Write the 3-second hook

Use `hook-writer`. Fire all three channels at once — verbal, bold on-screen text, a striking first frame — with no intro, no logo, no "hey guys". The on-screen text hook must work silently, and the hook must be true: a bait-and-switch creates a mid-video retention cliff the algorithm punishes. See `references/hooks-and-retention.md`.

## 4. Structure for watch-through and sends

Front-load the value, open a loop early, change the visual every ~2–4 seconds, cut all dead air, and engineer a loop or rewatch trigger so the ending feeds the start. Then ask the sends question: **who would DM this to whom, and why?** Relatable, useful-reference or conversation-starting beats travel; generic tips do not. See `references/hooks-and-retention.md`.

## 5. Production doc and cover brief

Output a shootable doc — one row per beat with **shot · on-screen text · spoken · audio · timing** — plus a one-line cover-frame brief: which frame, or a custom cover with bold text in the grid-safe centre. Keep hook text, faces and CTAs inside the safe zone; exact zones live in `instagram-reels-publishing`.

## 6. Instagram SEO, caption and hashtags

Instagram search is keyword-based now, so place the target keyword in the first ~3 seconds spoken, in the on-screen text, and in the caption's first sentence — and make sure the visual matches the caption. Keyword research and the search-first caption go to `instagram-seo`; caption craft to `caption-writer`; use 3–5 topic-label hashtags, not thirty.

## 7. Test with Trial Reels; film first, or use the Veo pack

For unproven hooks or formats, recommend a Trial Reel — shown to non-followers first, a free test that never touches follower-facing stats. Default to native filming for faces and voices. For faceless niches, b-roll or unfilmable shots, use the bundled Veo prompt pack (`references/veo-prompt-pack.md`; API layer in `tools/integrations/veo.md`) and follow Meta's AI-labelling rules for generated media — disclosure on Instagram is native/manual, not automatic.

## 8. Hand off

- **Caption →** `caption-writer`, keyworded via `instagram-seo`.
- **Publish** (specs, safe zone, cover, settings) **→** `instagram-reels-publishing`.
- **Schedule →** `scheduling-and-queue` (upload the video to WoopSocial Media, then schedule).

## Self-check

- Does the hook land within ~3 seconds on all three channels, with no intro tax?
- Does the script work on mute, with on-screen text carrying the story?
- Is it built for watch-through — fast, no dead air — with a loop/rewatch trigger?
- Can you name who sends this to whom, and why?
- Is the audio choice intentional, and flagged as a native in-app add if trending?
- Does it clear the eligibility gates: original, watermark-free, niche-clear?
- Keywords in spoken + on-screen + caption, and a cover-frame brief included?
- Is the output a shootable production doc — on-voice, truthful hook, no fabricated stats?

## Pushback you will hear

- **"Just repost my TikToks"** — the watermark and originality gates throttle reach; re-cut a clean native version via `cross-platform-repurposing`.
- **"Add the trending audio for me"** — the script names the audio direction; the human adds Instagram's licensed audio in-app. Never claim WoopSocial attaches it.
- **"Make it a polished brand ad"** — authentic, person-first content out-travels glossy spots; deliver a native version that still hits the goal.
- **"Guarantee this goes viral"** — no guarantees. A strong hook plus a send-worthy idea stacks the odds, and a Trial Reel tests it risk-free.
- **Thin concept** — shape the one idea; do not pad to fill a length tier.
- **Regulated or sensitive** — carry the guardrails, only verifiable claims, required disclaimers included.

## Neighbouring skills

- `short-form-video-script` — the master scripting craft this specialises for Instagram.
- `brand-profile`, `voice-builder` — voice and guardrails; `hook-writer` — the 3-second hook.
- `instagram-seo` — keywords and the search-first caption; `caption-writer` — caption craft.
- `trend-jacking` — live trend/audio research; `instagram-growth` — the growth strategy above this.
- `tiktok-script` — TikTok; `youtube-shorts` — Shorts; `cross-platform-repurposing` — adapting across platforms.
- `instagram-reels-publishing` — specs/safe zone/cover/publish; `scheduling-and-queue` — scheduling via WoopSocial; `tools/integrations/veo.md` — the Veo API/connection layer.

## Reference files

- `references/reels-mechanics.md` — the discovery engine, signals, gates, length tiers, Trial Reels, the grid.
- `references/hooks-and-retention.md` — the 3-second hook, sound-off design, watch-through tactics, the sends lever.
- `references/formats-and-audio.md` — Reels formats and original vs trending audio, including the native-only limit.
- `references/veo-prompt-pack.md` — AI-video pack for faceless/b-roll, with disclosure and film-first caveats.
- `references/examples.md` — worked production docs with cover briefs, sends design and IG keywords.
