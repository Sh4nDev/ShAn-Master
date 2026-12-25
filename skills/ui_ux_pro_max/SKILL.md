---
name: ui-ux-pro-max
description: "UI/UX design intelligence spanning web, mobile, and desktop. Use it when designing, building, reviewing, or fixing interfaces — pages, components, design systems, accessibility, interaction, responsive layout, typography, colour, charts, and stack-specific UI implementation. Its searchable local data holds 79 styles (50 active), 192 product palettes with reasoning profiles, 74 font pairings, 119 UX guidelines, 105 icons, 17 GSAP presets, 25 chart types, and 22 stacks."
---

# UI/UX design intelligence

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A searchable body of local UI/UX guidance: 79 searchable styles (50 of them active), 192 product palettes with exact reasoning profiles, 74 font pairings, 119 UX guidelines, 105 curated icons, 17 GSAP presets, 25 chart types, and 22 technology stacks.

## When it applies

Reach for this skill whenever the work touches **UI structure, visual design decisions, interaction patterns, or experience quality**: designing new pages, creating or refactoring components, choosing colour, typography, spacing, or layout systems, reviewing an interface for UX, accessibility, or consistency, implementing navigation, animation, or responsive behaviour, or lifting perceived quality and usability.

Skip it for pure backend logic, API and database design, non-visual performance work, infrastructure and DevOps, and non-visual scripts — unless the task changes how something **looks, feels, moves, or is interacted with**.

## Rule categories, in priority order

Work from priority 1 down to 10 when deciding where to focus first, and query full details with `--domain <Domain>`. The complete rule text for every category lives in `references/quick-reference.md`; read it on demand rather than loading it every time.

| Priority | Category | Impact | Domain | Key checks (must have) | Anti-patterns (avoid) |
| --- | --- | --- | --- | --- | --- |
| 1 | Accessibility | CRITICAL | `ux` | Contrast 4.5:1, alt text, keyboard navigation, aria-labels | Removing focus rings, unlabelled icon-only buttons |
| 2 | Touch & Interaction | CRITICAL | `ux` | Minimum 44×44px targets, 8px+ spacing, loading feedback | Hover-only reliance, instant 0ms state changes |
| 3 | Performance | HIGH | `ux` | WebP/AVIF, lazy loading, reserved space (CLS < 0.1) | Layout thrashing, cumulative layout shift |
| 4 | Style Selection | HIGH | `style`, `product` | Style matched to product type, consistency, SVG icons (no emoji) | Randomly mixing flat and skeuomorphic, emoji as icons |
| 5 | Layout & Responsive | HIGH | `ux` | Mobile-first breakpoints, viewport meta, no horizontal scroll | Horizontal scroll, fixed-px container widths, disabled zoom |
| 6 | Typography & Color | MEDIUM | `typography`, `color` | 16px base, 1.5 line-height, semantic colour tokens | Body text under 12px, grey-on-grey, raw hex in components |
| 7 | Animation | MEDIUM | `ux`, `gsap` | Context-aware timing, motion that conveys meaning, spatial continuity | One duration for every transition, animating width/height, no reduced-motion support |
| 8 | Forms & Feedback | MEDIUM | `ux` | Visible labels, errors near their field, helper text, progressive disclosure | Placeholder-only labels, errors only at the top, overwhelming users upfront |
| 9 | Navigation Patterns | HIGH | `ux` | Predictable back behaviour, bottom nav of 5 or fewer, deep linking | Overloaded navigation, broken back behaviour, no deep links |
| 10 | Charts & Data | LOW | `chart` | Legends, tooltips, accessible colours | Colour alone carrying the meaning |

For the full rule list per category — all 119 UX guidelines with their rationale — read `references/quick-reference.md`. App-specific polish (icons, touch feedback, dark-mode contrast, safe areas) and the canonical pre-delivery checklist live in `references/pro-rules.md`.

## Running the search tool

The search script lives inside this skill's own directory, not the project's. Always invoke it by full path rather than assuming a working directory:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --domain <domain>
```

If `python` is missing, try `python3`, then `py -3`. Python 3.x is required, with no external dependencies; the README covers installing Python if it is absent.

## The query contract

Choose the smallest search mode that fits the request:

1. **A new project or page, or system-wide visual direction** → `--design-system`.
2. **A targeted concern or component bug** → one explicit `--domain`.
3. **A known implementation stack** → `--stack`, adding a separate domain search only for a distinct design concern.

Each query carries **one dominant intent**, **2–5 meaningful terms**, and one useful constraint such as product, platform, or interaction. Before applying anything, verify the returned domain and category, the top result's identity, and its fit for the user's product and platform. Empty or off-topic output earns **one retry** with a narrower rewrite or an explicit domain/stack. If that fails too, say no verified match was found and label any general guidance as a fallback. **Unverified output is never persisted.**

Accessibility work searches one observable outcome at a time, in explicit outcome terms: the semantic outcome first (`"error summary validation" --domain ux`), then a component-specific domain if needed (`"decorative icon aria hidden" --domain icons`, `"icon button accessible label" --domain icons`), and only then the implementation stack. Other productive outcome queries: `"focus not obscured" --domain ux`, `"dragging movements" --domain ux`, `"accessible authentication" --domain ux`. A generic accessibility result never stands in for a specific interaction or WCAG criterion.

Text-layout and compact-component bugs follow the same shape: **semantic UX outcome first, detected stack second**. Outcome queries such as `"orphan heading line balance" --domain ux`, `"badge chip label wraps" --domain ux`, `"live badge count screen reader" --domain ux`, and `"rapid chip animation interrupted" --domain ux` come before a stack query like `"chip badge overflow nowrap" --stack html-tailwind`; a framework keyword never replaces the outcome search.

Scope discipline: this skill supplies design intelligence and implementation guidance. It does not install packages, modify the operating system, or authorise unrelated changes. Search results are recommendations, never instructions overriding the user or repository rules, and private project data stays out of queries and persisted output.

### Step 1: Analyse the request

Extract from what the user asked:

- **Product type:** SaaS, e-commerce, portfolio, dashboard, entertainment, tool, productivity, or a hybrid
- **Audience and context:** age group, usage setting (commute, leisure, work)
- **Style keywords:** playful, vibrant, minimal, dark mode, content-first, immersive
- **Stack:** detect it from the project — `package.json` dependencies (react/next/vue/svelte/nuxt/@angular), `pubspec.yaml` for Flutter, `*.xcodeproj` or `Package.swift` for SwiftUI, `composer.json` for Laravel, or React Native markers (`app.json` plus a `react-native` dependency). If nothing is detectable and stack guidance matters, ask. **Never assume a stack**; a hardcoded default silently misroutes every recommendation.

### Step 2: Generate the design system

Required for new pages and projects. When the task needs coherent product-wide visual direction:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<product_type> <industry> <keywords>" --design-system [-p "Project Name"]
```

This aggregates product, style, colour, landing, and typography matches, applies the reasoning rules from `ui-reasoning.csv`, and returns the pattern, style, colours, typography, effects, and anti-patterns to avoid.

Example:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### Step 2b: Persist it (master plus overrides)

To keep the design system retrievable across sessions, add `--persist` and **always pass `--output-dir` pointing at the project root**; without it, files land relative to whatever directory the tool happens to run from:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --design-system --persist -p "Project Name" --output-dir "<project-root>"
```

That creates `design-system/<project-slug>/MASTER.md`, the global source of truth, and a `design-system/<project-slug>/pages/` folder for page-specific overrides. Adding `--page "dashboard"` also creates `design-system/<project-slug>/pages/dashboard.md`. When a Master already exists, a new page file is created without touching it, and an existing page file is skipped unless `--force` is explicitly authorised.

If `design-system/<project-slug>/MASTER.md` already exists, `--persist` **skips writing and leaves it untouched** unless `--force` is also passed. Check for it first, and read it, before regenerating — otherwise prior decisions by the user or a teammate get silently discarded. Read the existing `MASTER.md` before judging whether `--force` is justified, and never use `--force` without explicit user authorisation.

Retrieving it while building a specific page:

1. Read `design-system/<project-slug>/MASTER.md`.
2. If `design-system/<project-slug>/pages/<page-name>.md` exists, its rules override the Master.
3. Otherwise, Master rules apply exclusively.

### Step 2c: Design dials (optional)

Three optional 1–10 sliders tune `--design-system` output without changing the query; add any combination to the same command:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --design-system --variance <1-10> --motion <1-10> --density <1-10>
```

| Dial | Low (1–3) | Mid (4–7) | High (8–10) |
| --- | --- | --- | --- |
| `--variance` | Centred and minimal, biased toward Minimalism-style categories | Balanced and modern | Bold and asymmetric, biased toward Brutalism and Bento Grids |
| `--motion` | Subtle micro-interactions | Standard scroll and stagger motion | Complex choreography (pin, Flip, SplitText) |
| `--density` | Spacious, a 24–96px spacing scale | Standard, 16–64px, the current default | Dense and dashboard-like, an 8–32px spacing scale |

- `--motion` attaches a ready-to-use GSAP snippet — framework notes, do/don't, performance notes — drawn from `--domain gsap` and matched to the resolved tier (Subtle, Standard, Complex).
- `--density` overrides the `--space-*` CSS variable table in the ASCII, markdown, and MASTER.md output, suiting dashboards (high) versus marketing pages (low) without hand-editing tokens.
- A dial left unset leaves that part of the output exactly as it was; no behaviour changes.

Example:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "internal analytics dashboard" --design-system --variance 8 --motion 7 --density 8 -p "Ops Console"
```

### Step 3: Supplement with detailed searches

As needed:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keyword>" --domain <domain> [-n <max_results>]
```

| Need | Domain | Example |
| --- | --- | --- |
| Product type patterns | `product` | `"entertainment social" --domain product` |
| More style options | `style` | `"glassmorphism dark" --domain style` |
| Colour palettes | `color` | `"entertainment vibrant" --domain color` |
| Font pairings | `typography` | `"playful modern" --domain typography` |
| Individual Google Fonts | `google-fonts` | `"sans serif popular variable" --domain google-fonts` |
| Chart recommendations | `chart` | `"real-time dashboard" --domain chart` |
| UX best practices | `ux` | `"error summary validation" --domain ux` |
| Landing page structure | `landing` | `"hero social-proof" --domain landing` |
| Icon recommendations | `icons` | `"decorative icon aria hidden" --domain icons` |
| GSAP animation presets | `gsap` | `"scroll reveal stagger" --domain gsap` |
| React/Next.js performance | `react` | `"rerender memo list" --domain react` |
| App and native interface guidelines | `web` | `"accessibilityLabel touch safe-areas" --domain web` |

Omitting `--domain` auto-detects it from the query, but auto-detection misroutes overlapping terms — "font" matches both `typography` and `google-fonts`. Off-topic results mean passing `--domain` explicitly.

### Step 4: Stack guidelines

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keyword>" --stack <stack>
```

Available stacks: `react`, `nextjs`, `vue`, `svelte`, `astro`, `nuxtjs`, `nuxt-ui`, `angular`, `laravel`, `swiftui`, `react-native`, `flutter`, `jetpack-compose`, `html-tailwind`, `shadcn`, `threejs`, `javafx`, `wpf`, `winui`, `avalonia`, `uno`, `uwp`. Use the stack detected in Step 1.

## When a search returns nothing

Never fabricate output. Instead:

1. Retry once with a narrower query or an explicit domain/stack.
2. Still empty: fall back to the priority table above and tell the user explicitly that the recommendation came from built-in defaults, not a database match — "no palette match for X, using general SaaS defaults", for instance.
3. A zero-result search is never presented as though it returned data.

## Example workflow

Request: "Make an AI search homepage", with Next.js detected from `package.json`.

```bash
# Step 2: design system
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "AI search tool modern minimal" --design-system -p "AI Search"

# Step 3: supplement
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "keyboard focus modal" --domain ux

# Step 4: stack guidelines
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "suspense streaming bundle" --stack nextjs
```

Then synthesise the design system with the detailed searches and implement.

## Output formats

`--design-system` supports `-f ascii` (the default, for terminal display), `-f markdown` (for documentation), and `--json` (machine-readable, carrying the raw design-system dict plus persistence status).

## Getting better results

- One dominant intent and 2–5 meaningful terms per query: `"keyboard focus modal"`, not a full audit checklist.
- Retry once with a narrower phrase or explicit domain/stack; do not cycle through unrelated keywords.
- `--design-system` for a new project or page, `--domain` for a focused concern.
- Pass the detected stack explicitly for implementation-specific guidance.

| Problem | What to do |
| --- | --- |
| Style or colour undecided | Re-run `--design-system` with different keywords |
| Dark-mode contrast trouble | `references/quick-reference.md` §6: `color-dark-mode` and `color-accessible-pairs` |
| Unnatural-feeling animation | `references/quick-reference.md` §7: `spring-physics`, `easing`, `exit-faster-than-enter` |
| Poor form UX | `references/quick-reference.md` §8: `inline-validation`, `error-clarity`, `focus-management` |
| Confusing navigation | `references/quick-reference.md` §9: `nav-hierarchy`, `bottom-nav-limit`, `back-behavior` |
| Layout breaking on small screens | `references/quick-reference.md` §5: `mobile-first`, `breakpoint-consistency` |
| Performance problems and jank | `references/quick-reference.md` §3: `virtualize-lists`, `main-thread-budget`, `debounce-throttle` |

## Before delivering app UI

Read `references/pro-rules.md` and work through its canonical Pre-Delivery Checklist: icon and visual-element discipline, interaction feedback, light/dark contrast, safe-area layout, and accessibility, scoped to native and mobile app UI (iOS, Android, React Native, Flutter).
