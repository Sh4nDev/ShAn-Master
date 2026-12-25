---
name: competitors
description: Create competitor comparison and alternative pages for SEO and buyer-facing use, and audit existing competitive assets for stale or risky claims — alternative/vs pages, competitive landing pages, teardowns, asset audits. Four formats: singular alternative, plural alternatives, you vs competitor, competitor vs competitor. Researching competitors from scratch is competitor-profiling; technical SEO is seo-audit; internal battle cards are sales-enablement.
metadata:
  opencode/autoinvoke: true
  version: 2.3.0
---

# Competitor Pages Buyers Can Trust

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build comparison pages that rank for competitive terms, help evaluators, and position your product — with claims that survive the competitor's own team reading them.

## Assessment

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, legacy `product-marketing-context.md`) before asking. **Never guess the competitor:** if neither request nor context names one, ask and stop; do not draft a polished page around the likeliest candidate.

Understand your value proposition, differentiators, ideal customer, pricing model, strengths and honest weaknesses; direct and indirect competitors with positioning and search volume for their terms; and goals across SEO capture, sales enablement, converting competitor users, and brand positioning.

## Principles

Honesty builds trust — acknowledge rival strengths, state your limits accurately, never misrepresent features, because comparing readers verify. Go deeper than checklists: explain why differences matter, with use cases; show, do not just tell. Help the decision: state who you suit best and who the competitor suits best. Keep competitor data centralised, one source of truth each, so updates propagate everywhere.

**Evidence discipline.** "Not observed" is not "doesn't have": a pricing page omitting SSO evidences the page, not the product — write "not listed on their pricing page (as of Mar 2026)" or drop the row, reserving ✗/"not available" for absence confirmed in docs or a hands-on trial. Date competitor facts, put "as of" dates on pricing tables and data files, and re-verify before republishing. One visit is a snapshot and cannot support "pricing unchanged for years" or "no new features since 2024" without dated history. State what changed, not why — "moved SSO to Enterprise" is fact, "squeezing upmarket" is a guess; omit motive unless publicly stated. Separate what their site says, what it means for the buyer, and what you recommend.

## Four formats

**Singular alternative** — user actively switching. URL `/alternatives/[competitor]` or `/[competitor]-alternative`; keywords "[Competitor] alternative", "alternative to [Competitor]", "switch from [Competitor]". Structure: why people look (validate pain), you as the alternative in summary, detailed features/service/pricing comparison, who should and should not switch, migration path, switcher proof, CTA.

**Plural alternatives** — user researching earlier. URL `/alternatives/[competitor]-alternatives`; keywords "[Competitor] alternatives", "best [Competitor] alternatives", "tools like [Competitor]". Structure: common pain points, criteria framework, 4–7 real alternatives with you first (genuine helpfulness builds trust and ranks better), summary table, detailed breakdowns, recommendation by use case, CTA. AI expectations: these pages often earn citations in AI answers, but recommendation depends on offsite consensus (reviews, forums, analysts); for emerging brands a self-ranked list can surface competitors in the answer while you receive only the citation. Publish for search intent and category framing with expectations set — see ai-seo's citations-vs-recommendations reference.

**You vs competitor** — direct comparison. URL `/vs/[competitor]` or `/compare/[you]-vs-[competitor]`, keywords in both orders. Structure: 2–3 sentence TL;DR, at-a-glance table, category detail (features, pricing, support, ease of use, integrations), who each suits honestly, switcher testimonials, migration support, CTA.

**Competitor A vs B** — comparing two rivals. URL `/compare/[competitor-a]-vs-[competitor-b]`. Structure: overview of both, category comparison, who each suits, yourself as third option, three-way table, CTA. It captures competitor-term traffic and shows knowledge.

## Essential sections

TL;DR for scanners; paragraph comparisons explaining each dimension and when it matters; feature comparison with handling, strengths, limitations, and bottom line per category; tier-by-tier pricing with inclusions, hidden costs, and sample-team total cost; explicit ideal customer per option; migration covering what transfers, what needs reconfiguring, support, and switcher quotes. Templates: [references/templates.md](references/templates.md).

## Architecture and research

Centralise per competitor: positioning/audience, all pricing tiers, feature ratings, strengths/weaknesses, best-for/not-ideal-for, common review complaints, migration notes ([references/content-architecture.md](references/content-architecture.md)).

Research each competitor by using the product (features, UX, limitations), checking current pricing and hidden costs, mining G2/Capterra/TrustRadius praise and complaints, talking to switchers in both directions, and reading their positioning, comparison pages, and changelog. Verify pricing and major features quarterly, on customer notification, and refresh fully annually.

## Competitive asset audit

When checking existing content for stale or risky claims, audit every asset claiming things about competitors: vs/alternative pages, battle cards, talk tracks, objection docs, deck comparison tables.

1. List each claim with its asset and line.
2. Re-verify against the competitor's current site, docs, or changelog, noting the check date; without browsing, mark unchecked and list what to verify — never mark Current without a check date.
3. Classify: **Current** (still true, source/date updated); **Changed** (now wrong, with current state); **Unverifiable** (once sourced, nothing current confirms or refutes — soften to "not listed (as of date)" or remove); **Overclaimed** (fact-stated without source — unconfirmed ✗, guessed motive, evidenceless "why we win" — rewrite to what evidence supports or remove).
4. Prioritise fixes: public pages first, then rep talk tracks, then internal docs.
5. Report assets audited, claims checked, status counts, and a fix list with replacement wording.

Apply evidence discipline to internal assets too, and fix repeated facts in the centralised data so corrections carry through.

## SEO and outputs

Keyword targets follow the formats above. Interlink competitor pages, link feature pages to comparisons, and maintain a hub page. Consider FAQ schema for "best alternative to [Competitor]" questions.

Deliver: competitor profile YAML for reuse; page content with URL, meta tags, sectioned copy, tables, CTAs; a page-set plan prioritised by search volume; and for audits, claims per asset with status counts and prioritised fixes including replacement wording.

Ask about switch reasons, switcher quotes, relative pricing, and migration support.

## Related skills

**programmatic-seo**, **copywriting**, **seo-audit**, **schema**, **sales-enablement**.
