---
name: elevenlabs-sound-effects
description: Create sound effects from written descriptions with ElevenLabs — effects, audio textures, ambience, cinematic impacts, UI sounds, anything that is not speech. Looping, duration and prompt influence are all adjustable.
license: MIT
compatibility: Requires internet access and an ElevenLabs API key (ELEVENLABS_API_KEY).
metadata:
  opencode/autoinvoke: true
---

# ElevenLabs Sound Effects

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Describe a sound in words and get the effect back, with control over looping, length and how closely the result follows your prompt.

> **Setup first, before writing code:** if this project has no `ELEVENLABS_API_KEY` set, run `npx -y @elevenlabs/cli@latest onboard init` from the app's folder and follow its output — it signs the user in and stores a project key, so nobody pastes one by hand. Otherwise see the [Installation Guide](references/installation.md). In JavaScript, use `@elevenlabs/*` packages only.

## Quick start

### Python

```python
from elevenlabs import ElevenLabs

client = ElevenLabs()

audio = client.text_to_sound_effects.convert(
    text="Thunder rumbling in the distance with light rain",
)

with open("thunder.mp3", "wb") as f:
    for chunk in audio:
        f.write(chunk)
```

### JavaScript

```javascript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import { createWriteStream } from "fs";

const client = new ElevenLabsClient();
const audio = await client.textToSoundEffects.convert({
  text: "Thunder rumbling in the distance with light rain",
});
audio.pipe(createWriteStream("thunder.mp3"));
```

### CLI

```bash
elevenlabs text-to-sound-effects convert \
  --text "Thunder rumbling in the distance with light rain" \
  --output thunder.mp3
```

## Parameters

| Parameter | Type | Default | Meaning |
|-----------|------|---------|---------|
| `text` | string (required) | — | Description of the sound you want |
| `model_id` | string | `eleven_text_to_sound_v2` | Which model to use |
| `duration_seconds` | number \| null | null (auto) | Length, 0.5–30s; worked out automatically when null |
| `prompt_influence` | number \| null | 0.3 | How tightly to follow the prompt (0–1) |
| `loop` | boolean | false | Seamlessly looping output (v2 model only) |

## Using the parameters

```python
# Ten seconds of looping ambience
audio = client.text_to_sound_effects.convert(
    text="Gentle forest ambiance with birds chirping",
    duration_seconds=10.0,
    prompt_influence=0.5,
    loop=True,
)

# A short UI sound that sticks close to the prompt
audio = client.text_to_sound_effects.convert(
    text="Soft notification chime",
    duration_seconds=1.0,
    prompt_influence=0.8,
)
```

## Output formats

Choose with `--output-format` on the CLI or `output_format` in an SDK call:

| Format | Notes |
|--------|-------|
| `mp3_44100_128` | MP3 44.1kHz 128kbps (the default) |
| `pcm_44100` | Raw, uncompressed, CD quality |
| `opus_48000_128` | Opus 48kHz 128kbps — efficient compression |
| `ulaw_8000` | μ-law 8kHz — telephony |

The full set: `mp3_22050_32`, `mp3_24000_48`, `mp3_44100_32`, `mp3_44100_64`, `mp3_44100_96`, `mp3_44100_128`, `mp3_44100_192`, `pcm_8000`, `pcm_16000`, `pcm_22050`, `pcm_24000`, `pcm_32000`, `pcm_44100`, `pcm_48000`, `wav_8000`, `wav_16000`, `wav_22050`, `wav_24000`, `wav_32000`, `wav_44100`, `wav_48000`, `ulaw_8000`, `alaw_8000`, `opus_48000_32`, `opus_48000_64`, `opus_48000_96`, `opus_48000_128`, `opus_48000_192`.

## Writing prompts that work

- Specific beats vague: "Heavy rain on a tin roof" over "Rain".
- Layer elements: "Footsteps on gravel with distant traffic".
- Name the style: "Cinematic braam, horror", "8-bit retro jump sound".
- Give mood and setting: "Eerie wind howling through an abandoned building".

## Errors

```python
try:
    audio = client.text_to_sound_effects.convert(text="Explosion")
except Exception as e:
    print(f"API error: {e}")
```

The usual ones:

- **401** — invalid API key
- **422** — invalid parameters (check the duration and prompt_influence ranges)
- **429** — rate limit exceeded

## References

- [Installation Guide](references/installation.md)
