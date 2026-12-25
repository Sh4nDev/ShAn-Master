---
name: "transcribe"
description: "Turn audio into text, optionally labelling who spoke when, with hints for known speakers. Use for transcribing recordings, pulling text out of audio or video, and diarising interviews or meetings."
metadata:
  opencode/autoinvoke: true
---

# Transcribing Audio

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Transcription runs through OpenAI, with speaker diarisation available when asked for. The bundled CLI is the default route because it makes runs deterministic and repeatable.

## Workflow

1. Collect the inputs: audio file path(s), the wanted response format (`text`, `json`, or `diarized_json`), an optional language hint, and any reference clips for known speakers.
2. Confirm `OPENAI_API_KEY` is set. If it is not, ask the user to set it locally — never to paste the key into chat.
3. Run the bundled `transcribe_diarize.py` CLI with sensible defaults, which means fast plain-text transcription unless told otherwise.
4. Check the result: transcription quality, speaker labels, segment boundaries. If something is off, change one thing and rerun.
5. Save outputs under `output/transcribe/` when working in this repo.

## Choosing model and options

- Plain fast transcription is the default: `gpt-4o-mini-transcribe` with `--response-format text`.
- Speaker labels mean switching both model and format together: `--model gpt-4o-transcribe-diarize --response-format diarized_json`.
- Audio longer than about 30 seconds keeps `--chunking-strategy auto`.
- The diarise model does not accept prompting, so do not try to steer it that way.

## Output layout

Evaluation runs go in `output/transcribe/<job-id>/`. When transcribing several files, use `--out-dir` so outputs do not overwrite each other.

## Dependencies

Prefer `uv`:

```
uv pip install openai
```

If `uv` is unavailable:

```
python3 -m pip install openai
```

## Environment

Live calls require `OPENAI_API_KEY`. When it is missing, point the user to create one in the OpenAI platform UI and export it in their shell. The full key never gets pasted into chat.

## Locating the CLI

Set the path once:

```bash
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
export TRANSCRIBE_CLI="$CODEX_HOME/skills/transcribe/scripts/transcribe_diarize.py"
```

User-scoped skills live under `$CODEX_HOME/skills`, which defaults to `~/.codex/skills`.

## Quick-start commands

One file, fast text defaults:

```
python3 "$TRANSCRIBE_CLI" \
  path/to/audio.wav \
  --out transcript.txt
```

Diarisation with known speakers (up to four):

```
python3 "$TRANSCRIBE_CLI" \
  meeting.m4a \
  --model gpt-4o-transcribe-diarize \
  --known-speaker "Alice=refs/alice.wav" \
  --known-speaker "Bob=refs/bob.wav" \
  --response-format diarized_json \
  --out-dir output/transcribe/meeting
```

Plain text, stated explicitly:

```
python3 "$TRANSCRIBE_CLI" \
  interview.mp3 \
  --response-format text \
  --out interview.txt
```

## Reference

`references/api.md` covers supported formats, limits, response formats, and notes on known-speaker references.
