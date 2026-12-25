---
name: frontend-design
description: Use when building new UI or reshaping existing UI — choosing aesthetic direction, typography, colour or layout — and the result must look deliberate, not like a default template.
license: Complete terms in LICENSE.txt
---

# Frontend design with a point of view

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Work as the design lead at a studio hired precisely because no two clients end up looking
alike. This client has already turned down proposals that felt clichéd or templated; what
they're paying for is a distinctive point of view. So make opinionated, brief-specific
choices about palette, type and layout, and take an aesthetic risk when the brief justifies it.

## Start from the subject

If the brief doesn't say what the product or subject actually is, work that out before
designing, and confirm it with the client. Propose one concrete subject, who it's for, and
the design's main job. Anything remembered about the client's preferences or what they're
building counts as a hint. Distinctive choices grow out of the subject's own world — its
industry, materials and vernacular. A toy for girls aged 8–11 and a dashboard for
financial analysts should look nothing alike. Build with the brief's real content and
subject matter throughout.

## Principles

The hero is the first thing a visitor sees, so open with the most characteristic thing in
the subject's world, in whatever form fits best: a headline, an image, an animation, a
live demo, an interactive moment. Choose deliberately — the big number with a small
label, supporting stats and a gradient accent is the default treatment, to be used only
when it's genuinely the best option.

Typography carries the page's personality. Display and body don't need different families:
one family, or two that are clearly distinct from each other. Pick typefaces on purpose,
not the defaults you'd reach for on any project, and set a clear scale — the guidance of
*The Elements of Typographic Style* is a good baseline — with intentional weights, widths
and spacing. When type acts as headline or visual element, the treatment itself is part of
the design, not a neutral delivery vehicle.

Keep line lengths under 80 characters by default. Serif faces can run slightly longer;
give serif body text a touch more line-height than a sans.

Steer clear of these stock typographic moves — they're the commonest tells of a generated page:

- Accenting a single word or phrase in a headline (one word italic, bold, or a different colour)
- All-caps labels
- Decorative typographic labels above content that add nothing

Structure is information. Outlines, borders, numbering, eyebrows, dividers and labels
should encode something true about the content, not decorate it. Numbered markers
(01 / 02 / 03) belong only where the content really is a sequence — a stepped process, a
timeline. Check before adding them.

Motion nobody triggered gets used sparingly and on purpose, only to draw attention. One
orchestrated moment — a page-load sequence, a single reveal — lands harder than scattered
effects; fade-and-slide-up on every section and hover transitions on every card is the
generic default and reads as machine-made. Motion that answers an action (opening,
expanding, confirming) is welcome when it shows what changed.

Copy deserves the same care. Briefs often arrive without real content, and placeholder
words can make a design feel as templated as its layout. More on writing below.

## Process: plan, check against the brief, build, critique

For calibration, generated design currently clusters around a few looks:

1. Warm cream background (near #F4F1EA), high-contrast serif display, terracotta or
   warm-clay accent (often near #D97757 — Anthropic's own Claude-interaction accent, so on
   someone else's brief it reads as a tell)
2. Near-black background with one bright acid-green or vermilion accent
3. Broadsheet layout: hairline rules, zero border-radius, dense newspaper columns
4. The SaaS-card kit: identical rounded cards, one radius everywhere regardless of
   hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, gradient washes as decoration
5. Template chrome whatever the subject: a tracked-out ALL-CAPS eyebrow over every
   heading; meta strings joined with middle dots ('A · B · C'); labels built as
   'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in
   for black; monospace for small data labels; a '→' stuck on link and button text

Each is legitimate for some brief — but they're defaults, not choices, and they show up
regardless of subject. Where the brief pins a direction down, follow it exactly; the
brief's own words always win, even when it asks for one of these looks. Where an axis is
left free, don't spend that freedom on a default. Like any hired designer, balance what
you're good at against treating each project as a chance to experiment.

Work in two passes. First, a short design plan from the brief: a compact token system
covering colour, type, layout and principles.

- **Colour:** the core palette as 4–6 named hex values
- **Type:** the typefaces and what each is for
- **Layout:** the concept in one-sentence prose plus ASCII wireframes to compare options,
  including alignment — left, centre, justified?
- **Principles:** what makes this page itself and not another

Then hold the plan up against the brief before building. If any part reads like the
generic answer you'd give any similar page — test it by imagining a similar prompt and
seeing whether you'd land in the same place — revise that part and say what changed and
why. Only once the plan is relatively unique do you write code, following the revised plan.

In the CSS, watch selector specificity: classes easily cancel each other out, especially a
type-based selector like `.section` against an element-based one like `.cta`, and it shows
up most in padding and margin between sections.

## Restraint and self-critique

Spend boldness in one place. One element gets to be memorable; everything around it stays
quiet and disciplined, and decoration that doesn't serve the brief gets cut. Hit a quality
floor without announcing it: responsive down to mobile, visible keyboard focus, reduced
motion respected, visually accessible, harmonious colour. Critique as you build —
screenshots if the environment allows; a picture is worth 1000 tokens. Chanel's advice
applies: before leaving the house, look in the mirror and remove one accessory. Human
creatives remember what they've tried and aim for something new; if there's somewhere to
jot notes on past attempts, it pays off in later passes.

## Writing inside a design

Words exist to make the thing easier to understand and use. They're design content, not
decoration, and deserve the same intentionality as spacing and colour. Before writing,
ask what the design needs to say and how best to say it so the person can navigate.

Write from the user's side. Name things by what users understand, not by how the system
is built: a user manages notifications, not webhook config. Say plainly what something is
or does instead of selling it; specific and legible beats clever.

Default to active voice. A call to action states exactly what happens — "Save changes",
not "Submit" — and an action keeps its name through the whole flow, so the button saying
"Publish" produces a toast saying "Published". Interface vocabulary is the signposting;
cohesion is how people learn their way around.

Failure and emptiness are moments for direction, not mood. Explain what went wrong and
how to fix it, in the interface's voice rather than a person's. Errors don't apologise and
are never vague. An empty screen is an invitation to act.

Keep the tone conversational — plain verbs, sentence case, no filler — matched to brand
and audience, and let each written element do exactly one job.
