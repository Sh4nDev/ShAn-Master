---
name: remotion-create
description: Create a new Remotion video from scratch
version: 4.0.538
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

# Create a Remotion Video

This covers starting a new Remotion project and composition. If that is not the immediate task, go to Remotion Best Practices instead.

## Scaffolding the project

Skip this section when a project already exists. First confirm Node.js and Git are installed and that the current folder is a sensible place for a new project. Inspect the folder — hidden files included — before deciding where to scaffold.

### The folder is empty

Empty, or holding nothing but disposable OS metadata such as `.DS_Store`: create the project right here. Delete only those disposable metadata files first, because `create-video` refuses non-empty folders. Not every hidden file is disposable — `.env` and `.git` are meaningful contents.

```bash
npx create-video@latest --yes --blank --no-tailwind .
npm i
```

### The folder has contents

When the folder holds meaningful files and no project exists yet, scaffold into a new subfolder, replacing `my-video` with a suitable project name:

```bash
npx create-video@latest --yes --blank --no-tailwind my-video
cd my-video
npm i
```

## Preview before building

The moment the project can run, open Remotion Studio in the browser — before writing or changing the composition. For a new project that means immediately after scaffolding and installing dependencies; for an existing one, before editing the video. Keep Studio running throughout so the user sees changes as they land and can steer the result.

## Designing the video

Keep the scaffold and add React markup on top. Follow the Remotion React Markup Best Practices and the [Video Layout Rules](video-layout.md) for video-first layout and text sizing. Before writing the root that registers `<Composition>` or `<Still>` elements, follow the Compositions and stills guidance.

Two shapes need their own guidance before you write code:

- **A timeline of clips** — multiple video or audio clips arranged on a timeline: follow Video editing first, and give every clip that should be edited independently its own authored JSX node.
- **A multi-scene video** — several subsequent scenes: follow the Multi-scene videos guidance.

Structuring the markup per Remotion Interactivity Best Practices lets the user edit in the Studio with changes written back to code.

If TailwindCSS is requested, see [tailwind.md](tailwind.md) for using it inside Remotion.

## Follow-up

Once creation finishes, later prompts go through Remotion Best Practices.
