---
name: marketing-loops
description: "Set up recurring, self-running marketing workflows — repeatable loops an agent runs weekly, daily or on a trigger instead of one-off tasks: weekly reviews, ad-fatigue checks, content refresh, churn watch, ranking-drop alerts, an SEO operator, an outbound/AI-SDR routine with reply triage. One-off ideas belong to marketing-ideas; the experimentation loop to ab-testing."
metadata:
  opencode/autoinvoke: true
  version: 1.6.1
---

# Marketing Loops: Work That Runs Itself

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A **marketing loop** is a repeatable workflow an AI agent runs on a cadence, with a defined trigger, a bounded set of steps, a self-check, and an explicit stopping condition. It turns tasks that otherwise rely on memory — the weekly SEO opportunity scan, the ad-fatigue refresh, the churn-signal watch — into always-on systems.

Think of it as the operational cousin of `marketing-ideas`: ideas say what to try once; loops say what to keep doing on schedule, wiring the other marketing skills together to do it.

## Setting one up

Read `.agents/product-marketing.md` first if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`), asking only for what is missing. Then:

1. **Clarify the job** — which outcome does the loop protect or grow: rankings, ad efficiency, activation, retention, revenue, referrals?
2. **Pick a loop** from `references/loop-catalog.md`, or adapt the closest match.
3. **Tune cadence** to how fast the signal actually moves (rule below).
4. **Fix the human checkpoint** — what runs autonomously versus what gets staged for approval before publishing or spending (`references/loop-guardrails.md`).
5. **Schedule it.**

Building several loops, or a whole marketing operating system? `references/loop-orchestration.md` covers composition and adoption order: start with tracking plus a weekly review, never everything at once.

## Anatomy: nine required parts

Every catalog loop has all nine. Author or adapt one and fill every part — a loop without a stop condition, self-check or state handling is a liability.

| Part | Defines |
|---|---|
| Check cadence | How often it *looks* — weekly, daily, on-trigger — matched to signal speed |
| Acts when | The condition for actually *doing* something versus checking and skipping; most runs of a good loop end "checked, nothing to do" |
| Purpose | The one outcome it exists to move |
| Skills used | Which marketing skills each iteration orchestrates |
| Loop body | The ordered steps of an iteration |
| Self-check | Verification before acting, so noise, seasonality or a tracking bug triggers nothing |
| State / idempotency | What it remembers between runs — last-run marker, dedupe key, cooldown, "already handled" set. Without this, loops double-act, re-nag and re-alert. Non-negotiable for anything scheduled; patterns in `references/loop-state.md` |
| Stop / bail-out | When it skips, halts, escalates or disables itself, and what happens on error. Every loop needs one, heartbeat loops included — theirs is "manual disable + error-halt", never "n/a" |
| Output | Where results land: file, PR, staged draft, notification, report |

The check/act split matters. A churn loop might check daily but act only when an account crosses a risk threshold and has not been contacted inside the cooldown. Conflate the two and the loop either misses the window or spams.

## The cadence rule

Match cadence to signal speed, not to how often an update would feel nice.

| Signal | Sensible cadence | Why |
|---|---|---|
| Rankings, backlinks, domain authority | Weekly | Slow-moving; daily checks read noise |
| Ad fatigue, CPA drift | Every 2–3 days | Meta/Google feedback loops run in days, not hours |
| Activation / onboarding funnel | Weekly | Needs enough signups for significance |
| Churn signals | Daily or on-trigger | The intervention window is short |
| Content / copy decay | Monthly | Erosion is gradual |
| Competitor changes | Weekly | Infrequent, but they matter |
| Social listening / mentions | Daily | Engagement windows close fast |

Over-frequent loops are the commonest failure: busywork, burned budget, and output everyone learns to ignore.

## When not to loop

Skip the loop, or mandate a human checkpoint, when: **strategy or creative direction is the real work** (loops maintain and optimise; they do not set positioning, invent campaigns or make brand calls); **the action publishes or spends unreviewed** (auto-drafting an ad, email or post is fine; auto-publishing or auto-shifting budget needs a checkpoint unless autonomous action was explicitly authorised with caps and allowlists); **the signal is too sparse** (a weekly conversion-rate loop on 40 visitors measures noise); or **it is a vanity loop** — if nobody acts on the output, delete it, because a dashboard email nobody reads is worse than nothing.

Anything that sends, spends, publishes or touches personal data gets `references/loop-guardrails.md`: the two-tier action model (autonomous-safe versus gated), spend/send caps, CAN-SPAM/GDPR/FTC/ToS rules, the always-escalate list, and a required kill switch.

## Scheduling

Loop bodies are agent-agnostic; scheduling depends on environment. In **Claude Code**: `/loop` for self-paced runs until a condition, `ScheduleWakeup` for dynamic pacing that reacts to state, `CronCreate` for fixed cron — with a loop-mechanics skill such as `loopify` if installed to choose and tune. With **any agent plus cron**, wrap the body as a scheduled prompt or script (`0 9 * * 1` for Mondays 9am). And **manual cadence** is legitimate: "run this skill every Monday" is a fine loop for high-judgment work, since the value is the repeatable body, not the automation. Default to time-of-day cron for review-style loops (weekly review, ranking watch) and dynamic pacing for monitor-until-threshold loops (churn watch, launch-day tracking).

## The catalog and the operators

`references/loop-catalog.md` holds 58 complete, adaptable loop specs across SEO & Content, Paid, Earned/Social/Partnerships, Outbound, Activation, Retention, Revenue, Referral & Advocacy, and Ongoing Ops. Start there and tune the closest match to product, stage and tooling.

Two bundles cover whole channels. The **SEO operator** (`references/seo-operator.md`) combines the SEO loops — site health, claim drift, striking-distance push, AI-answer check, keyword gap, content decay, competitor watch and more — into one schedule with shared memory in `.agents/seo/`, a first-run checklist, operating rules, a writing gate and a one-screen weekly report. The **outbound operator** (`references/outbound-operator.md`) runs day-to-day outbound — signal sweeps, staged outreach, reply triage, sending-domain health, weekly sequence retros — with a brief, approved claims, tiered approval rules, shared memory in `.agents/outbound/`, and a weekly report.

When nothing fits, author from `references/loop-template.md`: fill-in prompts, a worked before/after, a ship checklist. Fill all nine parts; if the self-check, state/idempotency and stop/bail-out cannot be answered concretely, the loop is not ready.

## Anti-patterns and honest language

Avoid: looping without a stop condition (runaway spend, infinite churn); one cadence for every loop (most run too often and get ignored); no self-check (acting on noise or a tracking bug); no checkpoint on spend/publish; building ten loops at once (prove one earns its keep, then add).

Banish the hype vocabulary — "set it and forget it", "fully autonomous marketing", "AI does everything", "10x on autopilot", "growth hacking machine". Loops are disciplined systems with checkpoints. Describe them honestly.

## Related skills

**marketing-ideas** (what to try once; loops operationalise what is worth repeating) · **ab-testing** (the experimentation loop: hypothesis, test, promote winner, repeat) · **analytics** (where most loops read their act/don't-act signal) · the channel skills the bodies orchestrate — `ads`, `seo-audit`, `emails`, `social`, `churn-prevention`, `pricing`, `referrals`
