---
name: product-marketing
description: "Create or update the product marketing context document — positioning, target audience and ICP, brand voice, learnings log — so foundational facts are stated once instead of repeated across marketing tasks. Run at the start of any new project; it produces `.agents/product-marketing.md`, which every other marketing skill reads."
metadata:
  opencode/autoinvoke: true
  version: 2.2.0
---

# The Product Marketing Context Document

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Create and maintain one document capturing the foundational positioning and messaging facts, stored at `.agents/product-marketing.md`, so no marketing task starts by re-asking them.

## Step 1: Check what already exists

Look for `.agents/product-marketing.md`, and also `.claude/product-marketing.md` and the legacy `product-marketing-context.md` in either folder. Found anywhere but the canonical path, offer to move it there.

**If it exists:** read it, summarise what is captured, and note the current **Document version** and recent **Changelog** entries so the user sees where the doc stands. Ask which sections to update and gather only those. Every substantive save bumps the version and adds a changelog entry (Step 4) — since every other skill reads this doc, a dated record of what changed and why earns its keep.

**If it does not:** offer two routes. **Auto-draft from the codebase** (recommended): study the README, landing pages, marketing copy and package.json, draft a V1, and let the user correct and fill gaps — far faster than a blank page. Or **start from scratch**, walking section by section conversationally. Most users pick the draft; present it and ask "What needs correcting? What's missing?"

## Step 2: Gather

Auto-drafting means reading the repo — README, landing and about pages, marketing copy, meta descriptions, package.json, existing docs — drafting every section from what is found, presenting it, and iterating until the user is satisfied. From scratch means one section at a time: briefly explain what is being captured, ask, confirm accuracy, move on; never dump all questions at once.

Throughout, push for **verbatim customer language**. Exact phrases beat polished descriptions because they mirror how customers actually think and speak, which makes copy resonate.

## Sections to capture

1. **Product overview** — one-line description; what it does in 2-3 sentences; product category (the "shelf" customers search); product type (SaaS, marketplace, e-commerce, service); business model and pricing.
2. **Target audience** — company type (industry, size, stage); decision-makers by role and department; primary use case; 2-3 jobs customers "hire" the product for; specific scenarios.
3. **Personas (B2B only)** — where several stakeholders buy, capture User, Champion, Decision Maker, Financial Buyer and Technical Influencer: what each cares about, their challenge, the value promised.
4. **Problems and pain points** — the core challenge before finding you; why current solutions fall short; the cost in time, money and opportunities; the emotional tension (stress, fear, doubt).
5. **Competitive landscape** — direct competitors (same solution, same problem: Calendly vs SavvyCal), secondary (different solution, same problem: Calendly vs Superhuman scheduling), indirect (conflicting approach: Calendly vs a personal assistant), and how each falls short.
6. **Differentiation** — capabilities alternatives lack, how the problem is solved differently, why that is better, why customers choose you.
7. **Objections and anti-personas** — the top three sales objections with responses, and who is explicitly not a good fit.
8. **Switching dynamics** — the JTBD four forces: Push (frustrations driving them from the current solution), Pull (what attracts them to you), Habit (what keeps them stuck), Anxiety (what worries them about switching).
9. **Customer language** — verbatim descriptions of the problem and of your solution, words to use, words to avoid, and a glossary of product-specific terms.
10. **Brand voice** — 3-5 attributes, each with what it means, what it does not mean, and a real line from existing copy; tone by context (support, launches, errors, sales, social); terms owned and words never used, with reasons. Build this from copy that already performed and the founder's own writing, not adjectives chosen in a meeting — see [references/brand-voice.md](references/brand-voice.md) for extraction steps, a worked profile, before/after examples and per-person voice guides.
11. **Proof points** — metrics worth citing, notable customers and logos, testimonial snippets, value themes with supporting evidence.
12. **Goals** — primary business goal, key conversion action, current metrics if known.
13. **Paid ads (optional, only if ads run)** — the **ads** skill reads this so the account never needs re-explaining: margin reality (target CPA or ROAS, and the hard floor to flag immediately); monthly budget and acceptable daily variance; conversion truth (which actions count, their values, known tracking weaknesses such as lag, double counting and offline gaps, and what separates a good lead from a form fill); campaign naming convention with one line per campaign; and the agent's remit — may read, compare, flag, draft and recommend, but may not change budgets or bids, pause or launch, edit tracking, or publish without approval.
14. **Learnings** — starts empty and fills as work ships.

## Step 3: The document template

```markdown
# Product Marketing Context

**Document version:** v1
**Last updated:** [date]

## Product Overview
**One-liner:**
**What it does:**
**Product category:**
**Product type:**
**Business model:**

## Target Audience
**Target companies:**
**Decision-makers:**
**Primary use case:**
**Jobs to be done:**
-
**Use cases:**
-

## Personas
| Persona | Cares about | Challenge | Value we promise |
|---------|-------------|-----------|------------------|
| | | | |

## Problems & Pain Points
**Core problem:**
**Why alternatives fall short:**
-
**What it costs them:**
**Emotional tension:**

## Competitive Landscape
**Direct:** [Competitor] — falls short because...
**Secondary:** [Approach] — falls short because...
**Indirect:** [Alternative] — falls short because...

## Differentiation
**Key differentiators:**
-
**How we do it differently:**
**Why that's better:**
**Why customers choose us:**

## Objections
| Objection | Response |
|-----------|----------|
| | |

**Anti-persona:**

## Switching Dynamics
**Push:**
**Pull:**
**Habit:**
**Anxiety:**

## Customer Language
**How they describe the problem:**
- "[verbatim]"
**How they describe us:**
- "[verbatim]"
**Words to use:**
**Words to avoid:**
**Glossary:**
| Term | Meaning |
|------|---------|
| | |

## Brand Voice
| Attribute | Means | Doesn't mean | Example line |
|-----------|-------|--------------|--------------|
| | | | |

**Tone by context:**
- Support:
- Launch:
- Errors:
- Sales:
- Social:
**Terms we own:**
**Never use (and why):**

## Proof Points
**Metrics:**
**Customers:**
**Testimonials:**
> "[quote]" — [who]
**Value themes:**
| Theme | Proof |
|-------|-------|
| | |

## Goals
**Business goal:**
**Conversion action:**
**Current metrics:**

## Paid Ads (optional)
**Target CPA / ROAS:**
**Hard floor:**
**Monthly budget and daily variance:**
**Conversions that count:**
| Action | Means | Value | Feeds bidding? |
|--------|-------|-------|----------------|
| | | | |
**Known tracking weaknesses:**
**Good lead vs. form fill:**
**Campaigns:** [name] — [what it's for]
**Agent may:** read, compare, flag, draft, recommend
**Agent may not (without approval):** change budgets or bids, pause or launch, edit tracking, publish ads

## Learnings
*Decisions and tested lessons. Newest first. Keep it to about 20 active entries.*
| Date | Learning | Evidence | Applies to | Status |
|------|----------|----------|------------|--------|
| | | | | |

## Changelog
*Newest first. One line per revision: what changed and why.*
- v1 ([date]) — Initial context.
```

## Step 4: Confirm, version, save

Show the completed document and ask about adjustments. Then set version and changelog — the paper trail for a doc every skill reads. A **new document** gets `Document version: v1` and one entry: `- v1 ([today]) — Initial context.` An **update** increments the version, refreshes `Last updated`, and prepends a changelog entry (newest first) summarising what changed and why in one line; past entries are never rewritten or reordered. Good entries name sections and reasons — `- v3 (2026-07-16) — Repositioned from "email tool" to "deliverability platform"; added RevOps to the ICP.` or `- v2 (2026-06-02) — Rewrote value prop and objections after 5 customer interviews; added competitor Acme.` — never "updated the doc". Dates are ISO (YYYY-MM-DD). A pure typo fix bumps nothing; every other change bumps and logs, and a real repositioning should be called out plainly, since downstream skills now generate against the new context.

Save to `.agents/product-marketing.md` and close with: "Other marketing skills will now use this context automatically. The Changelog at the bottom tracks every revision — check it to see how your positioning has evolved. Run `/product-marketing` anytime to update it."

## Maintaining learnings

The Changelog records how the document changed; **Learnings** records what shipping taught: which angles won, which offers flopped, which decisions were made and why. Drafting skills (copywriting, emails, ads, ad-creative, social) read it before writing, so each brief starts from what is already known.

One row per learning: a **learning** specific enough to change a draft ("Price-anchored headlines beat outcome headlines on the pricing page", not "Be clearer"); **evidence** with the test or campaign, number and sample size ("Variant B +18% trial starts, 2,400 visitors per arm, 3 weeks"); **applies to** naming channels, segments or skills; and **status** — `active`, `watch` (one data point, worth retesting), or `retired`.

What earns a row: a test that reached its planned sample, or the same pattern across two or more campaigns; a reasoned user decision (positioning, pricing, a channel cut) future drafts must respect; a correction given more than once ("never call it a platform"). What does not: single-run anecdotes (log as `watch` or omit), task notes, and anything belonging in another section — new objections go to Objections, new customer phrases to Customer Language.

Retire an entry when a later test contradicts it, the product or market shifts underneath it (new pricing, new ICP), or it has been irrelevant for two quarters: set status to `retired` with a line explaining why rather than deleting, so settled questions are not re-tested; move retired rows to the bottom and archive once active rows pass about 20. Any skill finishing a test, campaign or postmortem may propose a row — show it to the user, add on approval with a version bump and changelog line; scheduled loops do this through their session-end step (see **marketing-loops**).

## Tips

Be specific — "What's the #1 frustration that brings them to you?" beats "What problem do they solve?" Capture exact customer words over polished descriptions. Ask for examples; "Can you give me an example?" unlocks better answers. Validate as you go, summarising each section for confirmation. Skip what does not apply — B2C needs no Personas, non-advertisers no Paid Ads.
