---
name: geo-technical
description: Technical audit across eight categories — crawlability, indexability, security, URLs, mobile, Core Web Vitals, server-side rendering and page speed — with the GEO-critical checks for AI crawler access and SSR.
metadata:
  opencode/autoinvoke: true
  version: "1.0.0"
  author: geo-seo-claude
  tags: [geo, technical-seo, core-web-vitals, ssr, crawlability, security, performance]
license: MIT
---

# Technical Audit for Search and AI Citation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Why technique comes first

A site that cannot be crawled or indexed cannot be cited, by search engines or by AI platforms. This audit scores eight areas of technical health out of 100, with extra weight on the two things GEO depends on most: **server-side rendering**, because AI crawlers do not run JavaScript, and **AI crawler access**, because many sites block those crawlers in robots.txt without realising.

## Running it

Take the homepage plus 2-3 key inner pages. Fetch each with curl or WebFetch so you see raw HTML and HTTP headers, work through the eight categories, score each against its rubric, and write **GEO-TECHNICAL-AUDIT.md**.

---

## 1. Crawlability — 15 points

**robots.txt.** Fetch `https://[domain]/robots.txt`. Check syntax (`User-agent`, `Allow`, `Disallow`), and hunt for the classic errors: a missing User-agent line, wildcards swallowing important paths, `Disallow: /` shutting the whole site. Confirm the sitemap is declared: `Sitemap: https://[domain]/sitemap.xml`.

**AI crawler access (critical).** Look for directives aimed at GPTBot (ChatGPT/OpenAI), Google-Extended (Gemini training), Googlebot (Search + AI Overviews), bingbot (Bing Copilot, and ChatGPT via Bing), PerplexityBot, ClaudeBot, Amazonbot (Alexa), CCBot (Common Crawl), FacebookExternalHit (Meta AI), Bytespider (TikTok/ByteDance) and Applebot-Extended (Apple Intelligence). Score it: all major AI crawlers allowed = 5; some blocked but Googlebot and Bingbot allowed = 3; GPTBot or PerplexityBot blocked = 1; Googlebot blocked = 0, which is fatal.

One nuance worth stating in the report: blocking Google-Extended does not block Googlebot. It only governs AI training use, though it may reduce AI Overview presence. Recommend allowing it unless there is a specific data-licensing concern.

**Sitemaps.** Fetch the declared sitemap (or try `/sitemap.xml`, `/sitemap_index.xml`). Validate the XML, check `<lastmod>` dates exist and are honest, count URLs against the expected number of indexable pages, look for a sitemap index on large sites (50,000 URLs maximum per file), and sample-check that listed URLs return 200.

**Depth.** Homepage is depth 0; important pages should sit within **3 clicks**. Anything at depth 4+ gets far less crawl budget and is cited less. Check that key content is linked from the homepage or main navigation.

**Accidental noindex.** Look for `<meta name="robots" content="noindex">` and `X-Robots-Tag: noindex` on pages that should be indexed — paginated, category and key landing pages are the usual victims.

| Check | Points |
|---|---|
| robots.txt valid and complete | 3 |
| AI crawlers allowed | 5 |
| XML sitemap present and valid | 3 |
| Crawl depth within 3 clicks | 2 |
| No erroneous noindex | 2 |

## 2. Indexability — 12 points

**Canonicals.** Every indexable page needs `<link rel="canonical" href="...">`, self-referencing on the authoritative version. Flag conflicts between HTML and HTTP-header canonicals, and chains (A→B→C should be A→C).

**Duplicates.** www and non-www should both resolve with one redirecting; HTTP must redirect to HTTPS; pick one trailing-slash pattern and redirect the other; watch parameter variants like `?sort=price` minting duplicate pages.

**Pagination.** `rel="next"`/`rel="prev"` still matter to Bing even though Google has ignored them since 2019. Prefer canonicalising paginated pages to a view-all or first page, and never noindex paginated pages that hold unique content.

**Hreflang** (international sites). Check `<link rel="alternate" hreflang="xx">` tags for reciprocity (A points to B, B points back), an x-default fallback, and valid ISO 639-1 / ISO 3166-1 codes.

**Index bloat.** Estimate indexed pages from the sitemap count and a `site:domain.com` check, then compare with the number of genuinely valuable pages. A big surplus means thin, duplicate or parameter pages are flooding the index.

Scoring: canonicals 3, no duplicate issues 3, pagination 2, hreflang 2, no bloat 2.

## 3. Security — 10 points

HTTPS everywhere, HTTP 301-redirecting to it, no mixed content, and a valid, unexpired certificate. Then check response headers:

| Header | Expected value | Job |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS |
| `Content-Security-Policy` | A sensible policy | Blocks XSS |
| `X-Content-Type-Options` | `nosniff` | Stops MIME sniffing |
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Stops clickjacking |
| `Referrer-Policy` | `strict-origin-when-cross-origin` or stricter | Controls referrer leakage |
| `Permissions-Policy` | Sensible restrictions | Governs browser features |

Scoring: HTTPS with valid cert 4, HSTS 2, and 1 each for X-Content-Type-Options, X-Frame-Options, Referrer-Policy and CSP.

## 4. URL structure — 8 points

URLs should read like `/blog/seo-guide`, not `/blog?id=12345`: no session IDs, lowercase only, hyphens between words rather than underscores, no special characters or encoded spaces. Paths should mirror the site architecture (`/category/subcategory/page`) without needless depth, in one consistent pattern. Redirects: no chains (one hop maximum, A straight to C), no loops, and 301 for permanent moves rather than 302 unless the move is genuinely temporary. Parameters must not spawn duplicate indexable pages — handle them with canonicals or robots.txt Disallow, and configure parameter handling in Google Search Console and Bing Webmaster Tools.

Scoring: 2 each for clean URLs, logical hierarchy, no redirect chains, parameter handling.

## 5. Mobile — 10 points

Since **July 2024** Google crawls every site with mobile Googlebot only; there is no desktop crawl to fall back on. A site that fails on mobile fails for Google, full stop.

Check the viewport tag (`<meta name="viewport" content="width=device-width, initial-scale=1">`), no horizontal scrolling, no fixed layouts wider than the screen. Tap targets at least 48x48 CSS pixels with 8px between them, navigation usable by thumb. Base font at least 16px, nothing needing pinch-zoom, contrast meeting WCAG AA (4.5:1 normal text, 3:1 large). Content parity: everything on desktop must exist on mobile — beware "read more" toggles hiding text (Google has improved at expanding these since 2025, but parity is still the safe standard) — and media must load.

Scoring: viewport 3, responsive layout 3, tap targets 2, legible fonts 2.

## 6. Core Web Vitals — 15 points

Judged at the **75th percentile** of real-user (field) data; lab data helps debugging but field data drives the ranking signal.

| Metric | Good | Needs work | Poor |
|---|---|---|---|
| LCP (Largest Contentful Paint) | < 2.5s | 2.5-4.0s | > 4.0s |
| INP (Interaction to Next Paint) | < 200ms | 200-500ms | > 500ms |
| CLS (Cumulative Layout Shift) | < 0.1 | 0.1-0.25 | > 0.25 |

INP replaced FID in March 2024 and measures all interactions, not just the first.

Without CrUX data, estimate from the page itself. For LCP, examine the largest above-fold element — image size and format, web-font loading, server response time. For INP, look for heavy JavaScript, long tasks over 50ms and third-party scripts. For CLS, look for images without width/height, content injected above the fold, and font swap shifts (FOUT/FOIT).

Standard fixes — LCP: WebP/AVIF hero images at the right size, preloaded with `<link rel="preload">`; TTFB under 800ms; no render-blocking CSS/JS; preconnect to critical third parties. INP: break long tasks into chunks with `requestIdleCallback` or `scheduler.yield()`; trim third-party JS; `content-visibility: auto` for off-screen blocks; debounce and throttle handlers. CLS: width and height on every image and video; reserve space for ads and embeds with `aspect-ratio`; `font-display: swap` with size-adjusted fallbacks; never insert content above what is already rendered.

Scoring: 5 each for LCP < 2.5s, INP < 200ms, CLS < 0.1.

## 7. Server-side rendering — 15 points, GEO-critical

GPTBot, PerplexityBot, ClaudeBot and their peers **do not execute JavaScript**. They parse the raw HTML they fetch. A page rendered client-side by React, Vue or Angular therefore presents as an empty shell, and there is nothing to cite. Even Googlebot, which does render, queues JS pages separately and can take days or weeks to index them.

Detection is simple: `curl -s [URL]`, then compare against the rendered DOM. If headings, paragraphs, product details or article text are missing from the curl output, the site depends on client rendering. Check specifically for main content, H1-H3 headings, navigation, JSON-LD structured data, title/description/canonical/OG meta tags, and internal links — all should be in the raw HTML.

Remedies by stack: React → Next.js or Remix (SSR/SSG) or Gatsby (SSG); Vue → Nuxt.js; Angular → Angular Universal; Svelte → SvelteKit; anything else → a prerendering service such as Prerender.io or Rendertron.

Scoring: main content in raw HTML 8, meta tags and structured data in raw HTML 4, internal links in raw HTML 3. In narrative terms: fully server-rendered 15, main content rendered with some JS-only elements 10, critical content JS-dependent 5, empty body 0.

## 8. Page speed and server — 15 points

**TTFB** under **800ms**, ideally under 200ms; measure with `curl -o /dev/null -s -w 'TTFB: %{time_starttransfer}s\n' [URL]`. Slow TTFB points at server location, caching, database queries or a missing CDN.

**Weight and compression:** total page under **2MB** (critical pages under 1MB); gzip or brotli on; CSS/JS minified; watch unused CSS/JS, which can exceed half the downloaded bytes.

**Images:** WebP or AVIF over JPEG/PNG, sized to their display dimensions, `loading="lazy"` below the fold, explicit width/height to protect CLS — and never lazy-load above-fold images, which sabotages LCP.

**JavaScript:** code-split per page; bundles over 200KB compressed deserve a warning, over 500KB are critical; third-party scripts `async` or `defer`; nothing render-blocking in `<head>`.

**Caching:** long-lived `Cache-Control` on static assets (`max-age=31536000`, one year, with content-hashed filenames); HTML on short cache or `no-cache` with `ETag`/`Last-Modified` validation.

**CDN:** check whether assets come from a CDN domain or carry its headers — `CF-Ray` (Cloudflare), `X-Cache` (AWS CloudFront), `X-Served-By` (Fastly). Essential for a global audience.

Scoring: TTFB 3, page weight 2, images 3, JS bundles 2, compression 2, cache headers 2, CDN 1.

---

## IndexNow

An open protocol for instantly notifying search engines when content is created, updated or deleted. Bing, Yandex, Seznam and Naver support it; Google does not, though it monitors the protocol. It matters for GEO because ChatGPT and Bing Copilot both sit on Bing's index — faster Bing indexing means faster AI visibility on two major platforms. Check for a key file such as `https://[domain]/.well-known/indexnow-key.txt` or a CMS plugin (WordPress has an IndexNow plugin; many modern platforms support it natively), and recommend adding it where absent.

## Totals and interpretation

| Category | Max | Role |
|---|---|---|
| Crawlability | 15 | Core foundation |
| Indexability | 12 | Core foundation |
| Security | 10 | Trust signal |
| URL Structure | 8 | Crawl efficiency |
| Mobile Optimization | 10 | Google requirement |
| Core Web Vitals | 15 | Ranking signal |
| Server-Side Rendering | 15 | GEO critical |
| Page Speed & Server | 15 | Performance |
| **Total** | **100** | |

90-100 excellent; 70-89 good, minor issues on a solid base; 50-69 needs work, technical debt is costing visibility; 30-49 poor, major blockers; 0-29 critical failures needing immediate attention.

## Deliverable: `GEO-TECHNICAL-AUDIT.md`

```markdown
# GEO Technical SEO Audit — [Domain]
Date: [Date]

## Technical Score: XX/100

## Score Breakdown
| Category | Score | Status |
|---|---|---|
| Crawlability | XX/15 | Pass/Warn/Fail |
| Indexability | XX/12 | Pass/Warn/Fail |
| Security | XX/10 | Pass/Warn/Fail |
| URL Structure | XX/8 | Pass/Warn/Fail |
| Mobile Optimization | XX/10 | Pass/Warn/Fail |
| Core Web Vitals | XX/15 | Pass/Warn/Fail |
| Server-Side Rendering | XX/15 | Pass/Warn/Fail |
| Page Speed & Server | XX/15 | Pass/Warn/Fail |

Status: Pass = 80%+ of category points, Warn = 50-79%, Fail = <50%

## AI Crawler Access
| Crawler | User-Agent | Status | Recommendation |
|---|---|---|---|
| GPTBot | GPTBot | Allowed/Blocked | [Action] |
| Googlebot | Googlebot | Allowed/Blocked | [Action] |
[Continue for all AI crawlers]

## Critical Issues (fix immediately)
[With specific page URLs and what is wrong]

## Warnings (fix this month)
## Recommendations (optimize this quarter)
## Detailed Findings
[Per-category breakdown with evidence]
```
