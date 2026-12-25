---
name: remotion-studio
description: Previewing a Remotion video in Studio
version: 4.0.538
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

# Remotion Studio

Whenever you create or edit a video, start Studio and open its preview as soon as the project can run — before building the composition — and keep it open while you work so the user can watch changes and steer.

In Cursor, run Studio without `--no-open` and the browser opens automatically:

```bash
npx remotion studio
```

Other agent clients can do the same. If you have an in-app browser and intend to use it, suppress the automatic open instead:

```bash
npx remotion studio --no-open
```

Either way the URL gets printed: if Studio is already running for the project, the command prints the URL and exits; otherwise a long-running process starts and prints its URL. With `--no-open`, open the exact printed URL in the in-app browser and verify Studio loads; once a composition exists, verify its video preview loads too. Never use `--no-open` when you cannot open the URL in the in-app browser.

## Useful flags

| Argument | Purpose |
| --- | --- |
| `--log=<level>` | Logging level: `error`, `warn`, `info` (default), or `verbose` |
| `--port=<number>` | Request a specific Studio server port; otherwise Remotion finds a free one |
| `--force-new` | Start another Studio instance even when one is already running for the same project and port |
