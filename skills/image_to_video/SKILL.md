---
name: image-to-video
displayName: "Image-to-Video — Pro Pack on RunComfy"
description: >
  Animate a still image on RunComfy. This skill is a router: it reads the user's
  intent and sends the job to the matching i2v model in the RunComfy catalog —
  HappyHorse 1.0 I2V (Arena #1, native audio, identity preservation) for general
  animation, Wan 2.7 with `audio_url` for custom-voiceover lip-sync, or Seedance
  2.0 Pro for multi-modal animation from image + reference video + reference
  audio. Each model's documented prompting patterns are bundled so output is
  sharper without burning iterations on the wrong model. Calls
  `runcomfy run <vendor>/<model>/image-to-video` (or the endpoint variant) through
  the local RunComfy CLI. Triggers on "image to video", "image-to-video", "i2v",
  "animate image", "make this move", or any explicit ask to turn a still into video.
homepage: https://www.runcomfy.com
license: MIT
metadata:
  opencode/autoinvoke: true
---

# Image-to-Video on RunComfy

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

[runcomfy.com](https://www.runcomfy.com/?utm_source=skills.sh&utm_medium=skill&utm_campaign=image-to-video) · [HappyHorse I2V](https://www.runcomfy.com/models/happyhorse/happyhorse-1-0/image-to-video?utm_source=skills.sh&utm_medium=skill&utm_campaign=image-to-video) · [Wan 2.7](https://www.runcomfy.com/models/wan-ai/wan-2-7/text-to-video?utm_source=skills.sh&utm_medium=skill&utm_campaign=image-to-video) · [Seedance 2.0 Pro](https://www.runcomfy.com/models/bytedance/seedance-v2/pro?utm_source=skills.sh&utm_medium=skill&utm_campaign=image-to-video) · [GitHub](https://github.com/agentspace-so/runcomfy-skills/tree/main/image-to-video)

No single model wins every job, so this skill routes by intent instead of locking you in: portrait animation, custom-voiceover lip-sync, or multi-modal composition each go to the model built for them.

```bash
npx skills add agentspace-so/runcomfy-skills --skill image-to-video -g
```

## Choosing the model

Classify what the user actually wants, then follow the matching route below.

| What the user wants | Model | Why this one |
|---|---|---|
| Animate a portrait, identity kept stable | **HappyHorse 1.0 I2V** | #1 on Artificial Analysis Arena (Elo 1392); strong facial fidelity |
| Product reveal / 360 / macro motion | **HappyHorse 1.0 I2V** | Preserves geometry, smooth camera moves |
| Native synchronised ambient audio in one pass | **HappyHorse 1.0 I2V** | Audio synthesised in-pass |
| Animate **and** lip-sync to a **custom voiceover track** | **Wan 2.7 + `audio_url`** | Takes your own MP3/WAV (3–30s, ≤15MB) and drives lip-sync from it |
| Multi-language dub variants (same image, different audio per call) | **Wan 2.7 + `audio_url`** | Same shot, swap `audio_url` per language |
| Multi-modal: image + reference video + reference audio together | **Seedance 2.0 Pro** | Up to 9 image refs, 3 video refs (2–15s each), 3 audio refs |
| Brand-consistent narrative: character ref + scene ref + voice ref | **Seedance 2.0 Pro** | Image holds identity, video holds scene, audio holds voice |
| Nothing specified | **HappyHorse 1.0 I2V** | Best all-round quality plus native audio |

## Prerequisites

1. **RunComfy CLI** — `npm i -g @runcomfy/cli`
2. **RunComfy account** — `runcomfy login` opens a browser device-code flow.
3. **CI / containers** — set the `RUNCOMFY_TOKEN` environment variable instead of logging in.
4. **A source image URL** — JPEG/PNG/WebP, at least 300px, ≤10MB; aspect between 1:2.5 and 2.5:1 for HappyHorse, with similar specs on the other models.

---

## Route 1: HappyHorse 1.0 I2V — the default

Best for portraits, products and general animation. **Model**: `happyhorse/happyhorse-1-0/image-to-video` · **Arena rank**: #1 (Elo 1392)

### Schema

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `image_url` | string | yes | — | JPEG/JPG/PNG/WEBP. Min 300px. Aspect 1:2.5–2.5:1. ≤10MB. |
| `prompt` | string | yes | — | ≤5000 non-CJK or 2500 CJK chars. Describe **motion / camera / lighting**. |
| `resolution` | enum | no | `1080P` | `720P` or `1080P`. |
| `duration` | int | no | 5 | 3–15 seconds. |
| `seed` | int | no | 0 | Reuse it to compare variants fairly. |
| `watermark` | bool | no | true | Provider watermark toggle. |

The output keeps the input's aspect ratio; there is no independent reframing.

### Invoke

```bash
runcomfy run happyhorse/happyhorse-1-0/image-to-video \
  --input '{
    "image_url": "https://.../portrait.jpg",
    "prompt": "Gentle camera drift around the subject'\''s face, subtle breathing motion, identity-stable features, soft natural light."
  }' \
  --output-dir <absolute/path>
```

### Prompting

- **Lead with motion verbs** — "drift", "dolly in", "orbit", "tilt up", "reveal", "blink", "breathe". Front-load whatever is moving.
- **Do not restate the image**; the model can see it. Spend tokens on what changes.
- **State preservation goals explicitly**: "identity-stable features", "packaging unchanged", "background geometry stable".
- **Describe lighting evolution**: "rim light intensifying", "shadows shortening as camera rises".
- **One beat per clip** — a single primary motion (orbit OR dolly OR tilt OR character action).

---

## Route 2: Wan 2.7 + `audio_url` — custom voiceover lip-sync

**Model**: `wan-ai/wan-2-7/text-to-video` — note this is *not* `/image-to-video`; Wan 2.7's t2v endpoint accepts an `audio_url` that drives the lip-sync.

Wan 2.7's primary i2v animation has no dedicated endpoint here, so for pure i2v (image animated by motion prompt alone) prefer HappyHorse. Reach for Wan 2.7 specifically when the user has a custom audio track to lip-sync onto a generated talking-head clip.

### Schema (Wan 2.7 t2v with audio)

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompt` | string | yes | — | Up to ~5000 chars. Describe the talking-head shot: framing, lighting, motion. |
| `audio_url` | string | yes (for lip-sync) | — | WAV/MP3, 3–30s, ≤15MB. **Drives the lip-sync.** |
| `aspect_ratio` | enum | no | `16:9` | `16:9`, `9:16`, `1:1`, `4:3`, `3:4`. |
| `resolution` | enum | no | `1080p` | `720p` or `1080p`. |
| `duration` | enum | no | `5` | 2–15 whole seconds. Match your audio length. |
| `negative_prompt` | string | no | — | Concrete issues to avoid, e.g. "no subtitles, no flicker". |
| `seed` | int | no | — | Reproducibility. |

### Invoke

```bash
runcomfy run wan-ai/wan-2-7/text-to-video \
  --input '{
    "prompt": "Medium close-up of a confident spokesperson in a softly-lit recording booth, leaning slightly toward the camera, locked tripod, shallow DOF, warm key light from camera-left.",
    "audio_url": "https://.../voiceover-en.mp3",
    "duration": 12,
    "aspect_ratio": "9:16"
  }' \
  --output-dir <absolute/path>
```

### Prompting

- **Describe the talking-head shot** — framing, lighting, lens feel. The audio drives the lips; the prompt builds the visual frame around it.
- **Match `duration` to the audio length**; a longer clip goes silent once the audio ends.
- **Use `negative_prompt` for known issues**: `"no subtitles, no flicker, no distorted hands"`.
- **Multi-language dubs**: same prompt, swap `audio_url` per call, and lock the seed so visuals stay consistent across languages.

---

## Route 3: Seedance 2.0 Pro — multi-modal

**Model**: `bytedance/seedance-v2/pro`

Use it when one clip must combine a **subject image**, a **scene from a reference video**, and a **voice tone from reference audio**.

### Schema (i2v-relevant fields)

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompt` | string | yes | — | Chinese ≤500 chars OR English ≤1000 words. |
| `image_url` | array | yes (for i2v) | `[]` | 0–9 images. **The first is the primary subject.** |
| `video_url` | array | no | `[]` | 0–3 reference clips (MP4/MOV), 2–15s each. |
| `audio_url` | array | no | `[]` | 0–3 reference audio (WAV/MP3), 2–15s, < 15MB each. |
| `aspect_ratio` | enum | no | `adaptive` | `adaptive`, `16:9`, `9:16`, `4:3`, `3:4`, `1:1`, `21:9`. |
| `duration` | int | no | 5 | 4–15 whole seconds. |
| `resolution` | enum | no | `720p` | `480p` or `720p`. |
| `generate_audio` | bool | no | true | In-pass synchronised speech / SFX / music. |
| `seed` | int | no | — | Reproducibility. |

### Invoke

```bash
runcomfy run bytedance/seedance-v2/pro \
  --input '{
    "prompt": "Subject from image 1 walks through the café in video 1, voice tone matches audio 1. Medium close-up, slow push-in, warm light, gentle ambience.",
    "image_url": ["https://.../subject.jpg"],
    "video_url": ["https://.../cafe-locked-shot.mp4"],
    "audio_url": ["https://.../voice-tone.mp3"],
    "duration": 8
  }' \
  --output-dir <absolute/path>
```

### Prompting

- **Split image vs text duties**: `image_url` carries what must stay stable (face, costume, brand); `prompt` carries what should evolve (action, mood, lighting).
- **Number the references** in the prompt — "subject from image 1, lighting from video 1, voice from audio 1" — and Seedance routes the cues correctly.
- **Mind reference specs**: videos and audio must be 2–15s; audio under 15MB.
- **Do not mix radically different aesthetics**: a watercolour image 1 against photoreal video 1 makes the output drift.

---

## Limitations

- **Each route inherits its model's limits.** HappyHorse: 15s cap, output aspect equals input aspect. Wan 2.7: 15s cap, audio 3–30s/15MB. Seedance: 720p ceiling on this template, 15s cap.
- **No blending routes.** One model per call. HappyHorse animation plus Wan-style lip-sync in the same clip means two calls and a stitch, which is out of scope here.
- **Named variants go elsewhere.** If the user asked for a specific model not listed (Wan 2.6, Seedance 1.5), route to that brand's skill (`wan-2-7`, `seedance-v2`) instead of forcing it through here.

## Exit codes

| code | meaning |
|---|---|
| 0 | success |
| 64 | bad CLI args |
| 65 | bad input JSON / schema mismatch |
| 69 | upstream 5xx |
| 75 | retryable: timeout / 429 |
| 77 | not signed in or token rejected |

Full reference: [docs.runcomfy.com/cli/troubleshooting](https://docs.runcomfy.com/cli/troubleshooting?utm_source=skills.sh&utm_medium=skill&utm_campaign=image-to-video).

## How it works underneath

The skill picks HappyHorse 1.0 I2V, Wan 2.7 t2v+audio or Seedance 2.0 Pro from the user's intent and invokes `runcomfy run <model_id>` with the matching JSON body. The CLI POSTs to the Model API, polls the request, fetches the result, and downloads any `.runcomfy.net`/`.runcomfy.com` URL into `--output-dir`. `Ctrl-C` cancels the remote request before exit.

## Security and privacy

- **Token storage**: `runcomfy login` writes the API token to `~/.config/runcomfy/token.json` with mode 0600 (owner-only read/write). Setting `RUNCOMFY_TOKEN` bypasses the file entirely in CI / containers.
- **Input boundary**: the prompt travels as a JSON string via `--input`; the CLI does not shell-expand it, transmitting the JSON body directly to the Model API over HTTPS. No shell-injection surface from prompt content.
- **Third-party content**: image, mask and video URLs are fetched by the RunComfy model server, not by the CLI on your machine. Treat external URLs as untrusted — image-based prompt injection is a known risk for any image-edit or video-edit model.
- **Outbound endpoints**: only `model-api.runcomfy.net` for request submission and `*.runcomfy.net` / `*.runcomfy.com` on the download whitelist for generated outputs. No telemetry, no callbacks.
- **Download cap**: the CLI aborts any single download over 2 GiB, guarding against disk-fill from a malicious or runaway model output.
