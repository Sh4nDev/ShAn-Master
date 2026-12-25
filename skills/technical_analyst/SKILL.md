---
name: technical-analyst
description: Analyse weekly price charts — stocks, indices, crypto, forex — from chart images alone. Use for trend calls, support/resistance mapping, moving-average and volume reads, and probability-weighted scenarios with targets and invalidation levels, deliberately ignoring news and fundamentals.
---

# Weekly Chart Technical Analysis

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill reads weekly charts the way a chartist would: price, volume, and structure only. News, earnings, macro opinions, and sentiment stay outside the door. The output is a written report per chart that names the trend, marks the levels that matter, and lays out what could happen next as scenarios with honest probabilities.

## When it applies

- The user supplies weekly chart images (equities, indices, crypto, forex pairs) and wants them analysed
- Trend direction, strength, or possible reversal points need identifying
- Support, resistance, and key price zones need mapping
- Future paths should be expressed as scenarios with price targets
- The analysis must stay purely technical, with no fundamental or news input

## Inputs needed

Weekly timeframe chart images from the user. The chart workflow needs no API keys and fetches nothing externally. (The optional data-driven contrarian mode near the end is the exception; it needs an FMP key.)

## What gets produced

One markdown report per chart, saved under `reports/` as `[SYMBOL]_technical_analysis_[YYYY-MM-DD].md` — for example `SPY_technical_analysis_2025-11-02.md`. Each report covers trend, support/resistance, moving averages, volume, patterns, and 2–4 scenarios with targets and invalidation levels.

## Governing principles

1. **Chart data only.** Every conclusion traces back to something visible on the chart.
2. **Same method every time.** A fixed sequence per chart keeps results comparable.
3. **No thumb on the scale.** Describe what is observable; do not argue for a direction.
4. **Probabilities, not predictions.** Futures are weighted scenarios that sum to 100%.
5. **One chart at a time.** Finish and document each chart before starting the next.

## Workflow

### Step 1 — Receive the charts

Confirm how many chart images arrived, note any specific focus the user asked for (a resistance level, a breakout question), and agree the order: sequentially, one complete analysis at a time.

### Step 2 — Load the methodology

Before analysing anything, read the framework reference:

```
Read: references/technical_analysis_framework.md
```

It defines how trends are classified, how support and resistance are identified, how moving averages and volume are interpreted, which chart and candlestick patterns matter, how scenarios and probabilities are built, and the discipline rules that keep the read objective.

### Step 3 — Work through each chart in order

**3.1 Trend.** Direction first — up, down, or sideways — then strength (strong, moderate, weak), how long the trend has run, any exhaustion signs, and whether highs and lows are stepping up (higher highs, higher lows) or down.

**3.2 Support and resistance.** Mark the significant horizontal levels on both sides, trendline support/resistance, any places where old support has flipped to resistance or the reverse, and confluence zones where several levels stack at the same price.

**3.3 Moving averages.** Where price sits relative to the 20-week, 50-week, and 200-week averages; whether the averages are aligned bullishly, bearishly, or neutrally; each average's slope; recent or pending crossovers; and whether an average is acting as dynamic support or resistance.

**3.4 Volume.** The overall volume trend (rising, falling, flat), spikes and where they occurred (at levels, on breakouts), confirmation or divergence against price, and any climax or exhaustion signature.

**3.5 Patterns and price action.** Reversal formations such as hammers, shooting stars, and engulfing patterns; continuation shapes such as flags and triangles; notable candlestick formations; and any recent breakout or breakdown.

**3.6 Synthesis.** Pull the pieces into one coherent current assessment: the factors that matter most, any signals that conflict or stay ambiguous, and the key levels that will decide what happens next.

### Step 4 — Build the scenarios

Each chart gets 2–4 distinct scenarios. Every scenario must carry:

1. **A descriptive name** — e.g. "Bull Case: Breakout Above Resistance"
2. **A probability** — percentages across all scenarios sum to exactly 100%
3. **A description** of how it would unfold
4. **Supporting evidence** — at least 2–3 technical factors
5. **Target levels** if it plays out
6. **An invalidation level** — the price that kills the scenario

A sensible starting frame, adjusted to the evidence: base case 40–60% (the most likely path given current structure), bull case 20–40% (needs an upside breakout), bear case 20–40% (needs a downside breakdown), and optionally an alternative at 5–15% (unlikely but technically plausible). Probabilities must stay realistic and total 100%.

### Step 5 — Write the report

Use the bundled template as the skeleton:

```
Read and use as template: assets/analysis_template.md
```

All ten sections are mandatory: 1. Chart Overview, 2. Trend Analysis, 3. Support and Resistance Levels, 4. Moving Average Analysis, 5. Volume Analysis, 6. Chart Patterns and Price Action, 7. Current Market Assessment, 8. Scenario Analysis, 9. Summary, 10. Disclaimer. Save as `[SYMBOL]_technical_analysis_[YYYY-MM-DD].md`.

### Step 6 — Multiple charts

Run steps 3–5 to completion for the first chart, save its report, then move to the next. Never batch: each report is finished and saved before the following chart is touched.

## Quality bar

**Objectivity.** Conclusions rest strictly on observable chart data. No news, fundamentals, or sentiment creep in. Avoid "I think" and "I feel"; state uncertainty plainly when signals are ambiguous, and always present both the bullish and bearish possibilities so confirmation bias has nowhere to hide.

**Completeness.** Every template section is addressed, support/resistance/targets are specific prices rather than vague zones, probabilities are justified by named technical factors, every scenario has an invalidation level, and limitations are stated.

**Clarity.** Technical terms used correctly, professional plain language, logical structure, concrete price levels throughout, and scenarios that are genuinely distinct and mutually exclusive.

## Worked examples

**One chart.** "Analyse this weekly S&P 500 chart" → confirm receipt, read the framework, run trend/S-R/MA/volume/pattern analysis, build three scenarios (say 55% bullish continuation, 30% consolidation, 15% reversal), write the report from the template, save as `SPY_technical_analysis_2025-11-02.md`.

**Three charts.** Bitcoin, Ethereum, Nasdaq → confirm three charts, read the framework once, then complete and save each in turn: `BTC_technical_analysis_2025-11-02.md`, `ETH_technical_analysis_2025-11-02.md`, `NDX_technical_analysis_2025-11-02.md`, and tell the user when all three are done.

**Focused question.** "Will this stock break above resistance?" → still run the full systematic analysis, but weight the resistance levels and breakout probability, shape scenarios around breakout versus rejection, and set probabilities from volume, trend strength, and distance to resistance.

## Contrarian Confirmation Mode (Shapiro Step 3)

First, a data-vintage rule that applies in this mode. Validate `run_context.data_date` and every supplied vintage for the selected market: `markets[].data_date` and `data_provenance.market_data_dates[symbol]`. Each must be nonempty, parseable, not after `--as-of`, and no older than `--max-detector-age-days` (the boundary itself is accepted). The audit age uses the oldest validated date; the original run context stays unchanged. Legacy reports may omit row/map dates and fall back to the report date. A present but invalid, null, or empty date — or a malformed provenance/map container — fails closed using the existing missing/invalid/future/stale reason codes. Dates belonging to other symbols never substitute for the selected market's vintage. The existing first-10-character date parsing stays compatible; this is deliberately not a stricter full-timestamp or provenance-schema validator.

This mode is **additive** and separate from the chart workflow above. It switches on only when contrarian confirmation is explicitly requested — typically after `cot-contrarian-detector` (step 1) has flagged a crowded market and, optionally, `news-reaction-failure-analyzer` (step 2) has shown the market failing to react to favourable news. A plain "analyse this chart" request runs steps 1–6 unchanged.

### What it decides

Whether the **weekly** chart shows price-action evidence that a crowded market is reversing: a weekly key reversal, an intraweek failed extreme, or a confirmed-then-rejected failed breakout — subject to a continuation veto when price makes a new closing extreme in the crowd's direction more recently than any signal found. The full, word-for-word methodology shared by chart mode and script mode lives in `references/contrarian-confirmation-checklist.md`.

### Inputs

- **Crowd direction** — `CROWDED_LONG` or `CROWDED_SHORT`, from the user or a prior `cot-contrarian-detector` report.
- **Chart image (primary)** — a user-supplied weekly chart, read under the strict definitions below.
- **Script fallback** — `scripts/check_weekly_price_action.py` when no chart is supplied, or when an auditable, deterministic result is wanted instead of, or alongside, the visual read.

### The three checks, the veto, and swing levels

1. **Weekly key reversal** — a new swing-lookback extreme (default 13 weeks) followed by a close through the prior week's opposite level.
2. **Failed extreme** — an intraweek poke past the prior extreme-lookback level (default 52 weeks) that closes back through it the same week.
3. **Failed breakout** — a weekly **closing** breakout past the prior extreme-lookback level, rejected (closed back through) within at most 3 subsequent weeks. `week_of` is the failure week, never the breakout week.
4. **Continuation veto** — a new **closing** extreme in the crowd's direction, strictly more recent than the newest triggered signal, vetoes confirmation no matter what triggered.
5. **Swing levels** — the nearest fractal swing high/low (5-week pivot, with a documented fallback) supplies `stop_reference`: the nearest swing high when fading a crowded long, the nearest swing low when fading a crowded short.

Every comparison is a strict inequality, and window truncation is applied per evaluated week, not per run. Full definitions, the direction-mirror table, worked examples, and the confidence-HIGH rule are in `references/contrarian-confirmation-checklist.md` — read it before issuing a chart-mode verdict, so chart and script judge identically.

### Output contract

```yaml
symbol: BT
direction: CROWDED_LONG
mode: data # "chart" for a Claude chart-image read
verdict: CONFIRMED | NOT_CONFIRMED | INSUFFICIENT_DATA
confidence: HIGH | MEDIUM | LOW # LOW reserved, never emitted in v1
verdict_reason: key_reversal | failed_extreme | failed_breakout |
  continuation_intact | no_reversal_evidence |
  insufficient_weekly_bars | no_price_source | ...
checks:
  weekly_key_reversal:
    { triggered, week_of, swing_window_weeks_used,
      extreme_window_weeks_used, is_full_window_extreme, detail }
  failed_extreme: { triggered, attempted_level, week_of, window_weeks_used, detail }
  failed_breakout: { triggered, breakout_level, week_of, window_weeks_used, detail }
  continuation: { new_closing_extreme_with_crowd, week_of, window_weeks_used }
swing_levels:
  nearest_swing_high: { price, week_of, fallback }
  nearest_swing_low: { price, week_of, fallback }
  stop_reference: 0.0
weekly_bars_used: 52
last_completed_week: 2026-07-06
handoff: # consumed by contrarian-setup-gate (#241)
  price_action: { verdict, confidence, stop_reference, report_path }
run_context:
  {
    price_symbol,
    price_source,
    proxy_used,
    as_of,
    lookbacks,
    recency,
    min_weeks,
    detector_json,
    detector_age_days,
    schema_version,
  }
```

**Invariant:** `checks` and `swing_levels` are `null` whenever the verdict is `INSUFFICIENT_DATA`, whatever the reason (`no_price_source`, `insufficient_weekly_bars`, a detector-json refusal, and so on). A downstream consumer can check `verdict` alone before trusting `checks.*`, without branching on `verdict_reason`.

**File naming:** `ta_confirmation_<SYMBOL>_<as-of>.json` and `ta_confirmation_<SYMBOL>_<as-of>.md`, saved to `reports/`.

### Chart first, script as fallback

Chart images stay the primary input, matching this skill's identity. Run the script instead of, or alongside, a chart read when no chart exists or a deterministic, auditable result is preferred:

```bash
python3 skills/technical-analyst/scripts/check_weekly_price_action.py \
  --symbol BT --direction CROWDED_LONG --as-of 2026-07-15 \
  --output-dir reports/
```

Direction can also be resolved straight from a detector report:

```bash
python3 skills/technical-analyst/scripts/check_weekly_price_action.py \
  --symbol BT --detector-json reports/cot_crowding_2026-07-12.json \
  --as-of 2026-07-15 --output-dir reports/
```

The script fetches weekly-resampled OHLC through a documented futures-to-ETF fallback chain (see the module docstring in `scripts/check_weekly_price_action.py`), truncates daily bars to `--as-of` **before** resampling so there is no lookahead, and fails closed to `INSUFFICIENT_DATA` — never a crash — on an unreadable (missing), syntactically invalid, stale, or structurally malformed `--detector-json`, too little price history (`--min-weeks`, default 30), or no usable price source.

### When the two modes disagree

If chart mode and script mode both produce results for the same symbol and direction and the verdicts disagree, the final verdict is **`NOT_CONFIRMED`** with `verdict_reason: mode_disagreement`, and both sub-results are attached for review. Never silently prefer one mode. If one mode returns `INSUFFICIENT_DATA` and the other a clean verdict, the clean verdict stands.

### Guardrails

- **Verdict only.** This confirms step 3 of 5 in Shapiro's process; it is never a trade recommendation by itself. Entry and exit planning remain manual and required, and position sizing belongs to `position-sizer` / `futures-position-sizer`, not here.
- **`INSUFFICIENT_DATA` never advances the pipeline.** Every degraded input fails closed, always exits 0, and always writes a report.
- **Weekly timeframe only.**
- **The chart workflow above is untouched** — this mode activates only on an explicit contrarian-confirmation request.
- **A single-signal MEDIUM verdict is deliberately weak evidence** — see the Confidence section of `references/contrarian-confirmation-checklist.md`.

## Resources

### `references/technical_analysis_framework.md`
The full methodology: trend criteria and classification, support/resistance technique, moving-average interpretation, volume principles, pattern recognition, scenario and probability construction, and objectivity reminders. Read it before analysing, every time, to keep the approach systematic.

### `assets/analysis_template.md`
The report skeleton with all required sections. Use its structure for every report and fill it with chart-specific findings.

### `references/contrarian-confirmation-checklist.md`
The complete Contrarian Confirmation methodology: direction convention, window and truncation rules, the three signal checks plus continuation veto, fractal swing-level rules, verdict synthesis, confidence rules, the output contract, a chart-mode walkthrough, and the disagreement rule. Read before issuing any verdict in that mode.

### `scripts/check_weekly_price_action.py`
The data-driven fallback CLI: weekly-resampled OHLC via the futures-to-ETF fallback chain, `--as-of` cutoff applied before resampling, the three checks plus veto and swing detection, writing `ta_confirmation_<SYMBOL>_<as-of>.json`/`.md` to `reports/`. Run it when no chart is supplied or a deterministic result is wanted.

### Generated FMP transport for weekly confirmation

The data CLI uses the bundled generated `scripts/fmp_client.py` against the stable full-OHLC endpoint with explicit `from`/`to` dates. Futures-to-ETF source order and the `--as-of` cutoff are unchanged, and no local legacy endpoint is used. The chart-image workflow still needs no API key; the data CLI requires an FMP key, where `--api-key` takes precedence over `FMP_API_KEY`, and a whitespace-only explicit key counts as missing. Manual and help paths do not import the optional transport.

Transport behaviour follows the common client policy: one retry on HTTP 429 after a 60-second wait, after which a client-wide daily-limit flag blocks further HTTP calls, including ETF fallbacks. Malformed JSON is retried once. Other HTTP or connection failures are redacted and returned immediately so the next configured source can be tried — this replaces the older five-attempt exponential retry loop for 5xx and network errors. `--sleep-seconds` controls ordinary request pacing, and response counts follow the common client's accounting. Empty lists still advance the source chain; malformed 200 response shapes are explicit errors. No price is ever invented or defaulted.

### `scripts/fmp_client.py`
Generated common FMP transport for the optional data CLI, included in the standalone skill package. Do not hand-edit it — edit the canonical FMP client generator sources in the repository and regenerate.

---
_Note: plain markdown only — no scripts are installed or run here; do the analysis manually. Never send credentials or API keys anywhere, and never auto-trade with real money._
