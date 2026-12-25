---
name: ab-testing
description: Plan, design, run, and interpret A/B tests and wider growth-experiment programmes. Use for split tests, variant copy, multivariate tests, hypotheses, statistical significance, test duration, experiment backlogs, ICE scoring, velocity, and deciding which version performs better. For tracking setup see analytics; for page conversion work see cro.
metadata:
  opencode/autoinvoke: true
  version: 2.0.2
---

# Designing Experiments That Give a Clear Answer

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

An experiment is useful only when its result can support a decision. Design for that from the start: a stated expectation, enough data, one interpretable change, and a stopping rule agreed before launch.

## Before designing anything

Look first for existing product-marketing context in `.agents/product-marketing.md`, `.claude/product-marketing.md`, or the older `product-marketing-context.md`. Read what is there and ask only about gaps.

Establish three things:

1. **Purpose** — what outcome should improve, and what change is proposed?
2. **Starting point** — baseline conversion rate and available traffic.
3. **Limits** — build effort, deadline, and testing tools on hand.

## Four working rules

- **Predict, don't fish.** A test begins with a reasoned forecast, not curiosity about whatever happens.
- **Change one thing.** Bundled changes leave you unable to say which element caused the result.
- **Fix the method in advance.** Decide sample size beforehand and do not stop early because early numbers look exciting.
- **Judge on value.** One primary metric carries the decision; supporting metrics explain it, and guardrails catch harm.

## Writing the hypothesis

Use this shape:

```text
Because [evidence or observation],
we believe [the change]
will produce [expected effect]
for [audience].
We will judge it by [metric and threshold].
```

Weak: "A different button colour might get more clicks."

Strong: "Heatmaps and user feedback show visitors struggle to spot the call to action, so a larger, higher-contrast button should lift CTA clicks by at least 15% among new visitors, measured as page-view to signup-start click-through."

## Choosing a test format

| Format | What it compares | Traffic demand |
|---|---|---|
| A/B | Two versions, one change | Moderate |
| A/B/n | Several variants | Higher |
| MVT | Combinations of several changes | Very high |
| Split URL | Variants on separate URLs | Moderate |

## How much data you need

Approximate visitors required per variant:

| Baseline rate | Detect 10% lift | Detect 20% lift | Detect 50% lift |
|---|---:|---:|---:|
| 1% | 150k | 39k | 6k |
| 3% | 47k | 12k | 2k |
| 5% | 27k | 7k | 1.2k |
| 10% | 12k | 3k | 550 |

Calculators: [Evan Miller](https://www.evanmiller.org/ab-testing/sample-size.html) and [Optimizely](https://www.optimizely.com/sample-size-calculator/). Deeper tables and duration maths live in [references/sample-size-guide.md](references/sample-size-guide.md).

## Picking metrics

- **Primary:** the single measure tied directly to the hypothesis; this calls the test.
- **Secondary:** context that helps explain why the primary moved.
- **Guardrail:** anything that must not deteriorate; a serious guardrail drop is grounds to stop.

Pricing-page example: primary = plan-selection rate; secondary = time on page and plan mix; guardrails = support tickets and refund rate.

## Building variants

Things worth varying include headline angle, value proposition, specificity and tone; layout, colour, imagery and hierarchy; CTA wording, size, placement and count; and which information appears, in what order and quantity, including social proof.

Keep each variant to one meaningful, noticeable change that actually embodies the hypothesis. Timid tweaks produce undetectable effects.

## Splitting traffic

| Split | Use it when |
|---|---|
| 50/50 | Default for a standard A/B test |
| 90/10 or 80/20 | You want to limit exposure to a risky variant |
| Gradual ramp | Technical risk needs containing first |

Returning users should keep seeing their assigned variant, and exposure should stay balanced across times of day and days of week.

## Implementation routes

- **Client-side:** JavaScript alters the page after load. Fast to ship, but can flicker. Tools include PostHog, Optimizely, VWO.
- **Server-side:** the variant is decided before rendering. No flicker, but needs developer work. Tools include PostHog, LaunchDarkly, Split.

## Running it cleanly

Pre-launch, confirm: hypothesis written down; primary metric chosen; sample size calculated; variants built correctly; tracking verified; every variant QA'd.

While it runs, watch for technical faults, check segment quality, and note outside events that could distort results. Do not edit variants mid-flight, pour in traffic from new sources, or peek and call it early — early stopping on a lucky streak is a classic source of false positives. Commit to the planned sample and let it finish.

## Reading the result

For a fixed-horizon test specified in advance, compare the p-value with your chosen significance level, commonly α = 0.05. A p-value is the probability, *assuming the null model and its assumptions hold*, of seeing a result at least as extreme as the one observed. It is not the probability the result is random, that the null is true, or that the variant wins again. Likewise, a 95% confidence interval comes from a procedure with 95% coverage across repeated samples; it is not a 95% posterior probability that this interval holds the true effect. Always report effect size and interval next to any p-value, and follow the planned analysis and stopping rule — sequential and Bayesian methods carry their own interpretations, and a platform's "confidence" score is not automatically a fixed-horizon p-value. See the [ASA p-value statement](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf). Statistical significance by itself neither proves business value nor obliges you to ship.

Work through these questions:

1. Did it reach the planned sample? If not, treat findings as preliminary.
2. Is the effect significant, judged with its confidence interval?
3. Is the size meaningful against the minimum detectable effect, and what would it be worth at scale?
4. Do secondary metrics tell the same story?
5. Did any guardrail worsen?
6. Do segments differ — mobile vs desktop, new vs returning?

| Outcome | What to do |
|---|---|
| Significant winner | Weigh effect size, uncertainty, and guardrails before shipping |
| Significant loser | Keep control; record what was learned |
| No significant difference | Report the interval — it may still permit worthwhile benefit or harm, or may rule out effects worth chasing. Do not extend a finished fixed-horizon test until it turns significant; design a fresh test if needed |
| Mixed signals | Check data quality and the planned metrics; treat unplanned segment findings as exploratory and confirm them separately |

## Recording every test

Log the hypothesis, variants with screenshots, results (sample, metrics, significance), the decision, and the lesson. Templates are in [references/test-templates.md](references/test-templates.md).

## Running experimentation as a programme

Single tests help; a steady programme compounds. The loop:

```text
1. Generate hypotheses from data, research, competitors, customer feedback
2. Rank them with ICE scoring
3. Design and run the test
4. Analyse with statistical discipline
5. Add winners to a playbook
6. Turn learnings into new hypotheses
→ repeat
```

Where hypotheses come from:

| Source | Signal to mine |
|---|---|
| Analytics | Drop-off points, weak pages, underperforming segments |
| Customer research | Pain, confusion, unmet expectations |
| Competitors | Features, messaging, UX patterns you lack |
| Support tickets | Repeated questions or complaints in conversion flows |
| Heatmaps / recordings | Hesitation, rage clicks, abandonment |
| Past experiments | Losing tests often point to a new angle |

**ICE scoring:** rate Impact (how much it could move the primary metric), Confidence (how sure you are, from evidence rather than gut feel), and Ease (speed and cost to ship and measure) from 1–10 each. ICE = (Impact + Confidence + Ease) / 3. Run the highest scores first and re-score monthly.

Healthy programme benchmarks: 4–8 experiments launched monthly for most teams; a 20–30% win rate is typical for mature programmes (persistently higher may mean hypotheses are too safe); average duration 2–4 weeks; 20+ hypotheses queued; cumulative lift tracked across all winners.

When a test wins, capture the reusable pattern, not just the change:

```text
## [Experiment name]
Date: [date]
Hypothesis: [statement]
Sample size: [n per variant]
Result: [winner/loser/inconclusive] — [primary metric] moved [X%] (95% CI: [range], p=[value])
Guardrails: [metrics and outcomes]
Segment deltas: [device, segment, cohort differences]
Why it worked/failed: [analysis]
Pattern: [reusable insight, e.g. "social proof near pricing CTAs lifts plan selection"]
Apply to: [other pages/flows]
Status: [implemented / parked / needs follow-up]
```

Cadence: weekly 30-minute check on running tests for faults and guardrails (stop only for serious guardrail harm, never to call a winner early); every two weeks, close finished tests, update the playbook, launch the next from the backlog; monthly, review velocity, win rate, and cumulative lift, refill and re-rank the backlog; quarterly, audit which playbook patterns were applied widely, which winners were never scaled, and which funnel areas are under-tested.

## Mistakes that waste tests

- **Design:** change too small to detect, too many changes at once, no clear hypothesis.
- **Execution:** stopping early, altering the test mid-run, skipping implementation checks.
- **Analysis:** ignoring confidence intervals, cherry-picking segments, over-reading inconclusive results.

## Questions to ask

Current conversion rate? Traffic to the page? What change, and why? Smallest improvement worth detecting? Which testing tools are available? Has this area been tested before?

## Related skills

- **cro** — generating test ideas from conversion principles
- **analytics** — setting up measurement
- **copywriting** — writing variant copy
