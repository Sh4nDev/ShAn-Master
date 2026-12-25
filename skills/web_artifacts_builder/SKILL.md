---
name: web-artifacts-builder
description: Build elaborate multi-component claude.ai HTML artifacts with React, Tailwind CSS and shadcn/ui. For complex artifacts needing state, routing or shadcn/ui components — overkill for a simple single-file HTML/JSX artifact.
license: Complete terms in LICENSE.txt
metadata:
  opencode/autoinvoke: true
---

# Building rich HTML artifacts

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The workflow in five moves: scaffold with `scripts/init-artifact.sh`, develop by editing the generated code, collapse everything into one HTML file with `scripts/bundle-artifact.sh`, show the artifact, and test only if needed.

Stack: React 18, TypeScript, Vite, Parcel for bundling, Tailwind CSS, shadcn/ui.

## Design direction

Avoid the generic "AI slop" look: no wall-to-wall centred layouts, no purple gradients, no uniform rounded corners everywhere, no default Inter.

## 1. Scaffold

```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

You get a configured project: React + TypeScript via Vite; Tailwind CSS 3.4.1 with the shadcn/ui theming system; `@/` path aliases; 40+ shadcn/ui components pre-installed with all Radix UI dependencies; Parcel set up for bundling via `.parcelrc`; Node 18+ compatibility, with the Vite version auto-detected and pinned.

## 2. Develop

Edit the generated files to build the artifact.

## 3. Bundle into a single HTML file

```bash
bash scripts/bundle-artifact.sh
```

The result is `bundle.html`: JavaScript, CSS and dependencies all inlined, ready to share directly as an artifact. The project root must contain an `index.html`. Under the hood the script installs the bundling dependencies (parcel, @parcel/config-default, parcel-resolver-tspaths, html-inline), writes a `.parcelrc` with path-alias support, builds with Parcel without source maps, and inlines every asset with html-inline.

## 4. Share

Hand the bundled HTML file to the user in conversation.

## 5. Test (optional)

Only when necessary or requested. Playwright, Puppeteer or another available skill can drive it. Testing up front adds latency before the user sees anything, so present first and test afterwards if asked or if something looks wrong.

## Reference

shadcn/ui components: https://ui.shadcn.com/docs/components
