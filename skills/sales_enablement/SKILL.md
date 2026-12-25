---
name: sales-enablement
description: "Use when building material that helps reps close: sales or pitch decks, one-pagers and leave-behinds, battle cards, objection handling (including one live objection from a deal), demo and cold-call scripts, talk tracks, playbooks, proposal templates, persona cards, deal-specific ROI work, and win-loss analysis of why deals are won or lost. Public comparison pages belong to competitors, buyer interviews to customer-research, website copy to copywriting, cold outreach to cold-email, and the structure of the offer itself to offers."
metadata:
  opencode/autoinvoke: true
  version: 2.4.0
---

# Sales Enablement

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Produce collateral reps will genuinely reach for mid-deal: decks, one-pagers, objection answers, demo scripts and playbooks whose purpose is helping a buyer say yes.

## Gather context first

Check for `.agents/product-marketing.md` before asking anything; older setups may use `.claude/product-marketing.md` or the legacy `product-marketing-context.md`. Read what exists, then fill only the gaps:

- **Offer and edge** — what is sold, to whom, how it differs from the next-best alternative, and which outcomes can actually be proved
- **How selling happens** — self-serve, inside sales, field sales or hybrid; typical deal size and cycle length; which personas decide
- **What is needed** — which assets, for which funnel stage, and who uses them (AE, SDR, champion, prospect)
- **Starting point** — material that already exists, what works, what does not, and what reps request most

## Principles

**Trust decides usage.** Build with reps, in their words rather than marketing's. If reps rewrite the deck before sending it, the deck was wrong. Pilot drafts with top performers.

**Specific beats generic.** Persona, stage and use case should change the asset. A CTO deck and a VP Sales deck are different documents; a post-meeting one-pager does a different job from a trade-show handout.

**Scannable beats complete.** A rep mid-call has seconds, not half a minute. Bold headings, short bullets, clear hierarchy. If the answer cannot be found live, the document failed.

**Outcomes over features.** Every claim should land on revenue, efficiency or risk. "Cut reporting time by 80%" persuades; "AI-powered analytics" merely describes.

**Only defensible claims.** Reps repeat your words to buyers who can check them, and a claim disproved in a minute costs more than it earns.

- "Why we win" needs evidence: win/loss interviews, call recordings, customer quotes, or CRM reasons backed by one of those. Without evidence, present advantages as hypotheses for reps to test and say what would confirm them.
- Competitor claims follow the competitors skill's evidence rules: dated and sourced, "not listed on their site" instead of "they don't have it", and never state a competitor's motives as fact. Reasoning about motives is allowed when labelled a guess.
- Say where you lose. A competitive document that admits when the rival fits better is one reps will trust in front of a buyer.

## Sales deck

A working arc in 10–12 slides:

1. The problem the buyer lives with today
2. What doing nothing costs in time, money and risk
3. The market or technology shift creating urgency
4. Your approach, and how it differs
5. Product walkthrough: 3–4 key workflows, not a feature tour
6. Proof: metrics, logos, analyst recognition
7. One customer story, told well
8. Implementation path and timeline to live
9. ROI and payback period
10. Pricing, transparent and tiered where relevant
11. Next step, with a date attached

Keep one idea per slide, and design for presenting rather than reading: minimal text, strong visuals, slides supporting the conversation instead of replacing it.

Adjust emphasis by audience. Technical buyers want architecture, security, integrations and API, and care less about ROI maths. Economic buyers want ROI, payback, total cost and risk, not implementation detail. Champions need internal selling points, quick wins and peer proof, not deep technical or financial material.

Slide-by-slide detail: [references/deck-frameworks.md](references/deck-frameworks.md).

## One-pagers and leave-behinds

Use them to recap a meeting and keep momentum, to arm a champion selling internally, or as a trade-show handout that earns a follow-up.

Structure: the pain in one sentence; what you do and how; three differentiators against alternatives; one strong metric or customer quote; a clear next step with contact details.

Design rules: literally one page (front, or front and back at most), readable in 30 seconds, bold headings and whitespace, logo and website included, and a named contact rather than info@. On brand but clean — it is a sales tool, not a brand piece. Templates by use case: [references/one-pager-templates.md](references/one-pager-templates.md).

## Objection handling

Most objections fall into six buckets: price ("too expensive", "no budget this quarter", "the competitor is cheaper"), timing ("not now", "maybe next quarter", "too busy to implement"), competition ("we already use X", "what makes you different?"), authority ("I must check with my boss", "a committee decides"), status quo ("what we have works fine"), and technical ("does it integrate with X?", security, scale).

For each one, document five things: the objection as reps actually hear it; the real concern underneath; how to acknowledge and redirect; a specific proof point; and a follow-up question that keeps the conversation moving.

Ship two formats: a quick-reference table for live calls (objection, one-line response, proof, all on one screen) and a detailed document for preparation and training with full talk tracks and role-play scenarios. Library: [references/objection-library.md](references/objection-library.md).

### One objection from a live deal

When a rep brings a single live objection — "the CFO says Acme is half the price and I have a call in an hour" — answer that deal, not the category. Do not hand back a generic document.

1. Pin down the moment: who said it, their role, exact words, deal stage, and what happens next. Time is usually short, so state your assumptions and ask only for facts that would change the answer.
2. Name the likely concern behind the words and what in the deal points to it. If two readings fit, give the rep a question that separates them before arguing either.
3. Provide one response the rep can say as written: acknowledge, address the real concern, offer one proof point, end with a question.
4. Use only proof the rep can stand behind, drawn from the objection library, case studies and battle cards. If nothing fits, say so and name the claim to verify. Never invent a statistic, customer or competitor number, and never repeat the buyer's claim about a competitor as fact — "half the price" may cover different scope, so have the rep ask what is inside that number.
5. Say when not to fight. If the objection exposes a real fit gap, recommend qualifying out or narrowing scope.

Afterwards, suggest logging the objection and its outcome; live objections are the raw material for the library and for win-loss work.

## Battle cards

A battle card is a reusable guide against one competitor across many deals. A single live objection uses the section above; public comparison pages belong to competitors. Every line obeys the defensible-claims rules.

If the request does not name a competitor and context does not identify one, ask one short question. You may suggest the likely candidate for confirmation, but do not draft before they confirm — a polished card about the wrong rival looks finished, so nobody questions it.

Include: where they appear (segments, deal sizes, triggers); why buyers consider them, in buyer language; where they are genuinely strong; where you win and for whom, tied to evidence; discovery questions that surface criteria where you are stronger without trashing them; top objections with one-line responses and proof; when to walk away because they fit better; and a last-verified date with what changed since the previous version.

Keep it current: re-verify pricing and packaging quarterly and whenever reps hear something new; tag each competitor fact with source and date so stale lines can be found; hold it to one page and cut until a rep can find answers mid-call. Draw facts from competitor-profiling dossiers when they exist; the competitive asset audit in competitors checks existing cards for stale claims.

## Win-loss analysis

This turns CRM outcomes, call transcripts and buyer interviews into an evidence-backed answer to "why do we win and lose, and against whom?" — the evidence battle cards and "why we win" sections depend on.

1. Inventory sources and their bias: CRM loss reasons are rep-entered and skew toward price and timing; transcripts capture what buyers said during the deal; buyer interviews are most candid but smallest in sample.
2. Include wins. A loss reason means little without the deals won against the same competitor.
3. Segment before counting: by competitor, segment, deal size and stage lost. "We lose on price" overall often hides "we lose mid-market deals to one competitor on onboarding".
4. Code each deal with one primary reason plus any secondary ones, a supporting quote and the source, so primary counts add up. One coder, or double-code a sample, keeps "primary" meaning the same thing throughout.
5. Report counts with sample sizes. "6 of 9 losses to Acme cite onboarding time" beats "onboarding is a top theme". State n every time; small slices are directional, and under about 5 deals it is a signal to watch, not a finding.
6. Convert findings into assets. A one-word CRM reason is low-confidence: confirm it in transcripts or interviews before it changes a battle card. Then update battle cards, the objection library and discovery questions, and pass product gaps to the product team.

Coding schemes, interview questions and report format: [references/win-loss-analysis.md](references/win-loss-analysis.md).

## ROI calculators and value propositions

Design around three layers. Inputs the prospect supplies: time spent on manual processes, current tool costs, error rates or inefficiency, team size. Calculations: time saved per week/month/year, cost reduction across tools, headcount and errors, revenue impact from faster deals or higher conversion. Outputs the prospect sees: annual ROI percentage, payback in months, total three-year value.

Lead with what each persona values. CTO/VP Eng: architecture, scale, security, team velocity — open with technical strength and integration depth. VP Sales: pipeline, quota attainment, rep productivity — open with revenue impact and time saved per rep. CFO: total cost, payback, risk — open with ROI and financial predictability. End user: ease of use and learning curve — open with time saved and frustration removed.

Choose the format by volume: a spreadsheet is fastest and customises per deal (good for inside sales); a web tool is more polished, captures leads and scales (worth it at high deal volume); a slide-based ROI story suits executive presentations.

## Demo scripts and talk tracks

A reliable shape: opening (2 min, context, agenda, confirm goals); discovery recap (3 min, summarise learning, confirm priorities); solution walkthrough (15–20 min, 3–4 workflows mapped to their pain); interaction points spread through the demo rather than saved for the end; close (5 min, summarise value, propose next steps with a timeline).

Match length to type: discovery call 30 min to qualify and map the buying process; first demo 30–45 min across 3–4 workflows; technical deep-dive 45–60 min on architecture, security, integrations and API; executive overview 20–30 min on outcomes, ROI and strategic alignment.

Demo after discovery, never before — without knowing the pain you are guessing which features matter. Use their terminology, their data where possible, their workflow. Leave room for questions; a demo where the prospect barely speaks rarely closes.

Templates: [references/demo-scripts.md](references/demo-scripts.md). Cold-call openers, voicemails and first-minute pushback: [references/cold-call-scripts.md](references/cold-call-scripts.md).

## Case study briefs for sales

Marketing case studies tell stories; sales versions give reps fast proof. Keep them short, outcome-led and tagged for retrieval: customer profile (industry, size, buyer role); challenge in 2–3 sentences; solution in 1–2; three specific before/after metrics; one pull quote; tags for industry, use case, company size and persona. Organise so reps can pull by industry, by use case, or by company size instantly.

## Proposal templates

Sections: executive summary (their challenge, your solution, expected outcome, one page maximum); proposed solution mapped to their requirements; implementation plan with timeline, milestones and responsibilities; investment with pricing, terms and what is included; next steps and decision timeline.

Customise by mirroring discovery-call language, referencing the specific pains they named, including only relevant case studies, and naming the stakeholders already spoken with. Avoid the usual failures: over 10 pages and it will not be read (aim for 5–7); generic templating that signals low effort (customise the executive summary at minimum); and burying the price — be transparent and confident.

## Sales playbooks

Contents: buyer profile with goals and pains; qualification criteria (BANT, MEDDIC or your framework); discovery questions organised by topic rather than scripted; top-10 objection handling; competitive positioning per rival; recommended demo flow per persona; email templates for follow-up, proposal, check-in and breakup.

Build one at a product launch, when entering a new segment, or to cut new-hire ramp time. Playbooks die unmaintained: review quarterly, take input from top reps, remove stale material, and assign an owner — unowned, it rots.

## Buyer persona cards

One page per persona covering: role and reporting structure; goals; daily pains; the 3–5 objections expected from this role; evaluation criteria; their place in the buying process and who they influence; and the one messaging sentence that resonates most.

Know the five recurring types: the economic buyer signs and cares about ROI and risk; the technical buyer evaluates capability and integration; the end user lives in the product daily; the champion advocates internally and needs ammunition; the blocker opposes the purchase, so understand their concern in order to neutralise it.

## Deliverable formats

| Asset | Hand over |
|---|---|
| Sales deck | Slide-by-slide outline: headline, body copy, speaker notes |
| One-pager | Full copy with layout guidance |
| Objection doc | Table of objection, response, proof point, follow-up |
| Live objection | Likely concern, one say-as-written response, proof, follow-up question |
| Win-loss report | Scope, findings with counts and quotes, by-competitor breakdown, asset updates |
| Demo script | Scene by scene with timing, talk track, interaction points |
| ROI calculator | Input fields, formulas, output display with sample data |
| Playbook | Structured document with contents and sections |
| Persona card | One-page card per persona |
| Proposal | Section-by-section copy with customisation notes |

## Questions when context is thin

Which collateral is needed? Who uses it — AE, SDR, champion or prospect? Which stage: prospecting, discovery, demo, negotiation or close? Who is the target persona? What are the three objections heard most often?

## Tools and neighbours

For partner enablement, see the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md); Introw covers partner engagement tracking, deal registration and mutual action plans (`tools/integrations/introw.md`).

Related skills: **competitors** for public comparison pages, **competitor-profiling** for the dossiers behind battle cards, **customer-research** for buyer interviews, **copywriting** for website copy, **cold-email** for prospecting, **revops** for lifecycle, scoring, routing and pipeline, **pricing** for packaging decisions, and **product-marketing** for foundational positioning.
