---
name: link-building
description: "Earn backlinks and third-party mentions that lift rankings and AI citations — link prospecting, link gaps, competitor backlinks, unlinked-mention reclamation, broken-link replacement, resource pages, guest posting, best-of list inclusion, anchor text, and vetting link vendors. Never buy links that pass ranking credit; paid or exchanged placements carry rel=sponsored or nofollow. Press belongs to public-relations, directories to directory-submissions, reviews to referrals, communities to community-marketing, on-site AI work to ai-seo."
metadata:
  opencode/autoinvoke: true
  version: 1.0.1
---

# Earning Links and Mentions

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The goal is to get the pages that matter linked from — and mentioned on — sites that search engines and AI assistants already trust for the category, without creating anything Google would call link spam.

Judge every placement on two outcomes. **SEO:** does it pass authority to a page that needs it to rank? **AI citations:** is it a page engines cite for the category's prompts? A mention there helps even unlinked, because AI shortlists are assembled from what third-party pages say.

## Context first

Read `.agents/product-marketing.md` if present (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`) before asking questions, and only ask for what it lacks:

1. **Target pages** — links land on pages, and a homepage link rarely moves a commercial page.
2. **Target queries and prompts** — the keywords in play and the AI prompts where visibility is wanted.
3. **Current position** — rankings for those queries, and who outranks them.
4. **Assets** — data, tools, templates, integrations, a founder with expertise, customers, partners: anything someone might link to.
5. **Resources** — hours per week, budget, who does outreach.
6. **Tools** — Ahrefs, Semrush, DataForSEO, Moz, or none.
7. **History** — past vendors, paid placements, link swaps, any Search Console manual action.

## Step 1: Prove links are the bottleneck

Links cure an authority gap. They do nothing for a page that mismatches intent, is unindexed, or is thinner than what ranks.

First inspect the page itself: indexed, intent-matched, covering what top results cover? If not, hand over to **seo-audit**, whose rankings-push reference compares a page against the results above it.

Then run a **page-level** link gap: referring domains to the target page versus the three to five pages outranking it. Domain-level DR comparisons hide the real gap — a strong domain with an unlinked page still loses.

| Observation | Diagnosis | Response |
|---|---|---|
| Competitors hold several times your referring domains, from relevant sites | Authority gap | Build links to that page |
| Similar link counts, they still win | Content, intent or freshness gap | Fix the page first (**seo-audit**) |
| They rank on few links | Low-competition query | Better content and internal links likely suffice |
| Few links anywhere on your domain | Foundation gap | Directories, partners and reclamation before outreach |

Before chasing external links, point internal links from your strongest pages at the target. It is free, and often half the gap.

## Step 2: Have something worth citing

Outreach for a page with nothing to cite converts poorly and attracts paid-link offers. Linkable assets, roughly in order of how readily they earn links unaided: statistics and data roundups, original data and benchmarks (see the link-earning formats in **content-strategy**); free tools and calculators (**free-tools**); glossary and definition pages for category terms; templates, checklists and examples people reference in their own guides; integration and partner pages that partners have reason to link back to.

Place the asset near the target page and link from asset to target — links to a data study do not help a pricing page unless internal links carry the authority across.

## Step 3: Choose tactics

Work from the top; the first four need no new content and yield most for most sites.

| Tactic | Effort | Typical quality | Notes |
|---|---|---|---|
| Unlinked mention reclamation | Low | High | They already write about you; ask for the link |
| Partner, integration, customer, vendor pages | Low | High, relevant | Partner directories, integration marketplaces, "powered by" and case-study pages |
| Moved, broken, redirected links | Low | Varies | Links to your 404s or old URLs; redirect, then ask for updates |
| "Best X" list inclusion | Medium | High for AI citations | The listicles engines cite; request an honest evaluation |
| Resource and tools pages | Medium | Medium | Curated niche listings of tools or guides |
| Broken link replacement | Medium | Medium | A dead resource your asset can replace |
| Expert contributions, guest articles | Medium–high | Varies widely | Editorial sites only, never "write for us" networks |
| Podcast guesting | Medium | Medium, plus transcript citations | Hand to **public-relations** |
| Data-led digital PR, journalist requests | High | Highest ceiling | Hand to **public-relations** |
| Directories and launch sites | Low | Foundation only | Hand to **directory-submissions** |
| Review platforms | Medium | High for AI shortlists | Hand to **referrals** |
| Communities and Reddit | Ongoing | Mentions, rarely links | Hand to **community-marketing**; participate as yourself |

Playbooks per tactic — finding targets, what to send — are in [references/tactics.md](references/tactics.md).

**Targeting for AI citations:** the best target is a page an engine already cites for the category question. Run the user's prompts (or pull cited sources from a tracker; see **ai-seo**) and list the third-party pages that surface — usually "best X" lists, comparisons, review pages and community threads. Those top the prospect list whether or not they would give a followed link. Read the citation mix first, though: where engines mostly cite company sites, owned content beats outreach (see the citation-mix section of **ai-seo**).

## Step 4: Prospect, qualify, reach out

Find prospects by the tactic's search method, then qualify before writing anything: **relevant** (their readers plausibly need the product — topic relevance outweighs domain rating); **real** (organic traffic that is not collapsing, an engaged audience, editorial standards; skip sites whose outbound links are mostly unrelated commercial anchors); **reachable** (a named person owns the page); **worth it** (the link lands on a page that needs it, or the mention sits where engines cite).

Outreach is short, specific and about their page: what you noticed, why your resource helps their readers, one ask. Sequence mechanics, deliverability and follow-up limits live in **cold-email**; templates and a tracker layout in [references/prospecting-and-outreach.md](references/prospecting-and-outreach.md). Draft for the user to approve and send — never send on their behalf without explicit approval of list and copy.

## Step 5: Stay inside the rules

Google's spam policies (updated 2026-08-28) classify links created "primarily for the purpose of manipulating search rankings" as link spam: buying links that pass ranking credit, exchanging goods or services for links, excessive link exchanges, automated link creation, and keyword-rich anchors in guest posts, advertorials or distributed press releases. Paid links are fine carrying `rel="sponsored"` or `rel="nofollow"`.

In practice: paying for a placement is acceptable when the link passes no ranking credit — sponsored listings, newsletter placements and paid "best X" inclusions need the sponsored/nofollow attribute plus disclosure, and can still pay off in citations and referral traffic. Products sent in exchange for a review-with-link count as payment, so that link needs a qualifying attribute. Link swaps are acceptable in moderation when relevant; partner pages built purely to cross-link are not. Guest posts serve reach and expertise, with branded or plain anchors. Private blog networks, paid insertions into old articles ("niche edits") and automated link tools are never acceptable.

Vendor vetting, manual-action recovery and the rare case for a disavow file: [references/risk-policy.md](references/risk-policy.md).

## Step 6: Anchors and pace

Let other people choose anchor text; natural profiles are mostly branded, URL and generic anchors. Do not plan a link velocity — there is no safe monthly number for earned links, and a spike of low-quality links is a symptom of buying, where the links themselves are the problem. Spread links across the pages that need them; concentrating everything on one commercial page with matching anchors is exactly the pattern spam reviews hunt for.

## Step 7: Measure both outcomes

| Metric | How | Cadence |
|---|---|---|
| New referring domains to target pages | Ahrefs, Semrush, DataForSEO, or Search Console's Links report | Monthly |
| Rankings for target queries | Rank tracker or Search Console average position | Monthly; expect weeks-to-months of lag |
| Mentions on AI-cited pages | Count of target pages now mentioning you, linked or not | Monthly |
| AI mention and recommendation rate | Prompt tracking for target prompts (**ai-seo**) | Monthly |
| Outreach funnel | Qualified, contacted, replied, placed | Weekly |
| Referral traffic and conversions | Analytics by referring domain | Monthly |

Report placements by target page. A total link count hides where links went — ten links to the blog do nothing for a losing pricing page.

## As a loop

This work suits a weekly habit better than a campaign. The **marketing-loops** backlink-prospecting loop runs this skill on a schedule — find targets, qualify, draft outreach for approval, track who has been contacted — and its brand-mention loop feeds unlinked mentions here for reclamation.

## Tools

| Need | Options |
|---|---|
| Backlink data, link gap, competitor links | [Ahrefs](../../tools/integrations/ahrefs.md), [Semrush](../../tools/integrations/semrush.md), [DataForSEO](../../tools/integrations/dataforseo.md), Moz |
| Prospects and mentions | Search operators, [Exa](../../tools/integrations/exa.md), [Firecrawl](../../tools/integrations/firecrawl.md), Google Alerts, mention monitors |
| Contacts | [Hunter](../../tools/integrations/hunter.md), the site's about/contact page |
| Done-for-you placements | Managed services such as [LinkDR](https://linkdr.com) source sites, pitch editors and confirm links live — but a followed link paid per placement is a paid link, so run the vendor checks in [references/risk-policy.md](references/risk-policy.md) first |
| Free fallback | Search Console's Links report; search operators for prospects |

## Deliverable

1. **Diagnosis** — whether links bottleneck each target page, with the page-level gap.
2. **Assets** — what exists to link to; what to build first if nothing does.
3. **Tactic mix** — the three or four tactics to run first, and why.
4. **Prospect list** — qualified targets with page, contact, angle, and whether engines cite them.
5. **Outreach drafts** — for approval, at least one per tactic.
6. **Risk notes** — anything in the current profile or a proposed vendor that breaks the rules.
7. **Measurement** — referring-domain, ranking and AI-mention targets at 30 and 90 days.

## Related skills

**seo-audit** (authority problem or page problem?) · **content-strategy** (link-earning formats) · **free-tools** (tools that earn links) · **public-relations** (journalist requests, data PR, podcasts) · **directory-submissions** (foundation links) · **referrals** (G2, Capterra and review platforms) · **community-marketing** (Reddit and communities) · **ai-seo** (citation mix, prompt tracking, on-site work) · **competitor-profiling** (competitor link sources) · **cold-email** (outreach mechanics) · **marketing-loops** (the recurring loops)
