---
name: elevenlabs-voice-changer
description: Re-voice an existing recording into a different target voice with the ElevenLabs Voice Changer (speech-to-speech) API, keeping emotion, timing and delivery intact. Use it to convert one voice into another, change a recording's speaker or narrator, dub a voice-over in a different voice, build character voices from a scratch performance, anonymise a speaker, or for any voice conversion / voice transfer / speech-to-speech job — whenever the user mentions voice changing, conversion, speech-to-speech, swapping or re-voicing a clip, even without saying "voice changer". Not for creating or cloning a new voice from a sample — that is voice cloning (IVC/PVC), a separate feature; this skill converts a recording into an existing voice_id.
license: MIT
compatibility: Requires internet access and an ElevenLabs API key (ELEVENLABS_API_KEY).
metadata:
  opencode/autoinvoke: true
---

# ElevenLabs Voice Changer

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Swap who is speaking in a recording without touching how they speak. Voice Changer — formerly Speech-to-Speech, and the endpoint and SDK methods still carry the `speech_to_speech` / `speechToSpeech` name — preserves the original performance: emotion, pacing, intonation, breaths, whispers, laughs, cries. Only the voice changes.

> **Setup before writing code:** if this project has no `ELEVENLABS_API_KEY`, run `npx -y @elevenlabs/cli@latest onboard init` from the app's folder and follow its output — it signs the user in and stores a project key, so nobody copies one by hand. Otherwise see the [Installation Guide](references/installation.md). In JavaScript, use `@elevenlabs/*` packages only.

## Key facts

- **Input length cap:** 5 minutes per request — chunk longer recordings and stitch the outputs.
- **File size cap:** 50 MB per request — compress to MP3 if the source is bigger.
- **Pricing:** 1,000 characters per minute of audio processed; billed on duration, not text.
- **Recommended model:** `eleven_multilingual_sts_v2`, which often beats `eleven_english_sts_v2` even on English-only content.

## Quick start

### Python

```python
from elevenlabs import ElevenLabs

client = ElevenLabs()

with open("source.mp3", "rb") as audio_file:
    audio_stream = client.speech_to_speech.convert(
        voice_id="JBFqnCBsd6RMkjVDRZzb",  # George
        audio=audio_file,
        model_id="eleven_multilingual_sts_v2",
        output_format="mp3_44100_128",
    )

with open("converted.mp3", "wb") as f:
    for chunk in audio_stream:
        f.write(chunk)
```

### JavaScript

```javascript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import { createReadStream, createWriteStream } from "fs";

const client = new ElevenLabsClient();

const audioStream = await client.speechToSpeech.convert("JBFqnCBsd6RMkjVDRZzb", {
  audio: createReadStream("source.mp3"),
  modelId: "eleven_multilingual_sts_v2",
  outputFormat: "mp3_44100_128",
});

audioStream.pipe(createWriteStream("converted.mp3"));
```

### CLI

```bash
elevenlabs speech-to-speech convert \
  --voice-id JBFqnCBsd6RMkjVDRZzb \
  --audio source.mp3 \
  --model-id eleven_multilingual_sts_v2 \
  --output-format mp3_44100_128 \
  --output converted.mp3
```

## Parameters

| Parameter | Type | Default | Meaning |
|-----------|------|---------|---------|
| `voice_id` | string (required) | — | Target voice: a pre-made voice ID, a cloned voice, or one from the library |
| `audio` | file (required) | — | Source audio whose performance (emotion, timing, delivery) is preserved |
| `model_id` | string | `eleven_english_sts_v2` | `eleven_multilingual_sts_v2` for 29 languages, `eleven_english_sts_v2` for English only |
| `output_format` | string | `mp3_44100_128` | See the output formats table below |
| `voice_settings` | JSON string | — | Override stored voice settings for this request only |
| `seed` | integer | — | Best-effort deterministic sampling (0 – 4294967295) |
| `remove_background_noise` | boolean | `false` | Run the isolation model on the input before converting |
| `file_format` | string | `other` | `other` for any encoded audio, or `pcm_s16le_16` for 16-bit PCM mono @ 16kHz little-endian (lower latency) |
| `optimize_streaming_latency` | int (query) | — | 0–4; trades quality for latency. `4` is fastest but disables the text normalizer |
| `enable_logging` | boolean (query) | `true` | `false` selects zero-retention mode (enterprise only — disables history/stitching) |

## Models

| Model ID | Languages | Best for |
|----------|-----------|----------|
| `eleven_multilingual_sts_v2` | 29 | Recommended for everything — often outperforms the English model even on English audio |
| `eleven_english_sts_v2` | English | The API default; an English-only fallback |

Only models whose `can_do_voice_conversion` property is true work here. Voice Changer has no low-latency "flash/turbo" tier at present; if you need one, keep `pcm_s16le_16` input, an `opus_*` or low-bitrate `mp3_*` output, and raise `optimize_streaming_latency`.

### Languages (`eleven_multilingual_sts_v2`)

English (US, UK, AU, CA), Japanese, Chinese, German, Hindi, French (FR, CA), Korean, Portuguese (BR, PT), Italian, Spanish (ES, MX), Indonesian, Dutch, Turkish, Filipino, Polish, Swedish, Bulgarian, Romanian, Arabic (SA, AE), Czech, Greek, Finnish, Croatian, Malay, Slovak, Danish, Tamil, Ukrainian, Russian.

## Target voices

Any voice ID works — pre-made, your own clones, or the library.

**Popular voices:**
- `JBFqnCBsd6RMkjVDRZzb` — George (male, narrative)
- `EXAVITQu4vr4xnSDxMaL` — Sarah (female, soft)
- `onwK4e9ZLuTAKqWW03F9` — Daniel (male, authoritative)
- `XB0fDUnXU5powFXDhCwa` — Charlotte (female, conversational)

```python
voices = client.voices.get_all()
for voice in voices.voices:
    print(f"{voice.voice_id}: {voice.name}")
```

## Converting audio from a URL

```python
import requests
from io import BytesIO
from elevenlabs import ElevenLabs

client = ElevenLabs()

audio_url = "https://storage.googleapis.com/eleven-public-cdn/audio/marketing/nicole.mp3"
response = requests.get(audio_url)
audio_data = BytesIO(response.content)

audio_stream = client.speech_to_speech.convert(
    voice_id="JBFqnCBsd6RMkjVDRZzb",
    audio=audio_data,
    model_id="eleven_multilingual_sts_v2",
    output_format="mp3_44100_128",
)

with open("converted.mp3", "wb") as f:
    for chunk in audio_stream:
        f.write(chunk)
```

## Overriding voice settings for one request

Tune the target voice for a single call without touching its stored defaults:

```python
from elevenlabs import VoiceSettings

audio_stream = client.speech_to_speech.convert(
    voice_id="JBFqnCBsd6RMkjVDRZzb",
    audio=audio_file,
    model_id="eleven_multilingual_sts_v2",
    voice_settings=VoiceSettings(
        stability=0.5,
        similarity_boost=0.75,
        style=0.0,
        use_speaker_boost=True,
    ),
)
```

- **Stability** — lower means more emotional range, following the source more freely; higher means steadier delivery.
- **Similarity boost** — higher sits closer to the target voice's timbre, and may amplify source artifacts.
- **Style** — exaggerates the target voice's distinctive characteristics (v2+ models).
- **Speaker boost** — post-processing that sharpens the target voice's clarity.

## Noisy source audio

Either pre-process with the voice-isolator skill, or pass `remove_background_noise=True` and do it in the same call:

```python
audio_stream = client.speech_to_speech.convert(
    voice_id="JBFqnCBsd6RMkjVDRZzb",
    audio=audio_file,
    model_id="eleven_multilingual_sts_v2",
    remove_background_noise=True,
)
```

Cleaner input almost always converts better: the model is matching phonemes and prosody, and background noise gets in its way.

## Low-latency PCM input

Already holding raw 16-bit PCM mono @ 16kHz? `file_format="pcm_s16le_16"` skips decoding and cuts latency:

```python
audio_stream = client.speech_to_speech.convert(
    voice_id="JBFqnCBsd6RMkjVDRZzb",
    audio=pcm_bytes,
    model_id="eleven_multilingual_sts_v2",
    file_format="pcm_s16le_16",
)
```

Combine it with `optimize_streaming_latency` (0–4) as a query parameter for further latency cuts at some quality cost.

## Output formats

| Format | Notes |
|--------|-------|
| `mp3_44100_128` | MP3 44.1kHz 128kbps (default) — good for web/apps |
| `mp3_44100_192` | MP3 44.1kHz 192kbps (Creator+) — higher quality |
| `mp3_44100_64` | MP3 44.1kHz 64kbps — smaller files |
| `mp3_22050_32` | MP3 22.05kHz 32kbps — smallest MP3 |
| `pcm_16000` | Raw PCM 16kHz — real-time pipelines |
| `pcm_24000` | Raw PCM 24kHz — good streaming balance |
| `pcm_44100` | Raw PCM 44.1kHz (Pro+) — CD quality |
| `pcm_48000` | Raw PCM 48kHz (Pro+) — highest quality |
| `ulaw_8000` | μ-law 8kHz — Twilio / telephony |
| `alaw_8000` | A-law 8kHz — telephony |
| `opus_48000_64` | Opus 48kHz 64kbps — efficient streaming |

## Deterministic output

A `seed` makes repeated conversions of the same input return (best-effort) identical audio — handy for testing and A/B comparisons.

```python
audio_stream = client.speech_to_speech.convert(
    voice_id="JBFqnCBsd6RMkjVDRZzb",
    audio=audio_file,
    model_id="eleven_multilingual_sts_v2",
    seed=12345,
)
```

## Getting the input right

Conversion quality is capped by the input recording; the model swaps timbre, it cannot rescue a bad source.

- **Perform expressively.** Whisper, shout, laugh, cry — all of it is preserved. Flat in, flat out.
- **Mind microphone gain.** Too quiet and phonemes go under-detected; too loud and clipping bleeds into the result. Aim for healthy peaks, no clipping.
- **Accent and cadence come from the source, not the target.** Read in an American accent into the British "George" and you get George's timbre with an American accent. To dub *into* another accent or language, record someone speaking that accent or language and convert into a cloned or library voice.
- **Clean noise first** — `remove_background_noise=True`, or the voice-isolator skill before converting. Noise hurts more here than in TTS.
- **Split long recordings.** Past 5 minutes, chunking is mandatory: cut at natural pauses, convert each piece, concatenate.

## Common workflows

- **Re-voice a narration** — keep a scratch recording's performance, swap in a different narrator.
- **Localise / dub** — convert a voice-over into the same speaker's cloned voice in another language (`eleven_multilingual_sts_v2`).
- **Character voices** — act the line yourself, convert into a distinctive character voice for games or animation.
- **Anonymise a speaker** — replace a recognisable voice with a neutral pre-made one, keeping what was said and how.
- **With voice-isolator** — isolate first (or set `remove_background_noise=True`) for noisy field recordings.
- **With voice cloning** — clone a target from a short sample, then use its `voice_id` as the conversion target here.

## Errors

```python
try:
    audio_stream = client.speech_to_speech.convert(
        voice_id="JBFqnCBsd6RMkjVDRZzb",
        audio=audio_file,
        model_id="eleven_multilingual_sts_v2",
    )
except Exception as e:
    print(f"Voice changer failed: {e}")
```

The usual ones:

- **401** — invalid API key
- **422** — invalid parameters (check `voice_id`, `model_id`, or `file_format` against the supplied audio)
- **429** — rate limit exceeded

## References

- [Installation Guide](references/installation.md)
