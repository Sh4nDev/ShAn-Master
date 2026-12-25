---
name: programmatic-seo
description: Build SEO pages at scale from templates and data — directory, location, comparison, integration and templated landing pages targeting keyword patterns. Auditing existing SEO belongs to seo-audit; content planning to content-strategy.
metadata:
  opencode/autoinvoke: true
  version: 2.1.0
license: MIT
---

# Programmatic SEO Without the Penalty

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Generate pages at scale from templates and data that genuinely rank, genuinely help, and never trip thin-content penalties. Read `.agents/product-marketing.md` first if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`), asking only for what it lacks. Before designing anything, establish the business context (product, audience, conversion goal for these pages), the opportunity (which search patterns exist, how many pages they imply, how volume distributes), and the competitive landscape (who ranks now, what their pages look like, whether competing is realistic).

## Six principles

1. **Unique value on every page.** Each page must offer something specific to itself, not swapped variables in a template. Maximise differentiation.
2. **Proprietary data wins.** Defensibility runs: proprietary data you created, then product-derived data from your users, user-generated community content, exclusively licensed data, and finally public data anyone can use — the weakest.
3. **Subfolders, not subdomains.** `yoursite.com/templates/resume/` consolidates domain authority; `templates.yoursite.com/resume/` splits it.
4. **Real intent match.** Pages must actually answer what searchers asked.
5. **Quality over quantity.** A hundred great pages beat ten thousand thin ones.
6. **Stay penalty-safe.** No doorway pages, no keyword stuffing, no duplicate content — genuine utility only.

## The twelve playbooks

| Playbook | Pattern | Example |
|---|---|---|
| Templates | "[Type] template" | "resume template" |
| Curation | "best [category]" | "best website builders" |
| Conversions | "[X] to [Y]" | "$10 USD to GBP" |
| Comparisons | "[X] vs [Y]" | "webflow vs wordpress" |
| Examples | "[type] examples" | "landing page examples" |
| Locations | "[service] in [location]" | "dentists in austin" |
| Personas | "[product] for [audience]" | "crm for real estate" |
| Integrations | "[product A] [product B] integration" | "slack asana integration" |
| Glossary | "what is [term]" | "what is pSEO" |
| Translations | Content in multiple languages | Localised content |
| Directory | "[category] tools" | "ai copywriting tools" |
| Profiles | "[entity name]" | "stripe ceo" |

Implementation detail per playbook: [references/playbooks.md](references/playbooks.md).

Choose by what you hold: proprietary data points to directories and profiles; a product with integrations to integration pages; a design or creative product to templates and examples; a multi-segment audience to personas; local presence to locations; a tool or utility to conversions; content and expertise to glossary and curation; a defined competitor landscape to comparisons. Playbooks layer — "Best coworking spaces in San Diego" is curation over locations.

## Implementation framework

**Keyword pattern research.** Identify the repeating structure, its variables, and how many unique combinations exist. Validate demand through aggregate search volume, head-versus-long-tail distribution, and trend direction.

**Data requirements.** Decide what populates each page, whether it is first-party, scraped, licensed or public, and how it stays updated.

**Template design.** Header carrying the target keyword; a unique intro rather than swapped variables; data-driven sections; related-page internal links; CTAs fitted to intent. Uniqueness comes from conditional content driven by the data and original insight or analysis per page.

**Internal linking.** Hub and spoke: a main category hub, individual programmatic spokes, cross-links between related spokes. No orphans — every page reachable from the main site, present in the XML sitemap, with breadcrumbs carrying structured data.

**Indexation.** Prioritise high-volume patterns, noindex very thin variations, manage crawl budget deliberately, and keep separate sitemaps per page type.

**Build platform.** Confirm the platform can hold the page count, refresh the data, render server-side HTML, branch on data for conditional sections, and control indexation per page. Prefer the existing CMS if it can; otherwise serve the set on a subpath of the main domain. Options and tradeoffs: [references/implementation-platforms.md](references/implementation-platforms.md).

## Quality checks

Before launch: every page provides unique value, answers its search intent, and reads usefully; titles and meta descriptions are unique, heading structure is proper, schema markup is implemented, page speed is acceptable; pages connect to the site architecture with related pages linked and no orphans; everything sits in the XML sitemap, crawlable, with no conflicting noindex.

After launch, track indexation rate, rankings, traffic, engagement and conversion, and watch for thin-content warnings, ranking drops, manual actions and crawl errors.

## Mistakes that sink programmes

Thin content that merely swaps city names; keyword cannibalisation across pages targeting the same term; over-generation into patterns with no search demand; stale or incorrect data; and pages built for Google rather than users.

## Deliverable

A strategy document covering opportunity analysis, implementation plan and content guidelines, plus a page template specifying URL structure, title/meta templates, content outline and schema markup.

## Questions to settle first

Which keyword patterns are targeted? What data exists or can be acquired? How many pages are planned? How strong is the site's authority? Who ranks for these terms today? What is the technical stack?

## Related skills

**seo-audit** (auditing after launch) · **schema** (structured data) · **site-architecture** (hierarchy, URLs, internal linking) · **competitors** (comparison frameworks)
