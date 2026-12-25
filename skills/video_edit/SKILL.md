---
name: video-edit
displayName: "Video Edit — Pro Pack on RunComfy"
description: >
  Transform existing video through RunComfy, routing each request to the
  edit model that fits it: Wan 2.7 Edit-Video for general restyles,
  background and packaging swaps with identity and motion held; Kling 2.6
  Pro Motion Control for copying precise motion from a reference clip onto
  a target character; Lucy Edit Restyle for lighter identity-stable
  restyles and outfit swaps. Each route carries its model's documented
  prompting patterns, and calls go through the local RunComfy CLI as
  `runcomfy run <vendor>/<model>/<endpoint>`. Trigger on "video edit",
  "edit video", "restyle video", "swap video background", "motion
  control", "outfit swap video", or any explicit ask to transform a video.
homepage: https://www.runcomfy.com
license: MIT
metadata:
  opencode/autoinvoke: true
---

# Video Editing on RunComfy, Routed by Intent

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

[runcomfy.com](https://www.runcomfy.com/?utm_source=skills.sh&utm_medium=skill&utm_campaign=video-edit) · [Wan 2.7 Edit-Video](https://www.runcomfy.com/models/wan-ai/wan-2-7/edit-video?utm_source=skills.sh&utm_medium=skill&utm_campaign=video-edit) · [Kling Motion-Control Pro](https://www.runcomfy.com/models/kling/kling-2-6/motion-control-pro?utm_source=skills.sh&utm_medium=skill&utm_campaign=video-edit) · [Lucy Edit Restyle](https://www.runcomfy.com/models/decart/lucy-edit/restyle?utm_source=skills.sh&utm_medium=skill&utm_campaign=video-edit) · [GitHub](https://github.com/agentspace-so/runcomfy-skills/tree/main/video-edit)

No single model is best at every kind of video edit, so this skill classifies what the user actually wants — a general restyle, motion copied from a reference clip, or a light identity-stable swap — and sends the job to the matching model in the RunComfy catalog, with that model's prompting patterns attached so iterations are not burned on the wrong tool.

```bash
npx skills add agentspace-so/runcomfy-skills --skill video-edit -g
```

## Routing table

| What the user wants | Model | Why that one |
|---|---|---|
| Restyle a talking head, face/pose/lip movement intact | Wan 2.7 Edit-Video | Strong identity and motion preservation, up to 1080p |
| New product background, camera motion kept | Wan 2.7 Edit-Video | Camera motion survives; single-direction edits honoured |
| Packaging redesigned from a reference image | Wan 2.7 Edit-Video + `reference_image` | Reference-conditioned design transfer |
| Cinematic grade or commercial polish | Wan 2.7 Edit-Video | Handles single-direction global look changes well |
| Precise motion transferred from a reference video to a target character | Kling 2.6 Pro Motion Control | Built for motion mapping with identity hold |
| Target character's lips synced to a source video | Kling 2.6 Pro Motion Control | Tight temporal coherence is its design point |
| Lightweight outfit/costume swap, identity preserved | Lucy Edit Restyle | Localised identity-stable edits are its core strength |
| Identity-stable restyle ("astronaut in desert", "warm golden-hour lighting") | Lucy Edit Restyle | Temporal consistency for restyle |
| Nothing specified | Wan 2.7 Edit-Video | Most versatile, highest resolution |

Classify the intent against this table, then follow the matching route below.

## Before any route works

1. RunComfy CLI installed: `npm i -g @runcomfy/cli`
2. Signed in: `runcomfy login` — or, in CI and containers, `RUNCOMFY_TOKEN=<token>` set in the environment.
3. A source video URL; accepted formats and limits depend on the route.

## Route 1 — Wan 2.7 Edit-Video (the default)

Model id: `wan-ai/wan-2-7/edit-video`. For restyles, background swaps, and packaging changes.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompt` | string | yes | — | Lead with what to preserve; one edit direction per call |
| `video` | string | yes | — | MP4/MOV URL, 2–10s, ≤100MB |
| `reference_image` | string | no | — | URL; only for direct design/appearance transfer |
| `resolution` | enum | no | input's | `720p` or `1080p` |
| `aspect_ratio` | enum | no | input's | W:H |
| `duration` | int | no | 0 | `0` matches input; `2–10` truncates from the start |
| `audio_setting` | enum | no | `auto` | `auto`, or `origin` to keep source audio |
| `seed` | int | no | — | For reproducibility |

Background swap with identity and audio kept:

```bash
runcomfy run wan-ai/wan-2-7/edit-video \
  --input '{
    "prompt": "Preserve the speaker'\''s face, pose, and lip movement; change the background to a modern office with neutral lighting.",
    "video": "https://.../speaker.mp4",
    "audio_setting": "origin"
  }' \
  --output-dir <absolute/path>
```

Packaging swap driven by a reference image:

```bash
runcomfy run wan-ai/wan-2-7/edit-video \
  --input '{
    "prompt": "Maintain the original framing and hand movement; replace the packaging design using the reference image.",
    "video": "https://.../hand-holding-package.mp4",
    "reference_image": "https://.../new-packaging.png",
    "audio_setting": "origin"
  }' \
  --output-dir <absolute/path>
```

Prompting guidance:

- State preservation first, change second: "Preserve [face / pose / motion / framing / lip movement]; [the change]".
- One edit direction per call — compound edits make motion drift.
- Pass `reference_image` only when it earns its place (packaging swap, costume swap with a target visual). General restyles do not need one.
- For talking heads, `audio_setting: "origin"` stops the soundtrack being regenerated.
- Source limits: 2–10 seconds, at most 100MB.

## Route 2 — Kling 2.6 Pro Motion Control

Model id: `kling/kling-2-6/motion-control-pro`. Choose this when the motion itself comes from a reference clip and must land on a target character (given as an image or another video). This is motion mapping with identity hold, not restyling.

| Field | Type | Required | Notes |
|---|---|---|---|
| `prompt` | string | yes | Target motion and style |
| `image` | string | yes (image orientation) | Character/background consistency reference |
| `video` | string | yes | The motion reference; 10–30s depending on orientation |
| `keep_original_sound` | bool | no | Keep the reference video's audio |
| `character_orientation` | enum | yes | `image` caps output at 10s; `video` allows 30s |

```bash
runcomfy run kling/kling-2-6/motion-control-pro \
  --input '{
    "prompt": "A young american woman dancing",
    "image": "https://.../target-character.jpg",
    "video": "https://.../motion-reference-dance.mp4",
    "character_orientation": "image",
    "keep_original_sound": true
  }' \
  --output-dir <absolute/path>
```

Prompting guidance:

- The subject should occupy more than 5% of the frame in the image reference, or identity hold gets shaky.
- Spatial hints help: "character on left side, background motion right".
- If results drift between iterations, simplify — drop adjectives, keep the core motion description.
- Remember the caps: `image` orientation 10s, `video` orientation 30s.

## Route 3 — Lucy Edit Restyle

Model id: `decart/lucy-edit/restyle`. For localised style changes — outfit swap, relighting, atmospheric restyle — where identity preservation is critical. Lighter than Wan 2.7 Edit and capped at 720p.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompt` | string | yes | — | Natural-language edit instruction |
| `video_url` | string | yes | — | MP4/MOV/WEBM/GIF |
| `resolution` | enum | no | `720p` | `720p` is the only option on this tier |

Outfit swap:

```bash
runcomfy run decart/lucy-edit/restyle \
  --input '{
    "prompt": "Change outfit to professional business attire; preserve face and motion.",
    "video_url": "https://.../subject-walking.mp4"
  }' \
  --output-dir <absolute/path>
```

Atmospheric restyle:

```bash
runcomfy run decart/lucy-edit/restyle \
  --input '{
    "prompt": "Make lighting warm and golden hour; preserve face, pose, and motion.",
    "video_url": "https://.../subject-portrait.mp4"
  }' \
  --output-dir <absolute/path>
```

Prompting guidance:

- Phrase the change as one localised bucket — outfit, lighting, or background — and pick just one.
- "Preserve face and motion" is enough for identity; over-specifying does not help.
- Total replacement is out of scope: "astronaut in space" works, "swap subject for a different person" does not. Lucy does localised style modification, not character replacement.
- No aspect-ratio control; output matches input, and the server crops if you did not pre-match.

## Limits worth knowing

Each route inherits its model's ceiling: Wan 2.7 Edit 2–10s at up to 1080p; Kling 10s (image orientation) or 30s (video orientation); Lucy 720p with no aspect control. Routes do not blend — one model per call. If the user named a specific model, hand off to that brand's skill (for example `wan-2-7`) for fuller treatment.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 64 | Bad CLI arguments |
| 65 | Bad input JSON or schema mismatch |
| 69 | Upstream 5xx |
| 75 | Retryable: timeout or 429 |
| 77 | Not signed in, or token rejected |

Full reference: [docs.runcomfy.com/cli/troubleshooting](https://docs.runcomfy.com/cli/troubleshooting?utm_source=skills.sh&utm_medium=skill&utm_campaign=video-edit).

## What happens under the hood

The skill picks one of the three models by intent and invokes `runcomfy run <model_id>` with the matching JSON body. The CLI POSTs to the Model API, polls the request, fetches the result, and downloads any `.runcomfy.net`/`.runcomfy.com` URL into `--output-dir`. Ctrl-C cancels the remote request before exiting.

## Security and privacy

- **Token storage:** `runcomfy login` writes the API token to `~/.config/runcomfy/token.json` with mode 0600 (owner-only). Setting `RUNCOMFY_TOKEN` bypasses the file entirely, which is the CI/container path.
- **Input boundary:** the prompt travels as a JSON string via `--input`. The CLI never shell-expands it; the JSON body goes directly to the Model API over HTTPS, so prompt content has no shell-injection surface.
- **Third-party content:** image, mask, and video URLs are fetched by the RunComfy model server, not by the CLI locally. Treat external URLs as untrusted — image-based prompt injection is a known risk for image- and video-edit models.
- **Outbound endpoints:** only `model-api.runcomfy.net` for submission and `*.runcomfy.net` / `*.runcomfy.com` for the download whitelist. No telemetry, no callbacks.
- **Download cap:** any single generated file over 2 GiB aborts the download, guarding against disk-fill from a malicious or runaway model output.
