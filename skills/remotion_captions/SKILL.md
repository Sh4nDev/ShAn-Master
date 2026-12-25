---
name: remotion-captions
description: Transcribing, displaying and animating captions in Remotion
version: 4.0.538
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

# Remotion Captions

Captions are handled as JSON throughout, using the [`Caption`](https://www.remotion.dev/docs/captions/caption.md) type from `@remotion/captions`:

```ts
import type { Caption } from "@remotion/captions";
```

Its shape:

```ts
type Caption = {
  text: string;
  startMs: number;
  endMs: number;
  timestampMs: number | null;
  confidence: number | null;
  pageBreakAfter?: boolean;
};
```

## Which file to load for which job

- **Generating captions** by transcribing video or audio: [transcribe-captions.md](transcribe-captions.md)
- **Displaying captions** inside the video: [display-captions.md](display-captions.md)
- **Importing captions** from an `.srt` file: [import-srt-captions.md](import-srt-captions.md)

## Afterwards

When the caption work is done, load the Remotion Best Practices skill, and open Remotion Studio if it is not already open — unless the user said otherwise.
