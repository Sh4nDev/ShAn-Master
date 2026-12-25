---
name: geo-crawlers
description: Map which AI crawlers can reach a site by auditing robots.txt, meta tags and HTTP headers, then recommend allow/block settings that maximise AI visibility without giving up control.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - Write
license: MIT
metadata:
  opencode/autoinvoke: true
---

# Auditing AI Crawler Access

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

> **Scope:** this file is about crawler access through robots.txt, meta tags and headers. Two neighbouring jobs live in the sibling **geo-ai-index-access** skill: auditing preview controls (`nosnippet`, legacy `max-snippet` — rated a 9.2/10 GEO factor in a Zyppy meta-analysis, Jun 2026), and Bing indexation plus IndexNow setup, which matters because ChatGPT citations overwhelmingly track Bing results (87% match). Come here for the allow/block map; go there for those.

## Why this comes first

Before content quality matters, the bots that feed AI answers have to be allowed in. A blocked crawler means the page cannot surface in that product's responses at all, however good it is. Access is the floor everything else stands on.

It is also commonly broken by accident. An Originality.ai study in 2025 found more than 35% of the top 1,000 sites blocking at least one major AI crawler, and 5-10% blocking all of them — usually inherited from older, aggressive robots.txt rules rather than a deliberate decision. Nothing makes a site disappear from AI search faster.

---

## The crawlers, tier by tier

### Tier 1 — the AI search surfaces (allow)

These feed products where people actively ask questions. Blocking one removes you from that answer surface.

**GPTBot** (OpenAI) — `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.2; +https://openai.com/gptbot)`. Fetches pages for ChatGPT browsing, plugins and search; what it reads may also improve OpenAI's models. Block it and the content is absent from ChatGPT Search and from user-requested browsing. With ChatGPT past 300M weekly users in 2025, this is the single most consequential allow decision.

**OAI-SearchBot** (OpenAI) — `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; OAI-SearchBot/1.0; +https://docs.openai.com/bots/overview)`. Exists purely for ChatGPT search; unlike GPTBot, its fetches are not used for training. Blocking it keeps you out of ChatGPT search even if GPTBot is welcome. Search-only means there is no training trade-off to weigh — allow.

**ChatGPT-User** (OpenAI) — `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ChatGPT-User/1.0; +https://openai.com/bot)`. Acts when a person explicitly asks ChatGPT to open a URL, effectively browsing on their behalf. Blocking it turns away users who are already trying to read you.

**ClaudeBot** (Anthropic) — `ClaudeBot/1.0; +https://www.anthropic.com/claude-bot`. Supplies Claude's web search, citations and URL analysis. Block it and Claude can neither find nor open your pages.

**PerplexityBot** (Perplexity AI) — `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)`. Powers Perplexity's sourced answers. Because Perplexity always shows source links, it is among the best referral sources in AI search — high value for publishers and businesses alike.

### Tier 2 — the wider AI ecosystem (allow)

Large platforms where presence compounds reach.

**Google-Extended** (Google) governs whether Google may use your content for Gemini training and AI Overviews improvement. Crucially, blocking it does **not** touch ordinary Google Search ranking or inclusion — that is Googlebot's domain. Your pages can still appear in AI Overviews via normal indexing. The protection bought by blocking is slight and the presence lost is real; only a principled objection to training use argues for blocking.

**GoogleOther** (Google) handles miscellaneous non-ranking work: research, one-off crawls, AI data collection. Blocking barely affects search, but may keep you out of experimental AI features. Low risk to allow.

**Applebot-Extended** (Apple) feeds Apple Intelligence, Siri improvements and Apple's AI products, separately from plain Applebot (Siri search and Spotlight Suggestions). Blocking leaves Siri/Spotlight untouched but opts out of Apple Intelligence across 2B+ active devices.

**Amazonbot** (Amazon) — `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/600.2.5 (KHTML, like Gecko) Version/8.0.2 Safari/600.2.5 (compatible; Amazonbot/0.1; +https://developer.amazon.com/support/amazonbot)`. Indexes for Alexa answers and Amazon's AI features; relevant to voice search, lower priority than Tier 1, no real downside.

**FacebookBot** (Meta) serves Meta AI across Facebook, Instagram, WhatsApp and the Meta AI assistant — apps with 3B+ combined users. Link previews use a different crawler and are unaffected either way.

### Tier 3 — training only (decide by strategy)

Blocking these costs no search visibility; the question is purely whether you want your content in training corpora.

**CCBot** (Common Crawl, nonprofit) — `CCBot/2.0 (https://commoncrawl.org/faq/)`. Builds the Common Crawl dataset that many labs (Google, Meta, Stability AI among them) train on. Allow for long-term training presence, block for control; live AI search is unaffected.

**anthropic-ai** (Anthropic) covers safety research and Claude training, distinct from ClaudeBot's live features. Same logic as CCBot.

**Bytespider** (ByteDance) feeds TikTok AI features and Doubao. Aggressive crawling is widely reported and the visibility payoff for Western-market sites is minimal — block, unless Chinese/Asian markets are a target, in which case allow.

**cohere-ai** (Cohere) is training-only for Cohere's enterprise models and Coral. Low priority; follow your general stance on training data.

### Summary matrix

| Crawler | Tier | Call | Why |
|---|---|---|---|
| GPTBot | 1 | **Allow** | ChatGPT Search, 300M+ users |
| OAI-SearchBot | 1 | **Allow** | Search only, no training use |
| ChatGPT-User | 1 | **Allow** | User-initiated browsing |
| ClaudeBot | 1 | **Allow** | Claude search and analysis |
| PerplexityBot | 1 | **Allow** | Strong referral traffic |
| Google-Extended | 2 | **Allow** | Gemini features; no rank impact |
| GoogleOther | 2 | **Allow** | Google AI research |
| Applebot-Extended | 2 | **Allow** | Apple Intelligence, 2B+ devices |
| Amazonbot | 2 | **Allow** | Alexa and Amazon AI |
| FacebookBot | 2 | **Allow** | Meta AI, 3B+ app users |
| CCBot | 3 | Context | Training data only |
| anthropic-ai | 3 | Context | Training data only |
| Bytespider | 3 | **Block** | Aggressive, low benefit |
| cohere-ai | 3 | Context | Training data only |

### robots.txt for maximum visibility

```
# AI Crawlers - ALLOWED for AI search visibility
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: anthropic-ai
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: GoogleOther
Allow: /

User-agent: Applebot-Extended
Allow: /

User-agent: Amazonbot
Allow: /

User-agent: FacebookBot
Allow: /

# AI Crawlers - BLOCKED (aggressive/low value)
User-agent: Bytespider
Disallow: /

User-agent: CCBot
Disallow: /
```

---

## Three 2026 complications

robots.txt is no longer the whole story.

**User-triggered fetchers ignore robots.txt, deliberately.** When a person asks an assistant to read a specific URL, that fetch counts as the user's own request, not a crawl. Google documents this for its user-triggered fetchers, including **Google-Agent** and the **NotebookLM** fetcher; OpenAI's **ChatGPT-User** behaves the same. Two consequences: a robots.txt block will not reliably stop single-URL reads (real enforcement needs auth or a paywall at the server), and seeing these agents in logs is not indexation — it does not put content into AI Overviews or ChatGPT Search. Never report it as a visibility win; Tier 1 still controls that.

**Web Bot Auth (RFC 9421) signs crawler identity.** User-agent strings are trivial to spoof, and spoofed "GPTBot" traffic is common in logs. The Cloudflare-led Web Bot Auth proposal, built on HTTP Message Signatures, lets genuine crawlers sign requests so servers verify identity cryptographically instead of trusting UA strings and IP lists. Where a CDN/WAF supports signature checks, prefer them; when a client claims "we block AI bots", establish whether enforcement is UA-based (bypassable) or signature/IP-based before accepting the claim.

**RSL 1.0 adds machine-readable licensing.** Really Simple Licensing 1.0 (RSL Collective; official spec Dec 2025; steering members include Yahoo, Ziff Davis and O'Reilly) extends robots.txt with a `License:` directive pointing at an XML licence, with AI usage categories `ai-all`, `ai-input` and `ai-index`. A publisher can thus permit search indexing while refusing AI search use, or demand pay-per-crawl / pay-per-inference terms. Flag the caveat: it is a published standard with publisher momentum, but enforcement by major AI crawlers is not confirmed at scale. Treat it as a licensing stance, not a lock — and for visibility-first clients it is usually out of scope entirely.

---

## Audit procedure

1. **robots.txt.** Fetch `[domain]/robots.txt` with WebFetch and parse every User-agent block with its Allow/Disallow rules. For each crawler above, check for a dedicated block, then for a wildcard `User-agent: *` block, and classify effective access as Allowed, Blocked or Not Mentioned (inheriting wildcard rules). Note `Crawl-delay` values that could slow AI crawlers, and whether `Sitemap` directives exist for discovery.
2. **Meta tags.** On 5-10 key pages, inspect the HTML for `<meta name="robots" content="noindex">` (blocks everything), `nofollow` (no link following), the emerging `noai` and `noimageai`, and bot-specific tags such as `<meta name="GPTBot" content="noindex">`. Record page-level overrides of robots.txt.
3. **HTTP headers.** On the same sample, check `X-Robots-Tag` for `noindex`, `noai`, `noimageai` and bot-specific forms like `X-Robots-Tag: GPTBot: noindex`. Headers outrank meta tags and also cover non-HTML resources.
4. **AI-specific files.** Look for `/llms.txt`, `/.well-known/ai-plugin.json` and `/ai.txt`; record presence and quality of each.
5. **JavaScript dependence.** Determine whether the site is an SPA or heavily JS-rendered. GPTBot, ClaudeBot and PerplexityBot render JavaScript only in a limited way, while Googlebot renders fully (and Google-Extended inherits that). If key content needs JS, flag it, and check whether SSR or SSG mitigates it.

---

## Deliverable: `GEO-CRAWLER-ACCESS.md`

```markdown
# AI Crawler Access Report: [Domain]

**Analysis Date:** [Date]
**Domain:** [Domain]
**robots.txt Status:** [Found/Not Found/Error]

## Crawler Access Summary
| Crawler | Operator | Tier | Status | Impact |
|---|---|---|---|---|
| GPTBot | OpenAI | 1 | [Allowed/Blocked/Not Mentioned] | [Impact] |
| OAI-SearchBot | OpenAI | 1 | [Status] | [Impact] |
| ChatGPT-User | OpenAI | 1 | [Status] | [Impact] |
| ClaudeBot | Anthropic | 1 | [Status] | [Impact] |
| PerplexityBot | Perplexity | 1 | [Status] | [Impact] |
| Google-Extended | Google | 2 | [Status] | [Impact] |
| GoogleOther | Google | 2 | [Status] | [Impact] |
| Applebot-Extended | Apple | 2 | [Status] | [Impact] |
| Amazonbot | Amazon | 2 | [Status] | [Impact] |
| FacebookBot | Meta | 2 | [Status] | [Impact] |
| CCBot | Common Crawl | 3 | [Status] | [Impact] |
| anthropic-ai | Anthropic | 3 | [Status] | [Impact] |
| Bytespider | ByteDance | 3 | [Status] | [Impact] |
| cohere-ai | Cohere | 3 | [Status] | [Impact] |

## AI Visibility Score: [X]/100
**Tier 1 Access:** [X/5 crawlers allowed]
**Tier 2 Access:** [X/5 crawlers allowed]
**Tier 3 Access:** [X/4 crawlers allowed]

## Critical Issues
[Any Tier 1 crawlers that are blocked]

## Recommendations
### Immediate Actions
[Specific robots.txt changes needed]
### robots.txt Recommendation
[Complete recommended robots.txt content for AI crawlers]
### Additional Technical Findings
- **Meta Robots Tags:** [Findings]
- **X-Robots-Tag Headers:** [Findings]
- **JavaScript Rendering:** [Assessment]
- **llms.txt:** [Present/Absent]
- **Sitemap Accessibility:** [Assessment]
```

## Scoring

| Component | Weight | How it is earned |
|---|---|---|
| Tier 1 allowed | 50% | 20 points per Tier 1 crawler allowed (5 crawlers = 100, scaled to 50) |
| Tier 2 allowed | 25% | 20 points per Tier 2 crawler allowed (5 = 100, scaled to 25) |
| No blanket AI blocks | 15% | Full marks when there is no `User-agent: *` Disallow: / and no `noai` meta tags |
| AI-specific files | 10% | 5 for llms.txt, 5 for a sitemap AI crawlers can reach |

Add the weighted components and cap at 100.
