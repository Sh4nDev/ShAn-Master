---
name: cold-email
description: Write and run B2B cold outbound that earns replies — cold emails, follow-ups, sending setup and deliverability, secondary domains, inbox warmup, LinkedIn outreach, multichannel cadences, cold calls, reply handling, teardown and product-led outbound. Send from secondary domains, verify lists first, turn off open tracking, and stop every channel when a prospect replies. Copy avoids AI tells. For list building see prospecting; lifecycle email see emails; call scripts see sales-enablement.
metadata:
  opencode/autoinvoke: true
  version: 2.2.0
---

# Cold Outbound That Sounds Human

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The goal is email that reads like a sharp, thoughtful peer wrote it, lands in the inbox, works with other channels, and turns replies into meetings.

## Before writing

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, legacy `product-marketing-context.md`) if present; ask only for gaps. Understand: who exactly (role, company, why them), the desired outcome (meeting, reply, intro, demo), the specific problem solved for people like them, proof (result, case study, credibility signal), and research signals (funding, hiring, posts, news, tech-stack changes). Work with what is given — a strong signal plus clear value proposition is enough; note what would strengthen it rather than blocking.

## Writing principles

**Peer, not vendor.** Contractions, plain speech, read aloud; if it sounds like marketing copy, rewrite. **Every sentence earns its place** — cut anything not moving the reader toward replying; the best cold emails feel like they could have been shorter. **Personalisation must connect to the problem:** if removing the personalised opening leaves the email intact, it is decoration; the observation should lead naturally into the reason for writing (four-level system and signals in [personalization.md](references/personalization.md)). **Lead with their world:** "you/your" dominates "I/we"; never open with who you are or what your company does. **One low-friction ask:** interest-based CTAs ("Worth exploring?", "Would this be useful?") beat meeting requests; one CTA per email, answerable in one line.

Voice target: a smart colleague sharing something relevant — conversational, not sloppy; confident, not pushy. Calibrate: C-suite gets ultra-brief, peer-level, understated; mid-level gets more specific value and detail; technical readers get precision without fluff. Avoid template-with-fields feel, compressed pitch decks, stranger-LinkedIn-DM tone, and AI markers such as "I hope this email finds you well", "I came across your profile", "leverage", "synergy", "best-in-class".

## Structures that work

No single right shape; freeform is fine when it flows. Proven forms: observation → problem → proof → ask ("noticed X, which usually means Y; we helped Z; interested?"); question → value → ask; trigger → insight → ask ("congrats on X; that usually creates Y; we have helped similar companies; curious?"); story → bridge → ask (similar company, problem, solution, relevance). Full catalogue: [frameworks.md](references/frameworks.md).

Subject lines are short, boring, internal-looking — their only job is the open. Two to four words, lowercase, no punctuation tricks, colleague-like ("reply rates", "hiring ops", "Q2 forecast"), no pitch, urgency, emojis, or the prospect's first name. Data: [subject-lines.md](references/subject-lines.md).

Follow-ups each add something new — different angle, fresh proof, useful resource; "just checking in" gives no reason to respond. Three to five emails total with widening gaps, each standing alone, and the breakup email is genuinely the last touch. Cadence and templates: [follow-up-sequences.md](references/follow-up-sequences.md).

## Deliverability before copy

Send from secondary domains, never the primary, with SPF, DKIM, and DMARC configured and mailboxes warmed 3–4 weeks. Verify every list immediately before upload and keep bounces under 2%. Turn off open and click tracking; measure replies. Include a plain-text opt-out line and postal address in every email. Domain/mailbox maths, Google/Yahoo/Microsoft rules, monitoring, and stop-loss thresholds: [deliverability.md](references/deliverability.md).

## Beyond email

Most working outbound in 2026 is multichannel. LinkedIn profile, limits, engage-then-connect sequence, message copy, and the automation decision: [linkedin-outreach.md](references/linkedin-outreach.md). How email, LinkedIn, calls, video, and ads combine by tier, with a reply on any channel stopping all of them: [multichannel-cadence.md](references/multichannel-cadence.md) (call scripts in **sales-enablement**). Plays — value-first teardowns for services, product-led outbound for self-serve SaaS, problem-led with a free sample, founder-led: [outbound-plays.md](references/outbound-plays.md).

## Handling replies

Classify every reply: positive, information request, objection, not now, referral, out of office, unsubscribe. Answer positives within minutes and book with two proposed times plus a link. What an agent may handle alone vs what needs a human: [reply-handling.md](references/reply-handling.md).

## Quality check and avoid list

Before presenting: does it sound human read aloud, free of AI tells? Would you reply to it? Does every sentence serve the reader? Is personalisation tied to the problem? One clear low-friction ask?

Avoid openings like "I hope this email finds you well" or "My name is X and I work at Y"; jargon ("synergy", "leverage", "circle back", "best-in-class", "leading provider"); feature dumps (one proof point beats ten features); HTML, images, multiple links; fake "Re:"/"Fwd:" subjects; identical templates with only {{FirstName}} swapped; 30-minute call asks in first touch; "just checking in".

AI tells prospects delete on sight: contrast reveals ("It's not about X, it's about Y") and "no X, no Y, no Z" lists; a claim trailed by comma-joined restatements; self-answered questions ("The result? 40% more meetings.") and colon reveals (a genuine question is fine); stock phrases ("Here's the thing", "I'll be honest", "Quick question" opener, "Say goodbye to", "Unlock", "Take it to the next level"); em dashes. Full blacklist in the **copywriting** skill's AI-tells reference.

## Reference data

[benchmarks.md](references/benchmarks.md) (reply rates, funnels, expert methods, mistakes), [deliverability.md](references/deliverability.md), [linkedin-outreach.md](references/linkedin-outreach.md), [multichannel-cadence.md](references/multichannel-cadence.md), [outbound-plays.md](references/outbound-plays.md), [reply-handling.md](references/reply-handling.md), [personalization.md](references/personalization.md), [subject-lines.md](references/subject-lines.md), [follow-up-sequences.md](references/follow-up-sequences.md), [frameworks.md](references/frameworks.md). Let data inform choices; it is not a checklist to satisfy.

## Tools

Setup via the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md) and its sales-outbound quick start. Sending/sequences: Instantly, lemlist, Outreach. LinkedIn steps: HeyReach, lemlist (both carry LinkedIn terms-of-service risk). Verification: Truelist, Hunter. CRM/reply logging: HubSpot, Attio, Close. Booking: Calendly, SavvyCal. Instantly webhooks (reply received, lead interested, bounced, unsubscribed) are the simplest driver for cross-channel stop and reply triage from an agent.

## Related skills

**prospecting** (list, signals, enrichment, verification — the upstream step), **copywriting**, **emails** (lifecycle, not cold), **social**, **product-marketing**, **revops** (scoring, routing, pipeline), **sales-enablement** (calls, voicemails, objections), **marketing-loops** (scheduled signal sweeps, triage, domain health).
