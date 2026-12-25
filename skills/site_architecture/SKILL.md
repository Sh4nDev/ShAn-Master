---
name: site-architecture
description: Use to plan, map or restructure a website's page hierarchy, navigation, URL patterns and internal linking — sitemaps (visual, not XML), information architecture, breadcrumbs, what pages a site needs, how to organise them, choosing a builder, migrating, or adding a blog to an existing site. XML sitemaps and technical SEO belong to seo-audit; structured data to schema.
metadata:
  opencode/autoinvoke: true
  version: 2.1.0
---

# Site Architecture

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Plan structure so people can find things without thinking and search engines can understand what matters: hierarchy, navigation, URLs and internal links designed together, not one at a time.

## Context to gather

Check `.agents/product-marketing.md` before asking (older setups: `.claude/product-marketing.md`, or the legacy `product-marketing-context.md`), then fill gaps:

- **Business** — what the company does, who the primary audiences are, and the site's top three goals (conversions, SEO traffic, education, support)
- **Current state** — new build or restructure; if restructuring, what is broken (bounce, poor SEO, users unable to find things); URLs that must be preserved for redirects; current platform and whether changing it is on the table. Platform choice, adding a section to an existing site, and migration detail live in [references/platforms-and-migration.md](references/platforms-and-migration.md)
- **Site type** — SaaS marketing, content/blog, e-commerce, documentation, hybrid SaaS-plus-content, or small business/local
- **Inventory** — pages existing or planned, the most important ones by traffic, conversions or business value, and any planned expansions

## Starting points by site type

| Type | Typical depth | Key sections | URL shape |
|---|---|---|---|
| SaaS marketing | 2–3 levels | Home, Features, Pricing, Blog, Docs | `/features/name`, `/blog/slug` |
| Content / blog | 2–3 levels | Home, Blog, Categories, About | `/blog/slug`, `/category/slug` |
| E-commerce | 3–4 levels | Home, Categories, Products, Cart | `/category/subcategory/product` |
| Documentation | 3–4 levels | Home, Guides, API Reference | `/docs/section/page` |
| Hybrid SaaS + content | 3–4 levels | Home, Product, Blog, Resources, Docs | `/product/feature`, `/blog/slug` |
| Small business | 1–2 levels | Home, Services, About, Contact | `/services/name` |

Full hierarchy templates: [references/site-type-templates.md](references/site-type-templates.md).

## Designing the hierarchy

**Three-click guideline.** Important pages should be reachable within three clicks of the homepage. It is not a law, but critical pages buried four or more levels deep signal a structural problem.

**Flat versus deep.** Two levels suit small sites and portfolios — simple, but they do not scale. Three levels fit most SaaS and content sites, balancing depth against findability. Four or more suit e-commerce and large documentation sets, scaling well while risking buried content. Go as flat as clean navigation allows; a dropdown holding 20+ items is the cue to add a level.

Levels run L0 homepage (`/`), L1 primary sections (`/features`, `/blog`, `/pricing`), L2 section pages (`/features/analytics`, `/blog/seo-guide`), and L3+ detail pages (`/docs/api/authentication`).

Present hierarchies as an ASCII tree for quick drafts and text-only contexts:

```
Homepage (/)
├── Features (/features)
│   ├── Analytics (/features/analytics)
│   ├── Automation (/features/automation)
│   └── Integrations (/features/integrations)
├── Pricing (/pricing)
├── Blog (/blog)
│   ├── [Category: SEO] (/blog/category/seo)
│   └── [Category: CRO] (/blog/category/cro)
├── Resources (/resources)
│   ├── Case Studies (/resources/case-studies)
│   └── Templates (/resources/templates)
├── Docs (/docs)
│   ├── Getting Started (/docs/getting-started)
│   └── API Reference (/docs/api)
├── About (/about)
│   └── Careers (/about/careers)
└── Contact (/contact)
```

Switch to Mermaid when the audience needs a visual, relationships are complex, or navigation zones and linking patterns must be shown.

## Navigation

| Type | Job | Placement |
|---|---|---|
| Header nav | Primary navigation, always visible | Top of every page |
| Dropdowns | Group sub-pages under a parent | Expanding from header items |
| Footer nav | Secondary links, legal, sitemap | Bottom of every page |
| Sidebar nav | Movement within a section such as docs or blog | Left side of the section |
| Breadcrumbs | Current location in the hierarchy | Below header, above content |
| Contextual links | Related content and next steps | Inside page content |

Header rules: 4–7 primary items at most, since more invites decision paralysis; the CTA button sits rightmost ("Start Free Trial", "Get Started"); the logo links home from the left; items ordered by importance and traffic; mega menus capped at 3–4 columns.

Footer links group into columns — Product (Features, Pricing, Integrations, Changelog), Resources (Blog, Case Studies, Templates, Docs), Company (About, Careers, Contact, Press), Legal (Privacy, Terms, Security).

Breadcrumbs mirror the URL hierarchy, e.g. `Home > Features > Analytics` or `Home > Blog > SEO Category > Post Title`, with every segment clickable except the current page. Detailed patterns: [references/navigation-patterns.md](references/navigation-patterns.md).

## URL design

Principles: readable by humans (`/features/analytics`, not `/f/a123`); hyphens rather than underscores; path reflecting the hierarchy; one trailing-slash policy, enforced; lowercase always, with `/About` redirecting to `/about`; short but descriptive, so `/blog/landing-page-conversions` beats `/blog/how-to-improve-landing-page-conversion-rates`.

Patterns by page type: homepage `/`; features `/features/{name}`; pricing `/pricing`; blog posts `/blog/{slug}` and categories `/blog/category/{slug}`; case studies `/customers/{slug}`; documentation `/docs/{section}/{page}`; legal pages at root (`/privacy`, `/terms`); landing pages `/{slug}` or `/lp/{slug}`; comparisons `/compare/{competitor}` or `/vs/{competitor}`; integrations `/integrations/{name}`; templates `/templates/{slug}`.

Mistakes to avoid: dates in blog URLs (`/blog/2024/01/15/post-title` adds length, not value — use `/blog/post-title`); over-nesting such as `/products/category/subcategory/item/detail`; changing URLs without 301 redirects, which throws away backlink equity and breaks bookmarks; numeric IDs (`/product/12345`) instead of slugs; query parameters for content (`/blog?id=123`); and inconsistent parents, mixing `/features/analytics` with `/product/automation` — pick one.

Breadcrumb trails should track the URL path: `/features/analytics` gives Home > Features > Analytics, `/blog/seo-guide` gives Home > Blog > SEO Guide, `/docs/api/auth` gives Home > Docs > API > Authentication.

## Visual sitemaps in Mermaid

Use `graph TD` so hierarchy reads top-down, with subgraphs to annotate navigation zones:

```mermaid
graph TD
    HOME[Homepage] --> FEAT[Features]
    HOME --> PRICE[Pricing]
    HOME --> BLOG[Blog]
    HOME --> ABOUT[About]

    FEAT --> F1[Analytics]
    FEAT --> F2[Automation]
    FEAT --> F3[Integrations]

    BLOG --> B1[Post 1]
    BLOG --> B2[Post 2]
```

```mermaid
graph TD
    subgraph Header Nav
        HOME[Homepage]
        FEAT[Features]
        PRICE[Pricing]
        BLOG[Blog]
        CTA[Get Started]
    end

    subgraph Footer Nav
        ABOUT[About]
        CAREERS[Careers]
        CONTACT[Contact]
        PRIVACY[Privacy]
    end

    HOME --> FEAT
    HOME --> PRICE
    HOME --> BLOG
    HOME --> ABOUT

    FEAT --> F1[Analytics]
    FEAT --> F2[Automation]
```

More templates: [references/mermaid-templates.md](references/mermaid-templates.md).

## Internal linking

Link types: navigational (header, footer, sidebar movement between sections); contextual (related material inside text, e.g. "Learn more about [analytics](/features/analytics)"); hub-and-spoke (cluster content pointing at a pillar page); and cross-section (a feature page linking to a related case study).

Rules: no orphan pages — every page needs at least one inbound internal link; anchor text descriptive ("our analytics features", never "click here"); roughly 5–10 internal links per 1000 words as a guideline; important pages such as the homepage, key features and pricing linked most often; breadcrumbs everywhere as free internal links; related-content sections ("Related Posts", "You might also like") at page bottoms.

For content-heavy sites, organise around hubs:

```
Hub: /blog/seo-guide (comprehensive overview)
├── Spoke: /blog/keyword-research (links back to hub)
├── Spoke: /blog/on-page-seo (links back to hub)
├── Spoke: /blog/technical-seo (links back to hub)
└── Spoke: /blog/link-building (links back to hub)
```

Each spoke links back to the hub, the hub links to every spoke, and spokes link to each other where relevant.

Audit checklist: every page has an inbound internal link; no broken internal links; anchors descriptive rather than "click here" or "read more"; important pages hold the most inbound links; breadcrumbs on all pages; related-content links on blog posts; cross-section links joining features to case studies and blog to product pages.

## Deliverables

A complete architecture plan contains five pieces:

1. **Page hierarchy** as an ASCII tree with URLs at each node
2. **Visual sitemap** in Mermaid (`graph TD`, subgraphs for nav zones where helpful)
3. **URL map** — a table of page, URL, parent, nav location and priority, e.g. Homepage `/` in the header at high priority, Analytics `/features/analytics` under Features in the header dropdown at medium
4. **Navigation spec** — ordered header items with CTA, footer sections and links, sidebar nav if applicable, breadcrumb implementation notes
5. **Internal linking plan** — hub pages and spokes, cross-section opportunities, an orphan-page audit when restructuring, and recommended links per key page

## Questions and neighbours

Ask whether this is a new site or a restructure, the site type, how many pages exist or are planned, the five most important pages, which URLs must be preserved or redirected, and who the audiences are and what they are trying to accomplish.

Related skills: **content-strategy** for what to create and topic clusters, **programmatic-seo** for template pages at scale, **seo-audit** for technical SEO and indexation, **cro** for converting individual pages, **schema** for breadcrumb and navigation structured data, **competitors** for comparison-page frameworks and URL patterns, **launch** for go-live QA after a build or migration.
