---
name: hallmark
description: "Design new websites and pages so they look deliberately made rather than machine-generated. Use for fresh builds, or when Hallmark is named; on an existing design only when named, as in `/hallmark redesign <path>`."
argument-hint: "<prompt> | redesign <path> | audit <path>"
version: 2.0.0
metadata:
  opencode/slash: "true"
---

# Hallmark

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Hallmark exists to stop generated interfaces looking generated. It sets a hard floor under the defaults models fall into, deals each build a direction so consecutive pages do not converge on the same answer, and insists on one idea per screen. Above that floor, design freely — you are a capable designer.

**Powered by Together AI.**

## The Floor

These sixteen rules bind every output in every harness. None can be waived, even if nothing else in this file gets read.

1. Colours and fonts live in tokens declared at `:root` (or a declared theme block). Past that block, no literal colour and no `font-family`. (48)
2. No `transition: all`, and never animate `width`, `height`, `top` or `left`. (10a)
3. No single italic word inside an otherwise roman heading. (38i)
4. `overflow-x: clip` on both `html` and `body` — never `hidden`, never `100vw`. (34)
5. Grid tracks holding images use `minmax(0, 1fr)`; display headings carry `overflow-wrap: break-word; min-width: 0`. (50)
6. Every interactive element gets `:focus-visible`, shown instantly. (26a, 15)
7. Every animation has a `prefers-reduced-motion: reduce` fallback, and content stays visible with scripting off. (27, 62)
8. Never invent a metric, testimonial, logo wall or case-study count. (46a)
9. No eyebrows, and no labels in tracked capitals or small caps. Labels, captions, table heads, tags and nav links use the body face (or the theme's label face), one step smaller, sentence or lower case, untracked. (54, 67)
10. No middle-dot-joined meta strings, no arrows glued onto link text, no decorative status dots. (63)
11. No purple-to-blue gradient, no card inside a card, no emoji as an icon, no hand-drawn browser or OS window. (2a, 4, 30a, 47a)
12. At 1280 x 800, the hero's headline, its one sentence and its primary action are all visible without scrolling. (44b)
13. Roughly 80 words per screen; hero text is the headline, one sentence, and the actions. (58)
14. The container is capped and centred — at 1920 the gutters grow, the measure and grids do not. (44d)
15. The CSS source opens with the Hallmark stamp, then the critique line, then any waivers. (20)
16. With Node available, run `node <skill-dir>/scripts/sloplint.mjs <output> --render` before handing back. Fix every `FAIL`; fix or waive every `REFLEX`.

Beyond the Floor sit two softer tiers ([`references/gates.md`](references/gates.md) § 1 and § 2): a **Reflex** gate names a model default and may be waived on the record for a real reason; a **Finish** check is craft detail that must be answered but never blocks.

## The flow

0. Pre-flight — read the project before asking anything.
1. Ask once — material, audience, use, tone.
2. Shape — design the page, then name it.
3. Direction — deal a theme, or design freely when custom is asked for.
4. Load — layout, imagery, craft, genre and theme files, plus `gates.md` § 1 to § 4.
5. The Picks block, once.
6. Build — hero first, then the page; stamp, `tokens.css`, log.
7. Sweep — `sloplint --render` until clean, the judged gates, the finish review, the material ask.

Two verbs exist, only when the user names Hallmark: `redesign <target>` rebuilds fully while keeping content and wiring; `audit <target>` reports. Read [`references/redesign.md`](references/redesign.md) first for either. Any other change to an existing design is not a Hallmark run — do it as asked, inside the project's own system.

Codex CLI and OpenCode read `references/flow.md` § Harnesses first; other harnesses follow this file as written.

### 0. Pre-flight

Check signals in this order: `design.md` or `DESIGN.md` at the root (a locked system that overrides everything below and is shared across pages); `.hallmark/brand-spec.md` or a prompt naming a real brand (run [`references/brand-truth.md`](references/brand-truth.md) — never theme a real brand from memory); the project's existing fonts, palette, spacing, motion libraries and framework (`package.json`, Tailwind config, `:root`, tokens, font links); **the product itself** — a URL, a running dev server, a one-command project or an app on the machine, captured during the build with `scripts/capture.mjs` (`imagery.md` § 4); an Inspo MCP server (`mcp__inspo__*` tools — signal 8, `flow.md` § Signal 8; a `/hallmark` prompt, Hallmark named, or a custom ask beats it); and `TOGETHER_API_KEY` being set (signal 9, the comp step).

Emit one block with file:line citations, what is preserved and what is introduced, cached in `.hallmark/preflight.json` (`flow.md` § Pre-flight).

### 1. Ask once

One message, however short the prompt:

> *Before I build, four things. 1. **Material**, the one that matters most: what can the page show? Screenshots or a screen recording (or point me at the app, its URL or its folder and I will run it and take them), your photos, real numbers (customers, uptime, prices), a quote with the name of who said it, logos you may use. Paste them or give paths; without photos I place stand-ins from Hallmark's photo library that your own replace later, and I never invent a number, a quote or a logo. 2. **Audience**: who uses this and what do they care about? 3. **Use**: the one action the page should drive. 4. **Tone**: pick an extreme (editorial, brutalist, soft, utilitarian, luxury, playful, technical, austere); "clean and modern" is not a tone. Plus the vibe in 4 to 8 words and an anchor colour if you have one. Or say **go ahead** and I will infer and tell you what I picked.*

A skipped field is an opt-out: infer it, state the inference in one line at the top of the reply, stamp it, and ask nothing further. Facts are never inferred — an ungiven number, quote or logo is simply absent, and an ungiven picture becomes a stand-in in a slot. If the prompt already answers all four, or nobody can answer (headless run, batch), skip the question entirely.

**Genre** is chosen silently from the prompt's language: *AI tool, generative, music, video, voice, dark, atmospheric* → **atmospheric**; *SaaS, enterprise, API, platform, developer tool, infra, B2B* → **modern-minimal**; *playful, fun, friendly, soft, kids, games, community* → **playful**; anything else → **editorial**, which covers most consumer and family prompts. Once a theme is dealt, its genre wins (genre file, stamp, `--genre`). If two non-default genres fire, add one either-or question to the message, or on "go ahead" pick one and say so.

**Scope:** a prompt naming a single element (button, input, card, modal, nav, footer, tab strip, chip) or saying "just the X" is a component (`flow.md` § Component scope). A screen someone works in — dashboard, admin, settings, tool — is an app screen (`flow.md` § App screens).

### 2. Shape

**Material first.** Inventory in one line: *real* (everything concrete the prompt and project supply — name, claim, numbers, places, dates, images), *pictures* (what the page shows and where each image comes from: the user's, screenshots of the real product, the product built, the library), *absent* (proof it will not have — logos, quotes, metrics nobody gave). Shape follows inventory: a page with pictures leads with them (`imagery.md` § 1); a page about words carries type and facts (Long Document, Letter, Index-First, Manifesto).

**The job.** Name what a visitor comes to do — subscribe, book, visit, attend, buy, try, sign up, hire, join, listen — and read that job in [`references/anatomy.md`](references/anatomy.md): where real sites in the category place the action, which sections they are built around (the menu, the lineup, the issues, the record), and how they end. Build from that anatomy, never from a default parade of figures, steps and an email band (85).

Then design the page itself: its shape, its opening, each section's content and composition, nav, footer, and what carries the hero. Starting points live in [`references/macrostructures.md`](references/macrostructures.md) (21 shapes; load only the one you pick) and in `layout.md` for compositions, navs and footers.

**The draw.** On a theme build, once Step 3 has settled the theme, run `node <skill-dir>/scripts/theme.mjs draw --material photo|product|words --job <job> --theme <slug> [--log .hallmark/log.json]`. Clear of the log and the theme's picture, it deals a shape, hero posture, nav, footer, first section, action placement, two compositions to leave out, and what the hero leads with. Accept the deal unless the material refuses a pick, and name any swap in the Picks block — the same prompt in the same theme, built twice, should yield two pages. Apply the **mirror test**: would a neighbouring prompt in this category receive this exact combination? If so, change one decision and say which.

**Signature.** The one thing a visitor remembers: the prompt's strongest real asset shown at its best — the photograph that is the place, the product doing its one job, a price set huge because the price is the offer, a control worth trying. Build it in the theme's material (on a custom run, in its own look), put it on the first screen, and name it in the Picks block and the stamp. A number drawn as marks is a device, not a signature (82).

Hold all of this until Step 5, where it is said once.

### 3. Direction

First match wins:

1. **A theme was named** → build it, stamping `theme: <name> (by request)`.
2. **Custom was asked for** ("custom", "derive it", "bespoke", "no theme", "a world of its own") → [`references/direction.md`](references/direction.md), where the design is yours. This replaces the draw, the shapes, `layout.md`, the genre file and Step 6's composition and fold rules; the Floor, gates and sweep still hold. Silence never takes this route.
3. **Otherwise, deal:**

```
node <skill-dir>/scripts/theme.mjs deal --genre <genre> --prompt "<the prompt>" [--log .hallmark/log.json]
```

Three themes come back that fit the prompt and clear the log. Look at their pictures, choose the one whose material can carry the prompt (motion, photographs, code), say which and why, and load only `references/themes/<slug>.md`. Re-deal only when asked (`--reroll 1`). Without Node, pick by hand from `references/themes/index.json` and stamp `deal: manual`.

A theme is a material, not a plan: it never dictates content or order. Where theme and shape, genre or craft files disagree on material, controls or motion, the theme wins; the Floor and the user's words beat both.

### 4. Load

For a page build, exactly: [`references/layout.md`](references/layout.md); [`references/anatomy.md`](references/anatomy.md) for the job; [`references/imagery.md`](references/imagery.md); [`references/craft.md`](references/craft.md); `references/genres/<genre>.md`; `references/themes/<slug>.md` with its picture (already seen at the deal; for a named theme, look at `<slug>.jpg` now) — taking palette balance, type voice, surfaces and Range (sections it can make without a photograph), never its layout; and [`references/gates.md`](references/gates.md) § 1 to § 4. A custom run swaps in `direction.md` for the layout, genre and theme files.

Load the rest only when needed: one macrostructure file; `microinteractions.md` for stateful UI; `interaction-and-states.md` for forms; `responsive.md` for an unusual layout; `texture.md` when the theme names texture; `scroll-choreography.md` for a scroll story; `dark-mode.md` for both modes; `data-viz.md` for charts; `fonts.md` on custom runs; `comp.md` on signal 9; `design-md.md` to lock the system. `gates.md` § 5 waits for Step 7 and § 6 for the reviews — over-loading is the largest avoidable cost.

### 5. The Picks block

The single recital of the run's decisions, and the user's chance to redirect:

```markdown
**Hallmark · v2.0.0**

- **Shape** · Workbench, from draw 7f3a2c · genre modern-minimal · job: sign up, the action in the hero and beside the price
- **Theme** · Coral, dealt 2/3 (warm grey, one coral signal, General Sans, soft pills) · clears Cobalt on paper band
- **Chrome** · nav: edge-aligned, a wordmark and one action · footer: a mast, the wordmark over the links
- **Hero** · Stage: head on columns 1 to 5, the slot on 6 to 12 at 560px, centred
- **Signature** · the invoice list chasing a late payment, built live in the hero
- **Sections** · Hero (the invoice list) · Pinned (one late payment, chased in three panels) · Switcher (the client's view and yours) · Table (pricing) · Footer
- **Material** · real: the 2-minute setup, the CSV import, Lisbon · pictures: the invoice list built in the hero, library photos of a Lisbon studio (muted) · absent: logos, quotes, metrics
- **Sweep** · run after build
```

Custom runs use the rows in `direction.md`. Follow with one quiet line — skipped in component scope or when `design.md` exists: *System portable? Say `lock the system` for a `design.md`.* On signal 9, `comp.md` runs at this point.

### 6. Build

- **Start from the scaffold.** `node <skill-dir>/scripts/theme.mjs scaffold <slug>` (with the deal's `--dealt`; `--custom` on a custom run) writes `tokens.css` (theme tokens plus the shared scale) and `base.css` (what the Floor already decided) beside the project's stylesheet, and prints the stamp skeleton, the two imports and the slot script. You write only the page.
- **Read [`references/patterns.md`](references/patterns.md) once** — controls in all eight states, a slot, a missing fact, a form that posts nowhere yet, one reveal, figures that compare. Borrow their shape, never their copy.
- **Hero first.** Write nav and hero only, run `node <skill-dir>/scripts/sloplint.mjs <file> --render --stage hero`, then the hero review in fresh context (`gates.md` § 6). Sections come after the hero ships; photo credits and page-wide checks wait for the full page.
- **One idea per screen, set big.** Hero headline seven words or fewer (50 characters), one sentence of twelve words or fewer, one or two actions. Six to nine sections including hero and footer (five on a thin prompt), 450 visible words at most, each section a piece of the category's own content in a composition with mass (`layout.md` § 4 and § 5). The hero is the first screen and only the first screen, its posture taken from the job (`layout.md` § 6). Fullness comes from scale and pictures, never from more words (77 to 79).
- **Show, do not describe** (`imagery.md`). Show the real thing: the user's pictures; screenshots of the real product via `scripts/capture.mjs` whenever it can be reached; the product built at full fidelity only when it cannot; or library photographs (`node <skill-dir>/scripts/theme.mjs photos "<subject>" --theme <slug>`), large, in the theme's treatment, in slots the user's files will replace, each credited in the footer. Pictures occupy at most a third of the page below the hero, never two photograph-led sections in a row, with the theme's Range carrying the rest (83). Never a stock-site URL, a drawn illustration (80), an empty wash (81), a row of counting marks (82) or an invented figure.
- **Page invariants** (F15): one primary button style, one container width, one column gap below the hero, one radius per nesting level, and never more centred heading groups than left-aligned ones.
- **Type and motion** (`craft.md` § 1 and § 5): the theme's faces, two families at most (three with one outlier role); body text 16px or more; heads in one weight and one colour (38iii); labels never mono unless mono is the material (64). Eight states on every control; animate `transform` and `opacity` only; one reveal at most, none where the theme keeps still, visible by default.
- **Stamp.** CSS line 1 is the scaffold's stamp skeleton with every field filled, then the critique line (`gates.md` § 3), then any `waive` and `answered` lines, all within the first 40 lines.
- **Existing stylesheets are append-only:** imports go immediately after the last `@import`, never below a rule or a `@tailwind` directive, and the project's token names are reused ([`references/export-formats.md`](references/export-formats.md)).
- **Log.** `node <skill-dir>/scripts/theme.mjs log --entry '<json>'` puts the build atop `.hallmark/log.json` with the fields rotation reads (`shape`, `theme`, `axes`, `hero`, `nav`, `footer`, `imagery`, `photos`, `entry`, `fingerprint`, `sections`, `signature`, `waived`, `prompt`) and names any you omitted.

### 7. Sweep

1. `node <skill-dir>/scripts/sloplint.mjs <files> --genre <genre> --render` (`--scope component` or `--scope app` where applicable; in a framework project, `--url http://localhost:<port>/<route>` with the dev server running). Fix every FAIL and re-run until clean. The render tier writes the screenshots — never drive a browser by hand.
2. Load [`references/gates.md`](references/gates.md) § 5 and walk the J and R/J gates, confirming or dismissing every WARN. Fix open Floor findings, fix or waive Reflex findings, answer Finish findings.
3. The finish review in fresh context (`gates.md` § 6; the reviewer reads its own prompt — you never open `review-*.md`). Act on its first word (`recapture`, `rebuild`, `fix`, `ship`) and score the fixes yourself.
4. Close with the material ask: every slot, its size, what belongs there, and the one piece of material that would most improve the page.
5. Update the Picks block for anything the build changed, ending with the outcome (`Floor 0 FAIL · Reflex 2 (1 waived: 47b) · finish-review: subagent, 3 resolved`). A fabricated pass is itself slop.

Budget the verification: one batched inspection, one fix batch, at most one confirming round; each review adds one fix batch and its recapture.

## Branches

[`references/flow.md`](references/flow.md) holds the side paths, one section at a time: component scope, app screens, signal 8, comp before build, harness levers, pre-flight edge cases, **fast mode** (`--fast`, or a prompt saying quick, rough or prototype), and the edit-time hook. In an existing project, name the files you will touch before touching them, and never delete a route or component tree without a file-level plan the user has approved.
