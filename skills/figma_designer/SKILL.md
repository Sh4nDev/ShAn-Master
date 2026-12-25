---
name: figma-designer
description: "Design in Figma with real variables, text styles, auto layout and components, on a fixed visual system: Tailwind type and radius scales, spacing tokens, two-layer colour tokens, button and state rules. Use whenever creating, editing or reviewing anything in a Figma file through the Figma MCP — screens, landing pages, components, mockups, design systems, tokens, any UI — even when the skill isn't named and the ask is just 'design a page in Figma', 'make a button component', 'mock this up', or a shared figma.com link. Load before writing any use_figma code."
---

# Designing in Figma, system-first

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A set of working rules for Figma that layers over the official Figma skills without
replacing them.

- **`figma-use` loads before any `use_figma` call.** It carries the Plugin API rules
  (colour ranges, font loading, layout sizing); this skill adds design rules only.
- Full screens and pages also load `figma-generate-design`; component libraries and
  tokens also load `figma-generate-library`.
- Exact token names and values sit in the [Token reference](#token-reference) at the end.
  Read it before creating or binding any variable or text style.

## Workflow

1. **Inspect the file before touching it.** List local variable collections and text
   styles; search the file's libraries (`search_design_system`) for variables, styles and
   components. Whatever exists gets reused before anything new is created.
2. **Foundations first, if missing.** Before any screen:
   - `spacing` and `radius` variables
   - the two colour layers (`Core Colors`, then `Color System` with Light and Dark modes)
   - the text styles

   Light and dark are variable modes — never two sets of hardcoded colours.
   - **Tokens go on canvas.** A `Foundations` frame on the `Foundations` page, like
     components in their own frame, with one auto layout section per collection:
     `Core Colors` as a row per palette with a swatch per shade; `Color System` as a row
     per group, Light and Dark side by side via explicit variable modes on two columns;
     `spacing` as a bar per token sized to its value; `radius` as a square per token at
     that radius; text styles as one sample line each.
   - **Samples are bound, so they self-update.** Swatch fills bound to their variables,
     spacing bars and radius samples likewise, text samples in their styles. Edit a token
     and the frame follows.
   - **Labels** carry token name and, for Color System, the alias
     (`Surface/Primary → Grayscale/870`). Text can't bind to a colour value, so hex labels
     don't update themselves — re-sync them whenever tokens are created, renamed or changed.
3. **Section by section.** Hero first, then one section per step; never a whole page in
   one pass. Screenshot each section and fix it before moving on.
4. **Auto layout everywhere.** Every frame with children; padding and gap bound to
   spacing variables, never typed numbers.
5. **Bind, don't type.** Fills, strokes, radius, padding and gap all bound to variables;
   every text layer in a text style; designs bound to `Color System` tokens only, never
   `Core Colors` directly.
6. **Self-check at the end.** Run the checklist below, fix every failure, then report what
   was built and what was skipped.

## Typography

- **Fonts:** any font, normally the one the user or brand names; verify with
  `figma.listAvailableFontsAsync()` before loading.
- **One typeface per file** unless a pair is requested. Geist Mono may sit beside the main
  font for code, data or numbers only.
- **No italics. Nothing heavier than bold.**
- **Sizes only from the Tailwind type scale:** 12, 14, 16, 18, 20, 24, 30, 36, 48, 60, 72,
  96, 128. Between steps, snap down and take that step's line height.
- **Named text styles** exactly as in [Token reference → Text styles](#text-styles):
  Heading 1–6, Title 1–5, Body 1–6, Button-lg/md/sm/Xsm, Caption 1–5 — names and
  capitalisation exact, grouped in folders so the panel reads `Heading / Heading 1`,
  `Body / Body 4`, `Button / Button-md`. Every text layer uses one; loose sizes or
  weights are banned, and changing weight on a styled layer detaches the style.
- **Choosing a group:** Heading for page/section headings (Heading 1 is the hero); Title
  for card titles, list item titles, block-leading labels, nav items; Body for running
  text (within a size, 1 is strongest, the last regular); Button inside buttons only
  (Button-md main, Button-sm small header buttons); Caption for metadata, helper text,
  badges, timestamps, fine print.
- **New styles** take the next number in their group (Body 7), built from a scale step —
  never a new name or off-scale size.
- **Copy rules:** no hyphens inside text; no lone word on a heading's last line (break
  headings by hand at meaningful points with a line break in the text, not a narrower
  frame); the hero heading (Heading 1) carries no periods anywhere — two ideas split by
  line break (`See the slop` / `Decide what to fix`), not `See the slop. Decide what to fix.`

## Spacing

- Only the `spacing/*` number variables: 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96.
- Bind `paddingTop/Right/Bottom/Left` and `itemSpacing` with `setBoundVariable`; spacing
  variables take the `GAP` scope, covering padding and gap alike.
- Values between tokens snap to the nearest token, then bind.
- Main buttons: 8 vertical padding (`spacing/75`), 12 horizontal (`spacing/100`).

## Corner radius

- Tailwind radius values only (0, 2, 4, 6, 8, 12, 16, 24, full), as `radius/*` variables
  scoped `CORNER_RADIUS`, bound per corner (`topLeftRadius`…).
- **Nested radius:** shape inside shape with under 32 gap →
  `inner radius = outer radius − gap`, applied only when the result exceeds 2. A card at
  16 with 8 padding gives inner elements 8.
- Verify on every nested frame: parent radius and padding in, child radius computed, set
  to the matching `radius/*` variable.

## Colour

### Two token layers, every file

Names and structure fixed; hex values follow the brand. Full list:
[Token reference → Color](#color-1).

1. **`Core Colors`** — raw palettes: `Primary`, `Secondary`, `Accent`, `Grayscale`, plus
   semantic `Red` (error), `Green` (success), `Yellow` (warning).
   - At least 10 shades per palette, `00` (near white) to `1000` (near black); `500` is
     the base hue; shades built from the brand's base colours.
   - Transparent colours live here too, as `Grayscale-Alpha` (`700-16` … `700-80`) with
     opacity stored in the variable — an alias can't add opacity, so `Overlay/*` aliases these.
2. **`Color System`** — semantic tokens, `Light` and `Dark` modes, every value an alias
   to a Core Color, never raw hex.
   - Groups: `Border/`, `Surface/`, `Action/`, `Text/`, `Icon/`, `Overlay/`.
   - Each role: a base token plus the variants it needs (`-Hover`, `-Click`/`-Selected`,
     `-Disabled`, `-Subtle`, `-Inverted`).

Designs bind only to `Color System`, so a rebrand touches only `Core Colors`. Tokens are
named by role, never raw colour (no `Surface/Blue 500`). Variables are scoped to what
they colour — `FRAME_FILL`/`SHAPE_FILL` surfaces, `TEXT_FILL` text, `STROKE_COLOR`
borders — never left on `ALL_SCOPES`.

### Surfaces

- **Dark backgrounds, only:** `#000000` · `#181818` · `#1F1F1F` · `#272727` · `#313131` · `#131209`
- **No background gradients.** Flat surfaces, buttons and fade overlays included.
- **One exception:** the hero heading's text, left to right — dark theme `#FFFFFF` →
  `#9B9B9B`, light theme `#000000` → `#666666` — both stops bound to colour variables
  (`boundVariables.color` per stop) so the gradient switches with the mode.
- **One accent colour**, saturation under 80%.
- **Borders all the way around or not at all.** No single-side card borders; row dividers
  are 1px rectangles filled with a `Border/*` token.

## Contrast and accessibility

- Body text ≥ **4.5:1** against its background
- Large text (24+, or 18 bold+) and UI parts (icons, input borders, focus rings) ≥ **3:1**
- Gradient headings checked at the lightest end
- State never shown by colour alone — icon, label or weight change alongside
- Touch targets ≥ 44 × 44 on mobile frames
- Brand colour failing contrast with white text → darker shade of the same palette for
  the `Action/*` token, not different text

## Layout

- Hero heading and subheading max width **680**
- No eyebrow tag (small pill/label above a heading, e.g. `● Design QA, not a redesign`)
  by default — only when asked, or when an uploaded inspiration image shows one
- Desktop frames 1440 wide, centred content container 1200–1280
- 768 and 390 frames added when responsive versions are needed
- Three equal cards in a row is not the default: consider a two-column zigzag, asymmetric
  grid or bento
- Shared elements align across side-by-side cards: titles, prices, lists, buttons at the same Y

## Icons

- Phosphor, Solar or Iconamoon — never Material Icons or Material Symbols
- One stroke weight across the file
- Imported as SVG (`createNodeFromSvg`), recoloured with a bound `Icon/*` token; never
  redrawn from primitives

## Components and states

- Used more than once → component, text exposed as component properties
- **Interactive components:** Default, Hover, Pressed, Focus, Disabled variants; inputs
  add Error and Filled
- **Buttons:** one component set, two properties, every combination present (25 variants
  per size): `Type` = Primary | Secondary | Tertiary | Error | Warning; `State` =
  Default | Hover | Pressed | Focus | Disabled. Fills bound to `Action/*`
  (`Action/Primary`, `Action/Primary-Hover`, `Action/Primary-Click`,
  `Action/Primary-Disabled`), borders to `Border/*`, labels to `Text/*`. Focus gets a
  visible ring (2px outside stroke, 3:1 or better), not just a colour change.
- **Data views:** Loading (skeleton shaped like the real layout), Empty (a composed
  getting-started view) and Error states

## Motion (prototype only)

Smart Animate, custom bezier `0.22, 1, 0.36, 1`: 500ms layout changes, 300ms colour or
opacity. Figma's default linear/ease presets never.

## Content

- Real draft copy, never placeholder text
- Believable names, brands and numbers for the industry; no suspiciously round figures, no
  stock names like "Acme"
- **Banned filler:** "revolutionize", "supercharge", "cutting edge", "effortless",
  "transform your workflow", "take it to the next level", "harness the power", "world class"
- Sentence case headings and buttons

## Landing pages

Also follow the user's `landing-page-design` skill for structure and copy (intake
questions, section order, CTA rules), including the mandatory large tagline section with
word-by-word reveal as a prototype interaction. Skill unavailable? Ask for it before
planning sections.

## File hygiene

- Meaningful layer names (`Pricing / Card / Pro`); never `Frame 427`, `Group 3`, `Vector`,
  `Rectangle 1`
- Collections: `spacing`, `radius`, `Core Colors`, `Color System` (Light/Dark modes)
- Text styles as named above, foldered by type
- One page per area: `Foundations`, `Components`, `Screens`
- New top-level frames in clear canvas space, never over existing work; existing layers
  aren't deleted or moved unless asked

## Checklist before reporting

- [ ] Every text layer in a named style (Heading, Title, Body, Button, Caption) on the Tailwind scale
- [ ] Every padding and gap bound to a spacing variable
- [ ] Every radius bound to a radius variable; nested radii follow the formula
- [ ] Every fill/stroke bound to a `Color System` token (no raw hex, no Core Color); Light and Dark both work
- [ ] Core palettes ≥ 10 shades each; every Color System token an alias
- [ ] `Foundations` frame shows all tokens/styles, samples bound, labels in sync
- [ ] Contrast 4.5:1 body, 3:1 large text and UI parts
- [ ] No background gradients, single-side borders or italics
- [ ] Hero heading/subheading ≤ 680, hero heading period-free, no eyebrow tags unless asked or shown in inspiration
- [ ] Interactive components fully stated; buttons 5 types × 5 states
- [ ] Icons Phosphor/Solar/Iconamoon, one stroke weight
- [ ] No placeholder copy; no layer named `Frame` or `Group`

## Token reference

Names fixed; colour hex follows the brand; spacing, radius and type values fixed.

### Spacing

Collection `spacing`, one mode, `FLOAT`, scope `GAP`.

| Token | Value |
|---|---|
| spacing/0 | 0 |
| spacing/25 | 2 |
| spacing/50 | 4 |
| spacing/75 | 8 |
| spacing/100 | 12 |
| spacing/200 | 16 |
| spacing/300 | 24 |
| spacing/400 | 32 |
| spacing/500 | 40 |
| spacing/600 | 48 |
| spacing/700 | 64 |
| spacing/800 | 80 |
| spacing/900 | 96 |

### Radius

Collection `radius`, one mode, `FLOAT`, scope `CORNER_RADIUS`.

| Token | Value |
|---|---|
| radius/0 | 0 |
| radius/2 | 2 |
| radius/4 | 4 |
| radius/6 | 6 |
| radius/8 | 8 |
| radius/12 | 12 |
| radius/16 | 16 |
| radius/24 | 24 |
| radius/full | 9999 |

### Text styles

The file's one typeface (any font); names foldered (`Heading / Heading 1`); letter
spacing 0 unless set by the user.

| Folder / Style | Scale step | Size / line height | Weight |
|---|---|---|---|
| Heading / Heading 1 | `text-6xl` | 60 / 60 | Regular |
| Heading / Heading 2 | `text-5xl` | 48 / 48 | Regular |
| Heading / Heading 3 | `text-4xl` | 36 / 40 | Regular |
| Heading / Heading 4 | `text-3xl` | 30 / 36 | Regular |
| Heading / Heading 5 | `text-2xl` | 24 / 32 | Regular |
| Heading / Heading 6 | `text-xl` | 20 / 28 | Regular |
| Title / Title 1 | `text-xl` | 20 / 28 | Medium |
| Title / Title 2 | `text-lg` | 18 / 28 | Medium |
| Title / Title 3 | `text-base` | 16 / 24 | Medium |
| Title / Title 4 | `text-sm` | 14 / 20 | Medium |
| Title / Title 5 | `text-xs` | 12 / 16 | Medium |
| Body / Body 1 | `text-base` | 16 / 24 | Semibold |
| Body / Body 2 | `text-base` | 16 / 24 | Medium |
| Body / Body 3 | `text-base` | 16 / 24 | Regular |
| Body / Body 4 | `text-sm` | 14 / 20 | Semibold |
| Body / Body 5 | `text-sm` | 14 / 20 | Medium |
| Body / Body 6 | `text-sm` | 14 / 20 | Regular |
| Button / Button-lg | `text-lg` | 18 / 28 | Semibold |
| Button / Button-md | `text-base` | 16 / 24 | Semibold |
| Button / Button-sm | `text-sm` | 14 / 20 | Semibold |
| Button / Button-Xsm | `text-xs` | 12 / 16 | Semibold |
| Caption / Caption 1 | `text-sm` | 14 / 20 | Medium |
| Caption / Caption 2 | `text-sm` | 14 / 20 | Regular |
| Caption / Caption 3 | `text-xs` | 12 / 16 | Semibold |
| Caption / Caption 4 | `text-xs` | 12 / 16 | Medium |
| Caption / Caption 5 | `text-xs` | 12 / 16 | Regular |

Font style strings vary by family — check with `figma.listAvailableFontsAsync()` before
loading (Geist uses `SemiBold`; Inter-style families use `Semi Bold`).

### Color

#### Layer 1: `Core Colors`

One mode; raw hex from the brand.

| Palette | Role | Shades |
|---|---|---|
| `Primary` | main brand hue | 00, 50, 100, 150, 200, 300, 350, 400, 450, 500, 600, 700, 800, 850, 900, 950, 1000 |
| `Secondary` | second brand hue | 00, 50, 100, 150, 200, 300, 400, 500, 600, 700, 800, 850, 900, 950, 1000 |
| `Accent` | accent hue | 00, 50, 100, 150, 200, 300, 400, 500, 600, 700, 800, 850, 900, 950, 1000 |
| `Grayscale` | neutrals | 00, 50, 100, 150, 200, 250, 300, 400, 450, 500, 600, 700, 750, 800, 850, 870, 900, 950, 1000 |
| `Red` | error | 00, 50, 100, 150, 200, 300, 400, 500, 600, 700, 800, 850, 900, 950, 1000 |
| `Green` | success | 00, 50, 100, 150, 200, 300, 400, 500, 600, 700, 800, 850, 900, 950, 1000 |
| `Yellow` | warning | 00, 50, 100, 150, 200, 300, 400, 500, 600, 700, 800, 850, 900, 950, 1000 |
| `Grayscale-Alpha` | see-through neutrals for overlays | 700-16, 700-24, 700-40, 700-64, 700-80 (Grayscale/700 hex at 16%, 24%, 40%, 64%, 80% opacity, in the variable's own opacity field) |

`00` near white, `500` the base hue, `1000` near black. Grayscale dark steps stay on the
allowed dark backgrounds: `1000` = #000000, `870` = #181818, `850` = #1F1F1F, `800` =
#272727, `750` = #313131.

#### Layer 2: `Color System`

Modes `Light` and `Dark`; every value an alias to a Core Color. The Dark column is the
reference mapping; build Light by mirroring the shade (dark surface at Grayscale 870 →
light surface near Grayscale 00/50), then check contrast.

**Border**

| Token | Dark alias |
|---|---|
| Border/Primary | Grayscale/750 |
| Border/Primary-Disabled | Grayscale/800 |
| Border/Primary-light | Grayscale/700 |
| Border/Secondary | Grayscale/750 |
| Border/Tertiary | Grayscale/600 |
| Border/Action-Primary | Primary/400 |
| Border/Action-Disabled | Primary/600 |
| Border/Action-Secondary | Grayscale/500 |
| Border/Error | Red/400 |
| Border/Error-disabled | Red/700 |
| Border/Success | Green/400 |
| Border/Warning | Yellow/300 |
| Border/Warning - Disabled | Yellow/700 |

**Surface**

| Token | Dark alias |
|---|---|
| Surface/Primary | Grayscale/870 |
| Surface/Primary-Hover | Grayscale/800 |
| Surface/Primary-Selected | Grayscale/700 |
| Surface/Primary-subtle | Grayscale/850 |
| Surface/Secondary | Grayscale/800 |
| Surface/Secondary-Hover | Grayscale/700 |
| Surface/Secondary-Selected | Grayscale/700 |
| Surface/Secondary-Subtle | Grayscale/750 |
| Surface/Tertiary | Grayscale/600 |
| Surface/Tertiary-Hover | Grayscale/450 |
| Surface/Accent | Accent/500 |
| Surface/Accent-subtle | Accent/200 |
| Surface/Info | Primary/400 |
| Surface/Info-subtle | Primary/150 |
| Surface/Error | Red/500 |
| Surface/Error-subtle | Red/100 |
| Surface/Error - Darker | Red/700 |
| Surface/Inverted | Grayscale/00 |
| Surface/Inverted-Hover | Grayscale/250 |
| Surface/Inverted-Disabled | Grayscale/450 |
| Surface/Warning | Yellow/500 |
| Surface/Warning-subtle | Yellow/100 |
| Surface/Warning - Hover | Yellow/700 |
| Surface/Success | Green/500 |
| Surface/Success-Subtle | Green/100 |

**Action** (button and control fills)

| Token | Dark alias |
|---|---|
| Action/Primary | Primary/500 |
| Action/Primary-Hover | Primary/700 |
| Action/Primary-Click | Primary/600 |
| Action/Primary-Disabled | Primary/700 |
| Action/Secondary | Grayscale/600 |
| Action/Secondary-Hover | Grayscale/750 |
| Action/Secondary-Click | Grayscale/700 |
| Action/Error | Red/700 |
| Action/Error-Hover | Red/800 |
| Action/Error-Disabled | Red/800 |
| Action/Error-Subtle | Red/150 |
| Action/Warning | Yellow/500 |
| Action/Warning - Hover | Yellow/700 |
| Action/Warning - Disabled | Yellow/800 |
| Action/Warning - Subtle | Yellow/100 |

**Text**

| Token | Dark alias |
|---|---|
| Text/Primary | Grayscale/50 |
| Text/Primary-Disabled | Grayscale/750 |
| Text/Primary-Subtle | Grayscale/500 |
| Text/Secondary | Grayscale/200 |
| Text/Secondary-Disabled | Grayscale/500 |
| Text/Tertiary | Grayscale/400 |
| Text/Inverted | Grayscale/850 |
| Text/Error | Red/500 |
| Text/Error-Disabled | Red/800 |
| Text/Error-Inverted | Red/800 |
| Text/Error-Inverted-Disabled | Red/200 |
| Text/Success | Green/600 |
| Text/Success-Inverted | Green/700 |
| Text/Success-Inverted-Disabled | Green/300 |
| Text/Info | Primary/350 |
| Text/Info-Inverted | Primary/700 |
| Text/Info-Inverted-Disabled | Primary/200 |
| Text/Warning | Yellow/500 |
| Text/Warning - Disabled | Yellow/800 |
| Text/Warning-Inverted | Yellow/800 |
| Text/Warning-Inverted-Disabled | Yellow/300 |

**Icon**

| Token | Dark alias |
|---|---|
| Icon/Default | Grayscale/50 |
| Icon/Secondary | Grayscale/200 |
| Icon/Subtle | Grayscale/500 |
| Icon/Inverted | Grayscale/850 |
| Icon/Disabled | Grayscale/750 |
| Icon/Error | Red/500 |
| Icon/Error-Disabled | Red/800 |
| Icon/Error-Inverted-Disabled | Red/200 |
| Icon/Info | Primary/350 |
| Icon/Info-Disabled | Primary/200 |
| Icon/Warning | Yellow/500 |
| Icon/Warning-Inverted | Yellow/700 |
| Icon/Warning - Disabled | Yellow/800 |
| Icon/Warning-Inverted-Disabled | Yellow/300 |
| Icon/Success | Green/400 |
| Icon/Success-Inverted-Disabled | Green/300 |

**Overlay**

| Token | Value |
|---|---|
| Overlay/xs | Grayscale-Alpha/700-16 |
| Overlay/sm | Grayscale-Alpha/700-24 |
| Overlay/md | Grayscale-Alpha/700-40 |
| Overlay/lg | Grayscale-Alpha/700-64 |
| Overlay/xlg | Grayscale-Alpha/700-80 |

An alias can't add opacity — it takes its target as-is. Transparency therefore lives in
Core Colors (`Grayscale-Alpha`) and Overlay aliases it; opacity is never set on an
overlay layer by hand.
