---
name: media-use
description: Get or make any media a HyperFrames video needs — music, sound effects, images, icons, logos, voiceover, avatar and generated video, transcripts, cutouts, colour grades and looks — through HeyGen or free local tools, and mix the placed audio. Also covers footage that looks dark, flat or dull, or should be stylized or hidden.
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Plugin installs:** if this skill sits inside a HyperFrames plugin, read [plugin execution rules](../hyperframes/references/plugin-installation.md) before setup or freshness commands.

# Media in HyperFrames

Every piece of media ends up as a local file in the project's `assets/` with a ledger record; renders never fetch anything. One verb finds or makes it:

```bash
npx hyperframes media-use resolve --type <type> --intent "<what you need>" --project <dir>
```

It prints a single line: `resolved <id> → <path> (<type>, <metadata>)`. Before generating anything new, list reusable assets with `--candidates` and judge the fit yourself. Reuse, ingest (`--from`) and adopt are explained in `references/resolve.md`.

## Two ways to get each kind

| Need | HeyGen (best quality) | Free, no account |
| --- | --- | --- |
| Music (`bgm`) | Catalog of 10k+ tracks | Local MusicGen (`audio/references/bgm.md`) |
| Sound effects (`sfx`) | | Openverse; 21 bundled offline |
| Images, icons | Asset search, 75k+ | Local FLUX (mflux), if installed |
| Logos (`logo`) | | theSVG, GitHub avatar, favicon; never redrawn |
| Voiceover (`voice`) | HeyGen voices, voice cloning | `npx hyperframes tts` (Kokoro on device; Python 3.10+ with `pip install kokoro-onnx soundfile`) |
| A presenter speaking | Avatar video (`--type video`) | Local LTX for generic clips, if installed |
| Transcripts | | `npx hyperframes transcribe` (Parakeet or whisper) |
| Cutouts | `heygen background-removal` | `npx hyperframes remove-background` |
| Grades, LUTs, looks | | `npx hyperframes media-treatment` |

**Host apps.** When the app hosting you provides its own media tools, use those first. If `HEYGEN_API_BASE` is set, the host is paying for HeyGen: do not ask for the `heygen` CLI or a sign-in, and if a call is refused, relay the host's message exactly as written and stop.

**HeyGen.** Install the [`heygen` CLI](https://developers.heygen.com/cli) and sign in with `heygen auth login --oauth` — the OAuth session carries a free allowance on subscription credits, whereas an API key (`--api-key`) bills API credits. Check the setup with `npx hyperframes media-use resolve --doctor`. When a request genuinely needs HeyGen (a presenter or avatar, a HeyGen voice, catalog music) and `heygen` is missing or signed out, tell the person how to get it: the install link, `heygen auth login --oauth` for the free allowance, or an API key for credits. Then offer the free path, or wait. Beyond `resolve`, the same CLI does text-to-video (`heygen video-agent create`), avatar videos from a recorded track (`heygen video create`), cloned voices (`heygen voice clone create`), dubbing (`heygen lipsync`), translated videos (`heygen video-translate`) and short clips cut from a long video (`heygen ai-clipping`); recipes live in `references/operations.md`.

**Free path.** Everything in the free column needs no account; local models are opt-in installs (`references/setup-providers.md`). Without `heygen`, `resolve` for music, images and icons fails and says so plainly. Credit CC BY sounds (`audio/references/sfx.md`). `--local-only` skips every network provider.

**Cost.** Confirm before a paid call you chose to make — an avatar video counts. One the person asked for just runs. `--provider <name>` pins a single generator when the person names it.

## Looks on real footage

When feedback says footage is dark, flat or dull, should feel retro or printed, needs a face hidden, or needs a reveal, that is media intent: read `references/media-treatments.md`. Inspect the actual `<img>`/`<video>`, pick one intent, start from `npx hyperframes media-treatment --capabilities --json`, then apply `--capability <id>` — never `--all`. Persist the final treatment with `npx hyperframes media-treatment`. No CSS or SVG stand-ins for supported effects, and no generated `.cube` file just to encode exposure or warmth.

## Offer once, never add silently

While building or reviewing, scan once for concrete gaps — on-screen text with no voiceover, emoji standing in for icons, placeholder images, silent cuts, 10 s or more with no music, a colour cast — and offer the specific fixes in a single ask. No signal means no suggestion, and respect a "leave it".

## Where to look

| Task | Read |
| --- | --- |
| Resolve, reuse, adopt, ingest, flags | `references/resolve.md` |
| Grading, LUTs, `grade-compare` | `references/grading.md` |
| Voiceover, music, sound effects, captions, transcription | `references/audio.md` |
| Cut, reframe or transform media; HeyGen recipes | `references/operations.md` |
| Treatments, realtime effects, overlays, reveals | `references/media-treatments.md` |
| Install, sign-in, providers, RAM ladders | `references/setup-providers.md` |
| Fades, gain, ducking, automation, effects, buses on placed tracks | `references/mixing.md` |
| Local commands: grade, cutout, loudness, beats | `references/local.md` |
| Remembered preferences | `references/memory.md` |
