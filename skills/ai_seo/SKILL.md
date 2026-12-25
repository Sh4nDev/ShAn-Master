---
name: ai-seo
description: Optimise content to be discovered, extracted, and cited by AI search and assistants — AI SEO, AEO, GEO, LLMO, AI Overviews, ChatGPT, Perplexity, Claude, Gemini, Copilot, llms.txt, OKF, agent-readable sites, WebMCP, listicle/comparison format shifts, LinkedIn for AEO, and how LLMs see a brand. For traditional technical/on-page audits see seo-audit; for structured data see schema.
metadata:
  opencode/autoinvoke: true
  version: 2.10.1
license: MIT
---

# Getting Cited by AI Answers

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Traditional SEO earns a ranking; this discipline earns a citation inside a generated answer from Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini, or Copilot.

## Which reference to open

Start with the core workflow below and pull a reference only when the question needs it. Read bundled files from the installed skill directory, never a remote repository URL in their place; if a file is missing, name it and proceed without claiming to have read it. For time-sensitive statistics or platform behaviour, check dates and weigh evidence in order: official platform documentation, controlled experiments, large observational datasets (often vendor research), practitioner case studies. Where documentation and observational data conflict, documentation governs eligibility and crawler controls, and the data becomes a hypothesis. Never turn a study percentage into a client forecast without matching engine, industry, language, market, and date.

| Question | Reference |
|---|---|
| Why can't an agent read our site — bot access, discovery files, HTML? | [Agent readiness](references/agent-readiness.md) |
| AI referrals look tiny — how to measure delayed visits, branded search, pipeline? | [AI attribution](references/ai-attribution.md) |
| AI states our price/features/limits wrongly — find and fix the source | [Answer accuracy](references/answer-accuracy.md) |
| Which vendor do Claude Code/Cursor pick on "deploy this"? Becoming the mid-task default | [Agent defaults](references/agent-defaults.md) |
| Cited but not shortlisted; can our buyer's guide help rivals; measuring recommendations | [Citations vs recommendations](references/citations-vs-recommendations.md) |
| Structuring definitions, comparisons, FAQs; self-contained answer blocks | [Content patterns](references/content-patterns.md) |
| Product pages vs docs vs local vs ecommerce; what to improve first | [Content types](references/content-types.md) |
| Engine changed cited formats; listicles/comparisons still worth it; shift vs noise | [Format volatility](references/format-volatility.md) |
| LinkedIn posts/articles/company page for citations | [LinkedIn citations](references/linkedin-ai-citations.md) |
| Other languages/countries; ChatGPT Shopping | [Multilingual and commerce](references/multilingual-and-commerce.md) |
| What goes in an OKF bundle; requirement or experiment? | [Open Knowledge Format](references/okf.md) |
| Which prompts to track, how often, multi-turn buying conversations | [Prompt portfolio](references/prompt-portfolio.md) |
| Where to start per engine; search vs training crawlers | [Platform ranking factors](references/platform-ranking-factors.md) |
| AI misdescribes positioning; third-party consensus for a use case | [Positioning and consensus](references/positioning-and-consensus.md) |
| Video title, captions, chapters, description for citations | [YouTube citations](references/youtube-ai-citations.md) |

## Context first

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, legacy `product-marketing-context.md`) before asking. Then establish: whether the brand already appears in AI answers and which queries matter; content types produced, domain/SEO strength, existing schema; goals (cited as source, AI Overview presence, beating named rivals, improving existing vs creating new); and the competitive picture — who gets cited instead, Wikipedia coverage, review-site presence.

## How the engines differ

| Platform | Mechanism | Source selection |
|---|---|---|
| Google AI Overviews | Summarises top-ranking pages | Strongly tied to traditional rankings |
| ChatGPT with search | Searches the web, cites sources | Wider range, not only top-ranked |
| Perplexity | Always cites with links | Authoritative, recent, well-structured |
| Gemini | Google assistant | Google index plus Knowledge Graph |
| Copilot | Bing-powered | Bing index plus authoritative sources |
| Claude | Brave Search when enabled | Training data plus Brave results |

Per-platform detail: [platform-ranking-factors.md](references/platform-ranking-factors.md). A well-structured page can be cited from page 2–3, since selection weighs quality, structure, and relevance — but strong organic rankings remain among the best predictors, so structure layers on SEO rather than replacing it.

Statistics drift; re-check before quoting, and distrust vendor numbers without source or date. Reference points: AI Overviews appeared on about 48% of BrightEdge-tracked queries (Feb 2026) and position-one desktop CTR fell about 58% when one was present (Ahrefs, Dec 2025) — both sample-specific, not traffic-loss forecasts. Adding statistics and citations lifted visibility roughly 30–40% in the original GEO study (Aggarwal et al., 2023).

## Google's stance vs everyone else

Google's [AI features guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) holds that SEO best practices remain relevant because its generative features rest on core ranking and quality systems. Explicitly: no special markup or files required for AI Overviews/AI Mode; do not chunk content for AI; do not write separate AI content (scaled-content-abuse risk); helpful, reliable, people-first content with normal E-E-A-T wins; no AI-specific Search Console reporting.

ChatGPT, Claude, Perplexity, and Copilot behave differently: they reward extractable passages, FAQs, comparison tables, and definition blocks; they parse `llms.txt`, structured pricing, and machine-readable files; they cite beyond top ranks, including Reddit, Wikipedia, and review sites in engine-specific mixes.

Practical consequence: structural patterns (40–60 word answer blocks, FAQ schema, comparison tables) materially help non-Google engines and do not hurt Google, being ordinary good organisation. For Google, optimise for people and core Search — E-E-A-T, original information, semantic HTML, clean indexability. For the others, layer on extractable structure and machine-readable files. Writing for people and organising for clarity satisfies both.

## Query fan-out

Google's AI features generate concurrent related queries and retrieve for each — "how to fix lawns" fans out to herbicides, chemical-free removal, weed prevention — then synthesise. So one page per keyword underperforms covering the full topical cluster; long-tail intent matters less than topical authority and semantic equivalence; a comprehensive parent-topic page with sub-questions is retrieved more often than narrow pages. When planning, brainstorm the 5–10 likely fan-out queries and cover them across the site, one owning page per fact family (matrix in [content-patterns.md](references/content-patterns.md)). ChatGPT fans out too, and its literal background queries can be extracted via DevTools ([format-volatility.md](references/format-volatility.md)); after 5.6 its fan-outs shifted from "best/vs/top" modifiers toward `site:` and "official" searches.

## Auditing current visibility

**Test key queries.** Run 10–20 important queries per platform, recording AI Overview presence, ChatGPT/Perplexity citation, whether you are cited, and which competitors are. Write prompts as people type them, across awareness stages: problem-aware ("How do I [problem]?"), solution-aware ("What is [category]?" / "Best [category] for [use case]"), product-aware ("[brand] vs [competitor]", "Is [brand] good for [use case]?"), most-aware ("[brand] pricing", "Does [brand] integrate with [tool]?"). Keep only prompts that could change revenue — a glossary citation rarely sells. Collapse wording variants of one intent into a core prompt and run each several times.

**Analyse citation patterns.** Where rivals are cited and you are not, compare extractability, authority signals (citations, stats, expert quotes), freshness, schema, and third-party presence (Wikipedia, Reddit, reviews). Turn findings into work: a wrong or vague AI statement means the page that should state that fact does not say it plainly — fix that page first; absence makes the cited sources your PR/review/directory target list.

**Extractability check per priority page:** clear definition in the first paragraph; self-contained answer blocks; statistics with sources; comparison tables for "X vs Y"; FAQ in natural language; schema (FAQ, HowTo, Article, Product); expert attribution; updated within 6 months; headings matching query phrasing; crawler policy matching discovery/training goals.

**Bot access.** Audit user agents by purpose — they are not interchangeable. Search discovery: `OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`, `meta-webindexer`, plus conventional crawlers feeding answer products. User-triggered retrieval: `ChatGPT-User`, `Claude-User`, `Perplexity-User`, `meta-externalfetcher` (verify current vendor handling). Potential training: `GPTBot`, `ClaudeBot`, `meta-externalagent`. `Google-Extended` controls certain Gemini training/grounding uses of already-crawled content and does not affect Search inclusion or ranking. Check each group plus WAF/CDN rules separately; allowing discovery while disallowing training is legitimate, and blocking training does not necessarily block citations. Full robots.txt guidance: [platform-ranking-factors.md](references/platform-ranking-factors.md).

## Three pillars

### 1. Structure — extractable

Engines extract passages, not pages, so every key claim should stand alone. Patterns: definition blocks ("What is X?"), step-by-step ("How to X"), comparison tables ("X vs Y"), pros/cons, FAQ blocks, statistic blocks with sources — templates in [content-patterns.md](references/content-patterns.md). Rules: lead each section with the direct answer; keep key passages 40–60 words; H2/H3 headings phrased like queries; tables over prose for comparisons; numbered lists over paragraphs for processes; one clear idea per paragraph.

### 2. Authority — citable

Princeton GEO research (KDD 2024, across Perplexity.ai) ranked nine methods: cite sources +40%, add statistics +37%, quotations +30%, authoritative tone +25%, clarity +20%, technical terms +18%, unique vocabulary +15%, fluency +15–30%, and keyword stuffing −10% (actively harmful). Fluency plus statistics was the best combination; low-ranking sites gained most, up to 115% with citations.

Apply it: specific numbers with sources, citing original research rather than summaries, dates on statistics, original data over aggregated; named authors with credentials, expert quotes with title and organisation, "According to [source]" framing, author bios; prominent "Last updated" dates, refreshes at least quarterly on competitive topics, current-year references, outdated material removed; E-E-A-T through first-hand experience, specific detail, transparent sourcing and methodology, clear author expertise.

### 3. Presence — where engines look

Engines cite your site and places discussing you in engine/category-specific proportions: one large dataset put company sites at about 57% of citations (ChatGPT 47%, Gemini 69%; Profound, July 2026), while shortlist recommendations lean on third-party consensus. Measure your category's mix before choosing channels ([citations-vs-recommendations.md](references/citations-vs-recommendations.md)).

Surfaces: Wikipedia (7.8% of ChatGPT citations in Profound Aug 2024–Jun 2025 data); Reddit (1.8% then, nearly wiped from ChatGPT by Aug 2026 retrieval changes, still retrieved elsewhere — see [agent-readiness.md](references/agent-readiness.md)); industry publications and guest posts; LinkedIn, heavily cited for professional queries but engine-dependent (ChatGPT favours posts over articles, Gemini barely cites it; front-load the target phrase since a post's first words become its slug — [linkedin-ai-citations.md](references/linkedin-ai-citations.md)); review sites (G2, Capterra, TrustRadius for B2B SaaS); YouTube (often cited by AI Overviews); podcasts (transcripts and show notes get crawled); Quora.

Actions: keep Wikipedia accurate; participate authentically on Reddit as one surface in a portfolio, never the whole strategy; earn roundup/comparison features; make every third-party profile (G2, Capterra, Gartner, Crunchbase, LinkedIn) use the same segment and positioning as your About page, because models look for consensus ([positioning-and-consensus.md](references/positioning-and-consensus.md)); publish YouTube for how-to queries — models read the text layer, not the video ([youtube-ai-citations.md](references/youtube-ai-citations.md)); guest on category podcasts; answer Quora with depth.

## Machine-readable files

Google does not require these; non-Google engines and autonomous buying agents reward them, and they do not harm Google. Agents increasingly evaluate tools for users and skip pricing locked in JavaScript or behind "contact sales". Audit first with [agent-readiness.md](references/agent-readiness.md): access/discovery/parseability checklist, free scoring tools (`npx is-agentic`, Frase's checker), Markdown content negotiation and `Link` headers, `llms-full.txt`, and the emerging agent-actionable layer (WebMCP).

Add to the site root:

**`/pricing.md` or `/pricing.txt`** — structured pricing, e.g. tiers with price, limits (100 emails/month, 1 user), and features; Pro at $29/month billed annually or $35 monthly with limits and features; Enterprise custom with contact. It matters because agents compare programmatically before a human visits, opaque pricing is filtered out, and markdown parses without rendering or login — the same principle as `robots.txt`, `llms.txt`, `AGENTS.md`. Use consistent units, specific limits, full tier contents (not only differences), keep it updated (stale beats absent in harm), and link it from sitemap and pricing page.

**`/llms.txt`** — a context file ([llmstxt.org](https://llmstxt.org)) summarising what the product does, who it serves, and linking key pages including pricing.

**`/okf/`** — Open Knowledge Format bundle (Google-backed, v0.1, [introduced June 2026](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)): cross-linked markdown with YAML frontmatter, agent-readable without scraping, built for data-team catalog metadata and repurposed for sites by Suganthan Mohanadasan. No confirmed AI-search ranking signal; treat as protocol-layer registration like early schema.org. Implementation and when to skip: [okf.md](references/okf.md).

**Schema:** `Article`/`BlogPosting` for posts, `HowTo` for steps, `FAQPage` for Q&A, `Product` for pricing/features/reviews, `ItemList` for comparisons, `Review`/`AggregateRating` for trust, `Organization` for entity recognition. No study isolates a schema lift on citations, so expect parsing help, not a fixed boost; Google calls it not required for generative search but recommended for SEO generally. Implementation: **schema** skill.

## Agentic experiences

Agents also visit sites directly — visually (screenshot), via DOM, and via the accessibility tree. So: render meaningful content without heavy JS (blank-until-frameworks-load reads as blank); semantic HTML (`main`, `nav`, `article`, `button`, heading hierarchy, `alt` text); clean accessibility tree with labelled controls and correct-or-absent ARIA; stable selectors and predictable layouts; visible pricing, specs, and contact details on public indexable pages, with changing facts dated ("4.7 on G2 as of October 2026"); proof as selectable text, not baked into images or widget scripts. Universal Commerce Protocol (UCP) is an emerging Google-referenced standard for agent commerce hooks — watch adoption. For ecommerce/local, Google emphasises Merchant Center feeds, Google Business Profile, and Business Agent where applicable.

## Which content gets cited

Format mix is volatile. Comparisons (~33%) and listicles (~10%) were long-standing top earners, but ChatGPT 5.6 (Aug 2026) demoted exploited formats — listicle citations −50.5%, comparison −32.1% — while `site:`/"official" retrieval surged toward primary sources. Strategy is now per-platform; comparisons still work on Google AIO/Gemini/Perplexity. Data and per-platform table: [format-volatility.md](references/format-volatility.md). Evergreen winners: original research/data, definitive guides, owned official pages (product, docs, pricing) with extractable structure. Underperformers: generic unstructured posts, thin/gated/PDF-only content, undated unattributed material.

Citation is not recommendation. Being consulted differs from making the shortlist, which is governed by web-wide consensus and largely independent of your own content. Self-promotional "best [category]" listicles can backfire: in one 100-query B2B study, 69% of AI Overview citations earned by such listicles appeared in answers recommending competitors. See [citations-vs-recommendations.md](references/citations-vs-recommendations.md) for the retrieved → cited → mentioned → recommended ladder.

## Monitoring

Track AI Overview presence (manual or Semrush/Ahrefs), brand citation rate, share of AI voice vs competitors (Peec AI, Otterly, ZipTie, Omnia), citation sentiment, recommendation rate, and source attribution including delayed branded/direct visits ([ai-attribution.md](references/ai-attribution.md)). Tools: Otterly AI (ChatGPT, Perplexity, AI Overviews), Peec AI (adds Gemini, Claude, Copilot+), ZipTie (mentions/sentiment), LLMrefs (keyword→visibility mapping), Profound/Ahrefs Brand Radar/Semrush (larger programmes), Omnia (broadest engine coverage).

DIY monthly: run your top 20 queries through ChatGPT, Perplexity, and Google; log cited-or-not, who was, and which page; track month over month. Answers are non-deterministic, so run each query 3–5 times per platform and track mention rate with sample size ("cited 3/5, n=5"), comparing rates, not single runs. Google offers no AI-specific Search Console reporting; standard Performance, Coverage, and Core Web Vitals remain the Google measures.

## What not to do

Do not write separate content "for AI" (scaled-content-abuse risk); do not chunk pages into AI-bait fragments — use normal headings and paragraphs; do not mass-produce thin AI variations for ranking; do not pursue inauthentic mentions — fabricated citations, invented awards, owned "independent" review sites, bulk Reddit/Wikipedia spam (fake reviews can also breach the FTC's 2024 reviews rule); do not treat all AI user agents as one control — decide discovery, retrieval, training, and grounding separately; do not hide content behind non-rendering JS; do not skip E-E-A-T fundamentals.

## By content type

SaaS product pages, blog, comparison/alternative pages, documentation, local/ecommerce tactics: [content-types.md](references/content-types.md).

## Common mistakes

Ignoring AI search (Overviews on roughly half of tracked queries in many industries, BrightEdge Feb 2026); treating AI SEO as separate from SEO; writing for AI rather than humans; no freshness signals; gating authoritative content; ignoring third-party presence; no structured data; keyword stuffing (−10% visibility, Princeton GEO); hiding pricing behind "contact sales" or JS; blocking discovery crawlers without checking purpose; generic claims without data ("We're the best" vs "customers see 3x improvement in [metric]"); not monitoring at least monthly.

## Tools and related skills

Registry tools: `semrush` (AI Overview tracking, keywords, gaps), `ahrefs` (backlinks, content explorer, Overview data), `gsc` (Search Console), `ga4` (AI referral traffic) — see the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

Related: **seo-audit**, **link-building**, **schema**, **content-strategy**, **competitors**, **programmatic-seo**, **copywriting**, **lead-magnets** (packaging an owned library as an installable agent skill).
