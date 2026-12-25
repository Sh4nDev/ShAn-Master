---
name: elevenlabs-music
description: Generate music with the ElevenLabs Music API — instrumental tracks, songs with lyrics, background music, jingles, any AI-composed piece. Prompt-based generation, composition plans for granular control, and detailed output with metadata.
license: MIT
compatibility: Requires internet access and an ElevenLabs API key (ELEVENLABS_API_KEY).
metadata:
  opencode/autoinvoke: true
---

# ElevenLabs Music Generation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Describe the music in text and get it back: instrumental tracks, songs with lyrics, or fine-grained control through composition plans.

> **Setup before writing code:** if this project has no `ELEVENLABS_API_KEY`, run `npx -y @elevenlabs/cli@latest onboard init` from the app's folder and follow its output — it signs the user in and stores a project key, so nobody copies one by hand. Otherwise see the [Installation Guide](references/installation.md). In JavaScript, use `@elevenlabs/*` packages only.

Every example here uses `music_v2_5`, the most advanced generation model. Pass `music_v2` or `music_v1` only when an older model is explicitly requested.

## Quick start

### Python

```python
from elevenlabs import ElevenLabs

client = ElevenLabs()

audio = client.music.compose(
    prompt="A chill lo-fi hip hop beat with jazzy piano chords",
    music_length_ms=30000,
    model_id="music_v2_5",
)

with open("output.mp3", "wb") as f:
    for chunk in audio:
        f.write(chunk)
```

### TypeScript

```typescript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import { createWriteStream } from "fs";

const client = new ElevenLabsClient();
const audio = await client.music.compose({
  prompt: "A chill lo-fi hip hop beat with jazzy piano chords",
  musicLengthMs: 30000,
  modelId: "music_v2_5",
});
audio.pipe(createWriteStream("output.mp3"));
```

### CLI

```bash
elevenlabs music compose \
  --prompt "A chill lo-fi beat" \
  --music-length-ms 30000 \
  --model-id music_v2_5 \
  --output output.mp3
```

## Methods

| Method | What it does |
|--------|--------------|
| `music.compose` | Generate audio from a prompt or composition plan |
| `music.stream` | Stream audio chunks as they generate (paid plans) |
| `music.composition_plan.create` | Generate a structured plan for fine-grained control |
| `music.compose_detailed` | Audio plus composition plan and metadata; `store_for_inpainting=True` enables inpainting |
| `music.compose_detailed_stream` | Stream audio with composition plan, metadata and optional word timestamps as Server-Sent Events |
| `music.video_to_music` | Background music from one or more uploaded video files |
| `music.upload` | Upload audio for later inpainting, optionally extracting its composition plan or word-level timestamps |
| `music.finetunes.list` | List accessible music finetunes |
| `music.finetunes.create` | Train a finetune from uploaded audio |
| `music.finetunes.get` | Finetune status and metadata |
| `music.finetunes.update` | Update finetune metadata or visibility |
| `music.finetunes.delete` | Delete a finetune |

Full parameter details are in the [API Reference](references/api_reference.md). `music.upload` is limited to enterprise clients with inpainting access.

## Music finetunes

Create one from training audio with [`POST /v1/music/finetunes`](https://elevenlabs.io/docs/api-reference/music/finetunes/create), then poll the [get endpoint](https://elevenlabs.io/docs/api-reference/music/finetunes/get) until its status reads `completed`. Pass the returned `id` as `finetune_id` when composing. Manage accessible finetunes through the [list](https://elevenlabs.io/docs/api-reference/music/finetunes/list), [update](https://elevenlabs.io/docs/api-reference/music/finetunes/update) and [delete](https://elevenlabs.io/docs/api-reference/music/finetunes/delete) endpoints.

## Video to music

Uploaded video clips become background music via [`POST /v1/music/video-to-music`](https://elevenlabs.io/docs/api-reference/music/video-to-music) (`client.music.video_to_music`) — separate from prompt-based [`music.compose`](https://elevenlabs.io/docs/api-reference/music/compose) (`POST /v1/music`).

Videos are combined in order; an optional natural-language description and up to 10 style tags such as `upbeat` or `cinematic` steer the result. This endpoint still defaults to `music_v1`, so pass `model_id="music_v2_5"` for the most advanced model.

Three optional flags shape the outcome: `use_audio_as_reference` takes genre, BPM, instrumentation and mood from the video's own audio; `add_sfx` adds sound effects matched to the video; `separate_tracks` returns a ZIP holding music and effects as separate files for mixing.

### Python

```python
from elevenlabs import ElevenLabs

client = ElevenLabs()

audio = client.music.video_to_music(
    videos=["trailer.mp4"],
    description="Build suspense, then resolve with a warm cinematic finish.",
    tags=["cinematic", "suspenseful", "uplifting"],
    model_id="music_v2_5",
)

with open("video-score.mp3", "wb") as f:
    for chunk in audio:
        f.write(chunk)
```

### TypeScript

```typescript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import { createReadStream, createWriteStream } from "fs";

const client = new ElevenLabsClient();

const audio = await client.music.videoToMusic({
  videos: [createReadStream("trailer.mp4")],
  description: "Build suspense, then resolve with a warm cinematic finish.",
  tags: ["cinematic", "suspenseful", "uplifting"],
  modelId: "music_v2_5",
});

audio.pipe(createWriteStream("video-score.mp3"));
```

### CLI

```bash
elevenlabs music video_to_music \
  --videos trailer.mp4 \
  --description "Build suspense, then resolve with a warm cinematic finish." \
  --tags cinematic \
  --model-id music_v2_5 \
  --output video-score.mp3
```

The CLI takes one `--videos` file and one `--tags` value per request at present; multiple videos or tags need the Python or TypeScript SDK.

Current API schema constraints:

- 1–10 video files per request
- Combined upload size at or below 200 MB
- Combined video duration at or below 600 seconds
- `description` carries high-level musical direction; `tags` carry concise style cues

## Composition plans

A `music_v2_5` plan is an ordered list of `chunks`. Each chunk sets its own `text` (section label, lyrics, inline cues), `duration_ms`, `positive_styles`, `negative_styles` and `context_adherence` (`low`, `medium` or `high`; default `high`). Limits: up to 30 chunks per plan, each 3,000–120,000 ms, total length 3 seconds to 10 minutes; each chunk's `text` holds up to 6,132 characters across at most 30 lines of 200 characters.

Generate a plan, edit it, then compose:

```python
plan = client.music.composition_plan.create(
    prompt="An epic orchestral piece building to a climax",
    music_length_ms=60000,
    model_id="music_v2_5",
)

# Edit chunks in place
plan["chunks"][0]["text"] = "[Intro]\nQuiet strings rising"

audio = client.music.compose(
    composition_plan=plan,
    model_id="music_v2_5",
)
```

```typescript
const plan = await client.music.compositionPlan.create({
  prompt: "An epic orchestral piece building to a climax",
  musicLengthMs: 60000,
  modelId: "music_v2_5",
});

plan.chunks[0].text = "[Intro]\nQuiet strings rising";

const audio = await client.music.compose({
  compositionPlan: plan,
  modelId: "music_v2_5",
});
```

Or build a plan by hand to control lyrics and style section by section:

```python
composition_plan = {
    "chunks": [
        {
            "text": "[Verse]\nWalking down an empty street",
            "duration_ms": 15000,
            "positive_styles": ["pop", "upbeat", "female vocals", "acoustic guitar"],
            "negative_styles": ["dark", "slow"],
            "context_adherence": "high",
        },
        {
            "text": "[Chorus]\nThis is my moment",
            "duration_ms": 15000,
            "positive_styles": ["powerful vocals", "full band"],
            "negative_styles": [],
            "context_adherence": "high",
        },
    ]
}

audio = client.music.compose(composition_plan=composition_plan, model_id="music_v2_5")
```

```typescript
const compositionPlan = {
  chunks: [
    {
      text: "[Verse]\nWalking down an empty street",
      durationMs: 15000,
      positiveStyles: ["pop", "upbeat", "female vocals", "acoustic guitar"],
      negativeStyles: ["dark", "slow"],
      contextAdherence: "high",
    },
    {
      text: "[Chorus]\nThis is my moment",
      durationMs: 15000,
      positiveStyles: ["powerful vocals", "full band"],
      negativeStyles: [],
      contextAdherence: "high",
    },
  ],
};

const audio = await client.music.compose({
  compositionPlan,
  modelId: "music_v2_5",
});
```

Broad characteristics — genre, instrumentation, vocal style — belong in `positive_styles`, not `text`. The first chunk's styles set the overall tone, so give it 6–7 styles.

## Output formats

The `output_format` query parameter on compose, detailed compose and stream requests selects the audio format. `auto` picks a model-appropriate MP3; for `music_v2` and `music_v2_5` that is `mp3_48000_192`. Higher-bitrate MP3 options include `mp3_48000_240` and `mp3_48000_320`.

## Streaming

On paid plans, audio chunks can stream as they generate instead of waiting for the complete file:

```python
from io import BytesIO

stream = client.music.stream(
    prompt="A driving synthwave track with arpeggiated leads",
    music_length_ms=30000,
    model_id="music_v2_5",
)

buffer = BytesIO()
for chunk in stream:
    if chunk:
        buffer.write(chunk)
```

```typescript
const stream = await client.music.stream({
  prompt: "A driving synthwave track with arpeggiated leads",
  musicLengthMs: 30000,
  modelId: "music_v2_5",
});

const chunks: Buffer[] = [];
for await (const chunk of stream) {
  chunks.push(chunk);
}
```

### Detailed streaming

When the application needs generated-music metadata while audio is still arriving, use detailed streaming. `POST /v1/music/detailed/stream` accepts the same prompt or composition-plan body as detailed compose, streams `text/event-stream`, and can include word timestamps via `with_timestamps`.

```bash
elevenlabs music compose_detailed_stream \
  --prompt "A bright indie pop hook with warm guitars" \
  --music-length-ms 30000 \
  --model-id music_v2_5 \
  --with-timestamps true \
  --output-format auto
```

## Inpainting

Inpainting edits or extends a stored song by mixing **audio reference chunks** — unchanged slices of that song — with new **generation chunks** in one composition plan.

Step 1: obtain a `song_id`, either by storing a fresh generation or uploading existing audio.

```python
# Option A: keep a generation for later editing
result = client.music.compose_detailed(
    prompt="An upbeat pop song with verse and chorus",
    music_length_ms=60000,
    model_id="music_v2_5",
    store_for_inpainting=True,
)
song_id = result.song_id

# Option B: upload an existing track and extract its plan
uploaded = client.music.upload(
    file=open("my-song.mp3", "rb"),
    extract_composition_plan="music_v2_5",
)
song_id = uploaded.song_id
composition_plan = uploaded.composition_plan
```

```typescript
import { createReadStream } from "fs";

// Option A: keep a generation for later editing
const result = await client.music.composeDetailed({
  prompt: "An upbeat pop song with verse and chorus",
  musicLengthMs: 60000,
  modelId: "music_v2_5",
  storeForInpainting: true,
});
let songId = result.songId;

// Option B: upload an existing track and extract its plan
const uploaded = await client.music.upload({
  file: createReadStream("my-song.mp3"),
  extractCompositionPlan: "music_v2_5",
});
songId = uploaded.songId;
const compositionPlan = uploaded.compositionPlan;
```

Step 2: compose a plan that references the stored audio and regenerates the part you want changed.

```python
plan = {
    "chunks": [
        {"song_id": song_id, "range": {"start_ms": 0, "end_ms": 30000}},
        {
            "text": "[Chorus]\nWe're rising up tonight",
            "duration_ms": 30000,
            "positive_styles": ["bigger drums", "layered vocals", "anthemic"],
            "negative_styles": ["sparse"],
            "context_adherence": "high",
        },
    ]
}

audio = client.music.compose(composition_plan=plan, model_id="music_v2_5")
```

```typescript
const plan = {
  chunks: [
    { songId, range: { startMs: 0, endMs: 30000 } },
    {
      text: "[Chorus]\nWe're rising up tonight",
      durationMs: 30000,
      positiveStyles: ["bigger drums", "layered vocals", "anthemic"],
      negativeStyles: ["sparse"],
      contextAdherence: "high",
    },
  ],
};

const audio = await client.music.compose({
  compositionPlan: plan,
  modelId: "music_v2_5",
});
```

To borrow a stored slice's feel without copying it, attach a `conditioning_ref` (up to 30,000 ms) and a `condition_strength` of `low`, `medium`, `high` or `xhigh` to a generation chunk. Conditioning on the first chunk influences every later chunk. The full inpainting parameter list is in the [API Reference](references/api_reference.md).

## Content restrictions

- No referencing specific artists, bands or copyrighted lyrics
- `bad_prompt` errors carry a `prompt_suggestion` with alternative phrasing
- `bad_composition_plan` errors carry a `composition_plan_suggestion`

## Errors

```python
try:
    audio = client.music.compose(prompt="...", music_length_ms=30000)
except Exception as e:
    print(f"API error: {e}")
```

```typescript
try {
  const audio = await client.music.compose({
    prompt: "...",
    musicLengthMs: 30000,
  });
} catch (err) {
  console.error("API error:", err);
}
```

Common ones: 401 (invalid key), 422 (invalid parameters), 429 (rate limit).

## References

- [Installation Guide](references/installation.md)
- [API Reference](references/api_reference.md)
