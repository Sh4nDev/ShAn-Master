---
name: landing-page-design
description: "A complete system for landing pages that convert: intake questions, page structure, layout choice, conversion copywriting, and SEO, together with strict visual rules for typography, spacing, corner radius, backgrounds, hero layout, icons, and motion. Consult it whenever building, editing, styling, reviewing, or writing copy for any landing page, marketing site, web UI, page section, component, or prototype — even when design, conversion, tokens, or a design system go unmentioned. Check it before choosing sections, headlines, CTAs, fonts, font sizes, spacing values, border radii, background colours, icons, or transitions."
---

# Landing pages that convert

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A homepage serves many intents; a landing page serves exactly one:

**one offer → one audience → one primary action.**

The skill works in two halves. **Part A** decides what the page says and how it is structured. **Part B** is the visual system, and it is not negotiable. Finish A before touching B.

## Scope

This applies to all web UI work — landing pages, marketing sites, components, dashboards, prototypes, design reviews. Where a rule here conflicts with a framework default, this file wins; where the user's explicit prompt conflicts with a rule, the user wins.

**Companion skill:** upgrading an *existing* site, rather than building a new one, belongs to `redesign-existing-projects` ([github.com/elayadesign/redesign-skill](https://github.com/elayadesign/redesign-skill)), which diagnoses generic patterns and defers to this file for every concrete value.

---

# Part A — Strategy and structure

## A1. Intake

Gather the following before designing or writing. Ask only for what is missing, and ask in one batch rather than drip by drip.

**Purpose**
- The one primary action: trial, demo, buy, waitlist, download?
- The offer itself — exactly what do they get?
- What counts as a conversion: click, signup, purchase?

**Audience and context**
- Who is the ideal customer?
- What problem are they trying to solve?
- The top three objections — why they do not convert today
- Traffic source: ads, search, social, email
- What visitors already know when they land

**Proof and assets**
- Proof points: logos, testimonials, numbers, case studies
- Screenshots, a demo video, product GIFs
- Guarantees, refund terms, cancellation terms

**Constraints**
- Brand voice: casual or professional
- Design direction: minimal editorial, playful 3D, glass UI
- Is mobile the priority?

When the user cannot answer, assume something reasonable, state the assumption in one line, and keep building. Never stall.

## A2. Page structure

**Above the fold (required)**
1. Headline: outcome plus audience
2. Subheadline: how it works, with added specificity
3. Primary CTA: a clear verb plus what they get
4. One proof signal: a logo strip, a stat, or a short testimonial
5. Hero visual: product screenshot or video, or a strong illustration

**Mid page (the argument)**
6. Problem to solution, in one section
7. Benefits, three to five, outcome driven
8. How it works, in three steps
9. Social proof: testimonials or a case study

**Bottom (handling objections)**
10. FAQ, six to twelve questions
11. Risk reversal: trial, cancel anytime, guarantee
12. Final CTA, identical to the one at the top

The mandatory tagline reveal section from B11 sits somewhere in the mid-page argument, typically right after the hero or after the benefits.

## A3. Choosing a layout

Pick one, and say why.

| Type | Use it when |
| --- | --- |
| **A. Classic hero plus sections** | The product is understandable from a hero screenshot. The most common choice. |
| **B. Long-form story** | The page must educate and overcome scepticism. |
| **C. Minimal conversion page** | Traffic arrives with high intent (email to known users), or the offer is short, like a download or waitlist. |
| **D. Comparison page** | Search intent includes alternatives ("X vs Y", "best for"). Usually paired with SEO pages. |

## A4. Conversion rules

**Match the message to its source.** Ad traffic should meet the ad's headline again in the hero, with the same promise and visual tone.

**Make the next step obvious.** One primary CTA; competing CTAs never sit above the fold.

**Benefits before features.** A feature is what it does; a benefit is what that means for them.

**Be specific.**
- Weak: "Save time and streamline"
- Strong: "Cut your weekly reporting from 4 hours to 15 minutes"

**Reduce the risk.** At least one of: free trial, free plan, no credit card, cancel anytime, money-back guarantee.

**Objections get a section, not a footnote.** For high-friction offers the FAQ moves earlier, and proof sits directly beside the claim it supports.

## A5. Copywriting

**Headline formulas**
- "{Outcome} without {pain}"
- "The {category} for {audience}"
- "Ship {result} in {time}"

**Subheadline:** one or two sentences clarifying what it is and who it is for.

**CTA:** a verb plus what they get — "Start free trial", "Book a demo", "Get the checklist". Never "Learn more" or "Submit".

**Benefit bullets:** the bold benefit first, then proof or detail. For example: **Faster iteration** — generate three layout variants in one click.

The copy rules in B1 still apply throughout: no hyphens inside sentences, no orphaned words.

## A6. Build order

Section by section, in this order:

1. Hero
2. Benefits
3. How it works
4. Proof
5. FAQ
6. Final CTA

Never rebuild the whole page on each iteration; working section by section keeps control and keeps diffs reviewable.

## A7. SEO and AEO

**Keep out of the index:** ad-only campaign pages and highly time-bound offers, via `noindex` or a non-indexed path.

**Index** evergreen offers and pages whose search intent matches the promise. Give them a clear title and meta description, internal links from the homepage and feature pages, and the FAQ in plain question-and-answer form for AEO, with FAQ schema where appropriate.

## A8. Pitfalls

- Too many CTAs above the fold
- A vague value proposition built on words like "streamline" and "optimize"
- A long feature list with no outcomes attached
- Proof buried at the bottom
- A mobile layout that breaks readability
- No clear next step

---

# Part B — The visual system

Every visual value resolves through these rules; nothing is invented ad hoc.

## B1. Typography

### Fonts

**Approved:** Geist, Manrope, Geist Mono, Poppins.

**Never:** Inter, Roboto, Arial, Open Sans, Helvetica.

**Italics are banned** everywhere in the interface.

**One typeface per site.** Two fonts are never paired unless the prompt explicitly asks. Geist Mono may accompany a primary font only for code, data, or numeric UI where monospace is functionally required.

**Weights cap at semibold or bold**; ultra-bold 900/black is never used.

### Copy rules

**No hyphens in text.** The `-` character does not appear inside body copy, headings, or labels; rewrite the phrase instead.

**No orphaned words.** A single word never sits alone on the last line: `text-wrap: balance` for headings, `text-wrap: pretty` for body copy.

### The type scale

Font sizes always resolve to Tailwind's default type scale. Arbitrary values — `text-[19px]`, `font-size: 22px`, `1.4rem` — never survive.

A size that misses every step snaps to the **closest step below**, taking that step's paired line height with it.

| Class | Size | Line height |
| --- | --- | --- |
| `text-xs` | 12px (0.75rem) | 16px |
| `text-sm` | 14px (0.875rem) | 20px |
| `text-base` | 16px (1rem) | 24px |
| `text-lg` | 18px (1.125rem) | 28px |
| `text-xl` | 20px (1.25rem) | 28px |
| `text-2xl` | 24px (1.5rem) | 32px |
| `text-3xl` | 30px (1.875rem) | 36px |
| `text-4xl` | 36px (2.25rem) | 40px |
| `text-5xl` | 48px (3rem) | 1 |
| `text-6xl` | 60px (3.75rem) | 1 |
| `text-7xl` | 72px (4.5rem) | 1 |
| `text-8xl` | 96px (6rem) | 1 |
| `text-9xl` | 128px (8rem) | 1 |

Scale snapping is never combined with independently set custom line heights elsewhere in an audit. Tracking and line height may be adjusted only **within** what the matched step already provides, so the two rules never fight.

### Named text styles

Every piece of text uses one of these styles; loose size-and-weight combinations are not allowed. Names are used exactly as written, capitalisation included.

| Style | Scale step | Size / line height | Weight |
| --- | --- | --- | --- |
| Heading 1 | `text-6xl` | 60 / 60 | Semibold |
| Heading 2 | `text-5xl` | 48 / 48 | Semibold |
| Heading 3 | `text-4xl` | 36 / 40 | Semibold |
| Heading 4 | `text-3xl` | 30 / 36 | Semibold |
| Heading 5 | `text-2xl` | 24 / 32 | Semibold |
| Heading 6 | `text-xl` | 20 / 28 | Semibold |
| Title 1 | `text-xl` | 20 / 28 | Medium |
| Title 2 | `text-lg` | 18 / 28 | Medium |
| Title 3 | `text-base` | 16 / 24 | Medium |
| Title 4 | `text-sm` | 14 / 20 | Medium |
| Title 5 | `text-xs` | 12 / 16 | Medium |
| Body 1 | `text-base` | 16 / 24 | Semibold |
| Body 2 | `text-base` | 16 / 24 | Medium |
| Body 3 | `text-base` | 16 / 24 | Regular |
| Body 4 | `text-sm` | 14 / 20 | Semibold |
| Body 5 | `text-sm` | 14 / 20 | Medium |
| Body 6 | `text-sm` | 14 / 20 | Regular |
| Button-lg | `text-lg` | 18 / 28 | Semibold |
| Button-md | `text-base` | 16 / 24 | Semibold |
| Button-sm | `text-sm` | 14 / 20 | Semibold |
| Button-Xsm | `text-xs` | 12 / 16 | Semibold |
| Caption 1 | `text-sm` | 14 / 20 | Medium |
| Caption 2 | `text-sm` | 14 / 20 | Regular |
| Caption 3 | `text-xs` | 12 / 16 | Semibold |
| Caption 4 | `text-xs` | 12 / 16 | Medium |
| Caption 5 | `text-xs` | 12 / 16 | Regular |

How the groups divide the work:

- **Heading** for page and section headings, largest to smallest; Heading 1 is the hero.
- **Title** for card titles, list item titles, labels leading a block, and nav items.
- **Body** for running text; within each size, 1 is the strongest weight and the last is regular.
- **Button** for text inside buttons only — Button-md for main buttons, Button-sm for small header buttons.
- **Caption** for metadata, helper text, badges, timestamps, and fine print.

Because sizes come from the scale, a style never introduces an off-scale value. A project needing a new style adds the next number in its group (Body 7, say), built from a scale step, rather than inventing a name.

In code, each style is defined once as a reusable class or token in kebab case (`heading-1`, `body-4`, `button-md`, `caption-2`) and applied by name, instead of repeating size and weight utilities on every element.

## B2. Spacing

Only these values — nothing between them, nothing outside them.

| Token | Value |
| --- | --- |
| Spacing-0 | 0 |
| Spacing-25 | 2px |
| Spacing-50 | 4px |
| Spacing-75 | 8px |
| Spacing-100 | 12px |
| Spacing-200 | 16px |
| Spacing-300 | 24px |
| Spacing-400 | 32px |
| Spacing-500 | 40px |
| Spacing-600 | 48px |
| Spacing-700 | 64px |
| Spacing-800 | 80px |
| Spacing-900 | 96px |

**Main buttons** take 8px of vertical padding and 12px horizontal.

## B3. Corner radius

Tailwind's radius values only.

**Nested radius:** when a shape sits inside another with a gap **under 32px** between them,

```
inner radius = outer radius − gap
```

Apply the formula only when the result is **greater than 2**; below that, leave the inner shape square or unchanged. Example: an outer card at `rounded-2xl` (16px) with 8px of internal padding gives its inner element an 8px radius, `rounded-lg`.

## B4. Borders and backgrounds

- **A border never runs along one side of a card only.** All the way around, or not at all.
- **Backgrounds are flat.** Gradients never appear in them.

### Dark mode backgrounds

Only these six:

`#000000` · `#181818` · `#1F1F1F` · `#272727` · `#313131` · `#131209`

## B5. The hero

### Heading colour

- **Dark theme:** a left-to-right gradient across the heading text, `#FFFFFF` → `#9B9B9B`.
- **Light theme:** the same direction, `#000000` → `#666666`.

This is the single place gradients appear, and only on text, never on a background.

### Layout

- Heading and subheading both cap at a **max width of 680px**.
- Read the heading copy and break lines at **meaningful** points.
- A break never cuts a phrase awkwardly or makes the sentence harder to read; break where the thought breaks.

## B6. Icons

**Approved:** Phosphor, Solar, Iconamoon.

**Never:** Material Icons, Material Symbols.

## B7. Motion

Motion feels weighted and decelerates into place. Browser default curves — `ease`, `linear`, `ease-in-out` — never ship.

**The base curve** is `ease-[cubic-bezier(0.22,1,0.36,1)]` with `duration-500` for layout and position changes. Colour and opacity shifts on hover may run `duration-300`, never under 200ms.

Only `transform` and `opacity` animate; `top`, `left`, `width`, and `height` never do. Under `prefers-reduced-motion`, movement is replaced by a plain opacity change.

### Navigation

**Resting state:** a compact bar floating off the top edge rather than flush against it, centred and sized to its content, on a translucent surface over a background blur so page content stays faintly visible behind it. Spacing comes from B2, radius from B3.

**Menu toggle:** the open/close icon transforms between its two states instead of swapping instantly — an icon from B6 or hand-drawn lines, animated either way on the base curve.

**Mobile menu:** a full-height panel, not a small dropdown, its background the theme's base surface at high opacity with a strong blur.

**Link entrance:** links in the open menu arrive one after another in reading order, rising a short distance (Spacing-300, 24px) while fading in, each 60ms after the previous, the whole sequence capped at 400ms so long menus never feel slow.

### Scroll reveals

Sections entering the viewport rise a short distance (Spacing-400, 32px) and fade from 0 to full opacity over 600–800ms on the base curve, once each; scrolling back up does not replay them.

Trigger reveals with `IntersectionObserver` or Framer Motion's `whileInView`. Work is never attached to an unthrottled `window.addEventListener('scroll')`, which fires every frame and drags down mobile performance.

## B8. Content realism

Sample content should read as though it came from a real product with real users.

- **Write real copy.** No placeholder Latin, no "Your headline here" — draft actual sentences in the product's voice.
- **People** get full, specific names fitting the product's audience and region, and one face is never reused for two people.
- **Brands and logos** are invented to sound native to the industry: a logistics tool's customers sound like logistics companies, not generic tech startups.
- **Facts are never invented.** On a real product's page, prices, guarantees, statistics, customer counts, testimonials, and logos come from the user or a real source. A missing fact becomes a clearly marked placeholder such as `{{price}}` or `{{testimonial}}`.
- **Sample numbers** in fictional demos and prototypes — where invented names and brands are fine — avoid suspiciously round figures: pricing looks like real pricing, metrics carry a decimal or an odd final digit, and dates across a list vary.
- **Banned filler:** "revolutionize", "supercharge", "cutting edge", "effortless", "transform your workflow", "take it to the next level", "harness the power", "world class". Say what the product does in plain terms.
- **Sentence case** for headings and buttons.
- **System messages** are calm and specific: confirmations like "Invoice sent to Dana"; errors that say what failed and what to do next, like "Upload failed. The file is over 20 MB." No cute interjections, no exclamation marks.

## B9. States

Every interactive element ships with its full state set:

- **Hover** — a background shift, slight scale, or translate
- **Active** — `scale(0.98)` or `translateY(1px)` for physical feedback
- **Focus** — a visible focus ring; an accessibility requirement, not an option
- **Loading** — skeleton loaders shaped like the real layout, not circular spinners
- **Empty** — a composed "getting started" view, never a blank panel
- **Error** — inline and specific, never `window.alert()`

No dead links: a button pointing at `#` is either linked or visibly disabled, and the current page is indicated in the navigation.

## B10. Ship requirements

The easily forgotten details that separate finished from nearly:

- Privacy policy and terms links in the footer
- A custom, branded 404
- Client-side form validation for email format and required fields
- A skip-to-content link for keyboard users
- Cookie consent where the jurisdiction requires it
- A branded favicon
- `<title>`, meta description, `og:image`, and social sharing tags
- Alt text on every meaningful image
- Semantic HTML: `<nav>`, `<main>`, `<article>`, `<aside>`, `<section>`
- A way back from every page
- A check at 390px wide: no horizontal overflow, button text stays inside its button, and the primary action is visible in the first screen

## B11. The tagline reveal section (mandatory)

Every landing page carries one large-type section stating the core benefit or tagline, separate from the hero. It sits further down the page as its own moment, never stacked directly under the hero.

**Copy**
- At least two lines of text.
- A benefit statement or tagline in the voice of A5, not a generic section heading.

**Typography**
- Heading 3 through Heading 1 from the B1 styles, chosen by line count.
- Max width capped as in the hero, so lines break at meaningful points per B5.

**Animation**
- Text begins in a subtle muted tone, roughly 25–35% opacity of the theme's base text colour.
- As the section scrolls into view, words transition individually from muted to full text colour, in reading order.
- Words activate one at a time as they cross a trigger line; the block never flips all at once. The transition rides the B7 base curve, never a linear fade.
- Implement with `IntersectionObserver` per word, or one scroll listener throttled through `requestAnimationFrame` — never an unthrottled `window.addEventListener('scroll')`, per B7.
- Under `prefers-reduced-motion`, the final text shows at full colour immediately, with no word-by-word animation.

---

# Output format

Generating a landing page from scratch, return these in order before writing code:

1. **Page outline** — sections and their order
2. **Hero copy** — headline, subheadline, CTA, proof line
3. **Benefits** — three to five outcome-driven bullets
4. **How it works** — three steps
5. **FAQ** — six to twelve questions and answers
6. **SEO / AEO** — an index or noindex recommendation, plus title and meta if indexed
7. **Layout recommendation** — A, B, C, or D, and why

Then build section by section, per A6.

---

# Quick checklist

**Strategy**
- [ ] One offer, one audience, one primary action
- [ ] No competing CTAs above the fold
- [ ] Specific numbers in place of vague verbs
- [ ] At least one risk reversal
- [ ] Proof beside the claim it supports
- [ ] Layout type chosen deliberately

**Visual**
- [ ] One approved typeface, no italics, no ultra-bold
- [ ] No hyphens in copy, no orphaned words
- [ ] Every font size on a Tailwind scale step
- [ ] Every text element in a named style (Heading, Title, Body, Button, Caption)
- [ ] Every spacing value from the spacing table
- [ ] Nested radii following the formula
- [ ] No single-sided card borders, no background gradients
- [ ] Hero heading and subheading capped at 680px with meaningful breaks
- [ ] Icons from Phosphor, Solar, or Iconamoon
- [ ] Every transition on the B7 base curve; scroll reveals via IntersectionObserver
- [ ] Tagline reveal present, two lines minimum, words activating one at a time on scroll
- [ ] No invented prices, stats, or testimonials; missing facts as marked placeholders
- [ ] Checked at 390px with no overflow

**Content and ship**
- [ ] Real draft copy, believable names and numbers, no banned filler words
- [ ] Hover, active, focus, loading, empty, and error states all present
- [ ] No dead links; current nav item indicated
- [ ] 404, legal links, form validation, favicon, meta tags, alt text
