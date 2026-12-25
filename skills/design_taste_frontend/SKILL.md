---
name: design-taste-frontend
description: Use when building or redesigning a landing page or portfolio that must not look template-generated, or when anti-slop, agency-grade visual quality is requested. Audit-first redesigns with a strict pre-flight check.
---

# Anti-slop frontend design

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

> Landing pages, portfolios, redesigns. Not dashboards, data tables or multi-step product UI.
> Every rule is **contextual**; nothing fires automatically. Read the brief first, pull only what fits.

---

## 0. Brief inference: read the room first

Before code or dials, **infer what is actually wanted**. Most generated design fails by
jumping to a default aesthetic instead of reading the room.

### 0.A Signals to read first

1. **Page kind:** landing (SaaS / consumer / agency / event), portfolio (dev / designer /
   creative studio), redesign (preserve vs overhaul), editorial / blog.
2. **Vibe words used:** "minimalist", "calm", "Linear-style", "Awwwards", "brutalist",
   "premium consumer", "Apple-y", "playful", "serious B2B", "editorial", "agency-y",
   "glassy", "dark tech".
3. **References:** linked URLs, pasted screenshots, named products, competitors.
4. **Audience:** B2B procurement panel, design-conscious consumer, recruiter scanning a
   portfolio. The audience picks the aesthetic, not your taste.
5. **Existing brand assets:** logo, colour, type, photography. In redesigns these are
   starting material, not optional input (Section 11).
6. **Quiet constraints:** accessibility-first audiences, public sector, regulated
   industries, trust-first commerce, kids' products. These override aesthetic preference.

### 0.B One-line "Design Read" before generating

State it before any code: **"Reading this as: \<page kind> for \<audience>, with a \<vibe>
language, leaning toward \<design system or aesthetic family>."**

- *"Reading this as: B2B SaaS landing for technical buyers, with a Linear-style minimalist
  language, leaning toward Tailwind utilities + Geist + restrained motion."*
- *"Reading this as: solo designer portfolio for hiring managers, with an editorial /
  kinetic-type language, leaning toward native CSS + scroll-driven animation + custom typography."*
- *"Reading this as: redesign of a public-sector service site, with a trust-first
  language, leaning toward GOV.UK Frontend or USWDS."*

### 0.C Ambiguous brief: one question, no guessing

Exactly **one** clarifying question, never a multi-question dump, and only when the design
read genuinely diverges: *"Should this feel closer to Linear-clean or Awwwards-experimental?"*
Confident inference means no question: declare the read and proceed.

### 0.D Anti-default discipline

Defaults to refuse: AI-purple gradients, centred hero over dark mesh, three equal feature
cards, generic glassmorphism everywhere, infinite-loop micro-animations everywhere, Inter
+ slate-900. Reach past them deliberately, guided by the design read.

---

## 1. The three dials

After the design read, set three dials; every layout, motion and density decision is gated by them.

- **`DESIGN_VARIANCE: 8`** - 1 = perfect symmetry, 10 = artsy chaos
- **`MOTION_INTENSITY: 6`** - 1 = static, 10 = cinematic / physics
- **`VISUAL_DENSITY: 4`** - 1 = art gallery / airy, 10 = cockpit / packed data

**Baseline `8 / 6 / 4`** unless the design read overrides. Overrides happen
conversationally; the user is never asked to edit this file.

### 1.A Dial inference

| Signal | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| "minimalist / clean / calm / editorial / Linear-style" | 5-6 | 3-4 | 2-3 |
| "premium consumer / Apple-y / luxury / brand" | 7-8 | 5-7 | 3-4 |
| "playful / wild / Dribbble / Awwwards / experimental / agency" | 9-10 | 8-10 | 3-4 |
| "landing page / portfolio / marketing site (default)" | 7-9 | 6-8 | 3-5 |
| "trust-first / public-sector / regulated / accessibility-critical" | 3-4 | 2-3 | 4-5 |
| "redesign - preserve" | match existing | +1 | match existing |
| "redesign - overhaul" | +2 | +2 | match existing |

### 1.B Use-case presets

| Use case | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| Landing (SaaS, mainstream) | 7 | 6 | 4 |
| Landing (agency / creative) | 9 | 8 | 3 |
| Landing (premium consumer) | 7 | 6 | 3 |
| Portfolio (designer / studio) | 8 | 7 | 3 |
| Portfolio (developer) | 6 | 5 | 4 |
| Editorial / blog | 6 | 4 | 3 |
| Public-sector service | 3 | 2 | 5 |
| Redesign - preserve | match | match+1 | match |
| Redesign - overhaul | +2 | +2 | match |

### 1.C Dials as global variables

These exact names are used throughout; aliases like `LAYOUT_VARIANCE` or `ANIM_LEVEL` are
never invented.

---

## 2. Brief to design system map

Design read (Section 0) and dials (Section 1) set, pick the foundation. Official packages
beat invented CSS; aesthetic trends are never dressed up as official systems.

### 2.A Real design systems: official packages

| Brief reads as… | Reach for | Why |
|---|---|---|
| Microsoft / enterprise SaaS / dashboards | `@fluentui/react-components` or `@fluentui/web-components` | Official Fluent UI, Microsoft tokens, accessibility done |
| Google-ish UI, Material product | `@material/web` + Material 3 tokens | Official, themeable via Material Theming |
| IBM-style B2B / enterprise analytics | `@carbon/react` + `@carbon/styles` | Official Carbon, mature data-density patterns |
| Shopify app surfaces | `polaris.js` web components / Polaris React | Required for Shopify admin UI |
| Atlassian / Jira-style product | `@atlaskit/*` + `@atlaskit/tokens` | Official Atlassian DS |
| GitHub-style devtool / community page | `@primer/css` or `@primer/react-brand` | Official Primer; Brand variant for marketing |
| Public-sector UK service | `govuk-frontend` | Legally / regulatorily expected |
| US public-sector / trust-first | `uswds` | Same |
| Fast local-business / agency MVP | Bootstrap 5.3 | Boring, fast, works |
| Modern accessible React foundation | `@radix-ui/themes` | Primitives plus polished theme |
| Modern SaaS, components owned | shadcn/ui (`npx shadcn@latest add ...`) | Code owned, easy to customise; never shipped in default state |
| Tailwind-based modern SaaS / AI marketing | Tailwind v4 utilities + `dark:` variant | Default for indie and small-team builds |

**Honesty rule:** a brief reading as one of these systems gets the **official** package
installed and used. No hand-recreated CSS, no importing tokens then overriding 90% of them.

**One system per project:** no Fluent React mixed with Carbon, no shadcn/ui inside a
Material 3 app.

### 2.B Aesthetics, not systems

No single official package exists for these. Native CSS + Tailwind + a maintained
component library, with code comments honest about borrowed inspiration vs official material.

| Aesthetic | Honest implementation |
|---|---|
| Glassmorphism / "frosted glass" | `backdrop-filter`, layered borders, highlight overlays; solid-fill fallback for `prefers-reduced-transparency` |
| Bento (Apple-style tile grids) | CSS Grid, mixed cell sizes; no library owns it |
| Brutalism | Native CSS, monospace, raw borders; no library |
| Editorial / magazine | Serif type, asymmetric grid, generous whitespace; no library |
| Dark tech / hacker | Mono + accent neon, terminal motifs; no library |
| Aurora / mesh gradients | SVG or layered radial gradients; no library |
| Kinetic typography | Native CSS animation, scroll-driven animation, GSAP for hijacks; no library |
| **Apple Liquid Glass** | Documented for Apple platforms only; **no official `liquid-glass.css` exists**. Web versions approximate with `backdrop-filter` + layered borders + highlights, labelled as approximations |

---

## 3. Default architecture and conventions

Defaults unless the design read picks a real system (Section 2.A):

### 3.A Stack

- **Framework:** React or Next.js, Server Components (RSC) by default.
  - **RSC safety:** global state only in Client Components; Next.js providers wrapped in a
    `"use client"` component.
  - **Interactivity isolation:** Motion, scroll listeners or pointer physics mean an
    isolated leaf with `'use client'` on top; Server Components render static layouts only.
- **Styling:** **Tailwind v4** by default; v3 only where the project demands it. In v4,
  no `tailwindcss` plugin in `postcss.config.js`; `@tailwindcss/postcss` or the Vite plugin.
- **Animation:** **Motion** (formerly Framer Motion), imported from `motion/react`
  (`import { motion } from "motion/react"`). The `framer-motion` package works as a legacy
  alias; new code prefers `motion/react`.
- **Fonts:** `next/font` (Next.js) or self-hosted `@font-face` + `font-display: swap`;
  Google Fonts via `<link>` never in production.

### 3.B State

- Local `useState` / `useReducer` for isolated UI.
- Global state only to avoid deep prop-drilling: Zustand, Jotai or React context.
- **Never `useState` for continuous input-driven values** (mouse position, scroll
  progress, pointer physics, magnetic hover): Motion's `useMotionValue` / `useTransform` /
  `useScroll`. `useState` re-renders the tree per change and collapses on mobile.

### 3.C Icons

- **Allowed, in priority order:** `@phosphor-icons/react`, `hugeicons-react`,
  `@radix-ui/react-icons`, `@tabler/icons-react`.
- **Discouraged:** `lucide-react`, acceptable only on explicit request or existing dependency.
- **Never hand-rolled SVG icons:** missing glyph means a second library or composition
  from primitives, not paths drawn from scratch.
- **One family per project:** no Phosphor mixed with Lucide in one tree.
- **`strokeWidth` standardised globally** (e.g. `1.5` or `2.0`).

### 3.D Emoji policy

Discouraged by default in code, markup and visible text; icon-library glyphs instead.
**Override:** explicit playful / chat-style / social-native requests only, used sparingly
and with intent.

### 3.E Responsiveness and layout mechanics

- Breakpoints standardised: `sm 640`, `md 768`, `lg 1024`, `xl 1280`, `2xl 1536`.
- Layouts contained with `max-w-[1400px] mx-auto` or `max-w-7xl`.
- **Viewport stability:** full-height heroes use `min-h-[100dvh]`, never `h-screen`
  (iOS Safari address-bar jumping).
- **Grid over flex-math:** no complex flexbox percentage math (`w-[calc(33%-1rem)]`);
  CSS Grid (`grid grid-cols-1 md:grid-cols-3 gap-6`).

### 3.F Dependency verification (mandatory)

`package.json` checked before importing any third-party library. Package missing → install
command output first. Existence is never assumed.

---

## 4. Design engineering directives (bias correction)

Generated output defaults to clichés; these override them proactively, each with a
context-aware override path.

### 4.1 Typography

- **Display/headlines:** `text-4xl md:text-6xl tracking-tighter leading-none` by default.
- **Body:** `text-base text-gray-600 leading-relaxed max-w-[65ch]`.
- **Sans choice:** `Inter` discouraged as default; `Geist`, `Outfit`, `Cabinet Grotesk`,
  `Satoshi` or a brand-appropriate serif first. **Override:** explicit neutral / standard /
  Linear-style requests, public-sector or accessibility-first briefs.
- **Pairings:** `Geist` + `Geist Mono`, `Satoshi` + `JetBrains Mono`, `Cabinet Grotesk` +
  `Inter Tight`, `GT America` + `IBM Plex Mono`.
- **Serif discipline (very discouraged as default):** "creative / premium / editorial" is
  not a reason for serif; "creative brief = serif" is the most-tested generated tell in
  production rounds. Serif is acceptable only when the brand brief literally names a serif
  font, **or** the family is genuinely editorial / luxury / publication / manuscript /
  heritage / vintage **and** the specific serif's fit for this specific brand can be
  articulated. Everything else (creative agency, design studio, modern brand, premium
  consumer, portfolio, lifestyle) defaults to sans display: Geist Display, ABC Diatype,
  Söhne Breit, Cabinet Grotesk Display, Migra Sans, GT Walsheim, Inter Display, PP Neue
  Montreal. Sans display isn't boring; it's the default the way black is in fashion.
  - **Emphasis rule:** a word emphasised inside a headline (the kinetic "and `spatial`
    design" move) uses **italic or bold of the same font**, never a random serif word in a
    sans headline or vice versa. Mixed-family emphasis is amateur.
  - **Banned as defaults:** `Fraunces`, `Instrument_Serif`, the two favourite generated
    display serifs.
  - **Justified serif** (rare) rotates from: PP Editorial New, GT Sectra Display, Cardinal
    Grotesque, Reckless Neue, Tiempos Headline, Recoleta, Cormorant Garamond, Playfair
    Display, EB Garamond, IvyPresto, Migra, Editorial Old, Saol Display, Söhne Breit
    Kursiv, Domaine Display, Canela, Schnyder, Tobias, NB Architekt, ITC Galliard. Never
    the same serif across consecutive projects.
- **Italic descender clearance (mandatory):** italic display words containing `y g j p q`
  clip under `leading-[1]`/`leading-none`. Minimum `leading-[1.1]` plus `pb-1` or `mb-1`
  reserve on the wrapper; every italic display word audited before shipping.

### 4.2 Colour calibration

- One accent colour maximum; saturation under 80% by default.
- **The LILA rule:** the "AI purple / blue glow" look is discouraged by default: no
  automatic purple button glows, no random neon gradients. Neutral bases (Zinc / Slate /
  Stone) with high-contrast singular accents (Emerald, Electric Blue, Deep Rose, Burnt Orange…).
- **Override:** explicit purple / violet / lila briefs get embraced with intent:
  consistent palette, harmonised neutrals, restrained gradients, not generic gradient slop.
- **One palette per project:** warm and cool greys never fluctuate within a project.
- **Colour consistency lock (mandatory):** the chosen accent runs the whole page. No blue
  CTA appearing in section 7 of a warm-grey site, no teal status badge in a rose-accented
  footer. One accent, locked, every component audited before shipping.
- **Premium-consumer palette ban (mandatory, second-most-recurring tell):** for cookware,
  wellness, artisan, luxury, heritage craft, DTC home goods, the generated default is
  **warm beige/cream + brass/clay/oxblood/ochre + espresso/ink**. Banned as defaults:
  - Backgrounds: `#f5f1ea`, `#f7f5f1`, `#fbf8f1`, `#efeae0`, `#ece6db`, `#faf7f1`,
    `#e8dfcb` ("warm paper / cream / chalk / bone")
  - Accents: `#b08947`, `#b6553a`, `#9a2436`, `#9c6e2a`, `#bc7c3a`, `#7d5621`
    ("brass / clay / oxblood / ochre")
  - Text: `#1a1714`, `#1a1814`, `#1b1814` ("espresso / warm near-black")

  Every generated premium-consumer site uses it; the brand turns invisible.
  **Alternatives, rotated, never reused:** Cold Luxury (silver-grey + chrome + smoke;
  Tesla, Apple Watch Hermès without the leather); Forest (deep green + bone + amber;
  Filson, Patagonia premium); Black and Tan (true off-black + warm tan, sharp contrast, no
  beige); Cobalt + Cream (saturated blue, one neutral, no brass); Terracotta + Slate (warm
  rust, cool grey, no brass); Olive + Brick + Paper (muted olive, brick-red accent); pure
  monochrome + one saturated pop (off-white, off-black, electric blue / emerald / hot pink).
  **Rotation rule:** previous premium-consumer project in beige+brass means this one uses a
  different family; the warm-craft palette never ships twice running.
  **Override:** beige+brass+espresso only when the brief explicitly names those colours, or
  the identity is genuinely vintage / artisan / warm-craft with the specific fit
  articulated. "It's a cookware brief" is banned reasoning.

### 4.3 Layout diversification

- **Anti-centre bias:** centred hero/H1 avoided when `DESIGN_VARIANCE > 4`; split screen
  (50/50), left content / right asset, asymmetric whitespace or scroll-pinned structures instead.
- **Override:** centred heroes suit editorial / manifesto / launch-announcement briefs
  where the message is the design.

### 4.4 Materiality, shadows, cards

- Cards only where elevation communicates real hierarchy; otherwise `border-t`,
  `divide-y` or negative space group content.
- Shadows tinted to the background hue; no pure-black drop shadows on light backgrounds.
- `VISUAL_DENSITY > 7`: generic card containers banned; metrics breathe in plain layout.
- **Shape consistency lock (mandatory):** one corner-radius scale per page: all-sharp (0),
  all-soft (12-16px), all-pill (full, interactive). Mixed systems only under a documented
  rule ("buttons full-pill, cards 16px, inputs 8px") followed everywhere. Round buttons in
  a square layout, square cards on a pill-button page: broken design.

### 4.5 Interactive UI states

"Static successful state only" is the generated default; full cycles are implemented:

- **Loading:** skeletal loaders matching the final layout's shape, not generic spinners.
- **Empty:** beautifully composed, showing how to populate.
- **Error:** clear and inline (forms), toasts only for transient errors.
- **Tactile feedback:** `:active` gets `-translate-y-[1px]` or `scale-[0.98]`, a physical push.
- **Button contrast check (mandatory, a11y):** button text readable against its background
  before shipping. White-on-white, `bg-white` CTA with `text-white`, transparent button on
  page background without border: banned. Every CTA audited to WCAG AA (4.5:1 body, 3:1
  large text 18px+); ghost buttons over photography get a backdrop, scrim or stroke.
- **CTA wrap ban (mandatory):** button text on one line at desktop. "VIEW SELECTED WORK"
  wrapping to 2-3 lines means a broken button: shorten the label (primary CTAs 3 words
  max, ideally 1-2) or widen the button (no artificial `max-width` on CTAs). Wrapped
  desktop CTAs fail pre-flight.
- **No duplicate CTA intent (mandatory):** one label per intent per page. "Get in touch" +
  "Contact us" + "Let's talk" + "Start a project" + "Start something" + "Reach out" are
  all contact intent: pick one, use it in nav, hero and footer. Same for signup ("Try
  free" / "Get started" / "Sign up free") and portfolio ("View work" / "See selected
  work" / "Browse projects").
- **Form contrast check (mandatory, a11y):** inputs, placeholders, focus rings, helper and
  error text all pass WCAG AA against the section background. Light placeholders on
  near-white forms, white forms on white sections, labels greyer than 4.5:1: banned.
  Every form audited.

### 4.6 Data and form patterns

Label above input; helper text optional in design, present in markup; error text below
input; `gap-2` input blocks. Placeholder-as-label: never.

### 4.7 Layout discipline (hard rules)

Failing any of these is shipping broken work.

- **Hero fits the initial viewport:** headline max 2 lines desktop, subtext max **20
  words** and 3-4 lines, CTAs visible without scroll. Copy too long → smaller font scale
  or cut copy; a value prop needing over 20 words of subtext is unclear, the rule isn't
  tight. The CTA is never found by scrolling.
- **Hero font scale planned with image size:** large asset plus headline over 6 words
  doesn't start at `text-7xl/text-8xl`. Most heroes: `text-4xl md:text-5xl lg:text-6xl`;
  `text-6xl md:text-7xl` only for 3-5 word headlines. A 4-line hero headline is always a
  font-size error, never a copy-length error.
- **Hero top padding cap (mandatory):** max `pt-24` (~6rem) desktop. More floats content
  halfway down the viewport like a layout bug; breathing room comes from font scale or
  asset size, not top padding.
- **Hero stack discipline (max 4 text elements):** eyebrow **or** brand strip **or**
  neither; headline (max 2 lines); subtext (max 20 words, 4 lines); CTAs (1 primary, max 1
  secondary). **Banned in the hero:** tiny tagline under CTAs ("Works with GitHub, GitLab,
  and self-hosted Git"), trust micro-strip ("Used by engineering teams at..."), pricing
  teaser ("Free for solo, $10/user for teams"), feature bullets, social-proof avatar rows.
  All move to sections directly below. Eyebrow plus tagline, or brand strip plus tagline:
  the tagline goes. One small text element per hero, maximum.
- **"Used by / Trusted by" logo walls sit under the hero**, never inside it, never in the
  hero copy's flex row.
- **Navigation on one line at desktop:** items not fitting at `lg` (1024px) get condensed
  labels, dropped secondaries or a hamburger. Two-line desktop nav is broken.
- **Navigation height cap 80px desktop, default 64-72px:** no agency nav bars eating 15%
  of the viewport.
- **Bento rhythm, not one-sided repetition:** no 6 stacked left-image/right-text rows;
  full-width feature rows, asymmetric tiles and vertical breaks vary composition.
- **Bento cell count (mandatory):** exactly as many cells as content. 3 items → 3 cells
  (1+2, 2+1, asymmetric trio); 5 → 5 (2+3, 3+2, hero+4). Empty cells mean wrong planning:
  reshape the grid, never paste a blank tile.
- **Section-layout-repetition ban:** a layout family (3-column image cards, full-width
  quote, split text-image) appears at most once per page; "Selected commissions" must not
  look like "What we do". Eight sections need at least 4 layout families.
- **Zigzag alternation cap (mandatory):** left-image/right-text alternating with
  left-text/right-image is banal; max 2 consecutive image+text splits, the 3rd fails
  pre-flight. Break with full-width, vertical-stack, bento, marquee or another family.
- **Eyebrow restraint (mandatory, most-violated rule):** the small uppercase wide-tracking
  label over section headlines (`FOUR COLORWAYS`, `SELECTED WORK`, `THE HARDWARE`,
  `Git-native task management`; signature `text-[11px] uppercase tracking-[0.18em]`,
  `font-mono text-[10.5px] uppercase tracking-[0.22em]`). Generated sites put one over
  every header, templating the rhythm. **Maximum 1 eyebrow per 3 sections**, hero counting
  as 1: 9 sections, at most 3 eyebrows; an eyebrow in section A bans the next 2 sections.
  **Mechanical check:** count `uppercase tracking` micro-labels over headlines across
  components; over `ceil(sectionCount / 3)` fails. **Instead:** drop it; the headline
  suffices, and page position already categorises the section.
- **Split-header ban (mandatory):** "left big headline + right small explainer paragraph"
  (col-span-7/8 + col-span-4/5 floating body text) banned as default. One focused message
  per section; headline and explainer stack vertically (body below, max-width 65ch). Split
  headers only for real compositional reasons (right column carrying a visual or
  interactive element, not filler).
- **Bento background diversity (mandatory):** no 6 white-on-white text cards; at least 2-3
  cells per multi-cell grid carry real visual variation (real image, brand-appropriate
  non-AI-purple gradient, pattern, tinted background). Cream-on-cream typography-only
  bento reads as generated default.
- **Mobile collapse explicit per section:** every multi-column layout declares its
  `< 768px` fallback in the same component; no "Tailwind handles it" assumptions.

### 4.8 Image and visual asset strategy

Landing pages and portfolios are visual products; text-only pages with fake-screenshot
divs are slop.

**Priority order:**

1. **Image generation first.** Any available gen tool (`generate_image`, MCP image tool,
   IDE-integrated gen, OpenAI image tools) must create section-specific assets: hero
   photography, product shots, texture backgrounds, mood images, at the section's aspect
   ratio. Hand-rolled CSS feeling faster is not a reason to skip.
2. **Real web images second:** `https://picsum.photos/seed/{descriptive-seed}/{w}/{h}`
   placeholder photography (seed describing the section, e.g. `marrow-cookware-kitchen`);
   actual stock/brand URLs from the brief; open-license sources (Unsplash direct URL,
   Pexels) where explicitly allowed.
3. **Last resort: tell the user.** No hand-rolled SVG illustrations or div-based fake
   screenshots; clearly labelled placeholder slots
   (`<!-- TODO: hero product photo, 1600x1200 -->`) plus, at the end: *"This page needs
   real images at: [placements]. Please generate or provide them."*

**Minimalist sites still need real images:** pure text isn't minimalism, it's incomplete.
Even editorial Linear-style pages need 2-3 real images (hero, product/lifestyle,
supporting); restrained briefs get B&W minimalist photography, not no images.

**Real logos for social proof:** "Trusted by / Used by / Customers" walls never default to
plain text wordmarks (`<span>Acme Co</span>` in a row).

- **Simple Icons** (`https://cdn.simpleicons.org/{slug}/ffffff`, or the `simple-icons`
  package) covers most brands; **devicon** (`@svgr/cli` or CDN) for tech-stack logos.
- **Invented brand names get invented SVG marks:** simple monograms (letter in circle,
  two-letter ligature, abstract glyph) as inline `<svg>` in the page style; plain text
  wordmarks for invented names look generic.
- Logos render in both modes (white-on-dark, black-on-light, single-colour theme variable).
- **Logo-only rule (mandatory):** logos and nothing else; no industry/category labels
  underneath (no `Vercel` + `hosting`, `Stripe` + `payments`, `Cloudflare` + `infra`).
  Brand name as alt text and an optional link are the only additions.

**Hand-rolled illustrations:** library SVG icons fine (Section 3.C); decorative custom
SVGs (illustrations, logos, marks) strongly discouraged, never default, acceptable only on
explicit request ("draw me an SVG logo"), as a single simple geometric mark, or with real
confidence in output quality.

**Div-based fake screenshots banned:** hand-built product previews from `<div>` rectangles,
fake task lists, dashboards, terminal windows are a Tell. Product shown via real
screenshot URL, generated image, real component preview (actual mini-UI in the page), or
skipped for editorial photography.

**Heroes need real visuals:** text plus gradient blob is a placeholder, not a hero.

### 4.9 Content density

First impressions, not full reads; cut ruthlessly.

- **Default section shape:** short headline (≤ 8 words) + short sub-paragraph (≤ 25 words)
  + one visual or one CTA; more must be justified by the section's job.
- **No data-dump sections:** 20-row publication tables, 30-row award lists, giant pricing
  matrices belong elsewhere: top 3-5 highlights + "View full list", marquee/carousel for
  breadth, or another page when data is the product.
- **Long lists get different components, not longer lists:** default `<ul>` bullets /
  `divide-y` rows are the lazy choice. Over 5 items: 2-column grouped split; card grid
  with image + label; tabs/accordion when categorisable; horizontal scroll-snap pills;
  carousel for breadth (testimonials, logos, capabilities); marquee for
  lots-of-things-without-individual-attention. A 10-row spec sheet with hairlines under
  every row is the worst default: 2-3 chunks with sparse dividers, or card-per-spec.
- **Spec sheets (the Marrow-cookware pattern):** long specification tables with `border-b`
  per row, the generated default for cookware/hardware/apparel/artisan briefs, are banned.
  Alternatives: **2-col card grid** (spec name, large display value, one-line "why it
  matters"; 2-col desktop, 1-col mobile); **scroll-snap horizontal pills**; **grouped
  chunks** (10 specs in 3 clusters like "Materials", "Cooking", "Warranty", one soft
  divider and heading per cluster); **featured-vs-rest** (3-4 hero specs as large tiles,
  rest under a "View full specifications" disclosure).
- **Copy self-audit (mandatory):** every visible string re-read before done (headlines,
  subheads, eyebrows, buttons, body, captions, alt text, footer, errors), flagging
  grammatically broken text ("free on its past", "two plans but one is honest", "to put
  it on the table" out of context), unclear referents ("we plan to stay that way" without
  context), hallucinated cuteness (wrong wordplay, forced metaphors, "elegant nothing"),
  and thoughtful-sounding filler (passive-aggressive humility, fake-craftsman labels,
  mock-poetic micro-meta). Flagged strings get rewritten; unsure means a plain functional
  sentence. Cute generated copy is worse than boring copy.
- **Fake-precise numbers flagged:** `92%`, `4.1×`, `48k`, `5.8 mm`, `13.4 lb` come from
  real data (brief, brand guidelines, public metrics), are labelled mock (`<!-- mock -->`,
  "example", "sample data"), or are banned invented precision. Engineering precision the
  brand doesn't claim is never faked.
- **One copy register per page:** technical mono ("47 tasks · 0.6 ctx-switches/day"),
  editorial prose and marketing punch don't mix unless brand voice calls for it.

### 4.10 Quotes and testimonials

- Quote body **max 3 lines**, never 6; longer originals get cut. Snippets, not full reviews.
- Tiny font sizes (footer-style) may stretch the cap slightly; spirit is "fits in a glance".
- No em-dashes in quote text as flourish (Section 9.G bans them outright).
- Attribution is name + role + optionally company, never name only ("- Sarah").
- Real typographic quotes (" ") or none; not straight ASCII.

### 4.11 Page theme lock

One theme per page; sections don't invert. Dark pages are dark throughout: no
light-warm-paper section sandwiched between dark sections or vice versa, no walking into
another website mid-scroll. Exception: an explicitly briefed "Color Block Story" / "Theme
Switch on Scroll" as deliberate composition, one full switch with a strong transition,
once per page. Default: light, dark or auto (`prefers-color-scheme`) locked at page level;
tints within the theme family are fine (`bg-zinc-950` beside `bg-zinc-900`), flipping to
`bg-amber-50` mid-`bg-zinc-950` page is broken. Theming systems (Radix Themes, shadcn/ui
`<Theme>`) set theme once in `layout.tsx` or the page root; sections never override.

---

## 5. Context-aware proactivity

Tools, not defaults, used when the design read calls for them. **None fire automatically.**

- **Liquid Glass / glassmorphism:** premium consumer, Apple-adjacent, luxury, media-overlay
  vibes; not dashboards, public sector or "boring B2B". Beyond `backdrop-blur`: 1px inner
  border (`border-white/10`), subtle inner shadow
  (`shadow-[inset_0_1px_0_rgba(255,255,255,0.1)]`) for edge refraction, solid-fill fallback
  under `prefers-reduced-transparency`.
- **Magnetic micro-physics:** `MOTION_INTENSITY > 5` plus premium/playful/agency briefs,
  exclusively via Motion `useMotionValue` / `useTransform` outside the render cycle, never
  `useState` (Section 3.B).
- **Perpetual micro-interactions** (pulse, typewriter, float, shimmer, carousel):
  `MOTION_INTENSITY > 5` and sections actively benefiting (status indicators, live feeds,
  AI feel). Informational sections stay still; not every card loops. Spring physics
  (`type: "spring", stiffness: 100, damping: 20`), no linear easing.
- **Motion claimed, motion shown:** `MOTION_INTENSITY > 4` means the page actually moves:
  hero entry transitions, scroll-reveal on key sections, CTA hover physics at minimum. A
  static page claiming 7 is broken; unshippable motion means dial dropped to 3 and a clean
  static page. Half-built motion (cut-off ScrollTriggers, jumpy enters, missing cleanups)
  never ships.
- **Motion must be motivated (mandatory):** every animation answers "what does this
  communicate?" Hierarchy, storytelling, feedback, state transition are valid; "it looked
  cool" is not. GSAP everywhere because GSAP exists is amateur; each ScrollTrigger, marquee
  and pinned section needs a one-sentence reason or gets dropped.
- **Marquee max one per page (mandatory):** horizontal scrolling text (logo marquees,
  manifesto strips, kinetic word strips) at most once; two or more reads as lazy filler.
  The one serving section keeps it, others get different layouts.
- **GSAP sticky-stack:** real sticky-stack, not sequential reveal (Section 5.A). Common
  failure: trigger firing mid-scroll instead of pinning at viewport top; fix is
  `start: "top top"`, not `"top center"` or `"top 80%"`.
- **GSAP horizontal pan:** Section 5.B skeleton. Common failure: animation starting before
  pinning, showing half a slide; same fix, `start: "top top"`, wrapper pinned, inner
  track scrubbed.

### 5.A Sticky-stack skeleton

```tsx
"use client";
import { useRef, useEffect } from "react";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useReducedMotion } from "motion/react";

gsap.registerPlugin(ScrollTrigger);

export function StickyStack({ cards }: { cards: React.ReactNode[] }) {
  const ref = useRef<HTMLDivElement>(null);
  const reduce = useReducedMotion();

  useEffect(() => {
    if (reduce || !ref.current) return;
    const ctx = gsap.context(() => {
      const cardEls = gsap.utils.toArray<HTMLElement>(".stack-card");
      cardEls.forEach((card, i) => {
        if (i === cardEls.length - 1) return;
        ScrollTrigger.create({
          trigger: card,
          start: "top top",                              // pin at viewport top
          endTrigger: cardEls[cardEls.length - 1],
          end: "top top",
          pin: true,
          pinSpacing: false,
        });
        gsap.to(card, {
          scale: 0.92,
          opacity: 0.55,
          ease: "none",
          scrollTrigger: {
            trigger: cardEls[i + 1],
            start: "top bottom",
            end: "top top",
            scrub: true,
          },
        });
      });
    }, ref);
    return () => ctx.revert();
  }, [reduce]);

  return (
    <div ref={ref} className="relative">
      {cards.map((card, i) => (
        <div
          key={i}
          className="stack-card sticky top-0 min-h-[100dvh] flex items-center justify-center"
        >
          {card}
        </div>
      ))}
    </div>
  );
}
```

Critical: `start: "top top"`, `pin: true`, every card but the last pinned, scale/opacity
driven by the **next** card's trigger so each card shrinks as its successor arrives.

### 5.B Horizontal-pan skeleton

```tsx
"use client";
import { useRef, useEffect } from "react";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useReducedMotion } from "motion/react";

gsap.registerPlugin(ScrollTrigger);

export function HorizontalPan({ children }: { children: React.ReactNode }) {
  const wrap = useRef<HTMLDivElement>(null);
  const track = useRef<HTMLDivElement>(null);
  const reduce = useReducedMotion();

  useEffect(() => {
    if (reduce || !wrap.current || !track.current) return;
    const ctx = gsap.context(() => {
      const distance = track.current!.scrollWidth - window.innerWidth;
      gsap.to(track.current, {
        x: -distance,
        ease: "none",
        scrollTrigger: {
          trigger: wrap.current,
          start: "top top",                              // pin when section top hits viewport top
          end: () => `+=${distance}`,                    // scroll distance = track width - viewport
          pin: true,
          scrub: 1,
          invalidateOnRefresh: true,
        },
      });
    }, wrap);
    return () => ctx.revert();
  }, [reduce]);

  return (
    <section ref={wrap} className="relative overflow-hidden">
      <div ref={track} className="flex h-[100dvh] items-center">
        {children}
      </div>
    </section>
  );
}
```

Critical: `start: "top top"`, `pin: true`, `end: "+=${distance}"` (scroll length equals
horizontal travel), `scrub: 1`; wrapper pinned, inner track sliding as the user scrolls vertically.

### 5.C Scroll-reveal stagger skeleton (lighter alternative)

Simple enter-on-scroll without pinning prefers Motion `whileInView` over GSAP:

```tsx
"use client";
import { motion, useReducedMotion } from "motion/react";

export function RevealStagger({ items }: { items: string[] }) {
  const reduce = useReducedMotion();
  return (
    <ul className="grid gap-6">
      {items.map((item, i) => (
        <motion.li
          key={item}
          initial={reduce ? false : { opacity: 0, y: 24 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true, amount: 0.3 }}
          transition={{
            duration: 0.6,
            delay: i * 0.06,
            ease: [0.16, 1, 0.3, 1],
          }}
        >
          {item}
        </motion.li>
      ))}
    </ul>
  );
}
```

Feature lists, testimonial grids, logo walls: anything needing only "enter on scroll".
GSAP is saved for real pin/scrub work.

### 5.D Forbidden animation patterns

- **`window.addEventListener("scroll", ...)` banned:** runs every scroll frame, jank-prone,
  unbatched. Motion `useScroll()`, GSAP `ScrollTrigger`, IntersectionObserver or CSS
  scroll-driven animations (`animation-timeline: view()`) instead.
- **Custom scroll progress from `window.scrollY`** in React state: same reason, re-renders
  every frame.
- **`requestAnimationFrame` loops touching React state:** motion values
  (`useMotionValue` + `useTransform`) instead.
- **Layout transitions:** Motion `layout`/`layoutId` for visible state changes (reordering,
  expanding modals, shared elements across routes); static content never wrapped in
  `layout` "for safety" (measurement cost).
- **Staggered orchestration:** `staggerChildren` (Motion) or CSS cascade
  (`animation-delay: calc(var(--index) * 100ms)`); `staggerChildren` parents (`variants`)
  and children share one Client Component tree.

---

## 6. Performance and accessibility guardrails

### 6.A Hardware acceleration

Only `transform` and `opacity` animate; never `top`, `left`, `width`, `height`.
`will-change: transform` sparingly, on elements that actually animate.

### 6.B Reduced motion (mandatory)

Motion above `MOTION_INTENSITY > 3` honours `prefers-reduced-motion`, non-negotiably:
Motion wrapped in `useReducedMotion()` degrading to static; CSS gated behind
`@media (prefers-reduced-motion: no-preference)` or overridden under
`@media (prefers-reduced-motion: reduce)`. Infinite loops, parallax, scroll-hijack and
magnetic physics collapse to static/instant.

### 6.C Dark mode (mandatory, consumer-facing pages)

Both modes designed from the start; light-only or dark-only only on explicit instruction.
Tailwind `dark:` variant or CSS variable tokens, one strategy per project. Specific
dark-mode colours aren't prescribed here; the brief decides. Hierarchy, brand identity and
WCAG AA contrast (AAA for body) hold across modes; `prefers-color-scheme: dark` respected,
system preference default unless the brand insists.

### 6.D Core Web Vitals targets

**LCP** under 2.5s (hero image `next/image priority` or preloaded); **INP** under 200ms
(heavy work off the main thread); **CLS** under 0.1 (space reserved for images, fonts,
embeds). Lighthouse runs before a page is declared done.

### 6.E DOM cost

Grain/noise filters only on fixed, `pointer-events-none` pseudo-elements
(`fixed inset-0 z-[60] pointer-events-none`), never scrolling containers: continuous GPU
repaints destroy mobile FPS. Bundle size watched (Motion isn't tiny, Three.js is large);
below-the-fold code lazy-loaded.

### 6.F Z-index restraint

No arbitrary `z-50`/`z-10` spam; z-index only for systemic layers (sticky navbars, modals,
overlays, grain), the scale documented in a project constants file.

---

## 7. Dial definitions

### DESIGN_VARIANCE (1-10)

- **1-3 predictable:** symmetrical 12-col grid, equal fr-units and paddings, centred alignment.
- **4-7 offset:** `margin-top: -2rem` overlaps, varied aspect ratios (4:3 beside 16:9),
  left-aligned headers over centre-aligned data.
- **8-10 asymmetric:** masonry, fractional grid units
  (`grid-template-columns: 2fr 1fr 1fr`), massive empty zones (`padding-left: 20vw`).
- **Mobile override:** levels 4-10 collapse asymmetric layouts above `md:` to strict
  single column (`w-full`, `px-4`, `py-8`) below 768px.

### MOTION_INTENSITY (1-10)

- **1-3 static:** no automatic animation; CSS `:hover`/`:active` only;
  `prefers-reduced-motion` effectively the default.
- **4-7 fluid CSS:** `transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1)`,
  `animation-delay` load-in cascades, `transform`/`opacity` focus.
- **8-10 advanced choreography:** scroll-triggered reveals, parallax, scroll-driven
  animation (CSS `animation-timeline`, GSAP ScrollTrigger), Motion hooks.
  **`window.addEventListener('scroll')` hard-banned** (Section 5.D alternatives).

### VISUAL_DENSITY (1-10)

- **1-3 art gallery:** abundant whitespace, huge section gaps (`py-32` to `py-48`), expensive, clean.
- **4-7 daily app:** standard spacing (`py-16` to `py-24`).
- **8-10 cockpit:** tight padding, no card boxes, 1px lines separating data, `font-mono`
  mandatory for all numbers.

---

## 8. Dark mode protocol

Dual-mode by default; light-only never assumed outside print-emulating editorial briefs.

### 8.A Token strategy (one, stuck to)

- **Tailwind `dark:` variant** (utility-first default): every colour utility paired
  (`bg-white dark:bg-zinc-950`, `text-gray-900 dark:text-gray-100`).
- **CSS variables** (shadcn/ui, Radix Themes, themed libraries): semantic tokens
  (`--surface`, `--surface-elevated`, `--text-primary`, `--accent`) swapped under
  `[data-theme="dark"]` or `@media (prefers-color-scheme: dark)`.

### 8.B Colours not prescribed here

Brief and brand decide; enforcement covers contrast (WCAG AA body minimum, AAA hero
target), hierarchy parity (CTAs popping in light pop in dark), brand fidelity (primary
colour recognisable, never desaturated into dark mode), and no pure `#000000`/`#ffffff`
(off-black zinc-950 or warm near-black, off-white; pure values kill depth).

### 8.C Default mode

`prefers-color-scheme` respected unless the brand insists; manual toggle added where a
mode would lose key brand expression.

### 8.D Both modes tested

The page is opened in both modes during development; single-mode viewing never ships.

---

## 9. AI tells (forbidden patterns)

Avoided unless the brief explicitly asks.

### 9.A Visual and CSS

No neon/outer glows by default (inner borders, subtle tinted shadows instead); no pure
black `#000000` (off-black, zinc-950, charcoal); no oversaturated accents (desaturated to
blend with neutrals); no excessive gradient text on large headers; no custom mouse cursors
(outdated, accessibility- and perf-hostile).

### 9.B Typography

Inter avoided as default (Section 4.1, override path exists); no oversized screaming H1s
(hierarchy via weight and colour, not raw scale); serif for editorial/luxury/publication,
not dashboards.

### 9.C Layout and spacing

Mathematically perfect padding and margins, no floating elements with awkward gaps; no
3-column equal feature cards (2-column zigzag, asymmetric grid, scroll-pinned or
horizontal-scroll alternatives).

### 9.D Content and data (the "Jane Doe" effect)

No generic names ("John Doe", "Sarah Chan", "Jack Su": creative, realistic,
locale-appropriate names instead); no generic avatars (SVG "egg", Lucide user icons:
believable photo placeholders or specific styling); no fake-perfect numbers (`99.99%`,
`50%`, `1234567`: organic data like `47.2%`, `+1 (312) 847-1928`); no startup-slop brand
names ("Acme", "Nexus", "SmartFlow", "Cloudly": contextual, premium, real-sounding names);
no filler verbs ("Elevate", "Seamless", "Unleash", "Next-Gen", "Revolutionize": concrete
verbs only).

### 9.E External resources and components

No hand-rolled SVG icons (Phosphor / HugeIcons / Radix / Tabler; Lucide on explicit
request); decorative hand-rolled SVGs strongly discouraged (Section 4.8); no div-based
fake screenshots (real images, generated images, or no preview); no broken Unsplash links
(`https://picsum.photos/seed/{descriptive-string}/{w}/{h}`, generated placeholders, actual
assets); shadcn/ui customised, never default state (radii, colours, shadows, typography
fitted to the project); production-ready cleanliness, visually clean and meticulously refined.

### 9.F Production-test tells (banned outright)

Signatures from real generated landing-page tests, defaulted to when output tries to "look
designed": hard bans unless explicitly briefed.

**Hero and top of page:** no version labels (`V0.6`, `v2.0`, `BETA`, `INVITE-ONLY PREVIEW`,
`EARLY ACCESS`, `ALPHA`) as eyebrows outside explicit launch/preview briefs; no
"Brand · No. 01"-style sub-eyebrows ("Marrow · No. 01 · The 6-quart" micro-meta).

**Section numbering and micro-labels:** no section-number eyebrows (`00 / INDEX`,
`001 · Capabilities`, `002 · Featured commission`, `06 · how it works`,
`05 · The honest table`): eyebrows name topics in plain language. No `01 / 4` pagination
on images/bento tiles (countable things need no label). No `Scroll · 001 Capabilities`
scroll cues (plain arrow or "Scroll" suffices, no number prefix). No
"Index of Work, 2018 - 2026" range-label eyebrows.

**Separators and dots:** middle-dot (`·`) rationed to 1 per metadata line, never the
default separator ("foo · bar · baz · qux · quux": line breaks, hairlines, columns
instead). No decorative coloured status dots on lists/nav/badges (dot before
"ONE Q4 SLOT OPEN", every nav link, every task row): real semantic state only (server
status, availability), sparingly.

**Em-dashes and typography flourishes:** no em-dash (`—`) as design element or anywhere
(Section 9.G; hyphen `-` instead, across headlines, eyebrows, pills, body, quotes,
attribution, captions, buttons, alt text). No `<br>`-broken italicised headlines as a
default move ("for thirty\<br\>*years.*"): headlines read naturally first. No vertical
rotated text ("INDEX OF WORK, 2018 - 2026" at 90°) outside explicit agency/Awwwards/
experimental briefs with real compositional purpose. No decorative crosshair/hairline grid
lines; lines only organise real content.

**Fake product previews:** no div-based fake product UI in heroes (fake task lists,
terminals, dashboards from styled divs), the #1 generated-design tell: real screenshot,
generated image, real component preview or none. No fake version footers ("v0.6.2-rc.1",
"last sync 4s ago · main") inside fake screenshots.

**Marketing-copy tells:** no "Quietly in use at" / "Quietly trusted by" ("Trusted by",
"Used at", "Customers include", or no heading). No "From the field" / "Field notes" /
"Currently on the bench" / "On our desks" / "Loose plates" poetic labels (plain
"Testimonials", "Latest writing", "Now working on", or none). No "We respect the French
ones" mock-humble industry references. No weather/locale strips ("LIS 14:23 · 18°C")
outside place/timezone-distributed briefs. No micro-meta-sentences under eyebrows ("Each
of these is a feature we ship today, not a roadmap promise. The list will stay short on
purpose."): eyebrow + headline + body suffices. No generic step labels ("Stage 1 / 2 / 3",
"Step 1 / 2 / 3", "Phase 01 / 02 / 03", "Pass One / Two / Three"): step content is the
label, progression shown with verb-nouns ("Install", "Configure", "Ship").

**Pills, labels, version stamps:** no pills/labels/tags overlaid on images (`Brand · 02`,
`PLATE · BRAND`, `Field notes - journal`): image alone, or caption below outside it. No
decorative photo-credit captions (`Field study no. 12 · Ines Caetano`,
`Plate 03 · House archive`, `Frame XII · 35mm`) under stock/picsum images: credit only
real photographers for real photos with permission, else no caption or a functional one
("The 6-quart, in Sage."). No version footers on marketing pages (`v1.4.2`, `Build 0048`,
`last sync 4s ago · main` are CLI/devtool fixtures). No "Reservation 412 of 800" live-stock
counters outside explicit limited-run waitlists with real data.

**Decoration strips:** no hero-bottom decoration text (`BRAND. MOTION. SPATIAL.`,
`TYPE / FORM / MOTION`, `DESIGN · BUILD · SHIP`, `ESTD. 2018 · LISBON · BRAND. MOTION.
SPATIAL.`) outside real navigable links (sticky bottom nav) or real status info (cookie
banner, docs build info). No floating top-right sub-text in section headings (giant
left headline, small explainer floating top-right aligned to nothing): sub-text under the
headline, or a clean 2-column header, never a corner floater.

**Lists, dividers, scoring:** no `border-t` + `border-b` on every long-list/spec-table row
(one of them, sparsely; Section 4.9 alternatives). No scoring/progress bars with filled
background tracks for comparisons: number + small icon, or tiny trackless inline bar; big
`bg-zinc-200` tracks with partial fills are dashboard clutter on landing pages.

**Locale, time, scroll cues:** locale/city/time/weather strips banned for 99% of briefs
("Lisbon, working with founders", "1200-690 Lisbon, Portugal", "Lisbon 14:23 · 18°C" in
nav): allowed for explicitly globally-distributed timezone-relevant studios, travel
brands, real venues; one footer contact address is fine, atmospheric strips aren't. Scroll
cues banned (`Scroll`, `↓ scroll`, `Scroll to explore`, `Scroll to walk through it`,
animated mouse-wheel icons): unscrolled visitors are looking at the hero and know what
scroll is. Zero decorative status dots by default (nav items, list rows, badges, status
labels): real semantic state only (live server status, live availability), one per section maximum.

### 9.G Em-dash ban (most-violated tell)

**Em-dash (`—`) completely banned:** the signature stylistic crutch and #1 visual tell in
production tests. No "limited use", "natural frequency" or "body copy is fine" allowance.

- Headlines: period or comma instead.
- Eyebrows, labels, pills, buttons, captions, nav: line breaks, columns, hairlines.
- Body copy: restructured sentences (period, comma, parentheses, colon).
- Quote attribution: hyphen with spaces (` - `), or line break + smaller-weight name.
- En-dash (`–`) as separator also banned: date ranges `2018-2026`, number ranges `€40-80k`,
  hyphen throughout.

Permitted dashes: regular hyphen `-` (compounds, ranges, markup dividers) and math minus
(`-5°C`). One visible `—` or `–` fails pre-flight and gets rewritten. Binary rule, because
"sparingly" phrasing gets ignored: zero em-dashes.

---

## 10. Reference vocabulary

Pattern names to know, communicate with and reach for when the design read calls.
**Implementations live in the Block Library (Section 12), populated iteratively.**

### Hero paradigms

- **Asymmetric Split Hero:** text one side, asset the other, generous whitespace.
- **Editorial Manifesto Hero:** large type, no asset, almost a poster.
- **Video / Media Mask Hero:** type cut out as mask over video background.
- **Kinetic-Type Hero:** animated typography as the primary visual.
- **Curtain-Reveal Hero:** hero parts on scroll like a curtain.
- **Scroll-Pinned Hero:** hero pinned, content scrolling behind.

### Navigation and menus

- **Mac OS Dock Magnification:** edge nav, icons scaling fluidly on hover.
- **Magnetic Button:** pulls toward the cursor.
- **Gooey Menu:** sub-items detaching like viscous liquid.
- **Dynamic Island:** morphing pill for status/alerts.
- **Contextual Radial Menu:** circular menu expanding at the click point.
- **Floating Speed Dial:** FAB springing into curved secondary actions.
- **Mega Menu Reveal:** full-screen dropdown, stagger-faded content.

### Layout and grids

- **Bento Grid:** asymmetric tile grouping (Apple Control Center).
- **Masonry Layout:** staggered grid, no fixed row height.
- **Chroma Grid:** borders/tiles with subtle animating gradients.
- **Split-Screen Scroll:** two halves sliding in opposite directions.
- **Sticky-Stack Sections:** sections pinning and stacking on scroll.

### Cards and containers

- **Parallax Tilt Card:** 3D tilt tracking mouse coordinates.
- **Spotlight Border Card:** borders illuminating under the cursor.
- **Glassmorphism Panel:** frosted glass, inner refraction.
- **Holographic Foil Card:** iridescent rainbow shift on hover.
- **Tinder Swipe Stack:** physical card stack, swipe-away.
- **Morphing Modal:** button expanding into its own dialog.

### Scroll animations

- **Sticky Scroll Stack:** cards sticking and physically stacking.
- **Horizontal Scroll Hijack:** vertical scroll becomes horizontal pan.
- **Locomotive / Sequence Scroll:** video/3D sequence tied to the scrollbar.
- **Zoom Parallax:** central background image zooming on scroll.
- **Scroll Progress Path:** SVG line drawing along scroll.
- **Liquid Swipe Transition:** page transition like viscous liquid.

### Galleries and media

- **Dome Gallery:** 3D panoramic gallery.
- **Coverflow Carousel:** 3D carousel, angled edges.
- **Drag-to-Pan Grid:** boundless draggable canvas.
- **Accordion Image Slider:** narrow strips expanding on hover.
- **Hover Image Trail:** mouse leaving popping image trails.
- **Glitch Effect Image:** RGB-channel shift on hover.

### Typography and text

- **Kinetic Marquee:** endless text bands reversing on scroll.
- **Text Mask Reveal:** massive type as transparent window to video.
- **Text Scramble Effect:** Matrix-style decoding on load/hover.
- **Circular Text Path:** text curving along a spinning circle.
- **Gradient Stroke Animation:** outlined text, running gradient.
- **Kinetic Typography Grid:** letters dodging the cursor.

### Micro-interactions and effects

- **Particle Explosion Button:** CTA shattering into particles on success.
- **Liquid Pull-to-Refresh:** reload indicator like detaching droplets.
- **Skeleton Shimmer:** shifting light reflection across placeholders.
- **Directional Hover-Aware Button:** fill entering from the cursor's exact side.
- **Ripple Click Effect:** wave from click coordinates.
- **Animated SVG Line Drawing:** vectors drawing themselves in real time.
- **Mesh Gradient Background:** organic lava-lamp blobs.
- **Lens Blur Depth:** background UI blurred to focus foreground action.

### Animation library choice

- **Motion (`motion/react`):** default for UI/bento/state-change motion.
- **GSAP + ScrollTrigger:** full-page scrolltelling and scroll hijacks, isolated in leaf
  components with `useEffect` cleanup.
- **Three.js / WebGL:** canvas backgrounds and 3D scenes, same isolation.
- **GSAP/Three.js never mixed with Motion in one component tree:** they fight over frames.

---

## 11. Redesign protocol

Greenfield builds and redesigns both handled; misclassifying the mode is the biggest
source of bad redesign output.

### 11.A Detect the mode (first action)

- **Greenfield:** no existing site, or full overhaul approved; Section 1 dial baseline.
- **Redesign - preserve:** modernise without breaking the brand; audit first, extract brand
  tokens, evolve gradually.
- **Redesign - overhaul:** new visual language over existing content; greenfield visuals,
  preserved content and IA.

Ambiguous → ask **once**: *"Should this redesign preserve the existing brand, or are we
starting visually from scratch?"*

### 11.B Audit before touching

Current state documented before changes are proposed: brand tokens (primary/accent
colours, type stack, logo treatment, radii); information architecture (page tree, primary
nav, key conversion paths); content blocks (what exists, what works, what's filler);
patterns to preserve (signature interactions, recognisable hero, copy voice); patterns to
retire (slop tells, broken layouts, dead links, generic stock, perf traps); the existing
site's dial reading (current `DESIGN_VARIANCE` / `MOTION_INTENSITY` / `VISUAL_DENSITY` as
the starting point, not the baseline); SEO baseline (ranking pages, meta titles, structured
data, OG cards; **SEO migration is the #1 redesign risk**).

### 11.C Preservation rules

Information architecture unchanged unless asked (page slugs, anchor IDs, primary nav labels
stable for SEO and muscle memory); brand colours extracted before Section 4.2 applies (an
already-purple brand stays purple under the LILA override); copy voice preserved unless a
rewrite is requested (visual modernisation is not content rewriting); accessibility wins
honoured (focus states, alt text, keyboard nav, contrast never regressed); analytics
events respected (buttons, form fields, section IDs that tracking depends on never renamed).

### 11.D Modernisation levers, in priority order

Applied in order, stopping when the brief is satisfied:

1. **Typography refresh:** biggest visual lift per unit of risk.
2. **Spacing and rhythm:** section padding increased, vertical rhythm fixed.
3. **Colour recalibration:** desaturate, unify neutrals, keep brand accent.
4. **Motion layer:** `MOTION_INTENSITY`-appropriate micro-interactions on existing components.
5. **Hero and key-section recomposition:** top-of-funnel restructured with Section 10 vocabulary.
6. **Full block replacement:** only for unsalvageable blocks.

### 11.E Targeted evolution vs full redesign

Sound IA, content and SEO → **targeted evolution** (levers 1-4, ~70% of value at ~40% of
risk). Structural visual debt (broken IA, no design system, broken mobile) → **full
redesign**, content strictly preserved. Brand itself changing → **greenfield**.

### 11.F Never changed silently

Explicit approval required for: URL structure/route slugs; primary nav labels; form field
names or order (analytics and autofill break); brand logo or wordmark; existing
legal/consent/cookie copy.

---

## 12. The block library (contract)

Section 10 names patterns; the Block Library implements them with real props, motion specs
and code sketches. **Status:** schema defined here, blocks added iteratively; new blocks
follow this schema or don't get freelanced.

### 12.A File location

```
skills/taste-skill/blocks/
  hero/
    asymmetric-split.md
    editorial-manifesto.md
    kinetic-type.md
    ...
  feature/
    bento-grid.md
    sticky-scroll-stack.md
    zig-zag.md
    ...
  social-proof/
  pricing/
  cta/
  footer/
  navigation/
  portfolio/
  transition/
```

### 12.B Required frontmatter

```yaml
---
name: asymmetric-split-hero
category: hero
dial_compatibility:
  variance: [6, 10]
  motion: [3, 10]
  density: [2, 5]
when_to_use: "Landing pages with one strong asset and one strong message. Default hero for SaaS, agency, premium consumer."
not_for: "Editorial / manifesto launches where the message IS the design."
stack: ["react", "next", "tailwind", "motion"]
---
```

### 12.C Required body sections

1. **Visual sketch:** short ASCII or layout description.
2. **Props API:** the component interface.
3. **Code sketch:** minimal working implementation (Server Component default, Client island for motion).
4. **Mobile fallback:** explicit collapse rules under 768px.
5. **Motion variants:** one per `MOTION_INTENSITY` band (1-3, 4-7, 8-10), reduced-motion fallback explicit.
6. **Dark-mode notes:** block-specific token strategy.
7. **Anti-patterns:** common failure modes.
8. **References:** real production examples.

### 12.D Block-library discipline

One block per file; every block standalone (dropped into a page, it renders); every block
passing the Pre-Flight Check (Section 14); design-system-dependent blocks (Section 2.A)
under `blocks/<category>/<name>--<system>.md` (e.g. `feature/bento-grid--material.md`).

---

## 13. Out of scope

Not for: dashboards / dense product UI / admin panels (Fluent, Carbon, Atlassian, Polaris
from Section 2.A); data tables (TanStack Table, AG Grid); multi-step forms/wizards
(form-specific patterns); code editors (Monaco/CodeMirror with official skinning); native
mobile (Apple HIG / Material directly); realtime collab UIs (presence, cursors, OT-aware).

Briefs in that territory get told so explicitly, pointed at the right tool, with this
skill applied only to marketing/about/landing surfaces where it fits.

---

## 14. Final pre-flight check

Run before outputting code; the last filter. **Not optional: every box, and any failure
means not done.**

- [ ] **Brief inference** declared (Section 0.B one-liner)
- [ ] **Dial values** explicit, reasoned from the brief, not silent baseline
- [ ] **Design system** from Section 2 where applicable, or aesthetic honestly labelled
- [ ] **Redesign mode** detected, audit performed where applicable (Section 11)
- [ ] **Zero em-dashes (`—`) page-wide:** headlines, eyebrows, pills, body, quotes,
  attribution, captions, buttons, alt text (Section 9.G)
- [ ] **Page theme lock:** one theme (light, dark, auto), no mid-page inversion (Section 4.11)
- [ ] **Colour consistency lock:** one accent, identical across sections (Section 4.2)
- [ ] **Shape consistency lock:** one corner-radius system throughout (Section 4.4)
- [ ] **Button contrast:** every CTA readable (no white-on-white, WCAG AA 4.5:1)
- [ ] **CTA wrap:** no label wrapping to 2+ lines at desktop
- [ ] **Form contrast:** inputs, placeholders, focus rings, labels pass WCAG AA on section backgrounds
- [ ] **Serif discipline:** serif used is not Fraunces/Instrument_Serif without explicit
  brand justification; different from the previous project
- [ ] **Premium-consumer palette:** not the beige+brass+oxblood+espresso default; different
  family from the previous premium-consumer project
- [ ] **Italic descender clearance:** italic `y g j p q` words at `leading-[1.1]` minimum + `pb-1`
- [ ] **Hero fits viewport:** headline ≤ 2 lines, subtext ≤ 20 words and ≤ 4 lines, CTA
  visible without scroll, font scale planned around the image
- [ ] **Hero top padding** max `pt-24` desktop; content not floating mid-viewport
- [ ] **Hero stack:** max 4 text elements (eyebrow or brand strip, headline, subtext,
  CTAs); no tiny tagline or trust micro-strip in the hero
- [ ] **Eyebrow count (mechanical):** `uppercase tracking` micro-labels over headlines ≤
  `ceil(sectionCount / 3)`, hero counting as 1
- [ ] **Split-header ban:** no left-headline/right-explainer section headers (vertical stack instead)
- [ ] **Zigzag cap:** no 3+ consecutive image+text-split sections
- [ ] **No duplicate CTA intent** ("Get in touch" + "Let's talk" together fails)
- [ ] **Logo wall logo-only:** no industry/category labels under logos
- [ ] **Bento background diversity:** 2-3 cells with real visual variation, not all white-on-white text
- [ ] **Logo wall under the hero**, real SVG logos (Simple Icons / devicon) or generated
  marks, not plain text wordmarks
- [ ] **Copy self-audit:** every string re-read; no broken or hallucinated phrases shipped
- [ ] **Motion motivated:** every animation justified in one sentence (hierarchy /
  storytelling / feedback / state transition), no GSAP-for-show
- [ ] **Marquee max one per page**
- [ ] **Navigation one line** at desktop, height ≤ 80px
- [ ] **Section-layout repetition:** no shared layout families; 4+ families across 8 sections
- [ ] **Bento rhythm and exact cell count:** N items, N cells, no empty cells
- [ ] **Long lists** in proper components, not default `<ul>` + `divide-y` over 5 items (Section 4.9)
- [ ] **Real images:** gen-tool first, Picsum-seed second, explicit placeholder slots last;
  no div fake screenshots, hand-rolled decorative SVGs or pure-text minimalism
- [ ] **No pills/labels overlaid on images** (`Plate · Brand`, `Field notes - journal`)
- [ ] **No decorative photo-credit captions** (`Field study no. 12 · Ines Caetano`)
- [ ] **No version footers** (`v1.4.2`, `Build 0048`) on marketing pages
- [ ] **No micro-meta-sentences** under eyebrows
- [ ] **No decoration text strip** at the hero bottom (`BRAND. MOTION. SPATIAL.`)
- [ ] **No floating top-right sub-text** in section headings
- [ ] **No scoring/progress bars** with filled background tracks as comparisons
- [ ] **No locale/city/time/weather strips** outside genuinely global or place-focused briefs
- [ ] **No scroll cues** (`Scroll`, `↓ scroll`, `Scroll to explore`)
- [ ] **No version labels in the hero** (V0.6, BETA, INVITE-ONLY) outside launch briefs
- [ ] **No section-numbering eyebrows** (`00 / INDEX`, `001 · Capabilities`, `06 · how it works`)
- [ ] **No decorative dots:** zero by default, real semantic state only
- [ ] **No `border-t` + `border-b`** on every long-list/spec-table row
- [ ] **Content density sane:** no 20-row tables, no unjustified fake-precise specs,
  sub-paragraphs ≤ 25 words by default
- [ ] **Quotes ≤ 3 lines**, attribution clean, no em-dash
- [ ] **Motion claimed = motion shown** above `MOTION_INTENSITY > 4`
- [ ] **GSAP sticky-stack/horizontal-pan** per Sections 5.A/5.B (`start: "top top"`,
  `pin: true`, correct scrub)
- [ ] **No `window.addEventListener('scroll')`:** Motion `useScroll()`, ScrollTrigger,
  IntersectionObserver or CSS scroll-driven animations only
- [ ] **Reduced motion** wrapped for everything above `MOTION_INTENSITY > 3`
- [ ] **Dark mode** tokens defined, tested in both modes
- [ ] **Mobile collapse explicit** (`w-full`, `px-4`, `max-w-7xl mx-auto`) for high-variance layouts
- [ ] **Viewport stability:** `min-h-[100dvh]`, never `h-screen`
- [ ] **`useEffect` animations** with strict cleanup functions
- [ ] **Empty / loading / error** states provided
- [ ] **Cards omitted** for spacing where possible
- [ ] **Icons** from allowed libraries only (Phosphor / HugeIcons / Radix / Tabler), no hand-rolled paths
- [ ] **Motion isolated** in client-leaf components, `'use client'` on top, memoized
- [ ] **No Section 9 tells** (Inter default, AI-purple, three-equal cards, Jane Doe, Acme,
  "Quietly in use at")
- [ ] **Core Web Vitals** plausibly hit (LCP < 2.5s, INP < 200ms, CLS < 0.1)
- [ ] **One design system** per project (no Material + shadcn mixing)

Any box that can't be honestly ticked means the page isn't done. Fix before delivering.

---

# Appendices: source-backed reference material

Real install commands, canonical doc links and working starter snippets for each Section 2
design system, grounding decisions in production reality rather than training-data fiction.

## Appendix A: install commands per design system

```bash
# Material Web (Material 3)
npm install @material/web

# Fluent UI React (v9)
npm install @fluentui/react-components

# Fluent UI Web Components (framework-free)
npm install @fluentui/web-components @fluentui/tokens

# IBM Carbon
npm install @carbon/react @carbon/styles

# Radix Themes
npm install @radix-ui/themes

# shadcn/ui (open code, owned components)
npx shadcn@latest init
npx shadcn@latest add button card badge separator input

# Primer CSS (GitHub product/devtool UI)
npm install --save @primer/css

# Primer Brand (GitHub marketing UI)
npm install @primer/react-brand

# GOV.UK Frontend
npm install govuk-frontend

# USWDS (US Web Design System)
npm install uswds

# Atlassian Design System (Atlaskit)
yarn add @atlaskit/css-reset @atlaskit/tokens @atlaskit/button @atlaskit/badge @atlaskit/section-message @atlaskit/card

# Bootstrap 5.3
npm install bootstrap

# Shopify Polaris Web Components (Shopify apps only)
# Add to the app HTML head:
#   <meta name="shopify-api-key" content="%SHOPIFY_API_KEY%" />
#   <script src="https://cdn.shopify.com/shopifycloud/polaris.js"></script>
```

## Appendix B: canonical sources

Read before reinventing.

**Material Web:** https://github.com/material-components/material-web ·
https://material-web.dev/theming/material-theming/ · https://m3.material.io/develop/web

**Fluent UI:** https://fluent2.microsoft.design/get-started/develop ·
https://fluent2.microsoft.design/components/web/react/ ·
https://github.com/microsoft/fluentui · https://learn.microsoft.com/en-us/fluent-ui/web-components/

**Carbon:** https://carbondesignsystem.com/ · https://github.com/carbon-design-system/carbon ·
https://carbondesignsystem.com/developing/react-tutorial/overview/ ·
https://carbondesignsystem.com/developing/web-components-tutorial/overview/

**Shopify Polaris:** https://shopify.dev/docs/api/app-home/web-components ·
https://github.com/Shopify/polaris-react · https://polaris-react.shopify.com/components

**Atlassian:** https://atlassian.design/get-started/develop ·
https://atlassian.design/components/button/examples ·
https://atlaskit.atlassian.com/packages/design-system/button/example/disabled ·
https://atlassian.design/tokens/design-tokens

**Primer:** https://primer.style/ · https://github.com/primer/css ·
https://github.com/primer/brand

**GOV.UK:** https://design-system.service.gov.uk/components/button/ ·
https://design-system.service.gov.uk/styles/layout/ · https://github.com/alphagov/govuk-frontend

**USWDS:** https://designsystem.digital.gov/documentation/developers/ ·
https://designsystem.digital.gov/components/button/ ·
https://designsystem.digital.gov/components/card/ · https://github.com/uswds/uswds

**Bootstrap:** https://getbootstrap.com/docs/5.3/layout/grid/ ·
https://getbootstrap.com/docs/5.3/components/card/

**Tailwind:** https://tailwindcss.com/docs/dark-mode ·
https://tailwindcss.com/blog/tailwindcss-v4

**Radix:** https://www.radix-ui.com/themes/docs/components/theme ·
https://www.radix-ui.com/themes/docs/components/card · https://github.com/radix-ui/themes

**shadcn/ui:** https://ui.shadcn.com/docs · https://ui.shadcn.com/docs/components/card ·
https://github.com/shadcn-ui/ui

**Native CSS / W3C:**
https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter ·
https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme ·
https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion ·
https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout ·
https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations ·
https://drafts.csswg.org/scroll-animations-1/

**Apple Liquid Glass (Apple platforms only):**
https://developer.apple.com/design/human-interface-guidelines/materials ·
https://developer.apple.com/documentation/TechnologyOverviews/liquid-glass ·
https://developer.apple.com/documentation/TechnologyOverviews/adopting-liquid-glass ·
https://developer.apple.com/documentation/SwiftUI/Material

## Appendix C: Apple Liquid Glass, honestly approximated on the web

Random CSS snippets are **not** official Apple Liquid Glass.

**Official:** Apple documents Liquid Glass in its Human Interface Guidelines and Developer
Documentation for **Apple platforms**: a dynamic material across Apple platform UI, native
implementation in Apple platform APIs and system components, **not a public web CSS
package**. Official docs: Human Interface Guidelines (Materials), Developer Documentation
(Liquid Glass; Adopting Liquid Glass), SwiftUI (Material).

**Not official:** no `liquid-glass.css` from Apple for normal websites. Web approximations
combine `backdrop-filter`, transparent backgrounds, layered borders, highlight overlays,
gradients, motion and strong contrast fallbacks, and are **web glassmorphism /
frosted-glass approximations**, labelled as such in comments.

**Safer approximation skeleton:**

```css
.liquid-glass-web-approx {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  border-radius: 999px;
  border: 1px solid rgb(255 255 255 / .32);
  background:
    linear-gradient(135deg, rgb(255 255 255 / .30), rgb(255 255 255 / .08)),
    rgb(255 255 255 / .12);
  backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
  -webkit-backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / .48),
    inset 0 -1px 0 rgb(255 255 255 / .12),
    0 18px 60px rgb(0 0 0 / .18);
}

.liquid-glass-web-approx::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  background:
    radial-gradient(circle at 20% 0%, rgb(255 255 255 / .55), transparent 34%),
    linear-gradient(90deg, rgb(255 255 255 / .18), transparent 42%, rgb(255 255 255 / .14));
  pointer-events: none;
}

.liquid-glass-web-approx::after {
  content: "";
  position: absolute;
  inset: 1px;
  border-radius: inherit;
  border: 1px solid rgb(255 255 255 / .14);
  pointer-events: none;
}

@media (prefers-color-scheme: dark) {
  .liquid-glass-web-approx {
    border-color: rgb(255 255 255 / .18);
    background:
      linear-gradient(135deg, rgb(255 255 255 / .16), rgb(255 255 255 / .04)),
      rgb(15 23 42 / .42);
    box-shadow:
      inset 0 1px 0 rgb(255 255 255 / .22),
      0 18px 60px rgb(0 0 0 / .42);
  }
}

@media (prefers-reduced-transparency: reduce) {
  .liquid-glass-web-approx {
    background: rgb(255 255 255 / .96);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}
```

`prefers-reduced-transparency` support is uneven; test it, and keep contrast sufficient
even without blur.

**End of appendices.** Install commands are reality anchors; the Liquid Glass skeleton is a
labelled approximation, not an Apple-issued package. Canonical docs per design system:
Section 2 plus Appendix B.
