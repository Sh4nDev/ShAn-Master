---
name: emails
description: Create or optimise email sequences, drip campaigns, automated flows, and lifecycle programmes — welcome, nurture, onboarding, re-engagement, trigger-based, and cadence design. Copy avoids AI tells and fake Re: subject lines. Cold outbound belongs to cold-email; in-app onboarding to onboarding.
metadata:
  opencode/autoinvoke: true
  version: 2.1.4
---

# Designing Email Sequences

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build sequences that nurture relationships, prompt action, and move people toward conversion.

## Reference routing

Load the matching reference before drafting or auditing that part; combine when flow design and copy are both in scope. Welcome, nurture, re-engagement, and product-onboarding flows → [sequence-templates.md](references/sequence-templates.md) (goals, timing, order, conversion actions). Missing lifecycle emails or audits across onboarding, retention, billing, usage, win-back, campaigns → [email-types.md](references/email-types.md) (purposes, triggers, audiences, audit checklist). Individual email copy, CTA, personalisation, segmentation → [copy-guidelines.md](references/copy-guidelines.md) (structure, tone, length, merge fields, dynamic content, testing).

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, legacy `product-marketing-context.md`) before asking, including its Learnings section so tested angles, offers, and formats are not re-proposed as new. Establish sequence type (welcome/onboarding, lead nurture, re-engagement, post-purchase, event-based, educational, sales), audience context (who, entry trigger, existing knowledge and beliefs, current relationship), and goals (primary conversion, relationship building, segmentation, definition of success).

## Principles

One email, one job, one main CTA. Value before the ask — usefulness and trust earn the right to sell. Relevance beats volume: fewer, better, segmented emails. Every email moves the reader somewhere, with useful links and obvious next steps.

## Length, timing, subject, preview

Typical lengths: welcome 3–7 emails, lead nurture 5–10, onboarding 5–10, re-engagement 3–5, adjusted for sales cycle, product complexity, and relationship stage. Timing: welcome immediately, early sequence 1–2 days apart, nurture 2–4 days, long-term weekly or bi-weekly. Avoid weekends for B2B, test them for B2C, send at local time.

Subjects: clear over clever, specific over vague, benefit- or curiosity-driven, ideally 40–60 characters; test emoji since they polarise. Patterns: question ("Still struggling with X?"), how-to with timeframe, number ("3 ways to [benefit]"), direct ("[First name], your [thing] is ready"), story tease ("The mistake I made with [topic]").

Preview text extends the subject in about 90–140 characters without repeating it, completing the thought or adding intrigue.

## Sequence blueprints

**Welcome (post-signup):** 5–7 emails over 12–14 days to activate, build trust, convert — welcome plus promised value immediately; quick win day 1–2; story/why day 3–4; social proof day 5–6; objection handling day 7–8; core feature day 9–11; conversion day 12–14.

**Lead nurture (pre-sale):** 6–8 emails over 2–3 weeks — lead magnet plus intro immediately; topic expansion day 2–3; problem deep-dive day 4–5; solution framework day 6–8; case study day 9–11; differentiation day 12–14; objection handler day 15–18; direct offer day 19–21.

**Re-engagement:** 3–4 emails over 2 weeks after 30–60 days inactive, to win back or clean the list — genuine check-in, value reminder of what's new, incentive offer, last chance to stay or unsubscribe.

**Product onboarding:** 5–7 emails over 14 days toward activation, the aha moment, and upgrade, coordinated with in-app onboarding so email supports rather than duplicates — welcome plus first step immediately; getting-started help day 1; feature highlight day 2–3; success story day 4–5; check-in day 7; advanced tip day 10–12; upgrade/expand day 14+.

Detailed templates: [references/sequence-templates.md](references/sequence-templates.md).

## Lifecycle email catalogue

Onboarding: new-user and new-customer series, step reminders, invites. Retention: upgrade to paid or higher plan, review requests, proactive support, usage reports, NPS surveys, referral programme. Billing: annual switch, failed-payment recovery, cancellation survey, renewal reminders. Usage: daily/weekly/monthly summaries, key-event notifications, milestone celebrations. Win-back: expired trials, cancelled customers. Campaigns: monthly roundup/newsletter, seasonal promotions, product updates, industry news, pricing updates. Detail: [references/email-types.md](references/email-types.md).

## Copy guidelines

Structure each email as hook, context (why it matters to them), value, CTA, warm human sign-off. Format with 1–3 sentence paragraphs, white space, scannable bullets, sparing bold, mobile-first. Tone conversational, first- and second-person, active voice; read aloud to check it sounds like a person.

Lengths: 50–125 words transactional, 150–300 educational, 300–500 story-driven. Buttons for primary actions, links for secondary, one clear primary CTA, button text as action plus outcome. Personalisation and testing detail: [references/copy-guidelines.md](references/copy-guidelines.md).

**No AI tells.** Subscribers recognise generated email quickly and stop reading; write from the specific thing they should know or do. Never use contrast reveals ("It's not X, it's Y" — state Y with its reason), negation lists ("No X, no Y, no Z" — one plain absence like "No card required" is fine), trailing pile-ons of restating clauses, self-answered questions or colon reveals ("The result? 3x faster"), stock phrases ("Say goodbye to", "X, reimagined", "Unlock the power of", "Take it to the next level", "Here's the thing"), or em dashes in subjects/previews and more than one or two in a long email. Email-specific: no subject bait (fake "Re:"/"Fwd:", "You won't believe...", "🔥 Big news" — the subject should hold up alone), no stock openers ("I hope this email finds you well", "Just checking in", "Great news!"), no sign-off filler ("Feel free to reach out...") — ask one specific action or end. Full blacklist in the **copywriting** skill's AI-tells reference.

## Output format

Sequence overview: name, trigger, goal, length, timing, exit conditions. Per email: number and purpose, send timing, subject, preview, full body, CTA button text and destination, segment/conditions. Plus a metrics plan with benchmarks.

Ask what triggers entry, the primary goal, what recipients already know, what other emails they receive, and current performance.

## Tools and related skills

[Tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md): Customer.io (behaviour-based automation), Mailchimp (SMB, MCP), Nitrosend (AI-native sequences via prompts, MCP), Resend (developer transactional, MCP), SendGrid (transactional at scale), Kit (creator/newsletter).

Related: **lead-magnets**, **churn-prevention**, **onboarding**, **copywriting**, **ab-testing**, **popups**, **revops**.
