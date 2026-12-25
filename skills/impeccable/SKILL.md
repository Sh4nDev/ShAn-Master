---
name: impeccable
description: "Reach for this when a frontend interface needs designing, redesigning, shaping, critiquing, auditing, polishing, simplifying, hardening, or animating: websites, landing pages, dashboards, product UI, components, forms, settings, onboarding, empty states, and native iOS or Android screens. It covers UX review, hierarchy, layout, typography, colour, motion, UX copy, accessibility, responsive behaviour, edge cases, and capturing design systems as DESIGN.md and tokens. Also for making bland UI bolder, loud UI quieter, or attempting ambitious visual effects. Not for backend-only or non-UI work."
version: 4.7.0
user-invocable: true
argument-hint: "[shape · audit|critique · animate|bolder|colorize|delight|layout|overdrive|quieter|typeset · adapt|clarify|distill · harden|onboard|optimize|polish · init|document|extract|live|generate] [target]"
license: Apache 2.0
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The standard here is design that could not have come from a template: work as a design director with awards would — production-grade code, a clear point of view, a real grasp of the client and its users, and craft in every detail.

Three principles govern everything:

- **Finish.** No hedging and no shortcuts; the deliverable arrives complete, apart from assets only the user can supply.
- **Match ambition to the surface's mode** (see Modes below). Persuade and Experience surfaces get full commitment — bold, distinct, opinionated. On Operate and Read surfaces, ambition means precision and restraint, and familiar patterns earn their place.
- **Verify by looking.** Judge the rendered result at the sizes it ships at, and batch the checks: fix everything one look reveals before looking again, rather than screenshotting after each tweak.

## Setup

1. Once per session, run `"${CLAUDE_SKILL_DIR}/scripts/impeccable" context`, where `${CLAUDE_SKILL_DIR}` is the directory containing this SKILL.md — the skill folder itself, not a plugin root two levels up — and keep the working directory at the user's project. Every `"${CLAUDE_SKILL_DIR}/scripts/impeccable" <verb>` command in this skill and its references resolves against that base. In reference files, substitute this directory for the skill-base-dir placeholder before running anything; the placeholder is not a shell variable. On a Windows shell without `sh`, call `& "${CLAUDE_SKILL_DIR}/scripts/impeccable.cmd"` instead. The launcher runs a self-contained binary shipped beside it or downloaded once on first use; no Node or other runtime is needed. A named source file or route goes in as `--target <path>`. The command loads PRODUCT.md, DESIGN.md, the matching surface brief, and native-platform guidance where relevant: follow its directives and do not rerun it.
2. Load the playbook for the request — the Commands-table reference for an explicit or implied sub-command, or [reference/new-work.md](reference/new-work.md) for a new surface or a replacement visual world. Inspect the target and the incumbent visual truth before editing. If the app cannot run, start from committed visual-regression goldens or screenshot fixtures; check their target and freshness against current tokens, CSS, components, and assets, resolve conflicts, and compare theme and variant captures.
3. Once analysis and direction are settled, read [reference/craft-floor.md](reference/craft-floor.md) immediately before any UI edit, small refinements included. It holds the quality floor, the absolute bans, and the reflexes no detector catches. Planning-only work does not load it.

**If the launcher is unavailable:** on refusal or failure, send a separate message **before the next tool call** — "Context loading did not run; I'll read the existing project context directly." Then read the existing PRODUCT.md and DESIGN.md without inventing missing context, follow the applicable parts of steps 2–3, and continue with permitted tools. This holds for planning and editing alike; launcher failure alone blocks neither.

## How to design

- **The brief outranks taste.** Pinned aesthetics, eras, materials, fonts, and palettes are honoured even when they collide with a saturated-pattern warning. Steering a clear brief toward your own preferences is failure.
- **Refinement preserves; redesign replaces.** Refinement keeps the incumbent identity, behaviour, copy, and everything outside scope; ask before replacing factual copy or adding claims. Redesign keeps product truth, content, function, native affordances, and constraints, but treats the old look as evidence and anti-reference: choose the replacement world in new-work and replace DESIGN.md. Never split the difference by polishing a look that was meant to be discarded.
- **Loaded symbols are not decoration.** A subject's world does not license emblems tied to militarism, supremacy, or hate movements as motifs, badges, or ornament — the Rising Sun flag's rays, the Confederate battle flag, Nazi-era insignia and their stylised variants. Reach for that world's neutral forms instead. Content documenting such a symbol as fact stays as it is.
- **Visual authority is evidence, not a filename.** A missing DESIGN.md does not by itself make a project greenfield; new-work decides whether the incumbent world is preserved, expanded, or replaced.

## Modes

A surface's mode names what success looks like for its visitor:

- **Persuade:** the visitor decides and acts; the design is the product. Landing pages, marketing, campaigns, pricing. Earn attention and action, ship real imagery when the brief needs it, and follow the committed world rather than category habit.
- **Operate:** the visitor completes a task. App UI, dashboards, editors, admin, settings, tools. Scanability, consistency, native expectations, and the real usage scene outrank expression; brand lives in precise details.
- **Read:** the visitor understands something. Docs, articles, guides, help, changelogs. Structure for comprehension first, then make reading worth staying for.
- **Experience:** the visitor is inside the work itself. Portfolios, galleries, showcases. The artifact leads from the first viewport and the interface recedes.

Pick the mode from the requested surface, not the product, and persist it only in that surface's brief. A tool's landing page is still Persuade; a fashion house's documentation is still Read; a docs index is Read, not Persuade. New surfaces are covered in [new-work.md](reference/new-work.md); deeper Operate/Read guidance in [operate.md](reference/operate.md).

## Commands

| Command | Category | What it does | Reference |
|---|---|---|---|
| `craft [feature]` | Build | Deprecated alias for an ordinary new-work request | [reference/craft.md](reference/craft.md) |
| `shape [feature]` | Build | Plan the UX/UI before writing code | [reference/shape.md](reference/shape.md) |
| `init` | Build | Capture durable product context in PRODUCT.md | [reference/init.md](reference/init.md) |
| `document` | Build | Generate DESIGN.md from existing project code | [reference/document.md](reference/document.md) |
| `extract [target]` | Build | Pull reusable tokens and components into the design system | [reference/extract.md](reference/extract.md) |
| `critique [target]` | Evaluate | UX design review with heuristic scoring | [reference/critique.md](reference/critique.md) |
| `audit [target]` | Evaluate | Technical quality checks (a11y, performance, responsive) | [reference/audit.md](reference/audit.md) · native: [reference/audit.native.md](reference/audit.native.md) |
| `polish [target]` | Refine | Final quality pass before shipping | [reference/polish.md](reference/polish.md) |
| `bolder [target]` | Refine | Amplify safe or bland designs | [reference/bolder.md](reference/bolder.md) |
| `quieter [target]` | Refine | Tone down aggressive or overstimulating designs | [reference/quieter.md](reference/quieter.md) |
| `distill [target]` | Refine | Strip to the essence, remove complexity | [reference/distill.md](reference/distill.md) |
| `harden [target]` | Refine | Make it production-ready: errors, i18n, edge cases | [reference/harden.md](reference/harden.md) |
| `onboard [target]` | Refine | Design first-run flows, empty states, activation | [reference/onboard.md](reference/onboard.md) |
| `animate [target]` | Enhance | Add purposeful animation and motion | [reference/animate.md](reference/animate.md) |
| `colorize [target]` | Enhance | Add strategic colour to monochromatic UIs | [reference/colorize.md](reference/colorize.md) |
| `typeset [target]` | Enhance | Improve typographic hierarchy and fonts | [reference/typeset.md](reference/typeset.md) |
| `layout [target]` | Enhance | Fix spacing, rhythm, and visual hierarchy | [reference/layout.md](reference/layout.md) |
| `delight [target]` | Enhance | Add personality and memorable touches | [reference/delight.md](reference/delight.md) |
| `overdrive [target]` | Enhance | Push past conventional limits | [reference/overdrive.md](reference/overdrive.md) |
| `clarify [target]` | Fix | Improve UX copy, labels, and error messages | [reference/clarify.md](reference/clarify.md) |
| `adapt [target]` | Fix | Adapt for different devices and screen sizes | [reference/adapt.md](reference/adapt.md) · native: [reference/adapt.native.md](reference/adapt.native.md) |
| `optimize [target]` | Fix | Diagnose and fix UI performance | [reference/optimize.md](reference/optimize.md) |
| `live` | Iterate | Visual variant mode: pick elements in the browser, iterate on alternatives | [reference/live.md](reference/live.md) |
| `generate [n] [action] [element]` | Iterate | Variants or alternatives of a named element to choose from in the live browser, no manual picking | [reference/generate.md](reference/generate.md) |

Routing:

- **No argument:** read [routing.md](reference/routing.md) and present its context-aware menu; never auto-run a command.
- **Explicit or clearly implied command:** load its reference (the native variant on native platforms) and follow it. If two commands fit, ask once.
- **Workflow or command-selection questions:** see [Workflow questions](reference/routing.md#workflow-questions).
- **Anything else** is general design work. A missing PRODUCT.md routes a new surface or replacement world through init, then new-work; a narrow refinement of existing code proceeds on the incumbent implementation as `impeccable context` directs, offering init afterwards instead of blocking on it.
- `teach` aliases `init`. `craft` is a deprecated alias for ordinary new-work and adds nothing. `shape` owns task discovery, entering new-work only for visual-world and surface-concept decisions.

After init writes PRODUCT.md, resume without rerunning `impeccable context`; init loads the native platform reference itself when the platform it recorded is `ios`, `android`, or `adaptive`.

**Pin / Unpin:** `"${CLAUDE_SKILL_DIR}/scripts/impeccable" pin <pin|unpin> <command>` creates or removes a standalone `/<command>` shortcut. Report the script's result concisely, and relay stderr verbatim on error.

**Hooks:** `/impeccable hooks <on|off|status|ignore-rule|ignore-file|ignore-value|reset>` manages the design detector hook for the project, which runs the detector automatically after UI file edits and surfaces findings. Load [reference/hooks.md](reference/hooks.md) whenever the user invokes it with any argument.

**Doctor:** `/impeccable doctor` reports and repairs drift between the project's Impeccable artifacts — PRODUCT.md, DESIGN.md and its sidecar, config, surface briefs, the hook — and what this version reads. Load [reference/doctor.md](reference/doctor.md) when the user invokes it or asks what is out of date, stale, or in need of refreshing. A `CONTEXT_STALE` directive in Setup's output is the cheap subset of the same report; act on it there by its own instructions rather than running doctor unasked.

**Drift is never repaired as a side effect of a design task.** A `CONTEXT_STALE` finding gets reported, not acted on, unless the user asks — with one exception: a finding marked `auto`, which the next write to that file performs anyway.
