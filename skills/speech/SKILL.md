---
name: "speech"
description: "Generate spoken audio — narration, voiceover, accessibility reads, IVR prompts, single clips or batches — through the OpenAI Audio API using the bundled CLI and built-in voices. Needs OPENAI_API_KEY for live calls; creating custom voices is out of scope."
metadata:
  opencode/autoinvoke: true
---

# Generating Speech

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill turns text into spoken audio for the current project: narration, demo voiceover, phone prompts, accessibility reads. The default model is `gpt-4o-mini-tts-2025-12-15` with built-in voices, and the bundled CLI is preferred because its runs are deterministic and reproducible.

## Scope

Use it for one clip from a piece of text, or for a batch of many lines becoming many files. The deciding question is simply how many outputs are wanted: several lines or prompts means batch mode, anything else is a single generation.

## Workflow

1. Settle single versus batch first.
2. Gather everything up front: the exact text (verbatim — it will not be rewritten), voice, delivery style, output format, and any constraints.
3. For a batch, write a temporary JSONL file under `tmp/` with one job per line, run it once, then delete the JSONL.
4. Turn the user's direction into a short labelled instruction spec (see below) without touching the input text.
5. Run the bundled CLI, `scripts/text_to_speech.py`, with sensible defaults (`references/cli.md` has the flags).
6. For clips that matter, listen-check intelligibility, pacing, pronunciation, and whether constraints were honoured.
7. If iterating, change one thing at a time — voice, speed, or instructions — and re-check.
8. Save or return the finals, recording the text, instructions, and flags that produced them.

## Where files go

Intermediates (batch JSONL and the like) belong in `tmp/speech/` and get deleted afterwards. Final audio goes under `output/speech/` when working in this repo. `--out` and `--out-dir` control exact paths; keep filenames stable and descriptive so reruns land in the same place.

## Setup

Prefer `uv` for dependencies:

```
uv pip install openai
```

Without `uv`, fall back to `python3 -m pip install openai`.

Live calls need `OPENAI_API_KEY` in the environment. If it is missing, walk the user through it: create a key at https://platform.openai.com/api-keys, set it as an environment variable, and offer help with the exact steps for their OS and shell. Never ask them to paste the full key into chat — they set it locally and confirm when ready. If dependencies cannot be installed in the current environment, say precisely what is missing and how to install it locally.

## Defaults and hard rules

- Model: `gpt-4o-mini-tts-2025-12-15` unless another is requested.
- Voice: `cedar` by default; `marin` when a brighter tone is wanted. Built-in voices only — custom voice creation is outside this skill.
- The `instructions` parameter works on GPT-4o mini TTS models, not on `tts-1` or `tts-1-hd`.
- Input is capped at 4096 characters per request; split longer text into chunks.
- Rate limit: 50 requests per minute, and the CLI caps `--rpm` at 50.
- No live call without `OPENAI_API_KEY` present.
- End users must be told clearly that the voice is AI-generated.
- Call the API through the OpenAI Python SDK (`openai` package), never raw HTTP.
- Prefer the bundled CLI over writing fresh one-off scripts, and never modify `scripts/text_to_speech.py` — if something seems missing, ask the user first.

## Writing the instruction spec

Restate the user's direction as a short labelled spec. Making implicit details explicit is fine; inventing new requirements is not. "Narration for a demo" reasonably implies clear, steady pacing and a friendly tone. It does not license adding a persona, accent, or emotional style nobody asked for.

Include only the lines that apply:

```
Voice Affect: <overall character and texture of the voice>
Tone: <attitude, formality, warmth>
Pacing: <slow, steady, brisk>
Emotion: <key emotions to convey>
Pronunciation: <words to enunciate or emphasize>
Pauses: <where to add intentional pauses>
Emphasis: <key words or phrases to stress>
Delivery: <cadence or rhythm notes>
```

Keep it brief, add nothing the user did not provide or imply, and never rewrite the input text itself. Ask a question only when a missing detail genuinely blocks the work; otherwise proceed.

## Examples

A single narration clip:

```
Input text: "Welcome to the demo. Today we'll show how it works."
Instructions:
Voice Affect: Warm and composed.
Tone: Friendly and confident.
Pacing: Steady and moderate.
Emphasis: Stress "demo" and "show".
```

A batch of IVR prompts, one JSON object per line:

```
{"input":"Thank you for calling. Please hold.","voice":"cedar","response_format":"mp3","out":"hold.mp3"}
{"input":"For sales, press 1. For support, press 2.","voice":"marin","instructions":"Tone: Clear and neutral. Pacing: Slow.","response_format":"wav"}
```

## Instruction-writing habits

- Order the spec affect → tone → pacing → emotion → pronunciation/pauses → emphasis.
- Four to eight short lines is the sweet spot; avoid directions that fight each other.
- Names and acronyms benefit from pronunciation hints ("enunciate A-I") or a phonetic spelling in the text.
- On iterations, restate the invariants ("keep pacing steady") so unchanged qualities do not drift.
- Change one variable per follow-up.

Deeper principles live in `references/prompting.md`; ready-made specs in `references/sample-prompts.md`.

## Use-case guides

- Narration and explainers: `references/narration.md`
- Product demo voiceover: `references/voiceover.md`
- IVR and phone prompts: `references/ivr.md`
- Accessibility reads: `references/accessibility.md`

## Reference map

- `references/cli.md` — running single and batch jobs via `scripts/text_to_speech.py`: commands, flags, recipes.
- `references/audio-api.md` — API parameters, limits, voice list.
- `references/voice-directions.md` — instruction patterns with examples.
- `references/prompting.md` — how to structure instructions and iterate.
- `references/sample-prompts.md` — copy/paste instruction recipes, examples only.
- `references/narration.md`, `references/voiceover.md`, `references/ivr.md`, `references/accessibility.md` — per-use-case templates and defaults.
- `references/codex-network.md` — sandbox, network, and approval troubleshooting.
