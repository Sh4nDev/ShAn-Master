---
name: schema
description: Use when someone wants schema markup or structured data added, fixed, or optimised on their site. Also when they mention "schema markup," "structured data," "JSON-LD," "rich snippets," "schema.org," "FAQ schema," "product schema," "review schema," "breadcrumb schema," "Google rich results," "knowledge panel," "star ratings in search," or "add structured data" — in short, whenever enhanced Google results are the goal. For broader SEO problems see seo-audit; for AI search optimisation see ai-seo.
metadata:
  opencode/autoinvoke: true
  version: 2.0.2
license: MIT
---

# Structured Data and Schema Markup

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The aim is schema.org markup that helps search engines understand a page well enough to show rich results for it.

## Before writing any markup

**Look for product marketing context first.** If `.agents/product-marketing.md` exists — or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` filename from older setups — read it before asking anything, and only ask about what it does not already cover or what is specific to this task.

Then establish three things:

1. **Page type** — what kind of page is this, what is its primary content, and which rich results are even possible?
2. **Current state** — is there schema already, is it erroring, and which rich results already appear?
3. **Goals** — which rich results are being targeted, and what are they worth to the business?

## Principles

### 1. Accuracy before everything
Markup must describe content that is really on the page. Never mark up content that does not exist, and update the markup when the content changes.

### 2. JSON-LD is the format
Google recommends JSON-LD; it is also the easiest format to implement and maintain. Place it in `<head>` or at the end of `<body>`.

### 3. Stay inside Google's guidelines
Use only markup Google supports, avoid spam tactics, and check the eligibility requirements for the feature you want.

### 4. Validate, then keep watching
Test before deploying, monitor Search Console afterwards, and fix errors promptly.

## The common types

| Type | Suits | Required properties |
|------|-------|---------------------|
| Organization | Company homepage/about | name, url |
| WebSite | Homepage/site identity | name, url |
| Article | Blog posts, news | headline, image, datePublished, author |
| Product | Product pages | name, image, offers |
| SoftwareApplication | SaaS/app pages | name, offers |
| FAQPage | FAQ content | mainEntity (Q&A array) |
| HowTo | Tutorials | name, step |
| BreadcrumbList | Any page with breadcrumbs | itemListElement |
| LocalBusiness | Local business pages | name, address |
| Event | Events, webinars | name, startDate, location |

Complete JSON-LD examples live in [references/schema-examples.md](references/schema-examples.md).

### Valid vocabulary is not the same as a live Google feature

A type can be perfectly valid Schema.org and still earn no Google search appearance. Before building markup for a requested appearance, check Google's current [supported structured data gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery).

- **FAQPage:** Google stopped showing FAQ rich results on May 7, 2026 and removed the feature's documentation in June. The old government/health-site exception no longer leads anywhere. See Google's [documentation updates](https://developers.google.com/search/updates).
- **HowTo:** Google retired HowTo rich results in September 2023. See the [retirement announcement](https://developers.google.com/search/blog/2023/08/howto-faq-changes).
- **WebSite / SearchAction:** the sitelinks search box was retired in November 2024, though `WebSite` still supports site names. See the [search box announcement](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).

These types can still describe matching visible content in Schema.org terms. Explain that distinction, ask which consumer actually needs the markup, and never recommend implementing it to chase a retired Google appearance. A missing retired-feature report, or the Rich Results Test detecting the type, does not mean the implementation is broken — and unrelated supported markup should not be removed over it.

## Quick reference by type

### Organization (company page)
Required: name, url. Recommended: logo, sameAs (social profiles), contactPoint.

### Article / BlogPosting
Required: headline, image, datePublished, author. Recommended: dateModified, publisher, description.

### Product
Required: name, image, offers (price plus availability). Recommended: sku, brand, aggregateRating, review.

### FAQPage
Required: mainEntity, an array of Question/Answer pairs. Treat it as optional semantic markup for visible FAQs, not as a route to Google FAQ rich results, and check the feature-support guidance above before offering code.

### BreadcrumbList
Required: itemListElement, an array carrying position, name, and item for each crumb.

## Several types on one page

Combine them under `@graph`:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    { "@type": "Organization", ... },
    { "@type": "WebSite", ... },
    { "@type": "BreadcrumbList", ... }
  ]
}
```

## Validation and testing

Tools:

- **Google Rich Results Test** — https://search.google.com/test/rich-results — tests Google's currently supported features, not every Schema.org type
- **Schema.org Validator** — https://validator.schema.org/
- **Search Console** — enhancement reports exist for supported features; retired types need not have one

The errors that come up again and again:

- **Missing required properties** — check Google's documentation for the required fields.
- **Invalid values** — dates must be ISO 8601, URLs fully qualified, enumerations exact.
- **Mismatch with the page** — the schema describes something the visible content does not.

## Implementing it, by stack

- **Static sites** — put JSON-LD directly in the HTML template, using includes or partials for reusable schema.
- **Dynamic sites (React, Next.js)** — a component renders the schema, server-side rendered for SEO, with the data serialised to JSON-LD.
- **CMS / WordPress** — plugins such as Yoast, Rank Math, or Schema Pro, theme modifications, or custom fields mapped into structured data.

## What to hand back

The full JSON-LD in a code block:

```json
{
  "@context": "https://schema.org",
  "@type": "..."
}
```

Plus a testing checklist:

- [ ] The requested Google appearance is currently supported, or a separate semantic consumer is identified
- [ ] Validates in the Schema.org Validator; supported Google features also pass the Rich Results Test
- [ ] Required-field errors resolved; recommended-field warnings reviewed
- [ ] Markup matches the visible page content
- [ ] Every required property is present

## Questions worth asking

1. What type of page is this?
2. Which rich results are you hoping for?
3. What data is available to populate the schema?
4. Is there existing schema on the page?
5. What is the tech stack?

## Related skills

- **seo-audit** — overall SEO, including reviewing schema
- **ai-seo** — AI search optimisation, which schema helps by making content understandable
- **programmatic-seo** — templated schema at scale
- **site-architecture** — breadcrumb structure and navigation schema planning
