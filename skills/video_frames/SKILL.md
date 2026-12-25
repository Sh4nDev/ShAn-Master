---
name: video-frames
description: Pull frames out of a video file with ffmpeg so a vision model can analyse them. Use when the user wants a video analysed, described, or summarised; wants frames or screenshots extracted; supplies a video (.mp4, .mov, .avi, .mkv, .webm, …) and asks about its visual content; wants scenes, objects, or events identified; or wants timestamps burned onto frames for temporal reference. Output is JPEG frames attachable to LLM prompts. Needs ffmpeg on PATH. Supports scene-change detection, per-model sizing (Claude/OpenAI/Gemini), quality presets (efficient/balanced/detailed/ocr), a grayscale high-contrast OCR mode, and automatic FPS from --max-frames.
---

# Extracting Video Frames for Analysis

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Vision models cannot watch video, but they can look at stills. This skill converts a video into JPEG frames sized and compressed for LLM vision, with three ways to choose which frames (fixed rate, scene detection, target count), quality presets, model-aware dimensions, and OCR-friendly processing.

## Prerequisite

ffmpeg and ffprobe installed and on PATH:

```bash
brew install ffmpeg  # macOS
```

## Workflow

1. Get the video file path from the user.
2. Run `scripts/extract_frames.py`.
3. Parse its JSON output for frame paths, resolution, and token estimates.
4. Read the frames as image attachments and analyse them.
5. Answer the user's question about the content.
6. Clean up temp directories afterwards.

## Quick start

The plainest invocation extracts one frame per second at balanced quality:

```bash
python3 scripts/extract_frames.py video.mp4
```

Usually better: state how many frames you want and let the script work out the rate.

```bash
python3 scripts/extract_frames.py video.mp4 --max-frames 30
```

`--max-frames` is preferred over hand-setting `--fps` because it adapts to any length and keeps the count predictable.

## Quality presets

A preset bundles maximum dimension, JPEG quality, and extra processing:

| Preset | Max dim | Quality | Extras | Suits |
|---|---|---|---|---|
| `efficient` | 768px | 5 | — | Bulk frames, long videos |
| `balanced` | 1024px | 3 | — | General analysis (default) |
| `detailed` | 1568px | 2 | — | Fine detail, small objects |
| `ocr` | 1568px | 1 | Grayscale, high contrast, sharpening | Reading text and documents |

```bash
# Long video, keep costs low
python3 scripts/extract_frames.py long_video.mp4 --max-frames 20 --preset efficient

# Text in a screencast
python3 scripts/extract_frames.py screencast.mp4 --max-frames 40 --preset ocr
```

Quality (1 is best, 31 worst) and max dimension can each be overridden on top of a preset:

```bash
python3 scripts/extract_frames.py video.mp4 --preset balanced --quality 1 --max-dimension 1568
```

## Scene-change detection

Instead of sampling at a fixed rate, detect visual scene changes and take one frame per scene. Ideal for material with distinct segments — presentations, edited footage, tutorials.

```bash
python3 scripts/extract_frames.py video.mp4 --scene-threshold 0.3
```

- `--scene-threshold` (0.0–1.0): sensitivity. Lower means more sensitive, catching smaller changes. Start at `0.3`, the default when the flag is used.
- `--min-scene-interval` (default 1.0): minimum seconds between detected scenes, preventing bursts during rapid cuts.

`--fps` and `--scene-threshold` exclude each other, and `--max-frames` works only with `--fps` mode, not scene detection.

```bash
# Presentation with clear slide transitions
python3 scripts/extract_frames.py presentation.mp4 --scene-threshold 0.2

# Action footage: less sensitive, at least 2s apart
python3 scripts/extract_frames.py action.mp4 --scene-threshold 0.5 --min-scene-interval 2.0
```

## Sizing for a specific model

`--target-model` resizes frames to dimensions aligned with a model's tile boundaries, minimising wasted tokens:

| Model | Max dim | Reasoning |
|---|---|---|
| `claude` | 1568px | Largest native resolution before auto-resize |
| `openai` | 768px | Aligned to the 512px tile grid (shortest side 768) |
| `gemini` | 768px | Aligned to 768px tile boundaries |
| `universal` | 768px | Sweet spot across models (default) |

```bash
# Maximum detail for Claude
python3 scripts/extract_frames.py video.mp4 --max-frames 30 --target-model claude

# Efficient tile packing for GPT-4o
python3 scripts/extract_frames.py video.mp4 --max-frames 30 --target-model openai
```

`--target-model` sets the max dimension unless `--max-dimension` is given explicitly; the explicit override wins. Token formulas, tile calculations, and optimal-dimension tables per model live in `references/llm-image-specs.md`.

## OCR and grayscale

For videos containing text — screencasts, presentations, documents, terminal recordings:

```bash
# The whole OCR pipeline via preset
python3 scripts/extract_frames.py screencast.mp4 --preset ocr --max-frames 40

# Manual flags, combinable with any preset
python3 scripts/extract_frames.py video.mp4 --grayscale --high-contrast
```

- `--grayscale` shrinks files by roughly 60% with no OCR accuracy loss.
- `--high-contrast` applies `contrast=1.3, brightness=0.05` to separate text from background.
- The `ocr` preset turns on both, plus unsharp-mask sharpening, at 1568px and quality 1.

## Choosing FPS manually

If you set `--fps` directly instead of `--max-frames`:

| Video length | FPS | Reasoning |
|---|---|---|
| Under 30s | 2–5 | Short clip; capture the detail |
| 30s–5min | 1 | Coverage balanced against frame count |
| 5–30min | 0.5 | Avoid an excessive pile of frames |
| Over 30min | 0.1–0.2 | Sample key moments only |

Keep the total under about 50 frames for sensible context usage; frame count is simply `duration_seconds * fps`. `--max-frames` remains the better default — it derives the rate itself and clamps it to 0.05–30.0 FPS.

## Timestamp overlay

```bash
python3 scripts/extract_frames.py video.mp4 --timestamps --max-frames 30
```

Each frame gets the source filename and an `hh:mm:ss` timestamp in the bottom-right corner, white text on a semi-transparent black box. Use it when specific moments need referencing.

## Full option list

| Option | Type | Default | Meaning |
|---|---|---|---|
| `video_path` | positional | required | Path to the video file |
| `--fps` | float | 1.0 | Frames per second; excludes `--scene-threshold` |
| `--scene-threshold` | float | — | Scene-change sensitivity 0.0–1.0; excludes `--fps` |
| `--min-scene-interval` | float | 1.0 | Minimum seconds between scene-change frames |
| `--max-frames` | int | — | Derive FPS to produce roughly N frames |
| `--preset` | choice | balanced | `efficient` / `balanced` / `detailed` / `ocr` |
| `--max-dimension` | int | — | Override max pixel dimension (longest edge) |
| `--quality` | int | — | JPEG quality 1–31, 1 best |
| `--target-model` | choice | — | `claude` / `openai` / `gemini` / `universal` |
| `--grayscale` | flag | off | Convert frames to grayscale |
| `--high-contrast` | flag | off | Boost contrast for text readability |
| `--timestamps` | flag | off | Overlay filename and timestamp |
| `--output-dir` | string | temp dir | Where extracted frames go |

## Output JSON

The script prints JSON to stdout:

```json
{
  "output_dir": "/tmp/video_frames_abc123/",
  "frames": ["/tmp/video_frames_abc123/frame_00001.jpg", "..."],
  "preset": "balanced",
  "resolution": { "width": 1024, "height": 576 },
  "token_estimate": {
    "frame_count": 30,
    "per_frame": {
      "claude": 787,
      "openai_high": 765,
      "openai_low": 85,
      "openai_patch": 934,
      "gemini": 258
    },
    "total": {
      "claude": 23610,
      "openai_high": 22950,
      "openai_low": 2550,
      "openai_patch": 28020,
      "gemini": 7740
    }
  },
  "summary": {
    "video_duration_seconds": 120.5,
    "extraction_method": "max_frames",
    "scene_changes_detected": null,
    "frames_extracted": 30,
    "estimated_total_tokens": {
      "claude": 23610,
      "openai_high": 22950,
      "openai_low": 2550,
      "openai_patch": 28020,
      "gemini": 7740
    }
  }
}
```

Check `token_estimate.total` against the model's context limits before attaching frames. Note that `openai_high` and `openai_low` describe legacy models (GPT-4o, GPT-4.1), while `openai_patch` covers newer ones (gpt-5.4+, gpt-5-mini, o4-mini); see `references/llm-image-specs.md`. On error, JSON with an `"error"` key goes to stderr and the exit code is 1.

## After extraction

Parse the JSON for the `frames` paths, confirm `token_estimate.total` fits the context budget, read each JPEG with the Read tool, analyse them to answer the question, and delete the output directory if it was a temp dir.
