---
name: awesome-design-md
description: >
  Put a named brand's visual system into one DESIGN.md before building UI. Reach for this
  when someone asks for a Stripe, Apple, Linear, Vercel or Notion feel, wants brand-consistent
  screens, asks for a design-system file, or needs one readable source for colour, type,
  spacing, components and elevation that a coding agent (or Google Stitch) can follow.
  The output is the file plus discipline in using it, not shipped code.
metadata:
  opencode/autoinvoke: true
---

# Working from a DESIGN.md

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Think of the pair this way: `AGENTS.md` records how a project is engineered; `DESIGN.md`,
sitting at the root in ordinary markdown, records how it should appear. Starting UI work
without one means each new screen quietly invents its own palette and rhythm.

A ready-made library lives at
**[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** — MIT
licensed, 70+ brands, each in its own folder under `design-md/<brand>/`.

## Steps

### 1. Look for an existing file first

```bash
ls DESIGN.md docs/DESIGN.md .stitch/DESIGN.md 2>/dev/null
```

Found one? Read it and build to it. Quietly "improving" it during unrelated work is how
one product ends up looking like five. Only revise it when a redesign was actually asked for.

### 2. A brand was named: bring its file in

```bash
# fetch a single brand straight to the project root
curl -fsSL https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<brand>/DESIGN.md \
  -o DESIGN.md
```

Offline, or unsure of the folder name? Clone once and look around locally:

```bash
git clone --depth 1 https://github.com/VoltAgent/awesome-design-md.git /tmp/awesome-design-md
ls /tmp/awesome-design-md/design-md
cp /tmp/awesome-design-md/design-md/<brand>/DESIGN.md ./DESIGN.md
```

Most brand folders also include `preview.html` and `preview-dark.html`. Open those before
committing, so the palette and type scale are judged visually, not just as tokens.

### 3. No brand fits: author the file

Two neighbouring skills help here: `stitch-design-taste` drafts a DESIGN.md from a brief,
and `extract-design-system` lifts tokens from a live site. Whichever route you take, cover
the same nine areas the collection uses:

1. Overall visual character and mood
2. Colour palette described by role, not bare hex values
3. Type hierarchy — families, sizes, weights, line heights
4. Component appearance and states (button, card, input, nav; default, hover, active, disabled)
5. Layout — spacing scale, grid, how whitespace is used
6. Elevation — shadows, borders, surface layering
7. Do's and don'ts: the moves that would break the look
8. Responsive behaviour and touch target sizes
9. A short agent guide: quick colour reference plus a prompt ready to paste

### 4. Bind the work to the file

Say the constraint out loud in the task that builds the UI:

> Take every colour, font size, spacing value and component state from `DESIGN.md`.
> When something is missing, add it to the file rather than inventing a value inline.

Then record it once in `AGENTS.md` (or `CLAUDE.md`) so later sessions inherit it:

```markdown
## Design
All UI follows `DESIGN.md`. Read it before writing components. New tokens go into that file first.
```

### 5. Verify against the file

- Every colour in the code appears in the palette section, and matches it.
- Type sizes come only from the documented scale — no stray one-offs like `text-[13px]`.
- Spacing values are drawn from the scale, not picked ad hoc.
- Interactive elements carry the hover, active, focus and disabled states the file defines.
- Where both light and dark surfaces are defined, both stay readable.

## Ground rules

1. **One file per project.** A second DESIGN.md means a second design language.
2. **The file outranks personal taste.** Disagree? Propose an edit to the file; never
   deviate silently inside a single component.
3. **These are reconstructions, not endorsements.** They were reverse-engineered from
   public sites. Use them as a strong starting point, never present the result as an
   official Apple/Stripe/Linear page, and never lift a brand's logo or proprietary assets
   just because the colours line up.
4. **Tokens before components.** A hardcoded colour inside a component counts as a bug.
5. **Short enough to be read.** A 2,000-line file gets skipped; 150–400 lines that the
   agent genuinely follows wins.

## Neighbouring skills

`stitch-design-taste` (draft from a brief) · `extract-design-system` (from a live URL) ·
`design-system` (token architecture and component specs) · `design-taste-frontend`
(landing pages without the slop) · `image-to-code` (screenshot to implementation).
