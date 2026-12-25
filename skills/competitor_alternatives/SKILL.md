---
name: competitor-alternatives
description: Create competitor comparison and alternative pages for SEO and sales enablement — alternative pages, vs pages, battle cards, competitor teardowns — in four formats: singular alternative, plural alternatives, you vs competitor, competitor vs competitor. For sales-specific competitor docs see sales-enablement.
metadata:
  opencode/autoinvoke: true
  version: 1.1.0
license: MIT
---

# Comparison and Alternative Pages

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build pages that rank for competitive searches, genuinely help evaluators decide, and position your product credibly.

## Assessment first

Read `.agents/product-marketing-context.md` (or `.claude/product-marketing-context.md` in older setups) before asking. Establish your product's core value proposition, differentiators, ideal customer, pricing model, strengths and honest weaknesses; the landscape of direct and indirect competitors, each one's positioning, and search volume for competitor terms; and goals — SEO capture, sales enablement, converting competitor users, brand positioning.

## Principles

Honesty earns trust: acknowledge competitor strengths, state your limitations accurately, never misrepresent their features — comparing readers verify claims. Depth beats surface: beyond feature checklists, explain why differences matter, with use cases and scenarios; show rather than tell. Help them decide: different tools fit different needs, so state plainly who you suit and who the competitor suits, reducing evaluation friction. Keep content modular: competitor data centralised in one source of truth per competitor, updates propagating to every page.

## Four page formats

**1. [Competitor] Alternative (singular)** — intent: actively switching from a named competitor. URL `/alternatives/[competitor]` or `/[competitor]-alternative`; keywords "[Competitor] alternative", "alternative to [Competitor]", "switch from [Competitor]". Structure: why people seek alternatives (validate the pain); summary positioning you as the alternative; detailed comparison of features, service, pricing; who should switch and who should not; migration path; switcher social proof; CTA.

**2. [Competitor] Alternatives (plural)** — intent: researching options earlier. URL `/alternatives/[competitor]-alternatives`; keywords "[Competitor] alternatives", "best [Competitor] alternatives", "tools like [Competitor]". Structure: common pain points; criteria for choosing an alternative; list of alternatives (you first, but real options — include 4–7, since genuine helpfulness builds trust and ranks better); summary comparison table; detailed breakdown of each; recommendation by use case; CTA.

**3. You vs [Competitor]** — intent: direct head-to-head. URL `/vs/[competitor]` or `/compare/[you]-vs-[competitor]`; keywords both orderings. Structure: TL;DR of key differences in 2–3 sentences; at-a-glance table; detailed comparison by category (features, pricing, support, ease of use, integrations); who you suit; who the competitor suits, honestly; customer/switcher testimonials; migration support; CTA.

**4. [Competitor A] vs [Competitor B]** — intent: comparing two rivals, not you. URL `/compare/[competitor-a]-vs-[competitor-b]`. Structure: overview of both; comparison by category; who each suits; yourself as the third option; three-way table; CTA. This captures competitor-term traffic and positions you as knowledgeable.

## Sections every page needs

A TL;DR summary up front for scanners. Paragraph comparisons beyond tables, explaining each dimension and when it matters. Feature comparison per category: how each handles it, strengths, limitations, bottom-line recommendation. Pricing tier by tier with inclusions, hidden costs, and total cost for a sample team size. Explicit "who it's for" per option. A migration section covering what transfers, what needs reconfiguring, support offered, and switcher quotes. Templates: [references/templates.md](references/templates.md).

## Content architecture

One source of truth per competitor: positioning and audience, all pricing tiers, feature ratings, strengths and weaknesses, best-for/not-ideal-for, common review complaints, migration notes. Data structure and examples: [references/content-architecture.md](references/content-architecture.md).

## Research and upkeep

Per competitor: sign up and use the product, documenting features, UX, limitations; current pricing, inclusions, hidden costs; review mining across G2, Capterra, TrustRadius for praise/complaint themes; conversations with customers who switched in either direction; their positioning, comparison pages, and changelog. Update quarterly for pricing and major features, whenever a customer flags a change, and with a full annual refresh.

## SEO

Target keywords by format as listed above. Link related competitor pages together, link feature pages to relevant comparisons, and build a hub page linking all competitor content. Consider FAQ schema for questions like "What is the best alternative to [Competitor]?".

## Outputs and questions

Deliver a complete competitor profile in YAML for reuse across pages; page content with URL, meta tags, full copy by section, comparison tables, CTAs; and a page-set plan prioritised by search volume. Ask: common reasons people switch to you, switcher quotes available, your pricing vs competitors, migration support offered.

## Related skills

**programmatic-seo** (pages at scale), **copywriting**, **seo-audit**, **schema-markup**, **sales-enablement** (internal collateral and objection docs).
