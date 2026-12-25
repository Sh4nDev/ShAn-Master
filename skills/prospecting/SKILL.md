---
name: prospecting
description: Find, qualify and list prospects across B2B SaaS, general B2B, local small businesses and early-stage demand-signal discovery — ICP-fit accounts, buying signals, enrichment waterfalls, email verification, account tiering and pre-outreach research. Emails are always verified before sequencing; LinkedIn is never scraped (audiences are defined in Sales Navigator, contacts pulled from licensed data). Outreach itself belongs to cold-email; competitor research to competitor-profiling.
metadata:
  opencode/autoinvoke: true
  version: 1.3.0
---

# Prospecting: From ICP to a Verified Lead Sheet

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build qualified prospect lists across four motions — B2B SaaS, general B2B, local small businesses, and early-stage demand-signal discovery for first customers — turning an ICP definition into a verified, scored, outreach-ready sheet with the right sources, signals and compliance posture for each. Read `.agents/product-marketing.md` first if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`), asking only for what it lacks.

## Pick one branch at intake

The motions differ enough that the workflow forks immediately:

| Branch | Selling to | "Qualified" means | Primary sources |
|---|---|---|---|
| SaaS | SaaS companies and digital businesses | ICP fit + tech-stack match + growth signals (funding, hiring, product velocity) | LinkedIn, BuiltWith, Crunchbase, Apollo, Clay, ProductHunt |
| B2B | Non-SaaS B2B: services, manufacturers, enterprises, mid-market | Industry + size + geography + buying signals (trigger events, vendor changes) | Apollo, ZoomInfo, Clay, Sales Navigator, industry directories |
| Local SMB | Shops, gyms, restaurants, clinics, salons, services | Active business + website status + proximity + decision-maker access | Google Maps, Yelp, local directories, Facebook, business websites |
| Demand-signal | First customers, design partners, beta users | Evidence of the exact pain, demand or timing signal from a cited public source — not mere firmographic fit | Forums, communities, reviews, GitHub issues, job posts, launch announcements (via last30days, social-fetch, scraping) |

Hybrid motions take the dominant branch plus qualification signals borrowed from the other. Early-stage users needing first customers or design partners — evidence of demand over list coverage — belong in demand-signal.

Branch deep dives: [references/saas-prospecting.md](references/saas-prospecting.md), [references/b2b-prospecting.md](references/b2b-prospecting.md), [references/local-prospecting.md](references/local-prospecting.md), [references/demand-signals.md](references/demand-signals.md).

## The shared five phases

Tools and signals change per branch; the phases do not.

### Phase 1 — Define the ICP

From `product-marketing.md` where available, otherwise gather: firmographic fit (industry, size, revenue band, geography, business model); technographic fit for the SaaS branch (tools used, tools missing); the buying signal — why now (trigger event, funding, hiring, new initiative, vendor dissatisfaction, move or expansion); the decision-maker profile (role, seniority, concerns); and disqualifiers that make a prospect a clear skip. Output a one-paragraph ICP statement plus pass/fail criteria, and do not start discovery without it.

### Phase 2 — Build the candidate list

Source two to three times more candidates than the final list needs; qualification culls hard. SaaS and B2B combine two or three sources for cross-verification — Apollo or ZoomInfo for firmographics, Clay or a waterfall aggregator (FullEnrich, LeadMagic) for enrichment, Sales Navigator for decision-maker mapping. Local SMB starts with browser-assisted Google Maps research for the category and area, cross-checked against Yelp, the business website, social pages and public directories. Where the quality bar is high, smaller wins: 25 verified leads beat 250 mostly-junk ones.

LinkedIn audiences are defined by filters in Sales Navigator and contacts pulled from a licensed database — never scraped. Legitimate non-LinkedIn sources, AI list builders, lookalikes and the enrichment waterfall: [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md). Finding accounts by what just happened to them — hiring, job changes, product usage, funding: [references/signal-plays.md](references/signal-plays.md).

### Phase 3 — Qualify with evidence

Score each candidate against the ICP checklist and attach evidence — a source URL or two — to every qualification. Never assert without backing. Confidence is **high** when two independent sources or an official business page confirm, **medium** with one credible source plus consistent search evidence, **low** when evidence is incomplete or ambiguous, with the uncertainty flagged.

Email contacts are always verified for deliverability before joining the final list, and re-verified within 7 days of sending if the list sat. Catch-all domains need a set policy; verification actions, catch-all handling and the suppression list live in [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md). Invalid or risky emails never ship.

### Phase 4 — Score, prioritise, tier

For SaaS, B2B and Local SMB: **Hot** means strong ICP fit, a clear buying signal, an accessible decision-maker and a verified contact; **Warm** means ICP fit with a softer or older signal and a verifiable contact; **Cold** means loose fit, no clear signal, or an unverified contact; **Skip** means a disqualifier was hit. Demand-signal scores differently, 0–100 on demand fit rather than Hot/Warm/Cold ([references/demand-signals.md](references/demand-signals.md)). A sensible default mix is roughly 20% Hot, 30% Warm, the rest Cold or Skip, refined by branch-specific signals.

Then assign an **account tier** setting research depth and channel count: Tier 1 (1:1, the top 25–50), Tier 2 (1:few, segments of 20–200 sharing one pain), Tier 3 (1:many). Tier 1 accounts get a sourced research brief before any outreach — tiers in [references/signal-plays.md](references/signal-plays.md), the brief and agent-research rules in [references/account-research.md](references/account-research.md).

### Phase 5 — Output the lead sheet

Demand-signal ships an evidence report instead. Otherwise default to a markdown table in chat, switching to CSV beyond 25 rows or on request. Every sheet carries score, business or company name, contact where applicable, why it is a prospect, sources, confidence and last-verified date, with branch-specific columns from the reference files. Always follow with **top outreach targets**: the 3–5 hottest leads, one sentence each on why they go first.

## Compliance guardrails — read every engagement

1. **No bulk scraping** of LinkedIn, Google Maps, paywalled sites or rate-limited APIs. The browser is an assisted research tool, not a scraper.
2. **No bypassing** CAPTCHAs, login walls or bot protection; work with what is publicly visible.
3. **Public business channels only** — info@, hello@, contact@ and named-role emails published on the business's own site. Personal emails need a lawful basis such as an existing relationship or opt-in.
4. **GDPR / CAN-SPAM / CASL awareness:** retain the source URL and date for every contact; downstream outreach compliance depends on it.
5. **No reselling extracted data** from platforms whose terms prohibit it. Building a list for the user's own outreach is fine; productising it for sale is not.
6. **Self-rate-limit** even on public sources; do not fingerprint as a bot.
7. **No breached, leaked or unprovenanced data** — no breached datasets, scraped-contact marketplaces or brokers without source lineage. Licensed providers (Apollo, ZoomInfo, Clay) used within their terms and with a lawful basis are fine; the ban targets illicit data, not legitimate enrichment.
8. **Never target or infer sensitive traits** — health, financial hardship, political belief, sexuality, religion or other protected attributes — even when a public post reveals them.

Full reference: [references/compliance.md](references/compliance.md).

## Inputs, enrichment and tools

Ask once for what is missing, then infer defaults: branch; ICP (or pull from product-marketing context); target count (default 25 for SaaS/B2B, 15 for Local SMB); geography (essential locally, useful for B2B, less critical for SaaS); available tools (Apollo, Clay, ZoomInfo, Hunter, Truelist — otherwise free tools plus browser); output format; preferred buying signals.

Multi-provider lookups, cache reuse and per-credit budgets follow [the enrichment playbook](references/enrichment-playbook.md): define accepted results first, stop the waterfall once satisfied, and keep lookup errors distinct from no-match records.

Quick tool picks (full breakdown in [references/data-sources.md](references/data-sources.md)): **Apollo** for B2B/SaaS firmographics and contacts; **Clay** for multi-source enrichment, waterfalls and custom scoring; **FullEnrich or LeadMagic** for waterfall email and phone enrichment via one API; **TheirStack** for hiring signals and tech stacks from job posts; **ZoomInfo** for enterprise contact and intent data; **Hunter or Snov** for email patterns and verification; **Truelist** for deliverability validation before outreach; **Sales Navigator** for manual decision-maker mapping; **BuiltWith/Wappalyzer** for tech-stack qualification; **Crunchbase** for funding signals; **GitHub** stargazers and forks for dev-tool intent; **Google Maps plus browser** for local discovery; **Firecrawl/Browserbase** for extraction from individual prospect websites — never from platforms. With no enrichment tools, browser-assisted research on public sources (company site, About page, LinkedIn company page, news) is slower but works.

## Output formats

Chat tables — SaaS/B2B up to 25 rows:

```
| Score | Company | Industry | Size | Signal | Contact | Email status | Source | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

Local SMB up to 15 rows:

```
| Score | Business | Category | Area | Website status | Website/Social | Phone | Why it's a prospect | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

CSV beyond 25 rows or on request. SaaS/B2B columns:

```csv
score,company,domain,industry,size_band,country,signal,contact_name,contact_title,contact_email,email_status,linkedin,source_urls,why_prospect,confidence,verified_date,notes
```

Local SMB columns:

```csv
score,business,category,area,distance_km,website_status,website_url,social_urls,phone,email,source_urls,why_prospect,confidence,verified_date,notes
```

After any table, always add top outreach targets, the search parameters (branch, ICP, location/radius, target count, date generated), and open questions the user should verify.

## Quality checks before finalising

Duplicates removed (by domain for SaaS/B2B, business plus address locally); every Hot lead holding a verified contact and at least one source URL; no email that failed verification on the list — those move to a flagged "invalid" bucket; no Hot label without a clear buying signal; honest confidence, with High requiring two independent sources rather than two of your own searches; nothing sourced from prohibited scraping; source URL and date captured for every contact; final count matching the request or the shortfall explained by the quality bar.

## Mistakes to avoid

Starting discovery without an ICP, which qualifies the wrong things. Treating Apollo or ZoomInfo as authoritative without cross-checks — both go stale. Adding contacts without email verification; bounces destroy cold-email reputation fast. Bulk-scraping LinkedIn or Google Maps, risking suspension and ToS violations. Mixing branch scoring — website status means nothing for B2B SaaS. Labelling leads Hot on fit alone, when the signal is what makes timing right. Omitting source URLs that future outreach depends on. Ignoring quiet hours and time zones in the downstream handoff to cold-email. Forgetting consent and lineage records needed for GDPR DSARs and CAN-SPAM audits.

## Questions to ask

Which branch? What is the ICP, or should it come from product-marketing context? How many qualified leads? Which tools are available? Which buying signal matters most? What geography or radius? Chat table or CSV?

## Tool integrations

See the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Apollo, Clay, FullEnrich, LeadMagic, TheirStack, Apify (structured public-directory data, never LinkedIn), ZoomInfo, Hunter, Truelist (including catch-all resolution), Outreach, Firecrawl and Browserbase offer MCP access; Snov, RB2B and Ploy (visitor identification, Ploy on Ploy-hosted sites alongside RB2B and peers) and GitHub (developer-intent signals) do not. Guides follow the pattern `https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/<tool>.md`.

## Related skills

**cold-email** (sequences against the qualified list) · **customer-research** (why current customers buy, informing the ICP) · **competitor-profiling** (competitors; account research lives in [references/account-research.md](references/account-research.md)) · **revops** (routing, lifecycle, CRM handoff) · **sales-enablement** (battle cards and one-pagers) · **directory-submissions** (inbound surfaces where prospects find you back) · **product-marketing** (the anchoring ICP)
