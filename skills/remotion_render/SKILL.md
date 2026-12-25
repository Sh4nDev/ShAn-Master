---
name: remotion-render
description: Exporting a Remotion video or still
version: 4.0.538
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

# Rendering

## The basic commands

Render a video with:

```
npx remotion render
```

The full option list: https://www.remotion.dev/docs/cli/render.md

Render a single still instead:

```
npx remotion still
```

Options for that: https://www.remotion.dev/docs/cli/still.md

Several frames as images in one call use `render --frames`:

```bash
npx remotion render [composition-id] out/frames --frames=0,30,90 --image-format=png
```

See https://www.remotion.dev/docs/cli/render.md#--frames for the remaining options.

## Transparent video

For rendering a video that carries transparency, see [Transparent videos](./transparent-videos.md).
