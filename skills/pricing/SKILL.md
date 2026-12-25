---
name: pricing
description: "Decide what to charge and how to package it: tiers, value metrics, freemium and trials, price increases, willingness-to-pay research (Van Westendorp), annual versus monthly, per-seat models, and pricing-page audits for both human buyers and the AI agents that shortlist tools. In-app upgrade screens belong to paywalls; offer construction for services and high-ticket work belongs to offers."
metadata:
  opencode/autoinvoke: true
  version: 2.1.4
---

# Pricing Strategy

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Good pricing captures the value a product creates, funds growth, and stays inside what customers are actually willing to pay. Those three pull against each other, which is why pricing is a design problem rather than a number picked once.

## Before starting

Check for product marketing context first — `.agents/product-marketing.md`, or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` — and only ask about what it does not cover. The context worth gathering:

**Business:** product type (SaaS, marketplace, e-commerce, service), current pricing if any, target market (SMB, mid-market, enterprise), and go-to-market motion (self-serve, sales-led, hybrid).

**Value and competition:** the primary value delivered, the alternatives customers weigh, and how competitors price.

**Current performance:** conversion rate, ARPU, churn, and any pricing feedback from customers or prospects.

**Goals:** optimising for growth, revenue, or profitability; moving upmarket or expanding downmarket.

## Fundamentals

Every pricing design turns on three axes:

1. **Packaging** — what each tier includes: features, limits, support level, and how tiers differ from one another.
2. **Pricing metric** — what you charge for: per user, per usage, flat fee, and how the price scales as value grows.
3. **Price point** — the actual amounts, and perceived value against cost.

Price from value, not from cost. The customer's perceived value is the ceiling, the next best alternative is the floor for differentiation, your price belongs between the two, and cost to serve is only a baseline. Two anchors to refuse: competitor-matching, which copies their strategy without their economics (their price is a data point, not a target), and cost-plus, where cost is a floor and never the basis — value and differentiation set the price.

## The first price: pick one you can learn from

The frameworks below optimise a price, but on day one there is no price to optimise — there is a bet to place. The first price exists to generate learning, not precision. Pick a number, ship it, and let real buyers say whether it is wrong.

**The $10 / $100 / $1,000 rule of thumb.** With nothing else to go on, choose the order of magnitude that matches who you serve: roughly **$10/mo** for prosumer or individual products with high volume and low touch; **$100/mo** for SMB and team tools, the SaaS default; **$1,000/mo** for mid-market, business-critical, or sales-assisted products. Pick the bucket by customer and value delivered, start near the round number, and move within the bucket once signal arrives.

**Avoid the $9 trap.** Pricing ultra-low to reduce friction backfires twice: it creates false traction — signups that look like validation from people who would never pay a real price — and it traps you, because raising a price 5–10× later is far harder than starting higher, while the cheapest customers churn most and complain loudest (see [references/pricing-models.md](references/pricing-models.md) on low-price retention). Round and slightly higher beats clever and cheap.

**"Just charge $50 and see what happens."** When early Intercom agonised over pricing, Jason Fried's advice was essentially that. Stop modelling and get a real signal: if people pay without flinching, raise it; if nobody bites, a week taught you what a quarter of analysis would not.

The eight ways to structure charging — flat, usage, tier, user, feature, credit, outcome, hybrid — and the value/price ratio are covered in [references/pricing-models.md](references/pricing-models.md).

## Value metrics

The value metric is what you charge for, and it should grow as the value customers receive grows. A good one aligns price with value delivered, is easy to understand, scales as the customer grows, and is hard to game.

| Metric | Fits | Example |
|--------|------|---------|
| Per user/seat | Collaboration tools | Slack, Notion |
| Per usage | Variable consumption | AWS, Twilio |
| Per feature | Modular products | HubSpot add-ons |
| Per contact/record | CRM and email tools | Mailchimp |
| Per transaction | Payments, marketplaces | Stripe |
| Flat fee | Simple products | Basecamp |

The test is one question: as a customer uses more of this metric, do they get more value? Yes means the metric works; no means price and value have come apart. The metric then picks the model — flat, usage, tier, user, feature, credit, outcome, or hybrid — as laid out in [references/pricing-models.md](references/pricing-models.md).

## Tier structure

The good-better-best frame: a **Good** entry tier with core features, limited usage, and a low price; a **Better** recommended tier with full features, reasonable limits, and the anchor price; and a **Best** premium tier with everything, advanced features, at 2–3× the Better price.

Tiers can differ by feature gating (basic versus advanced), usage limits on the same features, support level (email to priority to dedicated), or access (API, SSO, custom branding). Detailed structures and persona-based packaging live in [references/tier-structure.md](references/tier-structure.md).

## Pricing research

**Van Westendorp** uses four questions to find the acceptable range: at what price is it too expensive to consider, too cheap to trust the quality, expensive but possibly worth considering, and a bargain. The intersections identify perceived acceptability and candidate prices to test. Treat the named "Optimal Price Point" honestly — it is a survey intersection, not proof of revenue or profit maximisation, and the four questions alone say nothing about conversion, churn, or demand at a new price.

**MaxDiff analysis** finds which features customers value most: show sets of features, ask most and least important, and let the results shape tier packaging.

Full research methods: [references/research-methods.md](references/research-methods.md).

## Raising prices

Signals the time has come — **market:** competitors have raised, prospects do not flinch, feedback says "it's so cheap"; **business:** conversion above 40%, monthly churn under 3%, strong unit economics; **product:** significant value added since the last pricing change, a more mature and stable product.

The available strategies: grandfather existing customers and charge the new price only to new ones; announce a delayed increase 3–6 months out; tie the raise to added features; or restructure the plans entirely.

Roll it out as a sequence, not a switch flip:

1. **Test on new customers first.** New signups carry no anchor and no relationship at stake, so their conversion gives a clean read on whether the market accepts the number — before a single existing account is touched.
2. **Do not grandfather forever by reflex.** It feels kind and can leave enormous money behind: a customer at $50/mo who should be at $250/mo is a $2,400/yr gap, $200/mo subsidised indefinitely across the whole base. Grandfather as a transition with a grace period, not a permanent exemption.
3. **Move small, then gradually.** Shift 5–10% of existing customers first, watch churn and support volume for a cycle, then expand in staggered waves. The blast radius stays contained and an off-ramp exists if churn spikes.
4. **Explain the why, months ahead, with a generous offer.** Usually the reason is more value shipped. Soften the landing: lock in the old price by upgrading to annual now, an extended grace window, or a one-time credit. Advance notice plus a generous option turns a resentment moment into a loyalty one.

Some churn is expected and acceptable. The customers most likely to leave over a justified increase tend to be the least profitable, highest-support, most price-sensitive accounts anyway.

## The pricing page itself

Above the fold: a clear tier comparison, the recommended tier highlighted, a monthly/annual toggle, and a primary call to action per tier. Standard supporting elements: a feature comparison table, who each tier is for, an FAQ, the annual discount called out (typically 17–20%), a money-back guarantee, and customer logos or other trust signals.

Psychology levers: anchoring (show the higher-priced option first), the decoy effect (make the middle tier the best value), charm pricing ($49 rather than $50, for value-focused buyers), and round pricing ($50 rather than $49, for premium positioning).

## Pricing page teardown

When the ask is auditing an existing page for clarity, transparency, and AI-readability — not the strategy behind it, and not conversion optimisation, which is `cro` — score two axes and return prioritised fixes:

- **Human buyer experience** — value-proposition clarity, plan differentiation, cognitive load, trust signals, pricing psychology, price transparency.
- **AI-agent readiness** — whether the LLMs and agents that increasingly shortlist tools can read and quote the pricing: machine-readable prices rather than figures locked in an image or behind "Contact us", extractable FAQ and objection coverage, per-tier depth stated in text, and structured data. Buyers now ask ChatGPT, Perplexity, or Claude "what's the best X and what does it cost?" before visiting; a page an agent cannot parse loses deals you never see.

The fast check is the **paste test**: give the pricing URL to a browsing-capable AI, or paste the rendered page text, and ask "what are the plans and prices?" A clean miss suggests agents fetching the page will struggle too — a heuristic, not proof that every agent fails.

AI-readiness fixes are usually high-impact and low-effort: prices in text, `Offer` schema. Hand implementation to **schema** for Product/Offer JSON-LD and **ai-seo** for extractability, AI-bot access, and `llms.txt`. The full 10-dimension rubric, scoring, and report template are in [references/pricing-page-teardown.md](references/pricing-page-teardown.md). *(The AI-agent-readiness lens is adapted from Kyle Poyar / Growth Unhinged.)*

## Checklist

**Before setting prices:**
- [ ] Target customer personas defined
- [ ] Competitor pricing researched
- [ ] Value metric identified
- [ ] Willingness-to-pay research conducted
- [ ] Features mapped to tiers

**Structure:**
- [ ] Number of tiers chosen
- [ ] Tiers clearly differentiated
- [ ] Price points set from research
- [ ] Annual discount strategy created
- [ ] Enterprise or custom tier planned

## Questions to settle first

1. What pricing research exists already?
2. What are current ARPU and conversion rate?
3. What is the primary value metric?
4. Who are the main pricing personas?
5. Self-serve, sales-led, or hybrid?
6. What pricing changes are under consideration?

## Related skills

- **churn-prevention** — cancel flows, save offers, revenue churn
- **cro** — pricing-page conversion
- **ai-seo** — making the page extractable and citable by AI, the teardown's second axis
- **schema** — Product/Offer structured data so machines can read tiers and prices
- **copywriting** — pricing-page copy
- **marketing-psychology** — the psychology underneath pricing
- **ab-testing** — testing pricing changes
- **revops** — deal-desk process and pipeline pricing
- **sales-enablement** — proposal templates and pricing presentations

<!-- Plain markdown only; no scripts were copied or run. -->
