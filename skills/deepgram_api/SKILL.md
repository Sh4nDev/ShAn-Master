---
name: deepgram-api
description: >
  Reference for Deepgram's speech-to-text, text-to-speech, voice agent, audio intelligence
  and account management APIs. Use it whenever building with Deepgram over REST or WebSocket:
  authentication, every endpoint, query parameters, request/response schemas and WebSocket
  message formats. Reference files are organised by domain — listen (STT, Nova and Flux STT),
  speak (TTS, Aura and Flux TTS), agent (voice agents), read (text/audio intelligence),
  models, projects, auth and self-hosted.
metadata:
  opencode/autoinvoke: true
---

# Deepgram API

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build on Deepgram's speech-to-text, text-to-speech, voice agent and audio intelligence APIs.

> **"Flux" names two separate products.** **Flux STT** is conversational speech-to-text on `/v2/listen` (`model=flux-general-en`). **Flux TTS** is turn-based speech synthesis on `/v2/speak` (`model=flux-{voice}-{language}`). They share a name and a design philosophy — turn-aware, built for voice agents — but endpoints, models, parameters and messages all differ. A request that just says "Flux" needs one check: transcribing audio, or producing it?

## Getting started

Every request authenticates with an API key or a JWT:

- **API key:** `Authorization: Token <API_KEY>`
- **JWT:** `Authorization: Bearer <JWT>`

Base servers:

- REST and STT/TTS WebSocket: `https://api.deepgram.com`
- Voice Agent WebSocket **and `GET /v1/agent/settings/think/models`**: `https://agent.deepgram.com`

That models endpoint lives on the `agent.` host, not `api.`: 404 on `api.deepgram.com`, 200 on `agent.deepgram.com`. All other REST stays on `api.deepgram.com`.

### Regional endpoints

To keep processing inside a geography, swap the host. Keys, paths and SDKs stay the same; only the base URL changes. Requests never route out of region — an unavailable region fails rather than falling back.

| Region | Host |
|---|---|
| EU | `api.eu.deepgram.com` |
| Australia | `api.au.deepgram.com` |
| India | `api.in.deepgram.com` |

**The data plane is regional; the Projects management API is not.** On all three regional hosts:

| Endpoint | Regional |
|---|---|
| `POST /v1/listen`, `wss://…/v1/listen` | Yes |
| `wss://…/v2/listen` | Yes |
| `POST /v1/speak`, `wss://…/v1/speak` | Yes |
| `POST /v2/speak`, `wss://…/v2/speak` | Yes |
| `POST /v1/read` | Yes |
| `wss://…/v1/agent/converse` | Yes |
| `GET /v1/models` | Yes |
| `POST /v1/auth/grant` | Yes |
| `/v1/projects/*` (keys, members, usage, billing) | **No — 404** |

Two host rules that catch people out:

1. **Regionally, Voice Agent moves onto the `api.` host.** There is no `agent.eu.deepgram.com` — the name does not resolve. Use `wss://api.eu.deepgram.com/v1/agent/converse`, and `GET /v1/agent/settings/think/models` moves with it. Globally it stays on `agent.deepgram.com`.
2. **Management calls stay on `api.deepgram.com`.** Point them at a regional host and `/v1/projects` returns 404, so an app that both transcribes and manages keys should split its base URL by call type.

Whisper models are served in none of the three regions; use Nova or Flux STT there. Dedicated and self-hosted hosts are covered in [Custom Endpoints](https://developers.deepgram.com/reference/custom-endpoints); the full per-region feature matrix and SDK snippets in [Regional Endpoints](https://developers.deepgram.com/reference/regional-endpoints).

## How the APIs fit together

```
                   ┌──────────────────────────────┐
                   │       api.deepgram.com        │
                   └──────────────────────────────┘
                                │
  ┌───────────┬───────────┬─────┴─────┬───────────┬───────────┐
  ▼           ▼           ▼           ▼           ▼           ▼
  /v1/listen  /v2/listen  /v1/speak   /v2/speak   /v1/read    /v1/projects/*
  Nova — STT  Flux — STT  Aura — TTS  Flux — TTS  Text AI     Management
  REST + WSS  WSS only    REST + WSS  REST + WSS  REST only   REST only

                   ┌──────────────────────────────┐
                   │      agent.deepgram.com       │
                   └──────────────────────────────┘
                                │
                                ▼
                   /v1/agent/converse
                   WebSocket only
                   audio ──▶ STT ──▶ LLM ──▶ TTS ──▶ audio
                   (Deepgram orchestrates the full pipeline)
```

## Which API should I use?

```
Audio → text (transcription)?
├─ General-purpose transcription (captions, batch, call logs, live streams with custom turn logic)
│  └─ Nova models via /v1/listen
│     ├─ Pre-recorded file    →  REST  POST https://api.deepgram.com/v1/listen?model=nova-3
│     └─ Live stream          →  WSS   wss://api.deepgram.com/v1/listen?model=nova-3
│
└─ Conversational audio / voice-agent-style turn detection
   └─ Flux STT models via /v2/listen
      └─ Live stream          →  WSS   wss://api.deepgram.com/v2/listen?model=flux-general-en

Text → audio (speech synthesis)?
├─ General-purpose TTS (broadest voice catalog, compressed/containerized audio)
│  └─ Aura models via /v1/speak
│     ├─ One-shot             →  REST  POST https://api.deepgram.com/v1/speak?model=aura-2-thalia-en
│     └─ Low-latency stream   →  WSS   wss://api.deepgram.com/v1/speak?model=aura-2-thalia-en
│
└─ Voice-agent TTS (turn-based lifecycle, barge-in, cross-turn consistency)
   └─ Flux TTS models via /v2/speak  — model is REQUIRED, and must be flux-*
      ├─ Pre-render a block   →  REST  POST https://api.deepgram.com/v2/speak?model=flux-alexis-en
      └─ Live conversation    →  WSS   wss://api.deepgram.com/v2/speak?model=flux-alexis-en

Full conversational voice agent (audio in, audio out)?
└─ WSS wss://agent.deepgram.com/v1/agent/converse
   Deepgram handles STT + your configured LLM + TTS internally

Analyze text for insights?
└─ REST POST /v1/read
   (summaries, sentiment, topics, intents)
```

## Speech-to-text: Nova (`/v1/listen`) versus Flux STT (`/v2/listen`)

Both families are actively maintained and industry-leading; they solve different problems, so match the choice to the use case.

| | Nova (`/v1/listen`) | Flux STT (`/v2/listen`) |
|---|---|---|
| Endpoint | `/v1/listen` | `/v2/listen` |
| Available models | `nova-3` (also `nova-3-medical`, `nova-3-pharma`), `nova-2`, `nova`, `enhanced`, `base` | `flux-general-en`, `flux-general-multi` |
| Best for | General transcription — captions, subtitles, call logs, batch | Conversational audio — voice agents, interactive assistants, turn-taking UIs |
| Output | Continuous transcript stream | Structured turn events + transcripts (built-in turn state machine) |
| Turn detection | Manual (`utterance_end_ms`, VAD events) | Built-in (EOT, eager-EOT, turn_index) |
| Transports | REST + WebSocket | WebSocket only |
| Intelligence overlays | Yes — `summarize`, `sentiment`, `topics`, `intents`, `diarize_model`, `redact`, etc. | No — smaller focused param set; no `smart_format` / `diarize_model` / `punctuate` |
| Mid-session reconfig | No (reconnect to change) | Yes (`Configure` message updates EOT thresholds, keyterms, language hints, and `numerals` live) |

**Choose Nova (`/v1/listen`, `model=nova-3`) when:**
- Generating captions, subtitles or transcripts for recorded media
- Running batch transcription over files (REST)
- Analytics overlays are needed (`summarize`, `sentiment`, `topics`, `intents`, `diarize_model`, `redact`)
- Streaming over WebSocket with your own turn-detection logic

**Choose Flux STT (`/v2/listen`, `model=flux-general-en`) when:**
- Building an interactive voice agent or assistant
- End-of-turn detection should be handled for you
- Low-latency turn signals and barge-in support matter
- EOT thresholds, keyterms, language hints or `numerals` must change mid-session without reconnecting

Migrating from Nova 3? See the official [Nova 3 → Flux migration guide](https://developers.deepgram.com/docs/flux/nova-3-migration).

## Text-to-speech: Aura (`/v1/speak`) versus Flux TTS (`/v2/speak`)

Both TTS families are actively maintained. `/v2/speak` is a **new endpoint, not a replacement**: `/v1/speak` is unchanged, with no aliasing, redirect or deprecation. The families do not overlap — Aura voices only on `/v1/speak`, Flux TTS voices only on `/v2/speak`.

| | Aura (`/v1/speak`) | Flux TTS (`/v2/speak`) |
|---|---|---|
| Endpoint | `/v1/speak` | `/v2/speak` |
| Models | `aura-2-*` (en, es, de, nl, fr, it, ja), `aura-*` | `flux-{voice}-{language}`, e.g. `flux-alexis-en` — English at launch |
| `model` param | Optional (defaults to `aura-asteria-en`) | **Required**; an `aura-*` string is rejected |
| Best for | Broadest voice catalog, multilingual, compressed audio, one-shot synthesis | Voice agents — streaming LLM output, barge-in, multi-turn conversations |
| Mental model | Text buffer → audio stream | Streaming-first, turn-based conversation |
| Turn lifecycle | None | `SpeechStarted` → audio → `Flushed` → `SpeechMetadata` per turn (server-assigned `speech_id`) |
| Cross-turn context | None (reconnect to reset) | Prosody persists across turns automatically — no API surface |
| Transports | REST + WebSocket | REST (batch) + WebSocket (streaming) |
| Streaming encodings | `linear16`, `mulaw`, `alaw` | `linear16`, `mulaw`, `alaw` — raw audio only |
| Batch encodings | `mp3`, `opus`, `flac`, `aac`, `linear16`, `mulaw`, `alaw` + `container` / `bit_rate` | Same — but batch-only; the socket rejects them |
| Interruption | `Clear` discards the buffer, no feedback | `Interrupt` → `SpeechInterrupted` with `text_spoken` / `text_remaining` |
| Mid-stream reconfig | No (fixed at connection) | Yes — `Configure` updates `speed` only |
| `speed` | `0.7` to `1.5`, Aura-2, English and Spanish only | `0.5` to `1.5` in `0.05` steps; capped at `1.15` when the text carries a pause marker (`PAUSE_SPEED_CAP_EXCEEDED` above that); see Inline controls for the pronunciation rule |
| `expressivity` | Not supported | `-2`…`2`, default `0` (beta; fixed for the connection) |
| Inline controls | Pronunciation `\{"word":"...","pronounce":"<IPA>"\}` (GA on Aura-2, English and Spanish, input up to 2000 characters, combinable with `speed`); no pause control | Pronunciation (Early Access, both transports) only with `speed` exactly `1.0`: `CONTROL_COMBINATION_INVALID` on batch, `DATA-0002` on the socket; pause `\{pause:500ms\}` on batch only, 500 to 3000 ms in 100 ms steps, at most 8 per request |
| Voice Agent `provider.version` | `v1` (the default when a provider is specified) | `v2` (required) |

**Choose Aura (`/v1/speak`) when:**
- A language other than English, or a specific Aura voice, is needed
- Compressed output (`mp3`, `opus`, `flac`, `aac`) is needed inside a Voice Agent, where Flux TTS returns `INVALID_SETTINGS`; on batch REST both families serve those encodings
- You are already on Aura and nothing in Flux TTS pulls you over — v1 is unchanged

**Choose Flux TTS (`/v2/speak`) when:**
- Building a voice agent, phone assistant or customer-service bot
- Streaming LLM tokens to a speaker in real time, wanting the lowest time-to-first-audio
- The user may barge in mid-response and you must know what they actually heard
- Tone should carry across turns without managing state yourself
- Pre-rendering fixed audio (IVR prompts, notifications) in a Flux TTS voice — use batch REST

Migrating from Aura? See [Migrating from Aura to Flux TTS](https://developers.deepgram.com/docs/flux-tts/migrating) and [Batch vs Streaming](https://developers.deepgram.com/docs/flux-tts/batch-vs-streaming).

## API domains

| Domain | REST | WebSocket | Reference |
|--------|------|-----------|-----------|
| Listen v1 — STT, Nova models | `POST /v1/listen` | `wss://api.deepgram.com/v1/listen` | [listen.md](references/listen.md) |
| Listen v2 — STT, Flux STT (conversational) | — | `wss://api.deepgram.com/v2/listen` | [listen.md](references/listen.md) |
| Speak v1 — TTS, Aura models | `POST /v1/speak` | `wss://api.deepgram.com/v1/speak` | [speak.md](references/speak.md) |
| Speak v2 — TTS, Flux TTS (turn-based) | `POST /v2/speak` | `wss://api.deepgram.com/v2/speak` | [speak.md](references/speak.md) |
| Voice Agent | `GET agent.deepgram.com/v1/agent/settings/think/models`; reusable agent configurations at `/v1/projects/{project_id}/agents` (`GET`, `POST`) and `/v1/projects/{project_id}/agents/{agent_id}` (`GET`, `PUT`, `DELETE`); agent variables at `/v1/projects/{project_id}/agent-variables` (`GET`, `POST`) and `/v1/projects/{project_id}/agent-variables/{variable_id}` (`GET`, `PATCH`, `DELETE`) | `wss://agent.deepgram.com/v1/agent/converse` | [agent.md](references/agent.md) |
| Read (Intelligence) | `POST /v1/read` | — | [read.md](references/read.md) |
| Models | `GET /v1/models`, `GET /v1/models/{model_id}`, `GET /v1/projects/{project_id}/models`, `GET /v1/projects/{project_id}/models/{model_id}`; `include_outdated=true` on either list call also returns non-latest model versions | none | [models.md](references/models.md) |
| Projects | `/v1/projects/*` | — | [projects.md](references/projects.md) |
| Auth | `POST /v1/auth/grant` | — | [auth.md](references/auth.md) |
| Self-Hosted | `/v1/projects/*/self-hosted/*` | — | [self-hosted.md](references/self-hosted.md) |

## Mistakes to avoid

### All APIs

1. **Feature flags are query parameters, except Voice Agent and the v2 mid-session updates.** On `/v1/listen`, `/v2/listen`, `/v1/speak` and `/v2/speak`, initial options go on the URL. Listen bodies carry audio (REST) or audio frames (WebSocket); Speak bodies carry text (the REST JSON `text` field, or WebSocket `Speak` messages). The exceptions: `/v1/agent/converse` takes no URL query parameters at all (configuration goes in the `Settings` message); `/v2/listen` accepts a `Configure` message after connecting to update EOT thresholds, keyterms, language hints and `numerals` mid-session; `/v2/speak` accepts a `Configure` updating `speed` only. Note too that `/v2/listen` has a much smaller parameter set than `/v1/listen` — `smart_format`, `diarize_model` and `punctuate` are unavailable there.
2. **Rate limits count concurrent connections, not total requests.** A 429 means too many simultaneous open connections, not excessive request volume. Diarization and other compute-heavy features shrink the concurrency allowance further. Limits apply per project rather than per API key and differ by region; the [API Rate Limits](https://developers.deepgram.com/reference/api-rate-limits) page holds the per-region concurrency tables.

### STT WebSocket (`/v1/listen`)

3. **KeepAlive goes as a text frame, not binary.** Ten seconds without audio closes the connection, so send `{"type":"KeepAlive"}` as a text (JSON) frame every 3–5 seconds during silence. Sent as binary it causes transcription delays — the audio pipeline chokes — rather than being a silent no-op.
4. **Never send empty byte payloads.** A zero-length binary frame to `/v1/listen` is treated as a close and terminates the connection. Check packet length before sending.
5. **`encoding` must match the actual audio.** Declaring `encoding=linear16` while sending opus earns a DATA-0000 error or garbled output. Omit `encoding` entirely for containerised formats (mp3, wav, ogg); Deepgram detects them automatically.
6. **Timestamps reset on reconnect.** Each new WebSocket connection restarts at 00:00:00. Real-time apps must carry a timestamp offset across reconnections or silently corrupt their transcript timeline.

### TTS WebSocket (`/v1/speak`)

7. **Do not send empty text.** A `Speak` message with an empty `text` field returns a 400; validate input first.
8. **Character rate limiting (DATA-0001) means slow down, not retry.** Reduce how fast text chunks are submitted; immediate retries compound the problem.

### Flux TTS (`/v2/speak`)

9. **`model` is required and must be a `flux-*` voice.** Unlike `/v1/speak` there is no default, and a connection or request without `model` is rejected. Aura strings are rejected on `/v2/speak` and Flux voices are not served by `/v1/speak`; the families never mix. Model strings look like `flux-{voice}-{language}`, e.g. `flux-alexis-en`, with no version segment — generations roll forward behind a stable name, as with Flux STT.
10. **`Flush` ends the turn; it is not a v1-style buffer flush.** There is no `Finalize` — it is folded into `Flush`. Audio streams on its own before you flush, so do not wait to send text. Take the turn's `SpeechMetadata`, not `Flushed`, as the end-of-turn signal: it arrives once all the turn's audio has been sent and carries billing and timing counts, so client-side character or duration tracking can be dropped. The server assigns the turn's `speech_id`; never send one.
11. **Streaming is raw audio only and rejects anything unrecognised.** The WebSocket emits non-containerised audio, so `encoding` is limited to `linear16` (default), `mulaw` or `alaw`. Compressed and containerised encodings (`mp3`, `opus`, `flac`, `aac`) and the `container`, `bit_rate`, `callback`, `callback_method` and `priority` parameters are **batch-only**; sending them to the socket fails the connection, as does any unknown or misspelled parameter. Compressed output means the batch REST transport.
12. **Insert whitespace between separate generations; the server will not.** Text normalisation runs before synthesis, but successive `Speak` messages concatenate verbatim: `"Hello world."` then `"How are you?"` is processed as `"Hello world.How are you?"`, causing sentence-boundary artifacts. Add a single space — or the right separator for non-whitespace languages — when stitching a reply, a tool-call result and another reply. Send plain text: SSML is not interpreted, and the only markup honoured is Flux TTS's own escaped inline controls. A pronunciation override `\{"word":"...","pronounce":"<IPA>"\}` works on both transports (Early Access) but only at `speed` 1.0; a pause marker `\{pause:500ms\}` is batch-only. A pause marker on the socket, or a pronunciation control on a socket whose `speed` is not 1.0, fails the connection with `DATA-0002`. On batch `POST /v2/speak` the same violations are a 400 whose `err_code` names the rule: `CONTROL_COMBINATION_INVALID` (pronunciation with a pause, or with a `speed` other than `1.0`), `PAUSE_SPEED_CAP_EXCEEDED` (a pause marker with `speed` above `1.15`), `BREAK_OUT_OF_RANGE` (a pause outside 500 to 3000 ms), `BREAK_INCREMENT_INVALID` (a pause off the 100 ms grid), `BREAKS_LIMIT_EXCEEDED` (more than 8 pause markers, or two with no text between them), `BREAK_SYNTAX_INVALID` (a malformed marker, such as a simple marker without backslashes or an escaped structured marker). A `speed` of exactly `1.0` never counts as a speed control and triggers none of these. See [Speed, Pause, Pronunciation](https://developers.deepgram.com/docs/tts-voice-controls).

### Voice Agent (`/v1/agent/converse`)

13. **Send `Settings` before any audio.** The agent ignores everything until it receives and acknowledges the Settings configuration; message ordering is strictly required.
14. **`agent.speak.provider.version` selects the TTS family — and omitting `agent.speak` now yields Flux TTS.** Set `version` to `v2` for Flux TTS or `v1` for Aura; specifying a provider while omitting `version` defaults to `v1`. Omit `agent.speak` entirely and the agent defaults to Flux TTS with the `flux-kit-en` voice. Switch families by changing `version` and `model` together — a `flux-*` model under `v1`, or an `aura-*` model under `v2`, is invalid:

```json
    { "agent": { "speak": { "provider": { "type": "deepgram", "version": "v2", "model": "flux-alexis-en" } } } }
    ```

15. **`GET /v1/agent/settings/think/models` lives on `agent.deepgram.com`, not `api.deepgram.com`.** The list of LLMs nameable in `agent.think.provider` returns **404 on `api.deepgram.com`** and 200 on `agent.deepgram.com` — same key, same path, different host, so a client with one hardcoded base URL silently gets a 404 that looks like a missing feature. The three regional `api.*` hosts serve it too.

### Flux STT (`/v2/listen`)

16. **Use `/v2/listen` with a `flux-general-*` model.** Two are served: `flux-general-en` (English) and `flux-general-multi` (multilingual, and the only model accepting `language_hint` / `language_hints`). `/v1/listen` does not support Flux STT, and `model=flux` alone is not valid. Leave out `language` and `encoding` parameters for containerised audio.
17. **`Configure` updates EOT thresholds, keyterms, language hints and `numerals` mid-session.** Unlike `/v1/listen`, Flux STT reconfigures live after connecting — no reconnect to change turn-detection sensitivity, boost new keyterms, re-bias language detection (`language_hints`, `flux-general-multi` only), or switch `numerals` on for a PIN or order number:

```json
    { "type": "Configure", "thresholds": { "eot_threshold": 0.8, "eot_timeout_ms": 3000 }, "keyterms": ["Deepgram"] }
    ```

The server replies `ConfigureSuccess`, echoing the full active configuration including `numerals` rather than only the fields sent, or `ConfigureFailure` with `code` and `description` identifying the rejected configuration. Omitted threshold fields keep their current values.

18. **`ForceEndTurn` outside a turn is a `Warning`, not an error, and the socket stays open.** Sending `{"type":"ForceEndTurn"}` with no turn in progress returns `{"type":"Warning","code":"FORCE_END_TURN_NO_ACTIVE_TURN","description":"Received ForceEndTurn while no turn was active; the request was ignored."}` and the connection continues; do not treat it as fatal or reconnect. `references/listen.md` shows the message shape (`ListenV2Warning`: `code`, `description`, `request_id`, `sequence_id`), where `code` is a free string, so individual codes such as `FORCE_END_TURN_NO_ACTIVE_TURN` come from the [Force End Turn](https://developers.deepgram.com/docs/flux/force-end-turn) docs. When `ForceEndTurn` does land mid-turn, the resulting `TurnInfo` carries `event: "EndOfTurn"` with `trigger: "manual"`. `trigger` is `model` | `manual` | `timeout`, appears on `EndOfTurn` and nowhere else, and is an open enum — tolerate unrecognised values.

### Nova diarization (`/v1/listen`)

19. **Use `diarize_model`, and never alongside `diarize`.** `diarize` is deprecated; `diarize_model` both enables diarization and picks the version, so `diarize=true` is unnecessary — and sending both fails the request: `400 "diarize_model cannot be used together with diarize or diarize_version."`. Values are `latest`, `v1` and `v2` for batch (`latest` is currently v2), `latest` or `v1` for streaming. With diarization on, `metadata.diarize_info` reports which model actually ran (`{"model_uuid": …, "arch": "v2"}`) — the only way to tell what `latest` resolved to.

### Text and audio intelligence (`/v1/read`, `/v1/listen`)

20. **`language` is required on `/v1/read` and validated before anything else.** There is no default: omitting it returns `400 INVALID_QUERY_PARAMETER` with "Failed to deserialize query parameters: missing field `language`", masking every other problem in the request. English only — `language=multi` is rejected, and `en-US` is accepted but echoed back as `en`. Two further `/v1/read` shapes: the JSON body takes **exactly one** of `text` or `url` (both or neither gives `PAYLOAD_ERROR`, and `url` must point at a plain-text document, since audio gives `REMOTE_CONTENT_ERROR`), and it is POST-only (`GET` and a WebSocket upgrade both return 405). `summarize` on `/v1/read` accepts `v2` as well as `true`. Result paths differ per endpoint — `/v1/read` returns `results.summary.text`, `/v1/listen` returns `results.summary.short` — so code handling both must branch. (`sentiment` maps to `results.sentiments` on both.)
21. **On the Nova streaming socket only `detect_entities` works, and the other four fail three different ways.** `detect_entities=true` is supported and puts `entities` at the **top level** of each `Results` message, beside `channel`, not inside `channel.alternatives[0]`. The rest are prerecorded-only: `summarize` fails the handshake with `400 "Summarization is not available for streaming."`; `topics` and `intents` fail it with `403 UNAUTHORIZED_FEATURES_REQUESTED`, which reads like a key-permissions problem even when the same key's prerecorded calls return 200; and `sentiment` is the trap — the handshake succeeds, no error is ever sent, and sentiment simply never appears.

### Authentication

22. **JWT TTL applies only to the initial handshake.** Tokens default to 30 seconds; once the WebSocket connection is established, expiry does not close it. Tokens are needed only for the upgrade request.

## SDK-specific skills

This `api` skill covers the product contracts — endpoints, query parameters, message shapes — identical across SDKs. For **language-idiomatic code** (imports, async patterns, builder APIs, common errors), install the SDK-specific skills. Each Deepgram SDK publishes 7 product skills named `deepgram-{lang}-{product}` (for example `deepgram-python-speech-to-text`, `deepgram-js-voice-agent`); the `deepgram-{lang}-` prefix avoids collisions when installing from several SDKs.

```bash
# Install all skills from a specific SDK
npx skills add deepgram/deepgram-python-sdk     # Python
npx skills add deepgram/deepgram-js-sdk         # JavaScript / TypeScript
npx skills add deepgram/deepgram-java-sdk       # Java
npx skills add deepgram/deepgram-go-sdk         # Go
npx skills add deepgram/deepgram-rust-sdk       # Rust
npx skills add deepgram/deepgram-dotnet-sdk     # C# / .NET

# Or install a specific product skill from one SDK (note the deepgram-{lang}- prefix)
npx skills add deepgram/deepgram-python-sdk --skill deepgram-python-speech-to-text
npx skills add deepgram/deepgram-js-sdk     --skill deepgram-js-voice-agent
```

Swift and Kotlin SDK skills are unlisted because those repositories are not public and `npx skills add` cannot reach them. For browser work, open the `browser-agent` skill, covering the four Browser Agent SDK packages on npm (`@deepgram/agents`, `@deepgram/react`, `@deepgram/ui`, `@deepgram/agents-widget`).

## Related Deepgram skills

| Skill | Purpose |
|---|---|
| `recipes` | Minimal runnable snippets per feature per language |
| `examples` | Full integration examples with third-party platforms (Twilio, LiveKit, etc.) |
| `starters` | Runnable starter apps (framework × feature matrix) |
| `docs` | Navigate Deepgram documentation |
| `audio-intelligence` | The `summarize`, `sentiment`, `topics`, `intents`, and `detect_entities` parameters on `/v1/listen` |
| `text-intelligence` | `POST /v1/read` for text you already have |
| `browser-agent` | The Browser Agent SDK packages for running an agent in a browser |
| `cli` | `deepctl` for shell and CI work |
| `self-hosted` | Running Deepgram on your own GPUs |
| `setup-mcp` | Install the Deepgram MCP server |

## Documentation

- [API Reference](https://developers.deepgram.com/reference/deepgram-api-overview)
- [Speech-to-Text Getting Started](https://developers.deepgram.com/docs/stt/getting-started)
- [Text-to-Speech Docs (Aura)](https://developers.deepgram.com/docs/tts-rest)
- [Flux TTS Overview](https://developers.deepgram.com/docs/flux-tts/overview)
- [Voice Agent Docs](https://developers.deepgram.com/docs/voice-agent)
- [Voice Agent TTS Models](https://developers.deepgram.com/docs/voice-agent-tts-models)
- [Audio Intelligence](https://developers.deepgram.com/docs/audio-intelligence)
- [Self-Hosted Deployments](https://developers.deepgram.com/docs/self-hosted-introduction)
- [Regional Endpoints](https://developers.deepgram.com/reference/regional-endpoints)
- [Custom Endpoints](https://developers.deepgram.com/reference/custom-endpoints)
- [API Rate Limits](https://developers.deepgram.com/reference/api-rate-limits) — per-region concurrency tables for every API; limits apply per project, not per API key
- [Working with Concurrency Rate Limits](https://developers.deepgram.com/docs/working-with-concurrency-rate-limits)
