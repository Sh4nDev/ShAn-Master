---
name: paywalls
description: Design and improve in-app paywalls, upgrade screens, upsell modals, and feature gates — the in-product moments where a user who has already felt value is asked to pay. Use for freemium or trial conversion problems, limit-reached and trial-expiry screens, and plan-upgrade prompts. Public pricing pages belong to cro; price decisions to pricing.
metadata:
  opencode/autoinvoke: true
  version: 2.0.0
---

# Paywalls and Upgrade Screens

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A paywall works when the ask arrives after the value. The whole craft is timing and framing: convert free users, or move users up a tier, at the moment they have experienced enough to see why paying makes sense.

## Understand before recommending

Check for product marketing context first — `.agents/product-marketing.md`, or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` — and only ask about what it does not cover. Then pin down three things:

1. **The upgrade context** — freemium to paid, trial to paid, a tier upgrade, a feature upsell, or a usage limit?
2. **The product model** — what is free, what sits behind the wall, what triggers prompts, and what the current conversion rate is.
3. **The user journey** — when this screen appears, what the user has already experienced, and what they are trying to do right now.

## Four principles

1. **Value before the ask.** Real value must land first, so upgrading feels like the natural next step. Time prompts after the "aha moment", never before it.
2. **Show, do not just tell.** Preview the paid feature, demonstrate what it does, make the upgrade tangible rather than a list of promises.
3. **A frictionless path.** When someone is ready, upgrading should be easy; nobody should have to hunt for pricing.
4. **Respect the no.** No traps, no pressure. Continuing free stays easy, because trust preserved today converts later.

## Where paywalls trigger

**Feature gates** — the user clicks something paid-only. Explain plainly why it is paid, show what the feature does, give a quick path to unlock, and leave an obvious way to continue without it.

**Usage limits** — the user hits a ceiling. Say clearly that the limit is reached, show what upgrading provides, and never block abruptly mid-task.

**Trial expiration** — the trial is ending. Warn early at 7, 3, and 1 day out, state exactly what happens on expiration, and summarise the value already received.

**Time-based prompts** — after a stretch of free use, a gentle reminder highlighting paid features still unused, and easy to dismiss.

## Anatomy of the screen

1. **Headline** framed on the gain: "Unlock [Feature] to [Benefit]"
2. **Value demonstration** — a preview, a before/after, "With Pro you could..."
3. **Feature comparison** — key differences, with the current plan marked
4. **Pricing** — clear and simple, annual against monthly
5. **Social proof** — customer quotes, "X teams use this"
6. **Call to action** — specific and value-led: "Start Getting [Benefit]"
7. **Escape hatch** — an honest "Not now" or "Continue with Free"

## Three standard shapes

### Feature lock

```
[Lock Icon]
This feature is available on Pro

[Feature preview/screenshot]

[Feature name] helps you [benefit]:
• [Capability]
• [Capability]

[Upgrade to Pro - $X/mo]
[Maybe Later]
```

### Usage limit

```
You've reached your free limit

[Progress bar at 100%]

Free: 3 projects | Pro: Unlimited

[Upgrade to Pro]  [Delete a project]
```

### Trial expiration

```
Your trial ends in 3 days

What you'll lose:
• [Feature used]
• [Data created]

What you've accomplished:
• Created X projects

[Continue with Pro]
[Remind me later]  [Downgrade]
```

## Timing and frequency

Show the paywall after a value moment but before frustration sets in — after activation or the aha moment, or when a genuine limit is hit. Keep it away from onboarding (too early), out of the middle of a flow the user is absorbed in, and never repeat it right after a dismissal.

Frequency discipline: cap prompts per session, cool down for days rather than hours after a dismissal, and track annoyance signals so the product learns when to back off.

## The flow around the screen

From paywall to payment, minimise steps, stay in context where possible, and pre-fill anything already known. After upgrading, unlock features immediately, confirm with a receipt, and guide the user into what they just bought.

## Testing

Worth A/B testing: trigger timing, headline and copy, price presentation, trial length, which features get emphasised, and the design or layout itself. Track paywall impression rate, click-through to upgrade, completion rate, revenue per user, and churn after upgrading. A fuller experiment catalogue lives in [references/experiments.md](references/experiments.md).

## Anti-patterns

Dark patterns to refuse outright: a hidden close button, deliberately confusing plan selection, guilt-trip copy. And the quieter conversion killers: asking before value is delivered, prompting too often, blocking critical flows, and making the upgrade process itself complicated.

## Questions to settle first

1. What is the current free-to-paid conversion rate?
2. What triggers upgrade prompts today?
3. Which features sit behind the paywall?
4. What is the user's "aha moment"?
5. What is the pricing model — per seat, usage-based, flat?
6. Mobile app, web app, or both?

## Related skills

- **churn-prevention** — cancel flows, save offers, post-upgrade churn
- **cro** — the public pricing page, as opposed to in-product moments
- **onboarding** — getting users to the aha moment before any ask
- **ab-testing** — running paywall variations properly

<!-- Plain markdown only; no scripts were copied or run. -->
