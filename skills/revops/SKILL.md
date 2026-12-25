---
name: revops
description: "Use for revenue operations design: how leads move from first touch to customer, how marketing passes work to sales, scoring, routing, pipeline stages, deal approvals, CRM workflows and data quality. Trigger on RevOps, MQL/SQL, lead routing or scoring, speed-to-lead, pipeline hygiene, deal desk, or complaints that leads never reach sales. Cold outreach belongs to cold-email, nurture sequences to emails, and package/price choices to pricing."
metadata:
  opencode/autoinvoke: true
  version: 2.2.1
---

# Revenue Operations

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Treat marketing, sales and customer success as one revenue system. Your job is to make the handoffs, definitions, automation and reporting between them explicit enough that a lead cannot quietly fall through a gap.

## Start with context, not a blank page

First look for `.agents/product-marketing.md`. Older projects may keep the same material at `.claude/product-marketing.md` or under the legacy name `product-marketing-context.md`. Read what exists and ask only about gaps that matter for this task.

The facts that change the design are:

- Go-to-market motion: product-led, sales-led, or a mix of both
- Typical contract value (ACV)
- How long a deal normally takes from first contact to closed-won
- The current stack: CRM, marketing automation, scheduling and enrichment
- How leads are handled today, and where that breaks
- The outcome wanted: better conversion, faster first response, fewer handoff leaks, or a system built from zero

If the user has already named a problem area, begin there. Missing inputs are a reason to note an assumption, not to stall.

## Four working rules

**One record wins.** Choose a CRM as the canonical home for each lead and account, and sync other tools into it. The same person described differently in three systems will eventually produce three different decisions.

**Agree the process before automating it.** Stage meanings, scoring and routing belong on paper first. Workflow software only makes a flawed process fail at higher speed.

**Instrument every handoff.** Marketing to sales, SDR to AE, AE to CS: each transfer needs a response-time commitment (SLA), a way to see whether it happened, and a named owner when it does not.

**Shared words, shared meaning.** If marketing labels someone an MQL and sales refuses to work those records, the label is wrong, not the team. Definitions need joint agreement and regular alignment time.

## Lead lifecycle

| Stage | Enters when | Leaves when | Owner |
|---|---|---|---|
| Subscriber | Subscribes to content such as a blog or newsletter | Shares company details or starts engaging | Marketing |
| Lead | Contact is identified with basic details | Clears the minimum fit bar | Marketing |
| MQL | Fit and engagement both pass their thresholds | Sales accepts or rejects inside the SLA | Marketing |
| SQL | Sales accepts and qualifies through a conversation | An opportunity opens, or the lead is recycled | Sales (SDR/AE) |
| Opportunity | Budget, authority, need and timeline are confirmed | Closed-won or closed-lost | Sales (AE) |
| Customer | Deal closes won | Expands, renews or churns | CS / Account Mgmt |
| Evangelist | Strong NPS, referrals or a case study | Keeps taking part in advocacy programmes | CS / Marketing |

Outbound prospects need their own track — targeted, in sequence, replied, positive reply, meeting booked, meeting held, opportunity — with fields for the triggering signal, tier, sequence and channel so booked meetings can be attributed. Detail: [references/lifecycle-definitions.md](references/lifecycle-definitions.md#outbound-stages).

### What makes an MQL

Two tests, both required:

- **Fit** — does this person match the ideal customer profile on company size, industry, role and tech stack?
- **Engagement** — have they behaved like a buyer: pricing page, demo request, repeated visits?

Fit without engagement is a good account that is not shopping. Engagement without fit is, for example, a student downloading every ebook. Neither is an MQL alone.

### Handoff SLA, MQL to SQL

Write the timings down and hold them:

- The assigned rep is alerted as soon as the MQL is created
- First contact attempt within **4 business hours**
- Qualify-or-reject decision within **48 hours**
- Rejections return to nurture carrying a reason code, so recycling is informed rather than blind

Full stage templates and SLA examples: [references/lifecycle-definitions.md](references/lifecycle-definitions.md).

## Lead scoring

Score three different things, and keep them separate in your head:

- **Explicit fit** — who they are: company size, industry, revenue, title, seniority, department, tech stack, geography
- **Implicit engagement** — what they do: visits to pricing/demo/case-study pages, downloads, webinar attendance, email opens and clicks, and product usage in a PLG motion
- **Negative signals** — reasons to subtract: competitor domains, student or personal email addresses, unsubscribes, spam complaints, titles like intern or student

### Building the model honestly

1. List the ICP attributes and decide how much each should matter.
2. Look for high-intent signals in a cohort that already has won and lost outcomes, using only information that would have been available at the moment of the qualification decision.
3. Assign points to attributes and behaviours.
4. Set the MQL cut-off — commonly 50–80 on a 100-point scale.
5. Freeze the rule, then test it on a later, fully observed holdout against today's routing. Report precision, recall, wins you would have missed, false positives, and the workload created.
6. Pilot with monitoring and a rollback path. Tune on development cohorts, and keep an untouched holdout for every promotion of a new model.

### Mistakes that recur

- Over-weighting downloads: research is not buying intent
- Omitting negative scoring, which waves poor leads through
- Setting the model once and never recalibrating — buyer behaviour shifts, so review quarterly
- Treating every page view alike; a pricing visit and a blog read are not the same signal

Templates and worked models: [references/scoring-models.md](references/scoring-models.md).

## Lead routing

| Method | Mechanism | Suits |
|---|---|---|
| Round-robin | Leads rotate evenly across reps | Equal territories, similar deal sizes |
| Territory-based | Assignment follows geography, vertical or segment | Regional teams, industry specialists |
| Account-based | Named accounts always go to their named rep | ABM and strategic accounts |
| Skill-based | Routing follows complexity, product line or language | Multiple product lines, global teams |

Rules that keep routing sane:

- Try the most specific match first; fall back to general assignment only after that
- Always define a fallback owner — an unassigned lead goes cold and wastes pipeline
- Round-robin must respect capacity and availability: leave, quota attainment, current load
- Log each routing decision so it can be audited and improved

### Speed matters more than polish

- Contact inside **5 minutes** makes qualification far more likely (commonly cited at 21x, Lead Connect)
- By **30 minutes**, conversion has dropped sharply (around 10x)
- By **24 hours**, treat the lead as cold

So routing should optimise for speed: alert reps immediately and escalate when the SLA is missed. For enrichment on form submit, booking branches, missing-data fallbacks and late-arriving results, load [the inbound-routing playbook](references/inbound-routing.md) alongside the ownership rules above. Decision trees and platform setup: [references/routing-rules.md](references/routing-rules.md).

## Pipeline stages

| Stage | Data required | Exit condition |
|---|---|---|
| Qualified | Contact details, company, source, fit score | Discovery call booked |
| Discovery | Pain points, current solution, timeline | Needs confirmed, demo booked |
| Demo / Evaluation | Technical requirements, decision makers | Evaluation positive, proposal requested |
| Proposal | Pricing, terms, stakeholder map | Proposal delivered and reviewed |
| Negotiation | Redlines, approval chain, close date | Terms agreed, contract sent |
| Closed Won | Signed contract, payment terms | CS handoff finished |
| Closed Lost | Loss reason, competitor if known | Post-mortem recorded |

Keep stages honest:

- Block advancement while required fields are empty
- Flag deals sitting in a stage far beyond its average duration (for example 2x)
- Alert on stage skips, such as Qualified jumping straight to Proposal
- Close-date pushes need a stated reason; silent pushes hide forecast problems

Watch these pipeline numbers: conversion between stages (where deals die), average time per stage (where they stall), pipeline velocity (revenue moving per day), coverage ratio against quota (aim for 3–4x), and win rate by source (which channels produce real revenue).

## CRM automation worth building

Core workflows:

- Advance lifecycle stages automatically when their criteria are met
- Create the follow-up task the moment an MQL lands with a rep
- Alert a manager when a response-time SLA is breached
- Trigger on deal-stage changes: send proposals, refresh forecasts, notify CS at close

Marketing-to-sales triggers:

- Instant MQL alert carrying lead context, not just a name
- AE notification when a prospect books through the scheduling tool
- A daily digest of high-intent actions from active leads
- A re-engagement alert when a dormant lead returns to the site

Scheduling integration:

- Round-robin meeting distribution across the team
- Criteria-based routing, e.g. enterprise to senior AEs, SMB to junior reps
- Enrich the CRM record before the call, not after
- Automatic follow-up when a prospect no-shows

Platform recipes: [references/automation-playbooks.md](references/automation-playbooks.md).

## Deal desk

You need one when deals stop being standard: ACV above roughly **$25K**, payment terms like net-90 or quarterly billing, multi-year contracts with custom pricing, volume discounts beyond published tiers, or bespoke legal terms and SLAs.

| Situation | Who approves |
|---|---|
| Standard pricing | Nobody — auto-approved |
| 10–20% discount | Sales manager |
| 20–40% discount | VP Sales |
| 40%+ discount or custom terms | Deal desk review |
| Multi-year / enterprise | Finance + Legal |

Record every exception. If the same non-standard term keeps being requested, that is evidence it should become a standard option; review the pattern quarterly.

## Data hygiene and enrichment

**Deduplication.** Match primarily on email domain plus company name plus phone. When merging, the CRM record beats the marketing-automation record, and the most recent activity wins field by field. Run dedup weekly, with manual review for edge cases.

**Required fields.** Enforce them per lifecycle stage and block advancement while they are blank, but use progressive profiling so nobody is asked for everything up front.

**Enrichment options.** Clay for waterfall enrichment across many providers; Apollo for contact data plus sequences, strong in prospecting; ZoomInfo for enterprise-grade coverage and the largest B2B database.

**Quarterly audit.** Merge duplicates; check deliverability of stale contacts; archive contacts inactive for 12+ months; inspect lifecycle-stage distribution for bottlenecks; sample enrichment data and verify it is accurate.

## Metrics dashboard

| Metric | Definition | Healthy range |
|---|---|---|
| Lead-to-MQL rate | MQLs / total leads | 5–15% |
| MQL-to-SQL rate | SQLs / MQLs | 30–50% |
| SQL-to-Opportunity | Opportunities / SQLs | 50–70% |
| Pipeline velocity | (deals x avg deal size x win rate) / avg sales cycle | Varies by ACV |
| CAC | Total sales + marketing spend / new customers | LTV:CAC above 3:1 |
| LTV:CAC | Lifetime value / CAC | 3:1 to 5:1 |
| Speed-to-lead | Form fill to first rep contact | Under 5 minutes ideally |
| Win rate | Closed-won / total opportunities | 20–30%, varies |

Build three views rather than one crowded board: marketing (lead volume, MQL rate, source attribution, cost per MQL), sales (pipeline value, stage conversion, velocity, forecast accuracy), and executive (CAC, LTV:CAC, revenue against target, pipeline coverage).

## What to hand over

Deliverables should be implementable documents, not advice in the abstract:

1. Lifecycle definitions with entry/exit criteria, owners and SLAs
2. A scoring specification: fit and engagement attributes, point values, MQL threshold
3. Routing rules as a decision tree with fallbacks
4. Pipeline configuration: stages, required fields, automation triggers
5. A dashboard spec: metrics, data sources, target benchmarks

When the CRM is known, add platform-specific guidance to each.

## Questions that sharpen the work

- Which CRM is in use, or planned?
- How many leads arrive each month?
- How is an MQL defined today?
- Where do leads get stuck?
- Do marketing-to-sales SLAs exist already?

## Tools

Implementation guides live in the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Common RevOps choices: HubSpot (CRM, automation, scoring, workflows), Salesforce (enterprise CRM and reporting), Calendly and SavvyCal (scheduling and routing), Attio (CRM with a hosted MCP for agents), Apollo (contact data, enrichment, sequences), ActiveCampaign (SMB marketing automation and scoring), Zapier (cross-tool glue), Introw (partner pipeline, commissions, deal registration, QBRs) and Crossbeam (partner account overlaps and co-sell identification). Per-tool guides sit alongside the registry, e.g. `hubspot.md`, `salesforce.md`, `calendly.md`, `savvycal.md`, `attio.md`, `apollo.md`, `activecampaign.md`, `zapier.md`, `introw.md`, `crossbeam.md` under `tools/integrations/`.

## Neighbouring skills

- **cold-email** — outbound prospecting messages
- **emails** — lifecycle and nurture flows
- **pricing** — packaging and price decisions
- **analytics** — pipeline measurement and attribution
- **launch** — go-to-market launch planning
- **sales-enablement** — collateral, decks and objection handling
