---
name: audio-intelligence
description: >
  Go beyond transcription to analyse what audio says. Use it when a task mentions
  "audio intelligence", "sentiment", "sentiment analysis", "summarize a recording",
  "summarization", "topics", "topic detection", "intents", "intent recognition",
  "entity detection", "detect entities", "extract names and amounts from a call",
  or "analyze a call recording". The capability is five query parameters on the
  speech-to-text endpoint /v1/listen (summarize, sentiment, topics, intents,
  detect_entities), not a separate API. Covers the prerecorded-only and English-only
  limits, where each result sits in the JSON, and the errors crossing a limit produces.
  Routes onward to the api, docs, recipes, starters and per-language SDK skills.
metadata:
  opencode/autoinvoke: true
---

# Deepgram Audio Intelligence

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

There is no separate audio-intelligence endpoint. Five query parameters ride on `/v1/listen`, the endpoint that already returns the transcript, so one call brings back transcript and analysis together. This skill gets a verified request working and states the limits exactly.

## Decide where you belong first

- **Input is audio** — a file, a URL, a call recording — and you want analysis: stay here, `POST https://api.deepgram.com/v1/listen`.
- **Input is already text** — transcript, email, chat log, support ticket: these parameters do not apply. The Read API, `POST /v1/read`, is the route; open the `text-intelligence` skill.
- **Transcript only**: drop these parameters and open the `speech-to-text` skill.
- **Streaming live audio**: check the matrix — `detect_entities` is the only one that works.

## Feature matrix

| Parameter | Prerecorded | Streaming (`wss`) | Language |
|---|---|---|---|
| `summarize=v2` (or `summarize=true`) | yes | **no** | English only; an explicit non-English `language` is a 400 (mistake 3 covers `detect_language`) |
| `sentiment=true` | yes | **no** | English only |
| `topics=true` | yes | **no** | English only |
| `intents=true` | yes | **no** | English only |
| `detect_entities=true` | yes | **yes** | English only |

`detect_entities` is the odd one out twice: the only feature that runs on the live socket, and the only one missing from the Read API. Streaming entity detection works on Nova, Nova-2, Nova-3 and Enhanced — not on Base models or Flux STT. [2]

## A verified request

```bash
curl -s -X POST 'https://api.deepgram.com/v1/listen?model=nova-3&smart_format=true&summarize=v2&sentiment=true&topics=true&intents=true&detect_entities=true' \
  -H "Authorization: Token $DEEPGRAM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://dpgr.am/spacewalk.wav"}'
```

That returns 200, with the analysis scattered across the response rather than gathered in one place:

| Result | Path |
|---|---|
| Summary | `results.summary.short` (with `results.summary.result` = `"success"`) |
| Sentiment per segment | `results.sentiments.segments[]` — `text`, `start_word`, `end_word`, `sentiment`, `sentiment_score` |
| Sentiment overall | `results.sentiments.average` — `sentiment`, `sentiment_score` |
| Sentiment per word | `results.channels[0].alternatives[0].words[]` gains `sentiment` and `sentiment_score` |
| Topics | `results.topics.segments[].topics[]` — `topic`, `confidence_score` |
| Intents | `results.intents.segments[].intents[]` — `intent`, `confidence_score` |
| Entities | `results.channels[0].alternatives[0].entities[]`: `label`, `value`, `raw_value`, `confidence`, `start_word`, `end_word` |

Mind the plural: the parameter is `sentiment`, the result key `sentiments`. `metadata` gains a `summary_info`, `sentiment_info`, `topics_info` and `intents_info` block per enabled feature, each carrying `model_uuid`, `input_tokens` and `output_tokens`. `sentiment_score` spans `-1` to `1`, with the neutral/positive and neutral/negative break at `0.333...` either side of zero; topic and intent `confidence_score` spans `0` to `1`. [3] Entity labels return uppercased (`NAME`, `ORGANIZATION`, `LOCATION_CITY`, `MONEY`, `DATE_INTERVAL`, `CARDINAL`). `value` holds the formatted text, `raw_value` the text as spoken, present when a formatting feature such as `smart_format` is on. [4] Deepgram documents 59 entity types; `redact` accepts 56 of them — `cardinal`, `ordinal` and `percent` are detected but invalid as `redact` values, and passing one returns a 400. [6]

`summarize` needs over 50 words of speech. Shorter input gets the original text back as `summary.short`, with no summarization tokens billed in or out — so a zero-token `summary_info` on a short clip is not a failure. [3]

On the live socket, `detect_entities=true` adds a **top-level** `entities` array to `Results` messages, beside `channel`, not inside `channel.alternatives[0]`. Read entities only where `is_final` is `true`: interim results can carry the key too, usually `[]`, sometimes populated, and those values are not final. A final result with nothing detected carries `"entities": []`. Field shape matches the table above, `raw_value` included when formatting is on. [4]

So entities arrive complete, the server holds a final result until the speaker moves to non-entity speech, 3 seconds of silence pass, or a `Finalize` message arrives. `no_delay=true` forces immediate finalization and leaves entities missed or incomplete in many cases — send it only when latency matters more than entity accuracy. [4]

## Narrowing topics and intents

`custom_topic` and `custom_intent` are repeatable, up to 100 of each, and add your own labels. `custom_topic_mode` / `custom_intent_mode` accept `extended` (the default: your labels plus the model's) or `strict` (yours only). Under `strict`, no match means `"segments": []`, which looks broken but is not. Start with `extended`. [3]

## Mistakes that bite

1. **Expecting these on streaming.** `summarize` fails the WebSocket handshake with 400 `"Summarization is not available for streaming."`. `topics` and `intents` fail it with 403 `{"err_code":"UNAUTHORIZED_FEATURES_REQUESTED","err_msg":"Project does not have access to the requested feature/s [\"topics\"]."}` — which reads as a permissions problem but is not: the same key's prerecorded `topics` requests succeed, and the docs matrix lists streaming as unsupported for both. [2] `sentiment` is worse: the handshake **succeeds** and no sentiment ever arrives. Only `detect_entities` works.
2. **Expecting non-English to fail loudly.** It does not. With `language=es` on real Spanish audio, `sentiment`, `topics`, `intents` and `detect_entities` return **HTTP 200** with the transcript, the analysis keys silently absent, and the reason only in `metadata.warnings`: `[{"parameter":"sentiment","type":"unsupported_language","message":"Sentiment is only supported for English."}]`, plus `"Topics are only supported for English."`, `"Intents are only supported for English."` and `"Entity detection is only supported for English."`. Read `metadata.warnings` before concluding the model found nothing.
3. **Assuming `summarize` behaves likewise.** With an explicit `language` it is the exception: `language=es` is a hard 400, `{"err_code":"Bad Request","err_msg":"Summarization v2 not supported for non-English languages"}`, and `language=multi` earns the same. Under `detect_language=true` with non-English speech it behaves like the others: HTTP 200, a `metadata.warnings` entry with `"parameter":"summarize"` and `"type":"unsupported_language"`, and `results.summary` present with `"result":"failure"` and a `short` string explaining the feature is English only. Check `summary.result` before using `summary.short`. [3]
4. **`language=multi` as a workaround.** It is not one. For `sentiment`, `intents` and `topics`, `multi` returns analysis when the detected speech is English and drops it with the same `metadata.warnings` when it is not — the same request succeeds or silently degrades depending on what the caller said. `summarize` with `language=multi` is a 400.
5. **`summarize=v1`.** Returns 400 `"To use the summarize feature, please use 'summarize=true' or 'summarize=v2'. The 'summarize=v1' parameter is deprecated."` Use `v2`; `true` is accepted and returns the same `summary.short` shape.
6. **Hunting for `results.summary.text`.** That is the Read API's shape; on `/v1/listen` the summary lives at `results.summary.short`.
7. **Putting any of these on Flux STT.** `/v2/listen` rejects all five at the handshake with 400 `{"err_code":"INVALID_QUERY_PARAMETER","err_msg":"Unknown query parameters: detect_entities"}`, and likewise naming `summarize`, `sentiment`, `topics` or `intents`. Transcribe with Flux STT, then send the transcript to `/v1/read`.
8. **Using these to mask PII.** Detection returns entities; it removes nothing. Masking is `redact`, a speech-to-text parameter that rejects `cardinal`, `ordinal` and `percent` (see the entity-type counts above). [6]

## Pricing

Turning these features on changes what a request costs. Rates and the billing model move, so read <https://deepgram.com/pricing> rather than any figure quoted in a skill.

## Use a different skill when

- Input is text, not audio, or you need the Read API's input limits: `text-intelligence` (`/v1/read`).
- You want every parameter and the full response schema: `api`, `references/listen.md`.
- Transcription, diarization, redaction or captions only: `speech-to-text`.
- A runnable demo app: `starters`. There is no `audio-intelligence` starter; the `text-intelligence` feature (13 frameworks) is the Read API app.
- A snippet under 50 lines: `recipes`, "Audio Intelligence `v1`" — `summarize`, `sentiment`, `topics`, `intents`, `entities` in Python, JavaScript, Go, .NET, Java, Rust and the CLI. [7]
- Language-idiomatic SDK code: install `deepgram-{js,python,java,go,rust,dotnet}-audio-intelligence` from the matching SDK repository (`npx skills add deepgram/deepgram-python-sdk`, and so on).
- Finding a docs page: `docs`. Docs inside your editor: `setup-mcp`.

## Sources

1. https://developers.deepgram.com/docs/audio-intelligence (getting started)
2. https://developers.deepgram.com/docs/stt-intelligence-feature-overview (the prerecorded/streaming/language matrix, and the streaming entity-detection model footnote)
3. https://developers.deepgram.com/docs/summarization, https://developers.deepgram.com/docs/sentiment-analysis, https://developers.deepgram.com/docs/topic-detection, https://developers.deepgram.com/docs/intent-recognition
4. https://developers.deepgram.com/docs/detect-entities
5. https://developers.deepgram.com/docs/language and https://developers.deepgram.com/docs/models-languages-overview
6. https://developers.deepgram.com/docs/supported-entity-types (59 entity types, 56 of them valid `redact` values) and https://developers.deepgram.com/docs/redaction
7. https://github.com/deepgram/recipes/blob/main/COVERAGE.md ("Audio Intelligence `v1`" section)
8. https://developers.deepgram.com/reference/speech-to-text/listen-pre-recorded and https://developers.deepgram.com/reference/speech-to-text/listen-streaming
9. https://developers.deepgram.com/docs/errors and https://deepgram.com/pricing
