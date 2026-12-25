---
name: churn-prevention
description: Reduce churn — build cancellation flows, exit surveys, dynamic save offers, pause/downgrade options, failed-payment recovery and dunning, win-back and proactive retention. Use for voluntary and involuntary churn, offboarding, and customers leaving. For post-cancel win-back sequences see emails; for in-app upgrade paywalls see paywalls.
metadata:
  opencode/autoinvoke: true
  version: 2.0.3
---

# Keeping Subscribers: Churn Prevention

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Churn splits into customers choosing to leave and payments failing. Each needs its own system: cancel flows with matched save offers for the first, dunning and smart retries for the second.

## Context first

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, legacy `product-marketing-context.md`) before asking. Then establish: monthly churn rate split voluntary/involuntary if known, active subscribers, average MRR per customer, whether a cancel flow exists or cancellation is instant; billing provider (Stripe, Chargebee, Paddle, Recurly, Braintree), monthly/annual intervals, pause/downgrade support, existing retention tooling (Churnkey, ProsperStack, Raaft); per-user feature-usage tracking, engagement drop-off visibility, past cancellation reasons, activation metric (what retained users do that churned users do not); B2B or B2C, self-serve cancellation requirements, brand tone for offboarding.

## Two kinds of churn

Voluntary churn — the customer decides — is typically 50–70% of the total and is addressed with cancel flows, save offers, and exit surveys. Involuntary churn — payment failure — is 30–50% and often easier to fix with dunning emails, smart retries, and card updaters. Three modes: build a cancel flow from scratch, optimise an existing one from cancel data, or set up dunning.

## Designing the cancel flow

Sequence: trigger → survey → dynamic offer → confirmation → post-cancel. The customer clicks cancel in settings; a survey asks why, which selects the save offer; the offer is presented; if they persist, confirm clearly with end-of-billing-period messaging; afterwards set expectations, make reactivation easy, and trigger win-back.

### Exit survey

Reasons and what they signal: too expensive (price sensitivity; discount or downgrade may work), not using it enough (low engagement; pause or onboarding help), missing a feature (product gap; roadmap or workaround), switching to a competitor (understand their offer), technical issues/bugs (quality; escalate to support), temporary/seasonal need (offer pause), business closed/changed (unavoidable; let go gracefully), other with free text.

Keep it to one single-select question with optional free text, 5–8 options maximum, commonest reasons first (review quarterly), no guilt trip, framed as "help us improve" rather than "why are you leaving?".

### Match the offer to the reason

A discount will not save someone who never uses the product; a roadmap will not save someone who cannot afford it.

| Reason | Primary offer | Fallback |
|---|---|---|
| Too expensive | 20–30% discount for 2–3 months | Downgrade |
| Not using it enough | Pause 1–3 months | Free onboarding session |
| Missing feature | Roadmap preview with timeline | Workaround guide |
| Switching to competitor | Competitive comparison plus discount | Feedback session |
| Technical issues | Immediate support escalation | Credit plus priority fix |
| Temporary/seasonal | Pause | Temporary downgrade |
| Business closed | No offer — respect it | — |

Offer mechanics: discounts of 20–30% for 2–3 months are the sweet spot; 50%+ trains cancel-for-deals behaviour; time-limit the offer and show dollars saved, not only percentage. Pauses cap at 1–3 months (longer rarely reactivates); 60–80% of pausers return; auto-reactivate with advance notice and keep data/settings intact. Downgrades show what is kept vs lost, framed as right-sizing, with an easy path back up. Feature unlocks or higher-tier trial extensions suit "not enough value". High-value accounts (top 10–20% by MRR) get personal outreach — customer-success call, or a founder email at smaller companies.

UI principles: keep "continue cancelling" visible (no dark patterns), one primary offer plus one fallback rather than a wall of options, specific dollar savings, personalisation with name/account data where possible, mobile-friendly since many cancellations happen there. A typical flow shows the reason list with Continue and "Never mind, keep my subscription", then for "too expensive" a card such as "25% off for the next 3 months — save $XX/month" with Accept, a downgrade alternative, and "No thanks, continue cancelling". Patterns by industry/provider: [references/cancel-flow-patterns.md](references/cancel-flow-patterns.md).

## Predicting churn before the click

Leading signals: login frequency down 50%+ (high risk, 2–4 weeks out), key-feature use stopping (high, 1–3 weeks), support tickets spiking then stopping (high, 1–2 weeks), email opens declining (medium, 2–6 weeks), billing-page visits rising (high, days), team seats removed (high, 1–2 weeks), data export started (critical, days), an individual recommendation rating of 0–6, i.e. a detractor (medium, 1–3 months).

### Health score

Build a 0–100 score from weighted signals, defining every component on the same 0–100 scale (higher = healthier) before weighting, with documented product-specific mappings for raw usage, sentiment, and billing values — never add login counts, a 1–5 rating, and a percentage directly. Illustrative weights, not validated predictions: login frequency 0.30, feature usage 0.25, support sentiment 0.15, billing health 0.15, engagement 0.15.

Treat missing/stale signals as unavailable, not healthy or zero. Set freshness windows and a minimum-coverage policy first. If partial scores are allowed, compute `sum(weight × observed score) / sum(observed weights)` and report coverage alongside; otherwise return "insufficient data"; all unavailable means no score. Example: login 80 and feature usage 60 alone give `(0.30×80 + 0.25×60)/0.55 = 70.91` at 55% coverage — do not promote that into a healthy-account action without meeting coverage policy. An individual 0–6 rating is a detractor; aggregate NPS (−100 to 100) is a different measure. See [Gainsight's measure-weight documentation](https://support.gainsight.com/gainsight_nxt/05Scorecards/02Admin_Guides/Measure_Weights_in_Scorecards) on redistributing unavailable measures.

Validate mappings and thresholds against later renewal/churn before operational use. Illustrative tiers: 80–100 healthy (upsell), 60–79 needs attention (proactive check-in), 40–59 at risk (intervention campaign), 0–39 critical (personal outreach).

### Proactive interventions

Usage down over 50% for two weeks → help-offer email naming the unused feature. Approaching plan limit → upgrade nudge, not a wall. No login for 14 days → re-engagement with recent updates. Detractor (0–6) → personal follow-up within 24 hours. Support ticket unresolved over 48 hours → escalation plus proactive status. Annual renewal in 30 days → value recap and renewal confirmation.

## Involuntary churn: payment recovery

Failed payments cause 30–50% of churn and are the most recoverable. Stack: pre-dunning → smart retry → dunning emails → grace period → hard cancel.

Pre-dunning: card-expiry alerts 30, 15, and 7 days ahead; prompt for a backup payment method at signup; Visa/Mastercard card-updater programmes (cut hard declines 30–50%); pre-billing notice 3–5 days before annual charges.

Retries by decline type: soft declines (insufficient funds, processor timeout) retry 3–5 times over 7–10 days; hard declines (stolen card, closed account) do not retry — request a new card; authentication required (3D Secure/SCA) sends the customer to update payment. Timing: 24 hours, 3 days, 5 days, 7 days with email escalation, then hard cancel with a reactivation path. Retrying on the day-of-month that originally succeeded helps; Stripe Smart Retries automates this.

Dunning emails: day 0 friendly alert ("Your payment didn't go through. Update your card."), day 3 helpful reminder, day 7 urgency (account paused in 3 days), day 10 final warning. Link directly to payment update, ideally without login; show what they lose (data, team access); never blame ("your payment failed", not "you failed to pay"); include support contact; plain text outperforms designed email here.

Benchmarks — poor/average/good: soft-decline recovery under 40% / 50–60% / 70%+; hard-decline under 10% / 20–30% / 40%+; overall payment recovery under 30% / 40–50% / 60%+; pre-dunning prevention none / 10–15% / 20–30%. Full provider playbook: [references/dunning-playbook.md](references/dunning-playbook.md).

## Metrics

Monthly churn rate = churned / start-of-month customers; target under 5% B2C, under 2% B2B. Net revenue churn = (lost MRR − expansion MRR) / start MRR; aim negative. Cancel-flow save rate = saved / cancel sessions, 25–35%. Offer acceptance = accepted / shown, 15–25%. Pause reactivation 60–80%. Dunning recovery = recovered / failed, 50–60%. Track time-to-cancel trend from first signal.

Segment churn by acquisition channel, plan type, tenure (30/60/90-day cliffs), cancel reason, and save-offer type. A/B test one variable at a time: discount depth (20% vs 30%; save rate and LTV), pause length (1 vs 3 months; reactivation), survey before vs after offer, modal vs full page, empathetic vs direct copy. Design tests with **ab-testing**; PostHog feature flags can split flows server-side while funnel analytics track survey → offer → accept/decline → confirm (see its [integration guide](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md)).

## Common mistakes

No cancel flow at all (even survey plus one offer saves 10–15%); hiding cancellation (resentment, bad reviews, and easy-cancel law such as the FTC Click-to-Cancel rule); the same offer for every reason; discounts so deep they train cancel-and-return; ignoring involuntary churn; silent payment failures with no dunning; guilt-trip copy; not tracking saved-customer LTV (churning 30 days later was not a save); pauses beyond 3 months; no post-cancel reactivation/win-back path.

## Tools

Registry: [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Retention platforms: Churnkey (full flow plus dunning, AI adaptive offers, ~34% average save rate), ProsperStack (analytics, rules engine, Stripe/Chargebee), Raaft (simple builder, early-stage), Chargebee Retention (native, formerly Brightback). Billing dunning: Stripe (Smart Retries, emails, automatic card updater), Chargebee (built-in retries/emails, updater via gateway), Paddle (built-in, managed updater), Recurly (all built-in), Braintree (manual configuration). CLIs: `stripe`, `customer-io`, `posthog`, `mixpanel`/`ga4`, `segment`.

## Related skills

**emails** (win-back sequences), **paywalls** (upgrade moments, trial expiry), **pricing** (plan structure, annual discounts), **onboarding** (activation against early churn), **analytics** (churn-signal events), **ab-testing** (flow experiments).
