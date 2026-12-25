---
name: design-system
description: Token architecture, component specifications and slide generation — three-layer tokens (primitive to semantic to component), CSS variables, spacing and typography scales, component specs, strategic slide creation. Use for design tokens, systematic design and brand-compliant presentations.
argument-hint: "[component or token]"
license: MIT
metadata:
  opencode/autoinvoke: true
  version: "1.0.0"
---

# Design systems: tokens, specs, slides

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## When to reach for this

- Creating design tokens
- Defining component states
- Building a CSS variable system
- Setting spacing and typography scales
- Design-to-code handoff
- Configuring a Tailwind theme
- **Generating slides and presentations**

## Token architecture

Detail: `references/token-architecture.md`

Tokens stack in three layers, each pointing at the one below:

```
Primitive (raw values)
       ↓
Semantic (purpose aliases)
       ↓
Component (component-specific)
```

```css
/* Primitive */
--color-blue-600: #2563EB;

/* Semantic */
--color-primary: var(--color-blue-600);

/* Component */
--button-bg: var(--color-primary);
```

## Where scripts live

Paths in this skill and its `references/` are relative to the folder containing this
SKILL.md, not to the project: `scripts/<file>` is this skill's own `scripts/` folder, and
`../<skill>/scripts/<file>` is a sibling sub-skill installed beside it. Build the full
path from that directory (Claude Code reports it as the skill's base directory on load)
and keep the working directory at the project root — the scripts read and write project
files like `docs/brand-guidelines.md`, `assets/design-tokens.json` and `src/` relative to it.

## Quick start

**Generate tokens:**

```bash
node scripts/generate-tokens.cjs --config tokens.json -o tokens.css
```

**Validate usage:**

```bash
node scripts/validate-tokens.cjs --dir src/
```

## Reference files

| Topic | File |
|-------|------|
| Token Architecture | `references/token-architecture.md` |
| Primitive Tokens | `references/primitive-tokens.md` |
| Semantic Tokens | `references/semantic-tokens.md` |
| Component Tokens | `references/component-tokens.md` |
| Component Specs | `references/component-specs.md` |
| States & Variants | `references/states-and-variants.md` |
| Tailwind Integration | `references/tailwind-integration.md` |

## Specifying a component

State by state, property by property:

| Property | Default | Hover | Active | Disabled |
|----------|---------|-------|--------|----------|
| Background | primary | primary-dark | primary-darker | muted |
| Text | white | white | white | muted-fg |
| Border | none | none | none | muted-border |
| Shadow | sm | md | none | none |

## Scripts

| Script | Purpose |
|--------|---------|
| `generate-tokens.cjs` | CSS generated from a JSON token config |
| `validate-tokens.cjs` | Hunts hardcoded values in code |
| `search-slides.py` | BM25 search plus contextual recommendations |
| `slide-token-validator.py` | Checks slide HTML for token compliance |
| `fetch-background.py` | Pulls images from Pexels/Unsplash |

## Templates

| Template | Purpose |
|----------|---------|
| `design-tokens-starter.json` | Starter JSON in the three-layer structure |

## How it connects

- **With brand:** primitives extracted from brand colours and typography
- **With ui-styling:** component tokens feeding the Tailwind config

**Skill dependencies:** brand, ui-styling
**Primary agents:** ui-ux-designer, frontend-developer

## The slide system

Brand-compliant decks built from design tokens, Chart.js and a contextual decision system.

### Sources of truth

| File | Purpose |
|------|---------|
| `docs/brand-guidelines.md` | Brand identity, voice, colours |
| `assets/design-tokens.json` | Token definitions (primitive→semantic→component) |
| `assets/design-tokens.css` | CSS variables, imported by slides |
| `assets/css/slide-animations.css` | CSS animation library |

### Searching slides (BM25)

```bash
# Basic search (domain auto-detected)
python scripts/search-slides.py "investor pitch"

# Domain-specific search
python scripts/search-slides.py "problem agitation" -d copy
python scripts/search-slides.py "revenue growth" -d chart

# Contextual search (premium system)
python scripts/search-slides.py "problem slide" --context --position 2 --total 9
python scripts/search-slides.py "cta" --context --position 9 --prev-emotion frustration
```

### Decision-system CSVs

| File | Purpose |
|------|---------|
| `data/slide-strategies.csv` | 15 deck structures, emotion arcs, sparkline beats |
| `data/slide-layouts.csv` | 25 layouts, component variants, animations |
| `data/slide-layout-logic.csv` | Goal → layout, plus break_pattern flag |
| `data/slide-typography.csv` | Content type → typography scale |
| `data/slide-color-logic.csv` | Emotion → colour treatment |
| `data/slide-backgrounds.csv` | Slide type → image category (Pexels/Unsplash) |
| `data/slide-copy.csv` | 25 copywriting formulas (PAS, AIDA, FAB) |
| `data/slide-charts.csv` | 25 chart types with Chart.js config |

### Contextual decision flow

```
1. Parse goal/context
        ↓
2. Search slide-strategies.csv → strategy + emotion beats
        ↓
3. For each slide:
   a. Query slide-layout-logic.csv → layout + break_pattern
   b. Query slide-typography.csv → type scale
   c. Query slide-color-logic.csv → colour treatment
   d. Query slide-backgrounds.csv → image if needed
   e. Apply animation class from slide-animations.css
        ↓
4. Generate HTML with design tokens
        ↓
5. Validate with slide-token-validator.py
```

### Pattern breaking (Duarte sparkline)

Premium decks keep engagement by alternating emotional poles:

```
"What Is" (frustration) ↔ "What Could Be" (hope)
```

The system places pattern breaks at the 1/3 and 2/3 positions.

### Non-negotiables for slides

1. Import `assets/design-tokens.css` — the single source of truth
2. Style through CSS variables: `var(--color-primary)`, `var(--slide-bg)`, and so on
3. Charts in Chart.js, never CSS-only bars
4. Navigation included: keyboard arrows, click, progress bar
5. Content centre-aligned
6. Built to persuade and convert

### Chart.js wiring

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

<canvas id="revenueChart"></canvas>
<script>
new Chart(document.getElementById('revenueChart'), {
    type: 'line',
    data: {
        labels: ['Sep', 'Oct', 'Nov', 'Dec'],
        datasets: [{
            data: [5, 12, 28, 45],
            borderColor: '#FF6B6B',  // brand coral
            backgroundColor: 'rgba(255, 107, 107, 0.1)',
            fill: true,
            tension: 0.4
        }]
    }
});
</script>
```

### Token compliance

```css
/* CORRECT — token-driven */
background: var(--slide-bg);
color: var(--color-primary);
font-family: var(--typography-font-heading);

/* WRONG — hardcoded */
background: #0D0D0D;
color: #FF6B6B;
font-family: 'Space Grotesk';
```

### Reference implementation

A working example with every feature:
`assets/designs/slides/claudekit-pitch-251223.html`

### Command

```bash
/slides:create "10-slide investor pitch for ClaudeKit Marketing"
```

## Best practices

1. Raw hex never appears in components — tokens only
2. The semantic layer is what makes theme switching (light/dark) possible
3. Component tokens allow per-component customisation
4. HSL format gives opacity control
5. Every token's purpose gets documented
6. **Slides import design-tokens.css and use var() exclusively**
