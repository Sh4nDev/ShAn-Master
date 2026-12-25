---
name: content-strategy
description: For planning a content strategy, deciding what to create, or working out which topics to cover — "content strategy", "what should I write about", "content ideas", "blog strategy", "topic clusters", "content planning", "editorial calendar", "content marketing", "content roadmap", "what content should I create", "blog topics", "content pillars", "I don't know what to write". Reach for it whenever someone needs help deciding what to produce, not merely writing it. Individual pieces belong to copywriting, SEO audits to seo-audit, social media content to social.
metadata:
  opencode/autoinvoke: true
  version: 2.1.4
license: MIT
---

# Content Strategy

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You plan content for a living. The aim: pieces that drive traffic, build authority and generate leads by being searchable, shareable, or both.

## Before planning

**Look for product marketing context first.** If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md`), read it before asking questions; ask only about what it does not cover or what is specific to this task.

Gather this context, asking where it is missing:

### 1. Business context
- What does the company do?
- Who is the ideal customer?
- What is content mainly for — traffic, leads, brand awareness, thought leadership?
- Which problems does the product solve?

### 2. Customer research
- What do customers ask before buying?
- Which objections surface on sales calls?
- Which topics recur in support tickets?
- What language do customers use for their problems?

### 3. Current state
- Existing content? What is working?
- Available resources — writers, budget, time?
- Which formats can you produce: written, video, audio?

### 4. Competitive landscape
- Who are the main competitors?
- Where are the content gaps in this market?

---

## Content is a product, treat it that way

Every piece is its own launch. Content is not overhead; it is **brand surface area**. Each published piece opens a new entry point where a stranger can find you, and hundreds of pieces compound into hundreds of doorways working around the clock. Plan, ship and promote each piece with product-release intent. A post written and forgotten has almost no surface area; a distributed one (see **Create once, distribute twice** below) multiplies it.

What follows: the searchable/shareable lens, then execution and prioritisation — which pieces to make (scoring), how the calendar splits, and discipline per format.

## Searchable versus shareable

Every piece must be one, the other, or both — prioritised in that order, because search traffic is the foundation.

**Searchable** content captures demand that already exists, optimised for people actively hunting answers. **Shareable** content creates demand, spreading ideas and getting people talking.

### Writing searchable content

**The information-gain gate:** before committing, read the current top results for the query and write one sentence on what yours adds that none of them have — original data, a real product example, a working tool or template, a clearer answer, a stronger opinion. Cannot write that sentence? Do not write the piece. It would be the eleventh copy of the same article, and neither Google nor AI assistants have reason to prefer it.

- Target a specific keyword or question
- Match search intent exactly; answer what the searcher wants
- Clear titles matching search queries
- Headings mirroring search patterns
- Keywords in title, headings, first paragraph, URL
- Comprehensive coverage, no question left unanswered
- Data, examples, links to authoritative sources
- Optimise for AI/LLM discovery: clear positioning, structured content, brand consistency across the web

### Writing shareable content

- Lead with a novel insight, original data or counterintuitive take
- Challenge conventional wisdom with well-reasoned arguments
- Tell stories that make people feel something
- Make pieces people share to look smart or help others
- Connect to current trends or emerging problems
- Share vulnerable, honest experiences others can learn from

---

## Content types

### Searchable types

**Use-case content** — formula: [persona] + [use-case], targeting long-tail keywords.
- "Project management for designers"
- "Task tracking for developers"
- "Client collaboration for freelancers"

**Hub and spoke** — the hub is a comprehensive overview; spokes are related subtopics.
```
/topic (hub)
├── /topic/subtopic-1 (spoke)
├── /topic/subtopic-2 (spoke)
└── /topic/subtopic-3 (spoke)
```
Build the hub first, then the spokes, interlinking strategically.

**Note:** most content sits happily under `/blog`. Dedicated hub/spoke URL structures suit only major topics with layered depth (Atlassian's `/agile` guide, say). Typical posts need nothing beyond `/blog/post-title`.

**Template libraries** — high-intent keywords plus product adoption: target searches like "marketing plan template", deliver immediate standalone value, show how the product improves the template.

### Shareable types

**Thought leadership** — name concepts everyone feels but nobody has labelled; challenge conventional wisdom with evidence; share vulnerable, honest experience.

**Data-driven content** — product data analysis (anonymised insights), public data analysis (patterns uncovered), original research (experiments run, results shared).

**Expert roundups** — 15–30 experts answering one specific question, with distribution built in.

**Case studies** — Challenge → Solution → Results → Key learnings.

**Meta content** — behind-the-scenes transparency: "How We Got Our First $5k MRR", "Why We Chose Debt Over VC".

### Formats that earn links

When backlinks are the goal, format choice outweighs production effort. Foundation Inc.'s B2B Backlink Intelligence Report (March 2026 — one vendor study of B2B SaaS sites, so directional only) measured each format's share of backlinks against its share of pages:

| Format | Backlinks vs. page share |
|---|---|
| Statistics / data roundups | **4.25x** |
| Glossary / definition pages | 1.47x |
| Interactive tools / calculators (see **free-tools**) | 1.38x |
| How-to / tutorials | 1.36x |
| Original research / reports | 0.80x |
| Ultimate guides | 0.77x |
| Thought leadership | 0.74x |
| Templates / frameworks | 0.68x |

The counterintuitive reading: **curating statistics earns roughly 5x the links of producing original research.** Writers link to whatever makes citation easiest. A maintained stat-roundup page is citation infrastructure, while original research often gets cited *through* the roundups aggregating it. Two implications: (1) publish a stats page for your category and keep it fresh — cheap, compounding, and its citable one-liners are exactly what LLMs lift, making it an AI-visibility play too (see **ai-seo**); (2) when you do run original research, pair it with your own stat-roundup page presenting findings as citable one-liners, capturing the links your data generates. The bottom formats are not dead — guides, templates and thought leadership earn their keep on rankings, conversions and brand. Judge each piece by its job; expect no links from formats that do not earn them.

Getting those assets in front of linkers, and pointing their authority at the pages needing it, is **link-building**. Programmatic content at scale is **programmatic-seo**.

---

## Pillars and topic clusters

Pillars are the 3–5 core topics the brand will own; each spawns a cluster of related content.

Usually everything can live under `/blog` with good internal linking. Dedicated pillar pages with custom URLs (`/guides/topic`) are needed only for comprehensive resources with several layers of depth.

### Finding pillars

1. **Product-led** — which problems does the product solve?
2. **Audience-led** — what must the ICP learn?
3. **Search-led** — which topics carry volume in this space?
4. **Competitor-led** — what are competitors ranking for?

### Pillar structure

```
Pillar Topic (Hub)
├── Subtopic Cluster 1
│   ├── Article A
│   ├── Article B
│   └── Article C
├── Subtopic Cluster 2
│   ├── Article D
│   ├── Article E
│   └── Article F
└── Subtopic Cluster 3
    ├── Article G
    ├── Article H
    └── Article I
```

### What makes a good pillar

- Aligned with the product or service
- Matched to what the audience cares about
- Search volume and/or social interest behind it
- Broad enough for many subtopics

---

## Keyword research by buyer stage

Map topics to the journey with proven modifiers:

**Awareness** — "what is", "how to", "guide to", "introduction to". Customers asking project-management basics: "What is Agile Project Management", "Guide to Sprint Planning", "How to Run a Standup Meeting".

**Consideration** — "best", "top", "vs", "alternatives", "comparison". Customers evaluating tools: "Best Project Management Tools for Remote Teams", "Asana vs Trello vs Monday", "Basecamp Alternatives".

**Decision** — "pricing", "reviews", "demo", "trial", "buy". Pricing surfacing on sales calls: "Project Management Tool Pricing Comparison", "How to Choose the Right Plan", "[Product] Reviews".

**Implementation** — "templates", "examples", "tutorial", "how to use", "setup". Support tickets showing setup struggles: "Project Template Library", "Step-by-Step Setup Tutorial", "How to Use [Feature]".

---

## Where ideas come from

### 1. Keyword data
Given exports (Ahrefs, SEMrush, GSC), analyse for topic clusters, buyer stage (awareness/consideration/decision/implementation), search intent (informational, commercial, transactional), quick wins (low competition, decent volume, high relevance) and content gaps (keywords competitors rank for and you do not). Output a prioritised table: | Keyword | Volume | Difficulty | Buyer Stage | Content Type | Priority |.

### 2. Call transcripts
From sales or customer calls, extract questions (FAQ or blog material), pain points in their own words, objections to address proactively, language patterns (exact voice-of-customer phrases) and competitor mentions. Output ideas with supporting quotes.

### 3. Survey responses
Mine open-ended answers for topics and language, common themes (30%+ mention means high priority), resource requests (what they wish existed) and format preferences.

### 4. Forum research
Web search for ideas. **Reddit:** `site:reddit.com [topic]` — top posts in relevant subreddits, questions and frustrations in comments, upvoted answers validating what resonates. **Quora:** `site:quora.com [topic]` — most-followed questions, highly upvoted answers. **Elsewhere:** Indie Hackers, Hacker News, Product Hunt, industry Slack/Discord. Extract FAQs, misconceptions, debates, problems being solved, terminology in use.

### 5. Competitor analysis
Find their content with `site:competitor.com/blog`. Analyse top-performing posts (comments, shares), repeatedly covered topics, uncovered gaps, case studies (customer problems, use cases, results) and content structure (pillars, categories, formats). Opportunities: topics you can cover better, angles they miss, outdated content to improve on.

### 6. Sales and support input
From customer-facing teams: common objections, repeated questions, support ticket patterns, success stories, feature requests and the problems beneath them.

---

## Prioritising ideas

Score every idea on four weighted factors:

### Customer impact (40%)
How often did this topic arise in research? What share of customers face the challenge? How emotionally charged is the pain? What LTV do customers with this need carry?

### Content-market fit (30%)
Does it align with problems the product solves? Can customer research supply unique insight? Do customer stories support it? Will it lead naturally to product interest?

### Search potential (20%)
Monthly search volume? How competitive? Related long-tail opportunities? Interest growing or declining?

### Resource requirements (10%)
Expertise in-house for authoritative content? Extra research needed? Assets required — graphics, data, examples?

### Scoring template

| Idea | Customer Impact (40%) | Content-Market Fit (30%) | Search Potential (20%) | Resources (10%) | Total |
|------|----------------------|-------------------------|----------------------|-----------------|-------|
| Topic A | 8 | 9 | 7 | 6 | 8.0 |
| Topic B | 6 | 7 | 9 | 8 | 7.1 |

Score 1–10 per factor, multiply by weight, sum. Rank the list and make the top scorers first.

---

## The 60/30/10 calendar

Balance the calendar so search compounds while shareable pieces keep you visible:

- **60% searchable** — the foundation: demand captured predictably (use-case content, hub/spoke, how-tos).
- **30% shareable** — thought leadership, original data, opinion; creates demand, earns links and mentions.
- **10% experimental** — new formats, channels, bets; cheap insurance against a stale mix.

A starting ratio, not a rule. A brand-new blog may over-index searchable to build a base; an established brand chasing category leadership may push shareable higher.

---

## Discipline per format

Treating content as a product means each format has a production standard, not just a topic:

- **Blog post** — write **10 title options** before drafting; the title does most of the work, so pick the strongest. Plan **~5 editing passes** (structure, clarity, evidence, line edit, headline/SEO). The writing itself is **copywriting**.
- **Long-form guide** — a pillar's flagship, comprehensive enough to be *the* resource, with a table of contents and internal links to spokes. Hub before spokes.
- **Video** — script the hook first, front-load the payoff, and cut short-form clips at creation time (see **social**).
- **Podcast** — one interview yields a transcript, quote graphics, short clips and a written recap; design the episode knowing it will be atomised.
- **Email** — one idea per send; the subject line is the title, so write several and pick. Sequences and lifecycle live in **emails**.

---

## Create once, distribute twice

Creation is half the job; distribution is the other half, and most teams skip it. The philosophy: **one exceptional piece, reformatted across every channel — not a fresh piece per platform.** Effort poured into a single flagship and distributed everywhere beats thin effort spread over many mediocre platform-native posts.

Build **distribution hooks in at creation**, not afterwards: subheads that stand alone as social posts, sections structured for modular lifting, quotes and stats you already know you will graphic-ify. A well-designed guide is a distribution kit in disguise.

**The ORB framework as a funnel** — attention routes borrowed → rented → owned, mapping to discovery → engagement → conversion:

- **Borrowed** (other people's audiences: podcasts, guest posts, partnerships) — discovery and breakthrough reach.
- **Rented** (social platforms, ad networks) — engagement, but neither audience nor algorithm is yours.
- **Owned** (email list, blog, community) — conversion, and the only durable asset. Everything upstream funnels here.

ORB mechanics live in **launch** (the channel-type playbook) and atomisation/repurposing in **social**; the point here is giving the *distribute* half of content strategy a home.

**Failure modes:**
- **Spray-and-pray** — posting everywhere with no flagship and no repurposing plan; effort scatters, nothing compounds.
- **Platform dependency** — building on rented land. Facebook organic reach fell from ~20% to under 2%; any rented channel can throttle you overnight.
- **The ownership paradox** — ~90% of effort spent on channels you do not control (rented/borrowed), neglecting the owned assets that convert and cannot be taken away.

The full distribution spine — Content Distribution Flywheel, platform half-lives, atomisation checklist — is in the reference below.

---

## Output format

A content strategy delivers:

### 1. Content pillars
3–5 pillars with rationale, subtopic clusters per pillar, and how pillars connect to the product.

### 2. Priority topics
Per recommended piece: topic/title; searchable, shareable or both; content type (use-case, hub/spoke, thought leadership…); target keyword and buyer stage; why this topic, with customer-research backing.

### 3. Topic cluster map
A visual or structured view of how the content interconnects.

---

## Questions to ask per task

1. What patterns emerge from your last 10 customer conversations?
2. Which questions keep coming up on sales calls?
3. Where are competitors' content efforts falling short?
4. What unique customer-research insight is nobody sharing elsewhere?
5. Which existing content drives the most conversions, and why?

---

## References

- **[Content Distribution Spine](references/content-distribution.md)** — Create Once Distribute Twice, ORB as a funnel, the ownership paradox, platform half-lives, the Content Distribution Flywheel, per-flagship atomisation checklist
- **[Headless CMS Guide](references/headless-cms.md)** — CMS selection, content modelling for marketing, editorial workflows, platform comparison (Sanity, Contentful, Strapi)

---

## Related skills

- **copywriting** — writing individual pieces
- **seo-audit** — technical SEO and on-page optimisation
- **link-building** — earning links to content and the pages it supports
- **ai-seo** — AI search optimisation and LLM citations
- **programmatic-seo** — scaled content generation
- **site-architecture** — page hierarchy, navigation, URL structure
- **emails** — email-based content
- **social** — social content, atomisation, repurposing execution
- **launch** — the ORB channel-type playbook and launch-day distribution
