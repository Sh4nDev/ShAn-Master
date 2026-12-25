---
name: analytics
description: Set up, improve, or audit analytics tracking and measurement — GA4, Google Analytics, event tracking, UTM parameters, GTM/tag manager, Mixpanel, Segment, tracking plans, and diagnosing events that do not fire. Use whenever someone asks how to know whether something works or wants marketing results measured. For ad-platform conversion delivery (pixels, CAPI, server-side) see conversion-tracking; for attribution models and reconciling conflicting numbers see attribution; for experiment measurement see ab-testing. Rate metrics must divide matching closed windows, never full-period spend by partial-period results.
metadata:
  opencode/autoinvoke: true
  version: 2.2.1
license: MIT
---

# Analytics Tracking That Answers Questions

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Good tracking exists to inform decisions. Build the smallest set of clean, well-named events that answers the questions the business actually asks.

## Start with context

Check for `.agents/product-marketing.md`, `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` before asking anything; fill only the gaps.

Then establish: which decisions this data must inform and what the key conversions are; what tracking and tools already exist; and the tech stack plus any privacy or compliance constraints.

## Principles

1. **Track for decisions, not volume.** Every event should change or confirm a choice. Vanity metrics and bloated event lists dilute signal.
2. **Questions first.** Decide what you need to know and what you would do with each answer, then work backwards to events.
3. **Name consistently.** Agree conventions before implementing and document them.
4. **Protect data quality.** Validate the implementation and keep monitoring it; clean data beats more data.
5. **Compute, don't eyeball.** Derive totals, rates, and deltas from row-level data with a script or spreadsheet — mental addition silently drops rows and corrupts everything downstream. Cross-check each headline figure a second independent way (a reconciliation total, a different grouping) and chase any mismatch to the exact row. When a claim concerns one segment — a campaign, ad set, channel, week — report that segment's own numbers rather than a neighbouring group's total.
6. **Match observation windows.** A rate divides numerator and denominator from the same closed window. Never divide a full period's spend by a partial period's conversions or revenue; restate both over the weeks that have data and name those weeks. Cohort rates include only cohorts whose window has ended — a trial still inside its window is pending, not failed, so exclude it from the denominator and label it pending.
7. **Recommend against the stated goal.** Argue recommendations from the brief's objective — launch target, audience, revenue, positioning — not merely from operational convenience, and name what each option trades away.

## The tracking plan

Keep one table as the source of truth:

```text
Event Name | Category | Properties | Trigger | Notes
```

Event families: pageviews (automatic, enriched with metadata); user actions (clicks, form submissions, feature use); system events (signup completed, purchase, subscription changed); custom conversions (goal completions, funnel stages). A fuller catalogue is in [references/event-library.md](references/event-library.md).

## Naming events

Use object-action, lowercase with underscores:

```text
signup_completed
button_clicked
form_submitted
article_read
checkout_payment_completed
```

Be specific (`cta_hero_clicked`, not just `button_clicked`), carry context in properties rather than the name, avoid spaces and special characters, and document decisions. Keep provider-defined names for automatic or recommended events (GA4 `click`, `view_search_results`, `purchase`) and map internal business names explicitly — inventing a custom name does not make a provider collect it.

## Essential events

Marketing site: `cta_clicked` (button_text, location), `form_submitted` (form_type), `signup_completed` (method, source), `demo_requested`.

Product/app: `onboarding_step_completed` (step_number, step_name), `feature_used` (feature_name), `purchase_completed` (plan, value), `subscription_cancelled` (reason).

See [references/event-library.md](references/event-library.md) for libraries by business type.

## Properties

Standard groups — page: `page_title`, `page_location`, `page_referrer`; user: `user_id`, `user_type`, `account_id`, `plan_type`; campaign: source, medium, campaign, content, term; product: `product_id`, `product_name`, `category`, `price`.

Keep property names consistent, include relevant context, do not duplicate automatically collected values, and never put PII in properties.

## GA4 setup

1. Create the GA4 property and data stream.
2. Install gtag.js or GTM.
3. Enable enhanced measurement.
4. Configure custom events.
5. Mark conversions in Admin.

```javascript
gtag('event', 'signup_completed', {
  'method': 'email',
  'plan': 'free'
});
```

Detail: [references/ga4-implementation.md](references/ga4-implementation.md).

## Google Tag Manager

Tags are the code that runs (GA4, pixels); triggers decide when they fire (page view, click); variables supply dynamic values (click text, data layer). Push structured events to the data layer:

```javascript
dataLayer.push({
  'event': 'form_submitted',
  'form_name': 'contact',
  'form_location': 'footer'
});
```

Detail: [references/gtm-implementation.md](references/gtm-implementation.md).

## UTM parameters

| Parameter | Purpose | Example |
|---|---|---|
| utm_source | Where traffic came from | google, newsletter |
| utm_medium | Marketing medium | cpc, email, social |
| utm_campaign | Campaign name | spring-sale |
| utm_content | Which version/placement | hero-cta |
| utm_term | Paid search keyword | running-shoes |

Naming discipline:

- **All lowercase.** GA4 treats `LinkedIn` and `linkedin` as different sources forever.
- **Hyphens between words** — no spaces, underscores, or `+`; one separator company-wide.
- **One spelling per source** (`linkedin`, never also `li` or `linkedin.com`). Keep allowed values in a shared sheet and build links from it.
- **No personal data** — emails, names, phone numbers, user IDs end up in reports and referrer logs, and Google's terms prohibit sending PII to GA4.
- **Specific but short:** `blog-footer-cta`, not `cta1`.
- **Test the final URL.** Shorteners and redirects can drop or double parameters; click the live link and inspect the landing URL before launch.

### Partner-link patterns

Fix the pattern per partner type once: medium names the kind of deal, source names who sent the traffic.

| Partner type | utm_source | utm_medium | utm_campaign | utm_content |
|---|---|---|---|---|
| Newsletter | `{partner}` (one per partner across publications) | `newsletter` | `{partner}-{publication}-{yyyy}-{mm}` | `{placement}-{yyyy-mm-dd}` |
| Creator (YouTube, LinkedIn, TikTok) | `{platform}` | `creator` | `{creator}` | `{post-date}` or video ID |
| Podcast | `{podcast}` | `podcast` | `{podcast}-{yyyy}-{mm}` | `{spot}-{yyyy-mm-dd}` (pre-roll, mid-roll) |
| Affiliate | `{partner}` | `affiliate` | `{partner}-affiliate` | placement, if several |
| Community | `{community}` | `community` | `{community}-{program}` | channel or post, if known |

Use `creator` as the medium for paid creator deals — not `social` (mixes with organic) or `video` (mixes with paid video ads); the platform goes in source. Give each placement its own link (a newsletter running you twice gets two links; the monthly campaign rolls them up). Add a custom GA4 channel group: default grouping sends `newsletter`, `creator`, `podcast`, and `community` to Unassigned (only `affiliate` and `email` map by default), so add a rule per medium. Podcast and video links often are not clickable, so pair them with a promo code or vanity URL; see **influencer-marketing** for partner measurement.

### Traffic from AI assistants

You cannot tag links that ChatGPT, Claude, Perplexity, Gemini, or Copilot place in answers. Some visits arrive with a referrer (`chatgpt.com`, `perplexity.ai`) or an assistant-added `utm_source`; many arrive as direct or later via branded search. Add a GA4 channel-group rule matching known assistant referrers/sources into an "AI assistants" channel and keep the list current. Treat that channel as a floor — the untagged remainder can be most of the effect. For full-effect measurement see **ai-seo**; for reconciliation see **attribution**.

## Debugging and validation

Tools: GA4 DebugView for real-time events, GTM Preview Mode to test triggers before publishing, and browser extensions such as Tag Assistant and dataLayer Inspector.

Checklist: events fire on the correct triggers; property values populate; no duplicates; works across browsers and mobile; conversions recorded correctly; no PII leaking.

Common faults: events not firing (trigger config, GTM not loaded); wrong values (variable path, data-layer structure); duplicates (multiple containers, trigger firing twice).

## Privacy and compliance

Cookie consent is required in the EU/UK/CA. Keep PII out of properties, set data-retention appropriately, and support user deletion. Implement consent mode (wait for consent), IP anonymisation, collect only what you need, and integrate a consent management platform.

## Output: tracking plan document

```markdown
# [Site/Product] Tracking Plan
## Overview
- Tools: GA4, GTM
- Last updated: [Date]
## Events
| Event Name | Description | Properties | Trigger |
| signup_completed | User completes signup | method, plan | Success page |
## Custom Dimensions
| Name | Scope | Parameter |
| user_type | User | user_type |
## Conversions
| Conversion | Event | Counting |
| Signup | signup_completed | Once per session |
```

## Questions to ask

Which tools (GA4, Mixpanel, …)? Which key actions matter? What decisions will this inform? Who implements — dev team or marketing? Any privacy/consent requirements? What is already tracked?

## Tool integrations

See the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Key options: GA4 (web analytics, Google ecosystem, MCP available), Mixpanel (product analytics, event tracking), Amplitude (product analytics, cohorts), PostHog (open-source analytics, session replay), Segment (customer data platform, routing) — each with a guide in that registry.

## Related skills

- **ab-testing** — experiment tracking
- **conversion-tracking** — getting conversions to ad platforms and GA4 and verifying arrival
- **attribution** — models, multi-touch/MMM/incrementality, reconciling conflicting numbers
- **seo-audit** — organic traffic analysis
- **cro** — conversion optimisation using this data
- **revops** — pipeline metrics, CRM tracking, revenue attribution
