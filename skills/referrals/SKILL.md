---
name: referrals
description: "Create, optimise and analyse referral, affiliate and word-of-mouth programmes — viral loops, refer-a-friend incentives, partner and ambassador programmes, affiliate payouts, and review campaigns on G2 and similar platforms including bad-review responses. Launch-specific virality belongs to launch."
metadata:
  opencode/autoinvoke: true
  version: 2.2.1
---

# Referral and Affiliate Programmes

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Design programmes that turn customers and partners into growth engines. Read `.agents/product-marketing.md` first if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`), asking only for what it lacks. Establish: programme type (customer referral, affiliate, or both), B2B or B2C, average customer LTV and current CAC from other channels; current state (existing programme, referral rate, incentives tried); product fit (shareability, network effects, whether customers naturally talk about it); and resources (tools in use or under consideration, incentive budget).

## Engineer virality before paying for it

Check first whether virality can live inside the product — usually cheaper and more durable than paid referrals — without forcing it where it does not fit. On the **viral potential spectrum**, collaboration tools, communication tools and user-facing outputs are *natural*: every use exposes the product to non-users, so build for it. Backend, competitive-advantage, internal-only and infrastructure products are *limited*: invest in referral programmes, content and partnerships instead. Natural-end products should consider product-embedded mechanisms — Powered By badges, exposure loops, social sharing, embeds, watermarks — before or alongside rewards. The spectrum diagnostic, seven viral mechanisms, value-presentation and timing practices, and affiliate power-law mechanics are in [references/viral-mechanisms.md](references/viral-mechanisms.md).

## Referral or affiliate?

**Customer referral** suits existing customers recommending into their network, products with natural word-of-mouth, and lower-ticket or self-serve offers. The referrer is a customer, rewards are one-time or limited, trust is high and volume lower.

**Affiliate** suits reaching audiences you cannot access, through creators, influencers and bloggers, on higher-ticket products justifying commissions. Affiliates may not be customers; the relationship is ongoing commission; volume is higher and trust variable. Partner recruitment and activation, cohort economics, executable terms, reconciliation and measured incremental growth are in [the operating playbook](references/affiliate-operations.md), which expands this branch rather than duplicating it.

## Designing the referral loop

```
Trigger Moment → Share Action → Convert Referred → Reward → (Loop)
```

**Trigger moments** with high intent: just after the first aha moment, after a milestone, after exceptional support, after renewing or upgrading.

**Share mechanisms**, ranked by effectiveness: in-product sharing (highest conversion), personalised link, email invitation, social sharing, and referral codes, which also work offline.

**Incentive structures:** single-sided rewards (referrer only) are simpler and suit high-value products; double-sided rewards convert better with win-win framing; tiered rewards gamify and lift engagement. Present the reward with the bigger-*feeling* number — lead with the larger figure, so "$10 off" rather than "40% off" on a low-priced product. Pay the reward at the aha moment or milestone, not at signup. Cut friction with one-click sharing and pre-written messages. Examples and incentive sizing: [references/program-examples.md](references/program-examples.md).

## Optimisation

When few customers refer: ask at better moments, simplify sharing, test incentive types, make the programme prominent in-product. When referrals do not convert: improve the referred landing experience, strengthen the new-user incentive, keep the referrer's endorsement visible.

Test incentives (amount, type, single versus double-sided, timing), messaging (programme description, CTA copy, landing copy) and placement (where and when the prompt appears).

| Problem | Fix |
|---|---|
| Low awareness | Prominent in-app prompts |
| Low share rate | Simplify to one click |
| Low conversion | Optimise the referred-user experience |
| Fraud or abuse | Verification and limits |
| One-time referrers | Tiered, gamified rewards |

## Measurement

Programme health: active referrers (referred someone in the last 30 days), referral conversion rate, rewards earned and paid. Business impact: percentage of new customers from referrals, referral CAC versus other channels, LTV of referred customers, overall programme ROI. Typical findings set expectations: referred customers show 16-25% higher LTV, 18-37% lower churn, and refer others at 2-3x the rate.

## Launch checklist

**Before:** goals and success metrics defined; incentive structure designed; tool built or configured; referral landing page created; tracking and attribution set up; fraud-prevention rules defined; terms and conditions written; the complete flow tested end to end.

**At launch:** announce to existing customers, add in-app prompts, publish programme details on the website, brief the support team.

**First 30 days:** review the conversion funnel, identify top referrers, gather feedback, fix friction, and remind non-referrers by email.

## Email sequences

Launch announcement:

```
Subject: You can now earn [reward] for sharing [Product]

We just launched our referral program!

Share [Product] with friends and earn [reward] for each signup.
They get [their reward] too.

[Unique referral link]

1. Share your link
2. Friend signs up
3. You both get [reward]
```

Nurture cadence: a reminder on day 7; "Know anyone who'd benefit?" on day 30; a success story with a referral prompt on day 60; and a milestone-triggered prompt — "You achieved [X] — know others who'd want this?"

## Affiliates and reviews in depth

Affiliate design, commission structures, recruitment and tools: [references/affiliate-programs.md](references/affiliate-programs.md). Power-law mechanics — buyout clauses around 12× monthly commission, the 20/80 super-promoter rule, launch-affiliate tactics: [references/viral-mechanisms.md](references/viral-mechanisms.md).

Reviews are advocacy's other half. Review-request programmes, responses, reputation triage and reusing testimonials with permission across G2, Capterra, Trustpilot, Google and app stores: [references/review-programs.md](references/review-programs.md). Platform rules differ, so check [references/review-platform-rules.md](references/review-platform-rules.md) before proposing incentives or automation.

## Questions to settle

Programme type — referral, affiliate, or both? Customer LTV and current CAC? Existing programme or starting fresh? Which tools or platforms are candidates? Reward and commission budget? Is the product naturally shareable?

## Tools

See the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). **Rewardful** for Stripe-native affiliate programmes, **Tolt** for SaaS affiliates, **Mention Me** for enterprise referral, **Dub.co** for link tracking and attribution, **Stripe** for commission payment processing, **Introw** for channel-partner programmes with tiers, deal registration and QBRs, and **PartnerStack** for enterprise partner and affiliate programmes — guides at `https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/<tool>.md`.

## Related skills

**launch** (launching the programme) · **emails** (nurture campaigns) · **marketing-psychology** (referral motivation) · **analytics** (attribution tracking)
