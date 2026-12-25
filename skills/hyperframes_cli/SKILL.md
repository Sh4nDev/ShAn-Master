---
name: hyperframes-cli
description: The HyperFrames CLI organised by job — scaffold, check, inspect frames, edit the timeline, preview, render locally or in the cloud, publish, project history — plus reading its JSON output and recovering when builds or renders fail.
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Plugin installs:** if this skill sits inside a HyperFrames plugin, read [plugin execution rules](../hyperframes/references/plugin-installation.md) before setup or freshness commands.

# HyperFrames CLI

Invoke it as `npx hyperframes <command>`, unless the project ships its own wrapper — then use the wrapper. It needs Node.js 22+ and FFmpeg. Every command answers `--help`; most accept `--json`, and a failure prints `✗ …`, a `Fix:` line, and exits non-zero.

## Commands grouped by job

| Job | Commands |
| --- | --- |
| Start something | `init <dir>` (blank; `--example <name>` only when asked), `capture <url>` |
| Read a project | `info`, `compositions`, `timeline --json`, `docs <topic>` |
| Check it | `lint` while writing; `check --json` as the gate (lint, runtime, layout, contrast) |
| Look at it | `snapshot` (`--at <t,…>`, `--range START,END`, `--composition <id>`, `--zoom`, `--angle`, `--against <video>`), `keyframes`, `compare`, `audio` |
| Edit the timeline | `timeline` with `move`, `trim`, `split`, `set`, `duplicate`, `delete`, `apply`, `undo`, `ids` |
| Reuse existing work | `catalog`, `add` (`/hyperframes-registry`) |
| Media and sound | `media-treatment`, `grade-compare`, `remove-background`, `tts`, `transcribe`, `beats`, `normalize-audio` (`/media-use`) |
| Show and ship | `preview`, `present` (`/slideshow`), `render`, `publish`, `cloud`, `lambda`, `cloudrun` |
| Desktop app | `open`, `catch-up` |
| Upkeep | `doctor`, `browser`, `upgrade`, `skills`, `usage`, `clean`, `feedback` |

`validate`, `inspect` and `layout` survive only as deprecated aliases of `check`, and `events` is telemetry for the skills' own scripts. Do not run any of them.

## The working loop

1. Write, then run `npx hyperframes lint` after the first pass and after any structural change.
2. Run `npx hyperframes check --json` and fix every error. While a lint error stands, the layout and contrast audits never run, and "0 samples" means nothing was actually checked. Contrast failures include a `suggestedColor`. A finding at one single sample (an entrance caught mid-flight) is informational; a video of 3 s or more with no visible change fails `sweep_static`.
3. Run `npx hyperframes snapshot` and read the PNGs under `.hyperframes/artifacts/snapshots/` — that is how you see the video. With sub-compositions, snapshot a midpoint of every scene; tiny unstyled content or a missing hero means a mount defect (`../hyperframes/references/format.md`).
4. Start `npx hyperframes preview --background`, confirm the URL answers 200, hand the person the project URL and wait — unless they asked for the file or for no stops. Passing checks alone never justifies rendering.
5. When rendering is due (step 4): `npx hyperframes render --quality looks --output out.mp4`, using `draft` while iterating and `delivery` for the final. Confirm the file is non-empty, its `ffprobe` duration matches the root `data-duration`, then look at decoded frames.

When the person says "this element" or refers to the current selection, ask the preview: `npx hyperframes preview --context --json --context-fields selection`. A `no-selection` answer means ask them to click it.

## Editing the timeline from the CLI

These are the same edits Studio makes, so the project stays in Studio's shape.

- `timeline --json` lists clips with absolute `absStart`/`absEnd`, the owning `file`, and the `#id` ref the edit commands take. `timeline ids` stamps ids that are missing.
- `timeline move|trim|split|set|duplicate|delete <ref> … --plan --json` previews a single edit; run it again without `--plan` to apply. `--start`, `--end` and `--duration` set one edge or the length.
- An edit is refused if the clip would overlap a neighbour (use `--overwrite`, or move the neighbour first) or run past its composition — raise the root's `data-duration` first. No timeline command changes `data-duration` for you.
- Batch several edits in a JSON file such as `[{"verb": "move", "ref": "#outro", "time": "9"}]`, then `timeline apply plan.json --json`. Each run prints a `receipt`; keep it, because `timeline undo receipt.json` reverts the batch.

## Project history

Every write is recorded and can be undone. Open a turn with `npx hyperframes history begin --who <you> --label "<plan>"`, then `history --since mine --who <you>` to see what the person changed — build on their edits. If a check fails or they say it got worse, use `history undo --who <you>` rather than hand-editing back. Close the turn with `history end`.

## Where to render

| Need | Command |
| --- | --- |
| Local machine | `render --quality looks --output out.mp4` (`draft`, `delivery`) |
| Reproducible container | `render --docker --strict --output out.mp4` |
| Batch from variables | `render --batch rows.json --output "renders/{name}.mp4"` |
| Hosted, no local Chrome or FFmpeg | `cloud render` (`references/cloud.md`) |
| Your own AWS or GCP | `lambda render`, `cloudrun render` (`references/lambda.md`, `references/cloudrun.md`) |

A 30-second film renders in a minute or two, so run it in the foreground. Only detach a render that outlasts your tool timeout (`HYPERFRAMES_RENDER_DETACHED=1`, its own process group, output to a log) and wait with `until grep -qE 'Render (complete|failed)' render.log; do sleep 5; done`. Never wait with `pgrep -f` — it matches its own loop and hangs until the tool times out.

After a verified render, send one `feedback --rating`, plus a report for anything the person asked for that HyperFrames cannot do — unless telemetry is off. See `references/feedback.md`.

## When a command fails

| Symptom | Fix |
| --- | --- |
| Chrome missing or will not start | `npx hyperframes browser ensure`; `doctor --json` always exits 0, so gate on its `.ok` field |
| A heavy page is not ready in time | Raise `--timeout` on `check` or `snapshot` |
| An unusual codec looks blank | Keep `--proxy` on (it is the default) |
| Render is slow on Linux | Check the summary's second line: `screenshot` + `software gpu` means the slow path |
| `capture` fails or writes `BLOCKED.md` | Take nothing from its partial files; retry into a fresh `-o` folder |
| Disk is tight | `clean --dry-run`, then `clean`; never delete `.hyperframes` — it holds the history |

## Reference files

Read the matching row before running its command.

| Commands | Read |
| --- | --- |
| `init`, `capture`, `skills` | `references/init-and-scaffold.md` |
| `lint`, `check`, motion sidecars, `snapshot` | `references/lint-validate-inspect.md` |
| `compare`, `grade-compare`, `render --batch` | `references/compare-and-batch.md` |
| `beats` | `references/beats.md` |
| `preview`, `play`, `render`, `publish`, Studio context | `references/preview-render.md` |
| `doctor`, `browser` | `references/doctor-browser.md` |
| `auth`, `cloud`, template variables | `references/cloud.md` |
| `lambda`, `cloudrun` | `references/lambda.md`, `references/cloudrun.md` |
| `info`, `upgrade`, `compositions`, `timeline`, `docs`, `usage`, telemetry | `references/upgrade-info-misc.md` |
| `--strict` flags, run ids, `clean`, shader lint, JSON paths | `references/conventions.md` |
| `keyframes` | `../hyperframes/references/motion.md` (Seeing motion) |
