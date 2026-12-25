---
name: attribution
description: Work out which marketing actually drives conversions and revenue, choose or interpret an attribution model, and reconcile conflicting dashboard numbers — first vs last touch, multi-touch, real CAC, MMM, incrementality, geo lift, holdouts, self-reported attribution, dark social, and first-party stitching of bookings/conversions on third-party domains. For event tracking and UTMs see analytics; pixels/CAPI see conversion-tracking; pipeline reporting see revops; AI-search blind spot see ai-seo.
metadata:
  opencode/autoinvoke: true
  version: 1.1.6
---

# Attribution Without Self-Deception

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The hardest marketing question is causal: which efforts actually produced this conversion and revenue? Money leaks where channels look brilliant in one dashboard and hopeless in another, where "direct" and branded search hide the real source, and where a model quietly encodes an opinion as fact.

Two pillars — identify which is needed first:

- **(A) Interpretation:** choosing models and measurement approaches, reconciling conflicting tool numbers. Applies to everyone, no engineering required.
- **(B) First-party build:** instrumenting and stitching attribution yourself when you control the site/app, especially when conversion happens on a domain you do not own.

Most requests start with A; use B only when the user controls the surface and wants to build. Read `.agents/product-marketing.md` if present — business type, sales cycle, and primary conversion drive nearly every recommendation.

Boundaries: event tracking, tracking plans, UTMs, GA4/GTM belong to **analytics** (attribution assumes tracking exists; analytics asks what events fire, attribution asks how touches join to conversions and survive to revenue). Pixels, CAPI, and server-side tracking belong to **conversion-tracking**; attribution consumes platform numbers and corrects their bias. Pipeline stages and CRM revenue dashboards belong to **revops**. AI-search visibility belongs to **ai-seo**; here it is named only as a blind spot.

## Pillar A — interpretation

### What attribution can and cannot say

It is directional, not truth: a causal model built from incomplete data — cookies expire, sessions fragment, offline touches vanish, people research on one device and buy on another. Every model is an opinion: first-touch gives the opening ad everything, last-touch the closing click; both err in opposite directions, and choosing a model means choosing whose story to believe. Say so aloud.

Separate outcomes from credit. Channel-reported conversions almost always sum above real conversions because each platform claims the same sale under its own window and view-through rules. Count real conversions once, deduplicated against one source of truth; explain platform credit separately; the two will not tie out, and a modelled allocation never replaces the conversion ledger. When someone demands one true number, offer a defensible, consistent number plus trend direction, and explain why objective truth is unavailable.

### Models and how each lies

Last non-direct is a last-touch variant that skips the junk drawer, not a separate school.

| Model | Credit rule | Best for | Distortion |
|---|---|---|---|
| First-touch | 100% to first known touch | Demand-gen valuation, short cycles | Ignores what closed; over-credits awareness |
| Last-touch | 100% to final touch | Direct response, quick ecommerce | Over-credits bottom funnel, branded search, direct |
| Last non-direct | 100% to last touch excluding direct | Cheap fix for direct pollution | Still single-touch; blind spot moves |
| Linear | Equal shares | Long multi-touch journeys | A throwaway visit equals a demo; flatters frequent channels |
| Time-decay | More near conversion | Longer cycles, recency matters | Under-credits top of funnel; still an assumption |
| Position-based (U-shaped) | 40% first, 40% last, 20% middle | B2B with clear created/closed moments | 40/40/20 is arbitrary; middle shortchanged |
| Data-driven (algorithmic/Shapley) | Modelled marginal contribution | High-volume accounts | Black box; needs volume; blind to unfed offline/dark touches |

Google Ads and GA4 retired first-click, linear, time-decay, and position-based as selectable reporting models in 2023; those UIs offer data-driven and last-click (plus GA4's paid-channels last-click). Teach the full table as concepts computable on your own event path, CRM, or warehouse — not as Google dropdown options.

Rules of thumb: never report one model alone for a long cycle — show first-touch and last-touch side by side, since the gap is the insight. Data-driven attribution needs volume: Google historically gated it near 3,000 ad interactions and 300 conversions in 30 days; hard minimums are gone and it is now default, but roughly 200 conversions and 2,000 ad interactions in 30 days are still recommended for quality. Below that it collapses toward last-click priors. On thin Google/GA4 data prefer last-click; elsewhere compute position-based or first+last. Consistency plus an out-of-model sanity check (self-reported) matters more than model choice. Maths, one journey scored six ways, and Shapley explained: `references/attribution-models.md`.

### Three measurement paradigms

Models split credit within tracked data; paradigms pursue causality at rising rigour and cost.

| Paradigm | Method | Answers | Needs | Caution |
|---|---|---|---|---|
| MTA | Stitch user-level touches, apply a model | Which touchpoints appear on converting journeys? | Clean cross-device tracking | Cookie loss/privacy gut the data; click paths over-weight search/direct, under-weight impressions |
| MMM | Top-down regression of spend vs outcomes over time | Each channel's aggregate contribution incl. offline/brand | 2–3 years weekly data, spend variation | Correlational, slow, needs real budget swings |
| Incrementality | Controlled experiment: exposed vs withheld (geo holdout, PSA, ghost ads, on/off) | Did the channel cause lift that would not otherwise happen? | Ability to withhold, volume for significance | Gold standard, but only a few tests at a time |

Choosing: small budget/short cycle — good UTMs, last-non-direct, and a self-reported survey beat fancy models. Mid budget, several channels — MTA day to day plus periodic incrementality on the biggest lines. Large budget with offline/brand spend — MMM for the portfolio, incrementality validating its coefficients. Incrementality breaks ties when two channels claim the same conversions. Budget × cycle × channel decision table and reading geo/PSA tests: `references/measurement-paradigms.md`.

### Self-reported attribution

A post-conversion "How did you hear about us?" catches what tracking structurally misses: podcasts, word of mouth, Slack communities, a founder's post, a friend's recommendation. It beats tracking with long consideration, high word-of-mouth, brand/community-led growth, or heavy dark social; a large "direct" slice signals a self-reported-shaped hole. Ask at conversion (signup, first purchase, demo request) while recall is fresh. Open-ended wording captures dark social; a pick-list quantifies but pre-biases — best is known channels plus free-text "other/tell us more". Treat answers as triangulation, not gospel: people credit the memorable touch, so discount survey share before turning it into credit (22% recalling YouTube evidences awareness, not a 22% conversion claim) and pair with incrementality or platform deltas before writing allocation rules. On the build side it is a form field stored as a person property (Pillar B, `references/first-party-tracking.md`).

### Reconciling conflicting sources

"Google says 50, Meta 40, GA 60, CRM 35 — who is right?" Nobody. Each source lies systematically: ad platforms over-count themselves (view-through plus click in their own window, every platform claiming the same sale, motivated to look good); GA/web analytics leans last non-direct click, loses cross-device and cookie-blocked users, dumps unknowns into direct; CRM reflects whatever a rep typed or a form captured, with overwrites and offline deals lacking trails; surveys favour the memorable touch and under-count boring retargeting.

Triangulate:

1. Pick one source of truth for the conversion count — usually CRM or backend, where money is real. Other tools explain origins; they do not redefine how many.
2. Never sum across platforms. One conversion with two claimants is one conversion; dedupe against the truth total.
3. Read directional agreement, not absolute match. Consistent trends across sources are trustworthy even when numbers differ.
4. Use self-reported as tiebreaker when platforms fight, incrementality when stakes justify a test. Never convert a platform-vs-GA gap into a multiplier ("Meta claims 2× GA" does not mean double Meta); investigate windows and view-through, ground overrides in incrementality.
5. Budget for the gap: "platforms claim N; we verify M; the delta is over-claiming, view-through, and untracked — here is our best allocation."
6. Operationalise as rules where possible: with a holdout or trusted survey band, apply a documented channel-level override (shifting credit from Direct/branded to the under-credited channel for the test window) instead of pretending raw MTA is truth. Detail: `references/measurement-paradigms.md`.

Output is an honest allocation with confidence levels, not decimal-place false reconciliation.

### Blind spots

**Direct** is the junk drawer: bookmarks and typed URLs, but also stripped referrers, app-to-web, dark social, and dropped touches. A large share may mix genuine direct, repeat users, and measurement loss — investigate composition before calling it a tracking defect. **Branded search** captures people who discovered you elsewhere and Googled your name; last-touch credits branded search for demand another channel created, so segment branded vs non-branded or you defund the top of funnel. **Dark social** — DMs, Slack/Discord, podcasts, newsletters, screenshots — carries no referrer and is visible only via self-reporting. **AI traffic** influences buyers who then arrive via branded search or direct, hiding the AI touch; name it and hand depth to **ai-seo**.

When direct and branded dominate, often the top of funnel works while attribution hides it — but confirm first: rule out existing customers, lost referrers, offline discovery, then check self-reported data or run incrementality. State which explanation evidence supports; this is marketing's most common misread in both directions.

### By business type

Full playbooks: `references/by-business-type.md`. **B2B SaaS** (long, sales-assisted, multi-person): single-touch misleads; anchor on CRM truth, first-touch plus position-based side by side, self-reported at demo/signup, pipeline/revenue attribution via **revops** as scoreboard; offline touches make MTA weakest and self-reported strongest. **Ecommerce/DTC** (short, self-serve, paid social + search): anchor on platform ROAS but distrust it (iOS/CAPI inflation), validate with MMM once spend is material and incrementality/geo-holdouts on major channels, post-purchase survey for pixel gaps; last-touch is defensible for quick-turn SKUs, MMM plus incrementality allocates real budget.

## Pillar B — own it first-party

For users controlling the site/app, especially conversions on domains they do not own (SavvyCal/Calendly/Cal.com booking, Stripe Checkout). Full runbook with code: `references/first-party-tracking.md`.

**Identity graph.** Join anonymous browsing to conversion: analytics assigns an anonymous `distinct_id` and stamps first-touch properties (`$initial_referrer`, `$initial_utm_*`); at conversion, `identify()` with a stable id (email or user UUID) merges anonymous history into a known person; conversion events then break down by first-touch channel.

**The identify gap.** The commonest failure is nothing calling `identify()`, so customers appear from nowhere. Audit first — many SaaS apps already identify at signup; find the specific un-instrumented conversions and close only those.

**Third-party-domain stitching.** You cannot run analytics on a booking tool or hosted checkout, so: at click time a capture-phase link decorator appends the anonymous `distinct_id` via metadata passthrough (e.g. `?metadata[ph_distinct_id]=<id>`), one document-level listener covering every CTA; the tool returns that metadata in its webhook; your handler fires an identity merge (`$identify` with booking email as `distinct_id`, smuggled anonymous id as `$anon_distinct_id`) plus a conversion event, joining booking to journey.

**Guardrails.** Anonymity guard, fail closed: smuggle only the anonymous id — after `identify()` the current id is email/UUID, and leaking it into a third-party URL or merging on it corrupts profiles. Reject PII-looking ids (containing `@`), cap length, send nothing when ambiguous; if the app identifies by UUID, test `distinct_id === device_id` instead. First-touch quality: exclude OAuth/checkout referrers (`accounts.google.com`, `checkout.stripe.com`, `login.*`), own subdomains, and dev hosts (`localhost`) from referrer classification — usually a settings change and the highest trust-per-effort fix. Cross-subdomain: marketing site to app subdomain needs one analytics project plus cross-subdomain cookie or the journey breaks; expect near-zero numbers until stitching is verified in production, using a campaign-window heuristic fallback and backfilling the pre-stitch cohort meanwhile.

**Reporting and last mile.** First payoff: conversion event by first-touch channel (`$initial_utm_source` / `$initial_referring_domain`), joined to revenue as channel → conversion → revenue. Confirm first- vs last-touch configuration (many tools default to last-touch; you want `$initial_*`). Store the full ordered touch path, not only `$initial_*`, so position-based/linear/time-decay can be scored on your own journeys. Finally write attribution into the CRM: a `source` field with `confidence` and `basis` (journey-linked vs self-reported vs campaign-window fallback) plus a paid-vs-organic read from medium, rolled up to account level, since one B2B org is several people with mixed emails. How pipeline uses it is **revops**. The pattern is tool-agnostic — PostHog, Segment, Amplitude, GA4 user-id; any metadata-passthrough-plus-webhook tool stitches. PostHog + SavvyCal are the worked example in the reference.

## Output: attribution readout

```markdown
# Attribution Readout — [date]
## The question
[Decision this informs]
## Source of truth
[System defining the conversion count, and why]
## What each source says
| Channel | Platform-reported | GA | CRM | Self-reported | Our read |
[De-duped against truth; never summed]
## Model comparison (long cycles)
[First-touch vs last-touch side by side]
## Confidence & gaps
[Gap, blind spots, what cannot be seen]
## Recommendation
[Allocation call with confidence; tiebreaker test worth running]
```

## Tools

See the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md): PostHog (first-party identify/merge, funnels), GA4 (model comparison, user-id stitching, MCP), Dub (short-link/click attribution, MCP), Segment (CDP routing), HubSpot (lead-source/self-reported fields, MCP), Salesforce (revenue truth), Supermetrics (pull platform numbers together, MCP), RB2B (de-anonymising B2B visitors).

## Related skills

**analytics** (tracking first), **conversion-tracking** (pixels/CAPI/audits), **revops** (pipeline and CRM revenue), **ai-seo** (AI blind spot), **ab-testing** (experiments; incrementality mindset on-site).
