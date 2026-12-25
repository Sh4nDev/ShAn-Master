---
name: onboarding
description: Improve post-signup onboarding, activation, first-run experience and time-to-value — empty states, checklists, the aha moment, stalled setup and low activation rates. Signup itself belongs to signup; ongoing sequences to emails.
metadata:
  opencode/autoinvoke: true
  version: 2.0.2
---

# Onboarding and Activation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Get new users to their aha moment fast, then turn that first win into a habit that retains. Read `.agents/product-marketing.md` first if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`), asking only for what it lacks. Before recommending anything, establish the product type and core value proposition (B2B or B2C), the activation definition — which action shows a user "gets it" — and the current post-signup reality, including where people drop off.

## Four principles

1. **Time-to-value is everything.** Strip every step between signup and core value; design the **Minimum Path to Value (MPTV)**, the fewest steps to enough value for a confident decision ([references/minimum-path-to-value.md](references/minimum-path-to-value.md)).
2. **One goal per session.** The first session pursues a single successful outcome; advanced features wait.
3. **Do, don't show.** Interactive beats tutorial; doing the thing beats learning about the thing.
4. **Progress motivates.** Make advancement visible and celebrate completions.

## The psychology underneath

- **Endowed progress:** people finish faster when progress is pre-started. A checklist opening at "20% done", with a step completed on their behalf, drives roughly **+40% completion** versus starting at 0%. Never start users from nothing.
- **Peak-end rule:** memory keeps the most intense moment and the ending, not the average. Engineer a clear high point and end every session positively.
- **Goldilocks rule:** motivation peaks at the edge of ability — neither trivial nor overwhelming. Tune early steps to be achievable but real.
- **BJ Fogg model:** behaviour needs **Motivation × Ability × Prompt** converging at one moment. A step that is not happening lacks one of the three: raise motivation, ease the task, or time the prompt better.
- **Boosters and blockers** (Ramli John): treat onboarding as a race track — add accelerants (pre-filled data, templates, quick wins, celebrations) and clear friction (required fields, dead ends, confusing empty states) from the lane.

## The toolkit

Assemble from ten components, using the fewest that reach value: **welcome forms** capturing role or goal to personalise the path (keep them short — Hick's Law); **initial screens** orienting toward one clear action; **drip emails** with one concept each; **skippable tutorials** that never trap; **videos** for complex workflows; **docs/help centre** for self-serve recovery; **onboarding calls** for complex or high-value accounts; **data inputs** bringing real data in so value feels real; **checklists** of ordered, value-first steps with visible progress; and **empty states** as guided first actions rather than dead ends.

## Defining activation

Judge activation by **lead-to-customer conversion plus 90-day retention**, not lead volume — signups that neither convert nor stick are worthless. Choose the **activation model** before designing the flow, since it shapes everything downstream: freemium, free trial, paid trial, money-back, or consultation. [references/activation-models.md](references/activation-models.md) covers the five models, the credit-card tradeoff, Model-Market Fit, and the Evernote-versus-Notion parable.

### Finding the aha moment honestly

1. Set signup as time zero, define an early activation window and a separate retention outcome after it — for example first-seven-day actions against week-four return activity, with windows fitted to product cadence.
2. Include every eligible signup with full follow-up through the retention window. Show recent immature cohorts separately; never count them as churned, and never restrict the denominator to users who already activated.
3. Compare only actions inside the early window. Behaviour during the retention window cannot predict itself: a week-four return is not an early predictor of week-four retention.
4. Treat correlated events and frequency thresholds as hypotheses. Report counts, uncertainty and acquisition/product segments, and confirm the definition on a later mature cohort before adopting it.
5. Test whether an onboarding intervention actually improves retention or conversion. Correlation alone never proves forcing the action causes retention.

Amplitude's [Compass setup](https://amplitude.com/docs/analytics/charts/compass/compass-aha-moment) separates early actions from later retention and requires time for every cohort member to retain; its [interpretation guide](https://amplitude.com/docs/analytics/charts/compass/compass-interpret-1) distinguishes correlation from causation.

Typical activation events: project management — first project created plus a team member added; analytics — tracking installed and first report seen; design tool — first design created and exported or shared; marketplace — first transaction completed. Track the percentage of signups activating, time to activation, steps to activation, and activation by cohort and source.

## Designing the flow

**The first 30 seconds.** Product-first suits simple, B2C and mobile products but risks blank-slate overwhelm; guided setup suits products needing personalisation but adds friction before value; value-first with demo data avoids the blank slate but may not feel real. Whichever is chosen: one clear next action, no dead ends, progress indication on multi-step paths.

**Checklists** fit multi-step setup, feature-rich products and self-serve B2B. Keep 3-7 items ordered by value with quick wins first, a progress bar or completion percentage, celebration on completion, and a dismiss option — never trap users.

**Empty states** explain what the area is for, show what it looks like populated, offer a clear primary action to add the first item, and optionally pre-populate example data.

**Tooltips and tours** suit complex UI, non-obvious features and easily missed power features: maximum 3-5 steps, dismissable anytime, never repeated for returning users.

## Email and in-app, coordinated

Trigger-based email: welcome immediately; incomplete-onboarding nudges at 24h and 72h; celebration plus next step on activation; feature discovery on days 3, 7 and 14. Email reinforces in-app actions rather than duplicating them, drives back into the product with a specific CTA, and personalises from actions already taken.

## Stalled users

Define "stalled" explicitly (days inactive, incomplete setup), then re-engage in layers: an email sequence reminding them of the value, addressing blockers and offering help; in-app recovery that welcomes them back to where they left off; and personal human outreach for high-value accounts.

## Measurement

Watch activation rate, time to activation, onboarding completion, and Day 1/7/30 retention. Funnel the drop-off step by step — Signup → Step 1 → Step 2 → Activation → Retention (illustratively 100% → 80% → 60% → 40% → 25%) — and attack the biggest drop first.

## Deliverables

An **audit** gives, per issue: finding, impact, recommendation, priority. A **flow design** gives the activation goal, the step-by-step flow, checklist items, empty-state copy, email triggers and a metrics plan.

## Patterns by product type

| Type | Key steps |
|---|---|
| B2B SaaS | Setup wizard → first value action → team invite → deep setup |
| Marketplace | Complete profile → browse → first transaction → repeat loop |
| Mobile app | Permissions → quick win → push setup → habit loop |
| Content platform | Follow/customise → consume → create → engage |

Experiment around flow simplification (step count, ordering), progress and motivation mechanics, personalisation by role or goal, and support availability; a comprehensive list sits in [references/experiments.md](references/experiments.md).

## References

- [references/minimum-path-to-value.md](references/minimum-path-to-value.md) — MPTV, Hick's Law, the inventory→remove→reconstruct process, abandonment benchmarks (40–60% after one session; 75–80% within day one), and Stripe, Calendly and Notion patterns.
- [references/activation-models.md](references/activation-models.md) — the five models, credit-card tradeoff, Model-Market Fit, Evernote vs Notion.
- [references/experiments.md](references/experiments.md) — A/B test and experiment ideas in depth.

## Questions that matter

Which early action predicts later retention, over what activation window and fully observed cohort? What happens immediately after signup? Where do users drop off today? What activation rate is targeted? Does cohort analysis comparing successful and churned users exist?

## Related skills

**signup** (before onboarding) · **emails** (onboarding series) · **paywalls** (converting during or after onboarding) · **ab-testing** (testing changes)
