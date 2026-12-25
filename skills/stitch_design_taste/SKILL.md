---
name: stitch-design-taste
description: A semantic design-system skill for Google Stitch. It produces agent-friendly DESIGN.md files that hold generated screens to premium, anti-generic standards — disciplined typography, calibrated colour, asymmetric layouts, perpetual micro-motion, and hardware-accelerated performance.
metadata:
  opencode/autoinvoke: true
---

# Design taste for Google Stitch

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this produces

A `DESIGN.md` written for Google Stitch screen generation. Stitch reads design through **visual descriptions** backed by concrete values, so this skill translates hard-won anti-slop frontend rules into that semantic language: natural-language direction paired with precise numbers its agent can act on.

The finished file is the **single source of truth** for prompting Stitch: new screens generated from it inherit a curated, high-agency design language instead of defaulting to generic output.

## Prerequisites

- Access to Google Stitch at [labs.google/stitch](https://labs.google/stitch)
- Optionally, the Stitch MCP Server for programmatic use from Cursor, Antigravity, or Gemini CLI

## What the DESIGN.md must encode

1. **Atmosphere** — mood, density, and design philosophy
2. **Colour calibration** — neutrals, the accent, and banned patterns, with hex codes
3. **Typographic architecture** — font stacks, scale hierarchy, anti-patterns
4. **Component behaviour** — buttons, cards, and inputs with their interaction states
5. **Layout principles** — grid systems, spacing philosophy, responsive strategy
6. **Motion philosophy** — animation specs, spring physics, perpetual micro-interactions
7. **Anti-patterns** — the explicit list of banned AI design clichés

## Writing it, step by step

### 1. Set the atmosphere

Judge the project's intent on three dials, using evocative labels:

- **Density:** "Art Gallery Airy" (1–3) → "Daily App Balanced" (4–7) → "Cockpit Dense" (8–10)
- **Variance:** "Predictable Symmetric" (1–3) → "Offset Asymmetric" (4–7) → "Artsy Chaotic" (8–10)
- **Motion:** "Static Restrained" (1–3) → "Fluid CSS" (4–7) → "Cinematic Choreography" (8–10)

Start from Variance 8, Motion 6, Density 4, then adapt to the vibe the user describes.

### 2. Map the palette

Every colour gets three things: a **descriptive name**, a **hex code**, and a **functional role**. Hard constraints:

- One accent colour at most, with saturation below 80%
- The "AI Purple/Blue Neon" look is banned outright — no purple button glows, no neon gradients
- Absolute neutral bases (Zinc/Slate) carrying one high-contrast accent
- One palette throughout; greys never drift between warm and cool
- Pure black (`#000000`) is never used — Off-Black, Zinc-950, or Charcoal instead

### 3. Fix the typography

- **Display and headlines:** tight tracking, controlled scale, nothing screaming; hierarchy comes from weight and colour as much as size.
- **Body:** relaxed leading, lines capped at 65 characters.
- **Font choice:** `Inter` is banned in premium or creative contexts. Reach for character: `Geist`, `Outfit`, `Cabinet Grotesk`, or `Satoshi`.
- **Serifs:** generic ones (`Times New Roman`, `Georgia`, `Garamond`, `Palatino`) are banned. Editorial or creative work that truly needs a serif uses a distinctive modern one — `Fraunces`, `Gambarino`, `Editorial New`, `Instrument Serif`. In dashboards and software UIs, serifs are banned entirely.
- **Dashboards** use sans pairings only: `Geist` + `Geist Mono`, or `Satoshi` + `JetBrains Mono`.
- **High density:** once density passes 7, every number is set in monospace.

### 4. Design the hero

The hero is the first impression; it must be striking and never generic.

- **Inline image typography** is the signature move: small, contextual photos embedded between words or letters of the headline, sitting at type height with rounded corners, punctuating the line visually.
- **Nothing overlaps.** Text never sits over images or other text; each element owns a clean spatial zone.
- **No filler text.** "Scroll to explore", "Swipe down", scroll arrows, and bouncing chevrons are banned; the content itself pulls people in.
- **Asymmetry:** centred heroes are banned when variance exceeds 4.
- **CTA restraint:** one primary call to action at most, and no secondary "Learn more" link.

### 5. Describe the components

For each component type, specify shape, colour, shadow depth, and interaction behaviour:

- **Buttons:** tactile push feedback in the active state; no neon outer glows; no custom mouse cursors.
- **Cards:** only where elevation communicates hierarchy, with shadows tinted toward the background hue. In high-density layouts, border-top dividers or negative space replace them.
- **Inputs and forms:** label above the field, helper text optional, error text below, standard gap spacing.
- **Loading:** skeletal loaders matching the layout's dimensions, never a generic circular spinner.
- **Empty states:** composed arrangements that show how data gets added.
- **Errors:** clear, inline reporting where the problem is.

### 6. Lay out the page

- No overlapping elements and no absolute-positioned content stacking; every element keeps its own clear zone.
- Centred heroes are banned above variance 4 — force a split screen, left alignment, or asymmetric whitespace.
- The generic row of three equal feature cards is banned; use a two-column zig-zag, an asymmetric grid, or horizontal scroll.
- CSS Grid over flexbox arithmetic; `calc()` percentage hacks are out.
- Contain layouts with a max-width (1400px centred, for example).
- Full-height sections use `min-h-[100dvh]`, never `h-screen`, which jumps catastrophically in iOS Safari.

### 7. Specify responsive behaviour

- **Below 768px,** every multi-column layout collapses to a single column, no exceptions.
- **Horizontal scrolling on mobile** is a critical failure.
- Headlines scale with `clamp()`; body text never drops below `1rem`/`14px`.
- Touch targets are at least `44px`.
- Inline typography images stack below the headline on mobile.
- Desktop horizontal navigation collapses into a clean mobile menu.
- Vertical section gaps shrink proportionally, e.g. `clamp(3rem, 8vw, 6rem)`.

### 8. Encode the motion

- **Spring physics by default:** `stiffness: 100, damping: 20` for a premium, weighty feel; linear easing is out.
- **Perpetual micro-interactions:** every active component carries an infinite loop state — pulse, typewriter, float, shimmer.
- **Staggered reveals:** lists never mount all at once; cascade delays produce a waterfall.
- **Performance:** animate `transform` and `opacity` only, never `top`, `left`, `width`, or `height`. Grain and noise filters live on fixed pseudo-elements only.

### 9. List the anti-patterns

Write these into the DESIGN.md as explicit "NEVER DO" rules:

- No emojis anywhere
- No `Inter`
- No generic serifs (`Times New Roman`, `Georgia`, `Garamond`); distinctive modern serifs only, where needed
- No pure black (`#000000`)
- No neon or outer-glow shadows
- No oversaturated accents
- No heavy gradient text on large headers
- No custom mouse cursors
- No overlapping elements — clean spatial separation always
- No three-column equal card layouts
- No generic placeholder names ("John Doe", "Acme", "Nexus")
- No fake round numbers (`99.99%`, `50%`)
- No AI copywriting clichés ("Elevate", "Seamless", "Unleash", "Next-Gen")
- No filler UI text: "Scroll to explore", "Swipe down", scroll arrows, bouncing chevrons
- No broken Unsplash links — use `picsum.photos` or SVG avatars
- No centred heroes on high-variance projects

## The DESIGN.md structure

```markdown
# Design System: [Project Title]

## 1. Visual Theme & Atmosphere
(An evocative account of mood, density, variance, and motion intensity.
For example: "A restrained, gallery-airy interface with confident asymmetric
layouts and fluid spring-physics motion. Clinical yet warm — like a
well-lit architecture studio.")

## 2. Color Palette & Roles
- **Canvas White** (#F9FAFB) — primary background surface
- **Pure Surface** (#FFFFFF) — card and container fill
- **Charcoal Ink** (#18181B) — primary text, Zinc-950 depth
- **Muted Steel** (#71717A) — secondary text, descriptions, metadata
- **Whisper Border** (rgba(226,232,240,0.5)) — card borders, 1px structural lines
- **[Accent Name]** (#XXXXXX) — the single accent: CTAs, active states, focus rings
(One accent maximum. Saturation under 80%. No purple or neon.)

## 3. Typography Rules
- **Display:** [Font Name] — tight tracking, controlled scale, weight-led hierarchy
- **Body:** [Font Name] — relaxed leading, 65ch maximum, neutral secondary colour
- **Mono:** [Font Name] — code, metadata, timestamps, high-density numbers
- **Banned:** Inter and generic system fonts in premium contexts; serifs in dashboards.

## 4. Component Stylings
* **Buttons:** flat, no outer glow, a tactile -1px shift when active. Accent fill for primary, ghost or outline for secondary.
* **Cards:** generously rounded (2.5rem) with a diffused whisper shadow, used only where elevation serves hierarchy; border-top dividers at high density.
* **Inputs:** label above, error below, focus ring in the accent colour, no floating labels.
* **Loaders:** skeletal shimmer at the exact layout dimensions; no circular spinners.
* **Empty States:** composed, illustrated arrangements — never bare "No data" text.

## 5. Layout Principles
(Grid-first responsive architecture. Asymmetric hero splits. Strict
single-column collapse below 768px. Max-width containment. No flexbox
percentage math. Generous internal padding.)

## 6. Motion & Interaction
(Spring physics on interactive elements. Staggered cascade reveals.
Perpetual micro-loops on active dashboard components. Hardware-accelerated
transforms only. CPU-heavy animation isolated in client components.)

## 7. Anti-Patterns (Banned)
(The explicit forbidden list: no emojis, no Inter, no pure black, no neon
glows, no three-column equal grids, no AI copywriting clichés, no generic
placeholder names, no broken image links.)
```

## Writing it well

- **Descriptive:** "Deep Charcoal Ink (#18181B)", not "dark text".
- **Functional:** say what each element is for.
- **Consistent:** one terminology from top to bottom.
- **Precise:** exact hex codes, rem values, and pixel values in parentheses.
- **Opinionated:** this is not a neutral template; it enforces a specific premium aesthetic.

## What makes it succeed

1. Atmosphere first — understand the vibe before detailing tokens.
2. Look for patterns in spacing, sizing, and styling.
3. Name colours by purpose, not merely appearance.
4. Document how visual weight creates hierarchy.
5. Encode the bans; the anti-patterns matter as much as the rules.

## Pitfalls

- Technical jargon left untranslated ("rounded-xl" where "generously rounded corners" belongs)
- Hex codes omitted, or descriptive names with no values behind them
- Functional roles forgotten
- Atmosphere described too vaguely to steer anything
- The anti-pattern list skipped — it is what makes the output premium
- Falling back to generic "safe" design instead of enforcing the curated aesthetic
