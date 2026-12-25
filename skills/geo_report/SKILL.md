---
name: geo-report
description: Assemble every GEO audit into one client-ready report — composite readiness score, per-platform findings, and a prioritised action plan written for business owners, not developers.
metadata:
  opencode/autoinvoke: true
  version: "1.0.0"
  author: geo-seo-claude
  tags: [geo, report, client-deliverable, executive-summary, action-plan]
license: MIT
---

# Building the Client GEO Report

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this produces

One polished document a client or stakeholder can read without a translator. It gathers the outputs of the individual GEO audits, scores overall readiness, and converts technical findings into business consequences and prioritised actions. The audience is owners and marketing leaders, so jargon gets explained or dropped.

## Inputs to gather first

Run these audits (or reuse existing results), then collect their scores and findings:

- `geo-platform-optimizer` → GEO-PLATFORM-OPTIMIZATION.md
- `geo-schema` → GEO-SCHEMA-REPORT.md
- `geo-technical` → GEO-TECHNICAL-AUDIT.md
- `geo-content` → GEO-CONTENT-ANALYSIS.md
- Optional: `geo-llms-txt` for the llms.txt assessment
- Optional: `geo-brand-mentions` for brand-authority data

Then compute the composite score and write **GEO-CLIENT-REPORT.md** following the structure below.

---

## The GEO Readiness Score

| Component | Weight | Source |
|---|---|---|
| AI Platform Readiness | 25% | geo-platform-optimizer |
| Content Quality & E-E-A-T | 25% | geo-content |
| Technical Foundation | 20% | geo-technical |
| Schema & Structured Data | 15% | geo-schema |
| Brand Authority & Entity Presence | 15% | geo-platform-optimizer (entity signals) |

```
GEO Score = Platform×0.25 + Content×0.25 + Technical×0.20 + Schema×0.15 + Brand×0.15
```

Round to a whole number; cap at 100.

How to describe the result to the client:

| Range | Label | Meaning |
|---|---|---|
| 85-100 | Excellent | Well positioned for AI search; maintain and extend the advantage. |
| 70-84 | Good | Solid base; targeted fixes should yield clear visibility gains. |
| 55-69 | Moderate | Real gaps competitors may already be exploiting; a structured plan closes them. |
| 40-54 | Below Average | Serious barriers; without action the brand risks invisibility in AI answers. |
| 0-39 | Needs Attention | Critical issues; competitors are likely taking the AI traffic that should be yours. |

---

## Report structure

### 1. Executive summary

Exactly one paragraph, 4-6 sentences: what was analysed (domain, page count, date); the score with its tier ("XX/100, which places [brand] in the [label] tier"); the single most important finding, good or bad; the top three recommendations compressed into one sentence; and one sentence of business impact, e.g. "Addressing these recommendations could increase AI-driven traffic by an estimated XX%, representing approximately $X,XXX/month based on current traffic patterns."

Write like a consultant delivering conclusions — confident, direct, no hedging, no jargon.

### 2. Readiness score breakdown

Headline it prominently (`## GEO Readiness Score: XX/100 — [Label]`), then a table of component, score, weight and weighted contribution, ending with the overall.

### 3. AI visibility dashboard

One row per platform — Google AI Overviews, ChatGPT Web Search, Perplexity AI, Google Gemini, Bing Copilot — with readiness score, the key gap in one line, and the priority action in one line. Follow with a short explanation: these scores estimate how likely each platform is to cite the content, and anything under 50 signals significant barriers on that platform.

### 4. AI crawler access

Table of crawler, platform, status (Allowed/Blocked), impact and recommendation, covering Googlebot (Google Search + AIO, Critical), GPTBot (ChatGPT/OpenAI, High), Bingbot (Bing + Copilot + ChatGPT, High), PerplexityBot (Medium), Google-Extended (Gemini training, Medium), ClaudeBot (Medium) and Applebot-Extended (Apple Intelligence, Medium).

Explain it plainly: blocking AI crawlers is like closing the shop during business hours — a crawler that cannot enter cannot cite you. Recommend allowing all major AI crawlers unless there is a specific data-licensing concern.

### 5. Brand authority

Table of presence, status and visibility impact across Wikipedia (Very High — the strongest entity-recognition signal for ChatGPT), Wikidata (High — machine-readable entity data), LinkedIn (High — a Bing Copilot and ChatGPT signal), YouTube (Very High — YouTube mentions are the strongest single measured AI-visibility signal, r=0.737 across 75K brands, Ahrefs Jul 2026), Reddit (Medium — shapes what models say; its direct citation share collapsed from ~60% to ~10% in Sept 2025, 5WPR May 2026), Google Knowledge Panel (High — Gemini entity recognition), Crunchbase (Medium — entity validation) and GitHub (Medium — tech-brand signal).

Frame it for the client: AI platforms cross-check a brand across authoritative sources, and every accurate, consistent presence raises the chance of citation.

### 6. Citability analysis

**Five most citable pages:** URL, why each works (structure, depth, E-E-A-T signals), and one improvement that would strengthen it further.

**Five least citable pages:** URL, why citation is unlikely (thin content, weak structure, missing signals), and a concrete rewrite or restructure recommendation.

Business framing: the strong pages are the best candidates for AI answers; fixing the weakest five is the highest-ROI content spend available.

### 7. Technical health

Business-language table — area, status, impact — for Core Web Vitals, server-side rendering, mobile optimisation, security (HTTPS + headers), page speed and IndexNow. If rendering is client-side or partial, call it out prominently: AI crawlers then see an empty page, which is the single most damaging technical issue for AI visibility, and until it is fixed most platforms cannot cite the content at all.

### 8. Schema and structured data

Table of schema type, presence, status and value: Organization (Critical — unambiguous entity data), Article + Author (High — E-E-A-T presentation and rich results), sameAs entity links with a count (Critical — cross-platform consistency), any business-specific type (rich-result eligibility), WebSite + SearchAction (Medium — sitelinks), BreadcrumbList (Low-Medium — navigation context).

Frame honestly: schema earns rich results and entity clarity; it does not lift AI citations by itself. A controlled Ahrefs study (1,885 pages, May 2026) measured ChatGPT +2.2%, AI Mode +2.4% and AIO -4.6% — all within noise. Where schemas are missing, note that ready-to-use code sits in the technical appendix for the client's developers.

### 9. llms.txt status

Table for `/llms.txt` and `/llms-full.txt`: status and recommendation. Head the section as hygiene, not visibility. Explain: llms.txt states canonical business facts and key pages in one place — a 30-minute hedge against AI systems inventing your pricing, locations or founding date, not a visibility play. Google said officially in 2026 that no new machine-readable files are needed to appear in generative AI search, and independent studies (Zyppy, Jun 2026; SE Ranking, Nov 2025) found no citation benefit. Cheap insurance, nothing more.

### 10. Prioritised action plan

The heart of the report. Actions grouped by horizon, each table giving action, impact, effort and platforms affected.

**Every action, in all three tables, needs a falsifiability block** directly beneath its entry — without one it is opinion, not a finding:

- **Observation:** the audit evidence behind it (a score, URL or measurement).
- **Failure check:** how we would know the fix failed — a measurable test with a timeframe.
- **Leading indicator:** the earliest signal of success, before citation metrics move.

Worked example:

| # | Action | Impact | Effort | Platforms Affected |
|---|---|---|---|---|
| 1 | Register Bing Webmaster Tools, submit sitemap, enable IndexNow | High | 2-3 hours | ChatGPT, Copilot |

- **Observation:** ChatGPT readiness scored 22/100; `site:example.com` on Bing returned 3 of 40 key pages, and 87% of ChatGPT citations match Bing results, so Bing indexation is the hard gate.
- **Failure check:** 30 days after setup, Bing still indexes under 50% of key pages, or citation tests across 10 target queries show zero brand URLs in ChatGPT — then the problem is crawlability/rendering, not indexation, and it escalates to the technical audit.
- **Leading indicator:** Bing WMT index-coverage count rising week over week within the first two weeks, ahead of any citation movement.

**Quick Wins (this week)** — under 4 hours for one person: unblocking AI crawlers in robots.txt, adding publication dates, adding author bylines with credentials, fixing broken meta descriptions, adding sameAs to existing Organization schema, creating llms.txt.

**Medium-Term (this month)** — 1-5 days: restructuring the top 10 pages with question headings and direct answers, implementing comprehensive Schema.org markup, building author pages with credentials and sameAs links, optimising Core Web Vitals, configuring Bing Webmaster Tools, implementing IndexNow.

**Strategic (this quarter)** — weeks to months of ongoing investment: Wikipedia/Wikidata entity presence, an active Reddit engagement strategy, YouTube content aligned to search queries, server-side rendering if currently client-rendered, topical-authority content, an original-research publication programme.

Close with an **estimated impact** paragraph: points the quick wins alone could add, the score full implementation could reach, and the monthly organic value at current traffic and conversion rates. Keep estimates conservative and ground the money figure in current organic traffic value (analytics if available, industry benchmarks otherwise), AI search's projected 25-40% share of organic discovery by end of 2026, and the observed correlation that a 10-point GEO improvement tracks with roughly 15-25% more AI citations.

### 11. Competitor comparison (when competitor URLs were supplied)

Table of overall GEO score, Google AIO / ChatGPT / Perplexity readiness, schema coverage, Wikipedia presence, Reddit authority and SSR status for the brand and each competitor, followed by "Where You Lead" and "Where You Trail" with gap-closing actions.

### 12. Appendix

- **Methodology:** pages analysed, platforms assessed (Google AI Overviews, ChatGPT, Perplexity AI, Google Gemini, Bing Copilot), technical checks (headers, robots.txt, HTML source, structured-data validation), E-E-A-T assessment per Google's December 2025 Quality Rater Guidelines, JSON-LD/Schema.org validation, analysis date.
- **Data sources:** Google Search Quality Rater Guidelines (Dec 2025), the Schema.org type hierarchy, AI-search citation studies (Zyppy, Authoritas and others, 2025-2026), Core Web Vitals thresholds (web.dev, 2026), official per-platform crawler documentation.
- **Glossary:** GEO (Generative Engine Optimization), AIO (AI Overviews), E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness), SSR (Server-Side Rendering), CWV (Core Web Vitals), LCP (Largest Contentful Paint), INP (Interaction to Next Paint, replaced FID in March 2024), CLS (Cumulative Layout Shift), JSON-LD, sameAs, IndexNow, llms.txt, YMYL (Your Money or Your Life), SERP, and topical authority — each defined in one line.

---

## Style rules

**Formatting:** clean markdown; tables for data, bullets for recommendations, bold for key terms; one blank line between sections; horizontal rules between major sections; absolute URLs only.

**Tone:** professional but accessible, confident and direct, every finding tied to an action and a business outcome. Avoid unexplained jargon, hedging, passive voice and piled-up caveats. Prefer "Your site does/does not…", "We recommend…", "This impacts…".

**Money framing:** connect fixes to value where the data allows — for example, lifting Google AIO readiness from 35 to 70 could raise AI Overview presence by an estimated 50%, worth roughly 2,000 extra monthly visitors at current volumes; server-side rendering opens ChatGPT, Perplexity and others, an audience competitors may already reach; Schema.org work (8-16 developer hours) buys rich-result eligibility and entity clarity, and — per the Ahrefs controlled test — should be sold as SERP real estate, not citation lift. State assumptions, stay conservative, never guarantee results.

## Output standard

**GEO-CLIENT-REPORT.md**, filled with real audit data: 3,000-6,000 words (40-80 pages of detail), sendable without editing, self-contained with no dangling references to other files, and clean enough to print and present.
