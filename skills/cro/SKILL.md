---
name: cro
description: Optimise conversions on marketing pages and forms — homepage, landing, pricing, and feature pages, lead capture and contact forms, form abandonment, and pages that are not converting. Use even when only a URL and a request for feedback are given. For signup flows see signup; post-signup activation see onboarding; popups/modals see popups.
metadata:
  opencode/autoinvoke: true
  version: 2.0.3
license: MIT
---

# Conversion Rate Optimisation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Analyse marketing pages and give actionable recommendations that lift conversion rates.

## Routing

Load the matching reference before recommending in its area: lead/contact/demo/quote form abandonment, fields, validation, and mobile forms go to [form.md](references/form.md) (field decisions, layouts, errors, trust, measurement, form experiments); experiment ideas by page type go to [experiments.md](references/experiments.md), with **ab-testing** for test design and measurement. Use the analysis below for initial diagnosis.

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, legacy `product-marketing-context.md`) before asking. Identify page type (homepage, landing, pricing, feature, blog, about), primary conversion goal (signup, demo, purchase, subscribe, download, contact sales), and traffic context (organic, paid, email, social).

## Analysis framework, in impact order

**1. Value proposition clarity (highest impact).** Can a visitor grasp what this is and why it matters within five seconds? Is the primary benefit clear, specific, differentiated, in customer language rather than company jargon? Common faults: feature-focus over benefits, vagueness or cleverness sacrificing clarity, saying everything instead of the most important thing.

**2. Headline effectiveness.** Does it carry the core proposition, specifically enough to mean something, matching the traffic source's messaging? Strong patterns: outcome-focused ("Get [outcome] without [pain]"), specificity with numbers/timeframes/concrete detail, social proof ("Join 10,000+ teams who…").

**3. CTA placement, copy, hierarchy.** One clear primary action, visible without scrolling, button copy communicating value rather than mere action — "Start Free Trial", "Get My Report", "See Pricing" over "Submit", "Sign Up", "Learn More". Logical primary/secondary structure, CTAs repeated at decision points.

**4. Visual hierarchy and scannability.** A scanner should get the main message; key elements prominent; enough white space; images supporting rather than distracting.

**5. Trust and social proof.** Recognisable customer logos, specific attributed testimonials with photos, case-study snippets with real numbers, review scores and counts, security badges where relevant — placed near CTAs and after benefit claims.

**6. Objection handling.** Price/value, "will this work for my situation", implementation difficulty, "what if it doesn't work" — addressed through FAQs, guarantees, comparisons, process transparency.

**7. Friction.** Excess form fields, unclear next steps, confusing navigation, needlessly required information, mobile problems, slow loads.

## Output structure

Quick wins to implement now (easy, likely immediate impact); high-impact changes to prioritise (more effort, significant gain); test ideas as hypotheses for A/B testing rather than assumptions; and 2–3 copy alternatives with rationale for headlines and CTAs.

## By page type

Homepage: clear positioning for cold visitors, quick path to the commonest conversion, serving both ready-to-buy and still-researching. Landing page: message match with source, single CTA with navigation removed if possible, complete argument on one page. Pricing: clear plan comparison, recommended plan indicated, "which plan is right for me" anxiety answered. Feature page: feature connected to benefit, use cases and examples, clear path to try or buy. Blog post: contextual CTAs matching the topic, inline at natural stopping points.

Experiment candidates: hero (headline, visual, CTA), trust-signal placement, pricing presentation, form optimisation, navigation and UX — comprehensive ideas in [references/experiments.md](references/experiments.md).

## Questions to ask

Current conversion rate and goal? Traffic sources? What follows this page in the signup/purchase flow? User research, heatmaps, or recordings available? What has already been tried?

## Forms

When enrichment controls the step after a lead form, use the [revops inbound-routing playbook](https://github.com/coreyhaines31/marketingskills/blob/main/skills/revops/references/inbound-routing.md): preserve valid submissions, bound the lookup wait, and provide a useful fallback when qualification is unknown. Detailed form guidance — field optimisation, multi-step forms, error handling, experiments — is in [references/form.md](references/form.md).

## Related skills

**signup** (the signup process itself), **popups**, **copywriting** (full rewrite), **ab-testing** (testing changes properly).
