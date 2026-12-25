---
name: remotion-best-practices
description: Router that points every Remotion task at the right specialist skill
version: 4.0.538
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

# Remotion Best Practices

## Respect edits the user made themselves

People often change code outside the conversation. If you spot a surprising change that appeared in the meantime, do not overwrite it — assume it was deliberate, or ask before touching it.

## Where each kind of work goes

- **Making a video:** whenever the user asks to make, create or build a new video or composition, load [Create a new Remotion video](./remotion-create/REFERENCE.md) — whether or not a Remotion project already exists. The same file covers setting up a brand-new project when none exists yet.
- **Writing markup:** for Remotion React markup, load [Remotion Markup Best Practices](./remotion-markup/REFERENCE.md).
- **Maps:** static maps, animated routes and markers, geographic explainers, Mapbox, MapLibre, MapTiler, GeoJSON, or 3D geographic flyovers — load [Remotion Maps](./remotion-maps/REFERENCE.md).
- **Multimedia in the browser:** trimming or cropping videos, reading their metadata and similar tasks — load [Remotion Multimedia](./remotion-multimedia/REFERENCE.md).
- **Interactivity:** well-structured markup lets users change things in the Studio and write the changes back to code. When that matters, load [Interactivity Best Practices](./remotion-interactivity/REFERENCE.md).
- **Captions:** load [Remotion Captions](./remotion-captions/REFERENCE.md).
- **SaaS, automation, applications:** for `<Player>`, rendering on Lambda, Vercel, Cloudflare or via Express.js, client-side rendering, or finding the right SaaS template, load the [Remotion SaaS skill](./remotion-saas/REFERENCE.md).
- **API and documentation lookups:** load [Remotion Docs](./remotion-docs/REFERENCE.md) to find and read current Remotion documentation.
- **Upgrading:** to move Remotion, related packages, compatible Mediabunny packages and the installed Remotion Agent Skills forward, load [Remotion Upgrade](./remotion-upgrade/REFERENCE.md).

## Preview first, render only when asked

When the user says "make" or "create" a video, they almost always want an interactive preview, not a rendered file. Do not render by default; only render when they are very explicit ("Render the video", "Export", "Give me the MP4").

As soon as the project can run, start Studio and open the preview in the browser before building or editing the composition. Keep it open while you work so the user can watch progress and steer.

- **In Cursor:** run Studio without `--no-open` so the browser opens by itself:

  ```bash
  npx remotion studio
  ```

- **In another agent client with an in-app browser:** either let Studio open the browser with the command above, or run:

  ```bash
  npx remotion studio --no-open
  ```

  That starts a long-running process and prints the preview's server URL (if the server is already running, it just prints the URL). With `--no-open`, open the exact printed URL in the in-app browser and verify Studio loads; once a composition exists, verify its video preview loads too. If you cannot open it there, run Studio without `--no-open` instead. A specific composition lives at `/[composition-id]`, for example `http://localhost:3000/MapAnimation`.

  :::note
  The Studio supports WebMCP tools.
  :::

- **With no in-app browser:** `npx remotion studio` opens Studio in the browser, or refocuses it if it is already open.

For launching a project in Studio, opening its exact local URL, or configuring Studio CLI flags, load [Remotion Studio](./remotion-studio/REFERENCE.md).

## Rendering

Only on an explicit request. The preview's own rendering interface is often friendlier than the command line, so consider pointing there first. From the CLI:

```
npx remotion render
```

More options: [Rendering](./remotion-render/REFERENCE.md). Anything beyond a simple `npx remotion render` belongs in [Rendering Best Practices](./remotion-render/REFERENCE.md).
