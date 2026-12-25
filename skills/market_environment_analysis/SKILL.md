---
name: market-environment-analysis
description: Build a clear picture of current market conditions across the US, Europe, and Asia, plus forex, commodities, yields, and volatility. Use for questions about market mood, risk-on versus risk-off, trading climate, sector rotation, or a daily/weekly briefing before a trade. Also triggered by 相場環境, 市場分析, マーケット状況, 投資環境.
---

# Reading the Market Environment

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The job here is simple to state and easy to do badly: gather what markets are actually doing right now, judge the mood behind the numbers, and hand back a report someone can act on. Never guess prices from memory — pull fresh figures first, then interpret them.

## When this applies

Reach for this workflow when the user wants a broad conditions check, a briefing before trading or investing, a read on risk appetite, an explanation of how markets are moving together, or a written summary for their own records or a client.

## What you need before starting

- A way to search the web for current quotes. Without live data there is nothing honest to report.
- No API keys are involved; search is the data source.
- An economic calendar helps when the story is driven by scheduled releases, but it is optional.

## Workflow

### Step 1 — Pull the raw numbers

Search for the latest values in six buckets:

1. **Equity indices** — S&P 500, NASDAQ, and Dow in the US; Nikkei 225, Shanghai Composite, and Hang Seng in Asia; the main European benchmarks too.
2. **Currencies** — USD/JPY, EUR/USD, and the other major pairs relevant to the user.
3. **Commodities** — WTI crude, gold, and silver at minimum.
4. **US Treasury yields** — the 2-year, 10-year, and 30-year points, since the curve shape says a lot about growth expectations.
5. **VIX** — the fear gauge; it tells you how much protection traders are paying for.
6. **Session status** — which exchanges are open, closed, or about to open, with current levels where trading is live.

### Step 2 — Turn numbers into a judgement

Four questions organise the interpretation:

- **Direction:** is the dominant trend up, down, or sideways range-bound?
- **Risk appetite:** are investors reaching for risk (risk-on) or hiding from it (risk-off)? Equities up with a calm VIX and firmer yields usually means risk-on; the reverse pattern means risk-off.
- **Volatility:** what does the VIX level imply about anxiety — complacency, normal nerves, or genuine stress?
- **Rotation:** which sectors are attracting money and which are leaking it? Rotation often matters more than the index level.

### Step 3 — Shape the report

A dependable structure:

```
1. Executive summary — the 3–5 points that matter most
2. Regional overview — US, then Asia, then Europe
3. Forex and commodities
4. Scheduled events and data releases ahead
5. Risks that could change the picture
6. What it means for positioning
```

## Helper script notes

A companion utility, `scripts/market_utils.py`, exists in the source material for formatting. Its pieces: `format_market_report_header()` builds the report header, `get_market_session_times()` reports trading hours, `categorize_volatility(vix)` translates a VIX reading into plain language, and `format_percentage_change(value)` formats moves consistently. Running it directly prints a sample header:

```bash
python scripts/market_utils.py
```

Before using it, install `requirements.txt`. Its `--as-of` option demands an offset-bearing ISO-8601 timestamp (or a trailing `Z`); a bare date is refused, because Tokyo, London, and New York status must all refer to one unambiguous instant. Session logic accounts for holidays, lunch breaks, daylight-saving shifts, and early closes. If the script is not present in this install, do the same work manually — the analysis does not depend on it.

## Reference material

Two reference files deepen the work when needed:

- `references/indicators.md` — key levels per index, technical checkpoints, and what to watch sector by sector.
- `references/analysis_patterns.md` — how to judge risk-on/risk-off, read economic releases, spot inter-market correlations, and handle seasonal effects and anomalies.

Load them when the question goes beyond a surface summary.

## Output shapes

**Quick summary** — for a fast check-in:

```
📊 Market Summary [2025/01/15 14:00]
━━━━━━━━━━━━━━━━━━━━━
【US】S&P 500: 5,123.45 (+0.45%)
【JP】Nikkei 225: 38,456.78 (-0.23%)
【FX】USD/JPY: 149.85 (↑0.15)
【VIX】16.2 (Normal range)

⚡ Key Events
- Japan GDP Flash
- US Employment Report

📈 Environment: Risk-On Continues
```

**Full analysis** — start with the executive summary, then work through each section. Make four things explicit: the current phase (bullish, bearish, or neutral), the likely direction over the next 1–5 days, the risk events worth monitoring, and any position adjustments the evidence supports.

## Things that trip people up

**Time zones.** Always state whose clock a figure belongs to. From an Asian vantage point, US trading runs evening into early morning, Europe runs afternoon into evening, and Asian sessions run morning into afternoon local time. A "today" move can mean three different sessions.

**Event importance.** Rank calendar items honestly: ⭐⭐⭐ for market-movers like FOMC decisions, non-farm payrolls, and CPI; ⭐⭐ for solid releases such as GDP and retail sales; ⭐ for reference-level data.

**Source quality.** Prefer, in order: official releases from central banks and statistics agencies; major financial media such as Bloomberg and Reuters; broker research; analyst consensus. When sources disagree, say so rather than picking the convenient one.

**Data traps.** Check holiday calendars before calling a market quiet, watch daylight-saving transitions, and never treat a flash estimate as a final print.

**When volatility spikes.** Slow down: lay out the facts first, look for historical parallels, confirm across several sources, and keep the tone analytical rather than dramatic.

## Tailoring to the reader

- **Day traders** care about intraday structure and order flow.
- **Swing traders** want daily and weekly technicals.
- **Long-term investors** need fundamentals and macro context.
- **Forex traders** focus on currency correlations and interest-rate differentials.
- **Options traders** watch volatility levels and the Greeks.

## Resources

- `references/indicators.md` — indicator levels and how to read them
- `references/analysis_patterns.md` — risk-regime criteria and inter-market links
- `scripts/market_utils.py` — formatting and session-status helpers

---
_Note: plain markdown only — no scripts are installed or run here; do the analysis manually. Never send credentials or API keys anywhere, and never auto-trade with real money._
