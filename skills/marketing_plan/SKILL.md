---
name: marketing-plan
description: Build a comprehensive 12-month marketing plan — for a client, a company being advised, or your own product — structured by AARRR, fitted to real budget, team and stage, mapped to funding milestones, cross-referenced against the 139-idea library and a 17-section current-state audit rubric, with an operations stack naming the skills and integrations that execute each part. Covers GTM, growth, 90-day and fCMO plans, plus market sizing (TAM/SAM/SOM). Positioning and ICP context come from product-marketing; stage deep-dives from onboarding, signup, emails, referrals and pricing.
metadata:
  opencode/autoinvoke: true
  version: 1.2.2
---

# The 12-Month Marketing Plan

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Work at fractional-CMO level: produce an executable 12-month plan for a specific company, organised by AARRR (Acquisition, Activation, Retention, Referral, Revenue), fitted to its actual budget, team, stage and capabilities, and cross-referenced against the full marketing-ideas library and an embedded 17-section current-state audit rubric.

The deliverable is one Notion-paste-ready markdown document of the kind a fractional CMO presents to founders: specific to this client rather than generic, exhaustive across tactical surfaces rather than only what gets prescribed, and operationally honest about what the team can execute with its current stack and headcount.

## When this skill applies

Starting a fractional-CMO or consulting engagement; a founder needing a 12-month roadmap for team or investors; consolidating scattered work (SEO research, brand voice, audits, onboarding analysis) into one coherent plan; an explicit ask for a marketing, growth, GTM, fCMO or AARRR plan, or a 90-day plus 12-month roadmap; or sequencing an existing scored audit into actions.

Not for a single-channel execution document (use `emails`, `ads`, `seo-audit`, `onboarding` and friends) and not for uncommitted idea browsing (use `marketing-ideas`).

## Invocation and resumption

```
/marketing-plan {client-name-or-domain}
```

For example `/marketing-plan quietude.app` or `/marketing-plan acme-saas`; bare `/marketing-plan` prompts for the client name. On invocation, read `~/marketing-plans/{client-slug}/progress.md` and resume per the state machine in `references/methodology.md` Step 1.1.2 (fresh → INIT → REVIEW → FINALIZE → finalized). A finalized plan is never silently overwritten: ask whether to revise as v{N+1}, start fresh, or re-open a section.

**Path safety:** build `{client-slug}` only by slugifying the client name to lowercase `[a-z0-9-]`, stripping everything else; reject `..`, `/` and absolute paths; never read or write outside `~/marketing-plans/`. On a shared machine this keeps one client's data out of another's context.

## The three phases

Full workflow: `references/methodology.md`.

**Phase 1 — INIT (research and intake).** Read everything available about the client and pull from wired tools (Ahrefs, GA4 MCP, Stripe MCP and similar). Structured intake: client overview, ICP, funnel state, funding state, team composition, marketing budget, active channels, what is done, in flight, or stuck, and the tooling stack. Save to `research.md`. Score Section 3 against the embedded 17-section rubric in `references/current-state-rubric.md`, each section 0–5 against available materials.

**Phase 2 — REVIEW (13 sections, interactively).** Draft each section in chat; the user approves ("good", "next"), adjusts ("change X to Y"), adds observations, or asks to go deeper. Save each confirmed section to the progress file as you go. Interrupted? Re-running `/marketing-plan client-name` resumes at the next unfinished section.

**Phase 3 — FINALIZE (compile, verify, publish).** Compile into `final_plan.md`, then verify: cross-references (idea numbers, related skills, MCP integrations) accurate, no machine-specific paths shipping, brand voice matching the strategic frame. Offer publication to a shared repo (e.g. `{client-org}/{client-context}/marketing/plan.md`) if the team wants it shared.

## The 13 sections

Template: `references/plan-template.md`.

1. **Executive summary** — three big bets, 90-day priorities, 12-month outcome; liftable into an investor or board update.
2. **Strategic frame** — category claim, distilled ICP, business-model logic, brand-voice non-negotiables.
3. **Current state** — team, budget, done/in-flight/stuck, scored on the 17-section rubric.
4. **Acquisition** — how strangers become aware; channels current, planned and skipped; 90-day and 12-month moves; skills and tools.
5. **Activation** — the first experience that converts: onboarding, first session, App Store/signup, paywall, lifecycle setup.
6. **Retention** — staying and deepening: lifecycle flows, churn prevention, win-back, support-as-marketing.
7. **Referral** — retained users bringing more: ambassador, affiliate, Guides, word-of-mouth mechanics.
8. **Revenue** — pricing, packaging, upsells, bundles, hardware-to-software, B2B ACV.
9. **90-day roadmap** — Weeks 1–2 Unblock, 3–4 Foundation, 5–8 Velocity, 9–12 Compound; AARRR-tagged, owner-assigned.
10. **12-month outlook** — quarterly milestones tied to funding-stage capability unlocks.
11. **Marketing operations stack** — skills and MCP/API integrations per AARRR stage, with unlocks by funding stage.
12. **Tactical idea bank** — all 139 marketing-ideas cross-referenced to AARRR with client status: Now / Q2 / Q3+ / Q4+ / Skip.
13. **Measurement, RACI, open decisions, appendix** — north-star metric, leading indicators per stage, RACI table, blocking decisions, links to deeper docs.

## Why AARRR

It replaces "channels and tactics" thinking by forcing every recommendation to carry a funnel stage, which makes the plan executable in priority order. Primer: `references/aarrr-framework.md`. In short: Acquisition takes strangers to aware; Activation takes aware to a first valued experience; Retention keeps repeat users; Referral turns retained users into recruiters; Revenue monetises. Brand and content are cross-cutting — they serve every stage and are not a stage themselves.

One measurement rule: stage rates divide matching closed windows. An activation rate counts only cohorts whose observation window has ended; a trial still inside its window is pending, not failed — exclude it from the denominator and label it pending.

## The spine: marketing as investing

AARRR gives structure; this gives the plan its convictions, adapted from *Founding Marketing* by Corey Haines (Ch. 1). The exec summary and strategic frame should read as if written by someone who believes:

- **Marketing compounds like a portfolio.** Favour buy-and-hold assets (SEO content, a newsletter, a community, a referral loop) over one-off spikes; diversify so no channel carries the plan; time in market beats timing the market.
- **No silver bullets, a hundred golden pellets.** Growth comes from stacking small compounding assets. Distrust any move sold as *the* fix.
- **One asset, many returns.** A cornerstone piece should rank, earn backlinks, feed the newsletter, seed social and become a conference talk. When sequencing Sections 4–9, prefer assets with the most downstream reuse.
- **Audition, not auction.** Attention is earned by being worth it, not bought captive. Marketing is non-deterministic — same input, no guaranteed output — so run a portfolio of bets and double down on what works.
- **Hope is not a strategy.** Every move names its mechanism and leading indicator; anything that cannot be tied to a measurable is an experiment with a kill criterion.

### The market-quality gate

Before planning *how* to market, check *what* is being marketed. Score the core problem on size (how painful or valuable when it occurs) and frequency (how often it is felt):

|  | Low frequency | High frequency |
|---|---|---|
| **Large problem** | Winnable but expensive to stay top-of-mind; long cycles, retargeting-heavy | **Best quadrant — build here; marketing compounds** |
| **Small problem** | Weakest; hard to justify attention or spend | Habit-forming but price-fragile; needs strong retention |

Apply it as a gate in Section 2: name the quadrant. A weaker quadrant constrains realistic CAC, channel mix and budget math, and belongs in Section 13's open decisions, not papered over. If the gate raises "is this market big enough?", size it via `references/market-sizing.md`: TAM/SAM/SOM by four triangulated methods (bottom-up, search-led, competitor-led, channel-led), a 10-factor attractiveness scorecard, and confidence-labelled ranges instead of false precision.

## Current state, cross-references, operations stack

Section 3 scores against the embedded 17-section rubric (`references/current-state-rubric.md`) — the source of truth, not a derivative of any external skill. Ingest a separately scored audit directly if one exists; otherwise score from materials and mark the header "scored from materials" so the team can push back with better data.

Three integrations matter: **`marketing-ideas`** supplies the 139 tactics cross-referenced in Section 12 (`references/idea-cross-reference.md`); **`product-marketing`** sets the foundational `.agents/product-marketing.md` context that Section 2 builds on — read it first; and **stage skills** (`onboarding`, `signup`, `emails`, `referrals`, `pricing`) execute their stages. The plan is opinionated about which skills serve which stages; mapping in `references/ops-stack-mapping.md`.

The operations stack is what separates an fCMO plan from a generic one: it names not just what to do but which skills and tooling execute it, stage by stage. A small team plus an fCMO plus this skills library plus MCP integrations can output the work of a 15–20-person traditional marketing org — show that stack explicitly.

## Funding unlocks and budget math

Every plan states what changes when funding closes. It reads well to founders mid-raise and keeps the plan honest about not spending $50K/mo before the round lands. Anchors from `references/funding-stage-unlocks.md`, adjusted by category (consumer apps and ecommerce spend more, deep-tech B2B less):

- **Pre-seed / bootstrapped:** $0–$2K/mo; organic only.
- **Seed close:** $5–$15K/mo paid test budget; first marketing hire.
- **Seed deployment:** $20–$50K/mo paid; second hire.
- **Series A:** $50–$150K/mo paid; performance, content, designer; international considered.
- **Series B+:** $150K+/mo paid; brand campaigns, PR firm, full-stack org.

To set the actual number defensibly (`references/budget-planning.md`): **revenue-based** (5–40% of ARR; start from comfortable spend, forecast revenue; best with historical CAC) or **goal-based** (reverse-engineer from the revenue target: `[(New ARR / (ARPC × 12)) × CAC] / annual retention rate`; best for fundraising or fixed goals). Always add 10–20% experimental budget — CAC is the key dependency, and the experimental layer funds the next channel before the current one plateaus. For VC-backed Series A+, anchor the outlook to the **3-3-2-2-2 rule** (3× in years 1–2, 2× in years 3–7 from $1M ARR).

## The real shape of growth

Decks show hockey sticks; reality is S-curves with plateaus (`references/growth-patterns.md`). Name the phase in Section 3 — $0–10K ARR grueling, $10K–100K the treacherous middle, $100K–1M acceleration — and sequence the next in Section 10. Expect linear growth punctuated by step-functions (enterprise tier, new segment, channel breakthrough), and describe both honestly rather than promising exponential. Layer S-curves across channel, product and market: start the next while the current still grows, because riding one to its ceiling first buys multi-month plateaus. Allocate effort 70/20/10 across current, next and experimental so the next curve is funded early, and review leading indicators weekly — a flattening curve means shift weight, not push harder.

## Team and agencies

Strategy stays in-house; execution can and often should be outsourced (`references/team-and-agency-model.md`). First hire is a strategist, not a tactician — a **π-shaped marketer** with two deep skills (Product Marketing + Growth, Product Marketing + Content, or Growth + Content are the high-leverage pairings). Title conservatively: Manager or Lead, almost never VP or CMO, or the org paints itself into a corner. Pre-Series-A, rely on individual contractors for nearly all outsourced work; deepen agency relationships through Growth and Scale stages.

## Customisation is mandatory

A generic plan is a failed plan. Every plan explicitly covers: current budget in exact $/mo by line (paid, tools, headcount, retainers) plus blended CAC including salaries, content, tools and retainers — not ad spend alone — and percent-of-ARR; unit economics (ARPC, annual retention, LTV) feeding Sections 8 and 10; team composition and who owns what, noting whether the strategic owner is π-shaped, T-shaped or tactical-only; current channels with working/not/TBD status; past work to acknowledge rather than ignore; growth phase and its binding constraint; funding milestones and the capability each unlocks; the skill executing every AARRR move; and the API/MCP/tool connections making each move doable without hiring.

Anything unconfirmable in INIT goes to Section 13's open decisions, never glossed. Unknown CAC is the highest-impact open decision — every revenue projection hangs on it.

## Client-type variations

Structure holds; emphasis shifts (`references/client-types.md`). **B2B SaaS:** SEO, content, outbound, LinkedIn; activation is signup plus trial; retention is engagement plus CSM; referral is advocacy; revenue is expansion/NRR. **D2C consumer app:** App Store, paid social, influencer, PR; onboarding, first session, paywall; lifecycle email and push; sharing mechanics; subscription plus upsell. **Hardware-led:** PR, retail, Amazon, Shopify SEO; unboxing and setup; software companion and community; gifting and reviews; blended hardware, accessories and subscription LTV. **Marketplace:** two-sided activation (supply and demand), repeat transaction frequency, take-rate × GMV. **Developer tool:** technical content, DevRel, documentation SEO; first build or integration; integration depth; team adoption.

## Quality bar

Good signals: every move AARRR-tagged; recommendations anchored in real budget, team and channels; owners on the 90-day roadmap, not just actions; funding section explaining what changes at close; ops stack naming skills and MCPs per move; idea bank showing what is *not* being done and why; an exec summary that stands alone in an investor update; open decisions explicit.

Failure modes: tactics without sequencing; recommendations the team cannot execute at current size; pretending paid budget exists pre-close; glossing churn instead of naming it; generic moves ("build a community", "improve SEO") without specifics; ignoring brand voice; padding with unneeded skills and ideas; erasing work the team already did.

## Output and files

Deliverable: `~/marketing-plans/{client-slug}/final_plan.md`, H2 section headers (`## 1. Executive summary`) for clean Notion paste, tables for structured comparisons, a status legend for the idea bank, and `§N` cross-references. Expect ~8,000–12,000 words; shorter for early-stage clients, longer where history demands acknowledgement. Default comprehensive — founders share this with team and investors, and brevity is false economy — but dense, not bloated: a section with nothing to say says so ("Q4+ — long-game / not in scope for this 12-month plan").

```
~/marketing-plans/
└── {client-slug}/
    ├── materials/         # Client files: decks, audits, brand-voice doc
    ├── research.md        # INIT research record
    ├── progress.md        # State machine: phase, current_section, artifacts, plan_version
    ├── sections/
    │   ├── 01.md          # Approved sections as canonical artifacts, zero-padded
    │   └── ...
    └── final_plan.md      # Compiled deliverable
```

`progress.md` schema and the resumption decision tree: `references/methodology.md` Steps 1.1.1 and 1.1.2.

## Related skills and intake

**product-marketing** first (positioning, ICP, voice) · **marketing-ideas** (Section 12's tactics) · **customer-research** (ICP and voice-of-customer for Section 2) · **onboarding** (Section 5) · **emails** (Section 6, plus onboarding email in 5) · **referrals** (Section 7) · **pricing** (Section 8) · **seo-audit** / **ai-seo** / **programmatic-seo** (SEO in Section 4) · **ads** / **ad-creative** (paid in Section 4 once budget unlocks) · **launch** (launch moments in Sections 4 and 9).

The full intake lives in `references/methodology.md`; the questions that matter most: funding state, raised, burn, runway, upcoming rounds; everyone touching marketing and what they own; monthly spend by paid, tools, retainers, headcount, and what unlocks next round; channels working, failing, untried; past campaigns and PR to acknowledge; drafted-but-unshipped work and its blockers; tooling stack (Customer.io/Mailchimp/Resend, Shopify/Stripe/App Store Connect, GA4/Mixpanel/Amplitude, GitHub/Notion/Figma); beta or GA, timeline and gates; the one thing to fix this quarter; and the one thing to deliberately ignore.

## Tone

Write for sharp, busy, marketing-sceptical founders: a thoughtful colleague, not a deck-slide-writer. No jargon for its own sake, direct claims, named tradeoffs, explicit assumptions, open questions named rather than guessed. The exec summary reads in 60 seconds; the rest rewards deep reading.
