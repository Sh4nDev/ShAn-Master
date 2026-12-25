---
name: sms
description: Use to plan, build or improve SMS, MMS and WhatsApp marketing — welcome flows, abandoned-cart texts, post-purchase and win-back sequences, promotional sends, transactional and auth messages — and for questions on Klaviyo SMS, Postscript, Attentive, Twilio, A2P 10DLC, TCPA, short codes, toll-free numbers, WhatsApp Business API, templates and click-to-WhatsApp. Email sequences belong to emails, copy framing to copywriting, phone-capture popups to popups.
metadata:
  opencode/autoinvoke: true
  version: 1.1.0
---

# SMS and WhatsApp Marketing

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build messaging programmes that earn revenue or activation while staying inside TCPA and carrier rules. Audience: DTC brands, mobile apps, and SaaS products where engagement is high enough to justify the channel.

## Context first

Read `.agents/product-marketing.md` if it exists (older setups: `.claude/product-marketing.md`, legacy `product-marketing-context.md`), then ask only about gaps:

- **Business type** — B2C e-commerce/DTC, B2B SaaS, mobile app, services or fintech; order volume or list size, since SMS economics depend on scale; geographic mix, because US and EU compliance differ sharply
- **Current state** — any existing SMS programme (platform, list size, opt-in and opt-out rates, revenue per send), the email programme SMS will layer onto, and number type: short code, toll-free or 10DLC long code
- **Compliance posture** — A2P 10DLC registration done for the US, opt-in mechanism in use (checkbox, keyword, double opt-in), SMS disclosures present in privacy policy and terms
- **Goal** — revenue, activation, or transactional messaging

## Choosing between SMS and email

SMS is not a shorter email. Deploy it where immediacy wins:

| Situation | Channel | Reason |
|---|---|---|
| Abandoned cart | SMS first | Around 98% opened within 3 minutes, versus roughly 20% of email in 24 hours |
| Order and shipping updates | SMS | Customers want these now, on their phone |
| Flash sale or limited drop | SMS | An urgency channel, read immediately |
| Auth codes / 2FA | SMS or app | Latency-sensitive; must land in seconds |
| Welcome series | Email primary, SMS layer | Email carries long-form content |
| Educational nurture | Email | Too much text for SMS, and costs accumulate |
| Newsletter | Email | Simply the wrong channel for SMS |
| Win-back | Both | SMS for the strong nudge, email for offer detail |
| Post-purchase upsell | SMS | High open rate riding purchase momentum |

Opt-in is what earns the right to interrupt. If a message could wait 24 hours without losing value, it belongs in email.

## WhatsApp

Where most customers sit outside the US — LATAM, Europe, Africa, the Middle East, India, Southeast Asia — WhatsApp often outperforms SMS for the same flows, under different rules:

- Free-form messages are allowed only inside the **24-hour window** after the customer's last message; outside it, a Meta-approved template is required
- Templates fall into marketing, utility and authentication categories; cart reminders and anything promotional count as marketing
- Pricing is per message since July 2025: every marketing template is charged, and from October 2026 service replies and in-window utility messages are charged too
- Blocks and reports lower the quality rating and can shrink daily messaging limits
- Meta currently does not deliver marketing templates to US numbers, so US marketing stays on SMS

Window mechanics, templates, opt-in, quality tiers, pricing, click-to-WhatsApp ads and playbooks: [references/whatsapp.md](references/whatsapp.md).

## Compliance before anything else

This is the foundation, not an afterthought — a single TCPA class-action settlement runs $5M–$40M.

**US, TCPA.** Marketing SMS requires express written consent; implied consent does not count. Disclosure at opt-in must state the programme name, expected frequency ("up to 4 msgs/month"), STOP/HELP instructions, "Msg & data rates may apply", and a link to terms. Honour STOP and its variants (END, CANCEL, UNSUBSCRIBE, QUIT) within seconds, every time. Answer HELP with brand name, STOP information and a support contact. Respect quiet hours: no marketing before 8am or after 9pm recipient-local, and since carrier rules and state laws (Florida, Oklahoma, Washington among them) run stricter than federal, default to 9am–8pm local. Keep auditable consent records: timestamp, opt-in source, and the exact disclosure text shown.

**US, A2P 10DLC (required since 2022).** Application-to-Person long codes must be registered through The Campaign Registry (TCR) via the SMS platform. Unregistered traffic is throttled or stopped, carriers filter it, and messages can show "delivered" while never arriving. Registration covers brand identity verification, campaign use case (marketing, account notification, OTP and so on), sample messages, opt-in mechanism and opt-out language — and the registered samples must match what is actually sent.

**EU/UK.** GDPR-derived consent: explicit opt-in with no pre-checked boxes, withdrawal as easy as giving consent, data-subject access requests applying to SMS records, and the ePrivacy Directive layered over GDPR.

**Canada, CASL.** Express consent, sender identification and an unsubscribe in every message; implied consent covers existing business relationships within 24 months; penalties reach CAD $10M per violation.

Full detail, edge cases, opt-in copy and STOP/HELP templates: [references/compliance.md](references/compliance.md).

## Number types in the US

| Type | Throughput | Cost | Fits | Trust |
|---|---|---|---|---|
| Short code (5–6 digits) | 100+ msg/sec | $500–$1,000/mo plus setup | High-volume marketing | Highest, carrier-vetted |
| Toll-free (1-8XX) | ~3 msg/sec | $10–$30/mo | Mid-volume, B2C support | Medium-high, carrier-verified |
| 10DLC long code | 1–250 msg/sec | $2–$10/mo | SMB, conversational, transactional | Medium, needs A2P registration |

Rule of thumb by list size: under 10K use 10DLC, 10K–100K toll-free, 100K+ a short code.

## Operating principles

**Sends cost money.** At $0.0075–$0.04 per send plus carrier fees, 100K messages cost $750–$4,000. That economics forbids blasting; segment hard.

**Opt-in quality beats volume.** Email-to-SMS opt-in typically converts at 5–25%. A clean list of 10K outperforms a poor list of 100K.

**Each message justifies itself.** The recipient handed over their phone number; if they would not be glad to receive this text, do not send it.

**Brevity is billing.** 160 GSM-7 characters make one segment; 161+ means two segments and double billing. Emojis force UCS-2 encoding at 70 characters per segment. Plan segment counts deliberately.

**One call to action, one link.** Short links are mandatory (`klvy.co`, `txt.attn.tv`, or a branded short domain), with UTM parameters on every link.

**Identify the sender inline.** Begin with "From [Brand]:" or a branded short code on every send, automated flows included — recipients cannot see a from-address, so identity must live in the message.

## Sequence designs

**Welcome / opt-in confirmation, immediate.** First send confirms and delivers the reward: "From Acme: Thanks for joining! Here's 10% off: ACME10. Use at checkout: acme.co/sale. Reply STOP to opt out." An optional second send 24 hours later reminds and showcases best sellers.

**Abandoned cart**, usually the highest-ROI e-commerce flow: 30 minutes after abandonment, a reminder with the cart link; 4 hours later, soft urgency with social proof; optionally at 24 hours, a discount if margin allows. Never discount in the first message — that trains customers to abandon on purpose. Hold it for send two or three.

**Browse abandonment:** one send an hour after browsing, product plus "Thinking it over?" and a link.

**Post-purchase:** immediate order confirmation with delivery ETA (transactional, separate consent basis), then two days after delivery a check-in with a review prompt and cross-sell.

**Win-back:** at 60–90 days since last purchase, a "we miss you" with curated picks; 14 days later a discount; 14 days after that, a final opt-out warning and last chance.

**Promotional campaigns** — flash sales, drops, launches, BFCM — get one or two sends at most, scheduled against email to avoid a same-day double-tap.

**Transactional** messages (order updates, shipping, delivery, auth codes, account alerts) sit in a separate compliance bucket: generally acceptable without marketing consent when tied to a transaction the user initiated, but still subject to A2P 10DLC registration in the US.

Full templates with copy and timing: [references/sequence-templates.md](references/sequence-templates.md).

## Copy rules

Structure each message as sender ID, a hook whose first five words earn the read, specific value, a single CTA with short link, and the compliance footer "Reply STOP to opt out" — required on the opt-in confirmation and at least quarterly after that, and carrier-recommended on every promotional message.

Length economics: 160 GSM-7 characters is one segment and the target; emojis, accented characters or curly quotes switch to UCS-2 at 70 characters per segment; 161–306 characters is two concatenated segments, acceptable for richer messages at double cost; MMS with an image and up to 1,600 characters costs 3–5x SMS, reserved for high-impact moments.

Voice: conversational rather than corporate, like texting a friend; no subject line, formatting or marketing-speak; emojis sparingly, one per message at most; ALL CAPS reads as shouting except for codes such as ACME10.

Personalise with a first-name token where available (worth roughly 20% CTR), recent product or category browsing, and location-based offers. Do not fake intimacy — "Hey friend!" backfires. Copy patterns with character counts: [references/sequence-templates.md](references/sequence-templates.md).

## Platforms

| Platform | Best for | Native MCP | Cost |
|---|---|---|---|
| Klaviyo SMS | DTC e-commerce already on Klaviyo email | Yes | $$ |
| Postscript | DTC Shopify, deep integration | No | $$ |
| Attentive | Mid-market and up, full-service | No | $$$ |
| Twilio | Custom builds, transactional, developers | No | $ raw API |
| Brevo SMS | EU-focused email plus SMS | Yes | $ |
| SimpleTexting | SMB simplicity | No | $ |
| Customer.io | Behaviour-based automation with SMS | No | $$ |

Quick picks: Klaviyo email plus DTC means Klaviyo SMS; Shopify wanting deeper SMS features means Postscript; custom product messaging or B2B transactional/auth means Twilio, or Customer.io for behaviour-driven flows. Deep dives: [references/platforms.md](references/platforms.md).

## Measurement

| Metric | Signals | Healthy range, DTC e-commerce |
|---|---|---|
| Opt-in rate | Top-of-funnel health | 5–25% of email subscribers |
| CTR | Message relevance | 8–15%, versus ~3% for email |
| Conversion per send | Revenue impact | 1–5% per promotional send |
| Revenue per send | Channel economics | $0.20–$2.00 |
| Opt-out rate per send | Audience fatigue | Under 2%; under 0.5% promotional |
| Cost per send | Cost discipline | $0.0075–$0.04 |
| List growth | Momentum | 5–15%/month early, 1–3% steady-state |

Tag every link `utm_source=sms&utm_medium=sms&utm_campaign=[campaign-name]`, and attribute SMS-driven sessions, last-click revenue and assisted conversions. Compare LTV of SMS subscribers against email-only — SMS opt-ins typically run 1.5–3x. Test send time, copy length versus MMS, discount amount and trigger timing, personalisation tokens, and CTA wording ("Shop now" versus "See it" versus "Last chance"). Use **ab-testing** for test design and **analytics** for attribution.

## Delivering a plan

Return, in order: a compliance check flagging blockers first (A2P 10DLC status, opt-in mechanism); strategy ranking which flows to build first by ROI for this business model; sequence designs with trigger, delay, copy including character counts, CTA and segmentation; a platform recommendation based on stack, list size and complexity; a measurement plan with KPIs, benchmarks and an A/B test queue; and the compliance footer with STOP/HELP templates. Be specific — "30 minutes after cart abandon, again at 4 hours, discount at 24 hours", never "send at the right time".

## Questions and common mistakes

Ask: US, EU or both; whether A2P 10DLC registration is complete; platform in use or under consideration; email list size and SMS opt-in rate; sequences already running; business type; and whether the goal is revenue, activation, retention or transactional.

Mistakes that recur: skipping A2P registration so messages are filtered away; treating SMS like email with daily blasts until opt-outs kill the list; discounting in the first cart message; generic sender identity without the brand in the text; ignoring quiet hours and sending at 6am local; missing STOP/HELP handling; emoji overload forcing UCS-2 and doubling cost; registered sample messages not matching actual sends, which carriers flag and block; no conversion tracking, leaving channel ROI unjustifiable; and unthrottled bulk bursts triggering carrier filtering.

## Tools and neighbours

Implementation guides are in the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md): Klaviyo (e-commerce email plus SMS, MCP available), Postscript (deepest Shopify integration), Attentive (mid-market+ full-service), Twilio (raw API, transactional, dev-first), Plivo (lower per-send cost alternative), AudienceTap (AI-forward DTC, on-pack QR opt-in), Brevo (EU email plus SMS, MCP available) and Customer.io (behaviour-based automation), each with a guide under `tools/integrations/`.

Related skills: **emails** as the sister channel carrying long-form content while SMS carries urgent nudges, **copywriting** for copy at scale, **popups** for phone capture, **churn-prevention** for combined win-back, **onboarding** for milestone nudges, **analytics** for attribution and revenue-per-send, **ab-testing** for test design, and **lead-magnets** for opt-in incentives such as 10% off for joining.
