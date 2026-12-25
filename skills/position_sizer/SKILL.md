---
name: position-sizer
description: Work out how many shares a long stock trade can carry for a given risk budget. Use for questions about share count, risk per trade, Kelly criterion, ATR-based stops, fractional shares on small accounts, or whether a position breaches portfolio concentration limits.
---

# Position Sizing by Risk

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Position size is where risk management stops being a slogan. This skill converts an account size, an entry, and a tolerable loss into a concrete share count, using whichever of three methods fits the trader's inputs:

- **Fixed fractional** — risk a chosen percentage of equity on the trade; the stop distance decides the share count.
- **ATR-based** — let Average True Range set a volatility-aware stop distance instead of picking one by eye.
- **Kelly criterion** — derive the mathematically growth-optimal risk fraction from historical win rate and average win/loss, then use half of it in practice.

Two behaviours to remember up front: in shares mode any portfolio caps supplied are applied and whole shares are the default; Kelly run without an entry price returns only a risk budget, not a share count.

## When to use it

- "How many shares should I buy?" for a specific setup
- Sizing from a stop-loss distance or a risk-per-trade percentage
- Kelly or ATR sizing questions
- Small accounts where rounding down to whole shares would leave most of the intended risk budget unused
- Checking a planned position against concentration limits

## Requirements

No API keys. Python 3.9 or newer, standard library only, if the companion script is available; otherwise do the same arithmetic manually and show it.

## Workflow

### 1. Collect the inputs

Equity goes in as positive dollars via `--account-size`, and exactly one method is chosen. Values are passed directly on the command line; there is no built-in default risk percentage, so ask rather than assume.

| Method | Required flags | Notes |
|---|---|---|
| Fixed fractional | `--entry --stop --risk-pct` | Risk is in percentage points: `1` means 1%. |
| ATR-based | `--entry --atr --risk-pct` | ATR must be positive; `--atr-multiplier` is optional, positive, default 2. |
| Kelly | `--win-rate --avg-win --avg-loss` | Win rate strictly between 0 and 1; win/loss are positive magnitudes in the same units. Add `--entry` to get shares, `--stop` for stop-based risk. Do not pass `--risk-pct`. |

Sanity rules: numbers must be finite, entry/stop/risk positive where they apply, and the stop must sit below the entry for a long trade. For brokers that allow fractional shares, add `--fractional` and optionally `--share-precision` (0–8 decimal places, default 4).

If the user names a ticker but gives no prices, look up the current price with available tools and propose entry/stop levels from the chart structure, clearly labelled as suggestions.

### 2. Run the calculation

From the repository root the script lives at `skills/position-sizer/scripts/position_sizer.py`; from an installed skill folder, `python3 scripts/position_sizer.py` with the same arguments.

```bash
# Fixed fractional — the everyday case
python3 skills/position-sizer/scripts/position_sizer.py \
  --account-size 100000 \
  --entry 155 \
  --stop 148.50 \
  --risk-pct 1.0 \
  --output-dir reports/

# Fractional shares — small account or expensive stock
python3 skills/position-sizer/scripts/position_sizer.py \
  --account-size 1000 \
  --entry 155 \
  --stop 148.50 \
  --risk-pct 1.0 \
  --fractional \
  --share-precision 4 \
  --output-dir reports/

# ATR-based stop
python3 skills/position-sizer/scripts/position_sizer.py \
  --account-size 100000 \
  --entry 155 \
  --atr 3.20 \
  --atr-multiplier 2.0 \
  --risk-pct 1.0 \
  --output-dir reports/

# Kelly as a budget only (no entry price)
python3 skills/position-sizer/scripts/position_sizer.py \
  --account-size 100000 \
  --win-rate 0.55 \
  --avg-win 2.5 \
  --avg-loss 1.0 \
  --output-dir reports/

# Kelly with entry and stop, for a share count
python3 skills/position-sizer/scripts/position_sizer.py \
  --account-size 100000 \
  --entry 155 \
  --stop 148.50 \
  --win-rate 0.55 \
  --avg-win 2.5 \
  --avg-loss 1.0 \
  --output-dir reports/
```

### 3. Ground the explanation

Read `references/sizing_methodologies.md` before presenting results, so the method choice, risk guidelines, and portfolio-constraint advice rest on the documented methodology rather than improvisation.

### 4. Show scenarios, not just one number

When comparison is useful, run the variants the available inputs support: fixed fractional at 0.5%, 1.0%, and 1.5% risk; ATR at 1.5×, 2.0×, and 3.0× multipliers. Present shares, position value, and dollar risk side by side in a table.

### 5. Apply portfolio limits

When the user provides portfolio context, caps and current sector exposure are expressed as percentages of equity. Confirm existing sector exposure before relying on a sector cap — the CLI assumes zero exposure if it is omitted and never looks holdings up from `--sector`.

```bash
python3 skills/position-sizer/scripts/position_sizer.py \
  --account-size 100000 \
  --entry 155 \
  --stop 148.50 \
  --risk-pct 1.0 \
  --max-position-pct 10 \
  --max-sector-pct 30 \
  --current-sector-exposure 22 \
  --output-dir reports/
```

Always name which constraint binds and why it, rather than the risk budget, sets the final size.

### 6. Report the result

Kelly budget mode: give the Half Kelly percentage and the dollar budget, then ask for an entry price before talking about shares. Shares mode should cover:

- the method and why it was chosen
- exact share count and position value
- stop price, dollar risk, and risk as a percentage of the account — or, for Kelly without a stop, an explicit statement that stop-based risk is unknown
- any constraint that limited the size
- risk reminders: total portfolio heat, and the discipline of actually taking the stop
- for small accounts: fractional shares do not remove broker minimums, spread and slippage, commissions and fees, margin limits, borrow availability, or day-trading controls

## Reading the output

On exit code 0, stdout prints two report paths; read those exact files. `--output-dir` defaults to `reports/` relative to the working directory, and the files match `position_sizer_YYYY-MM-DD_HHMMSS_<run-id>.json` and `.md` by their full stem. A zero budget or zero shares is a legitimate answer, not an error.

On a nonzero exit, stop and surface the stderr diagnostic. Exit 2 means a usage problem — missing mode flags, non-finite arguments, and the like. Exit 1 covers invalid sizing values and failures writing the report. Fix the inputs or the output location before retrying, and never quietly substitute files from an earlier run.

Rounding and precedence details worth knowing:

- In ATR mode the derived stop is rounded to cents, and sizing plus `final_risk_*` use the distance from entry to that reported stop. The rounded stop must remain positive and below entry.
- In risk-percentage mode (no Kelly inputs), if both `--stop` and `--atr` are given, the ATR-derived stop wins and appears in `parameters.stop_price`. Final risk dollars and percentages round half-up to two places.
- Kelly uses the unrounded Half Kelly fraction for both budget and shares. With an entry, the budget is divided by the entry-to-stop distance, or by the entry price itself when no stop is given. Kelly ignores ATR inputs entirely. Its percentages keep extra precision in the reports; final risk dollars round half-up to cents.

### JSON report

The v1.0 schema lives at `references/position-sizer.schema.json` and covers both modes. Inside `calculations`, only the active method carries a value; the others are null. When present, `exact_input_decimals` preserves the Kelly input digits so the run can be replayed exactly.

- `budget` mode returns `recommended_risk_budget` and `recommended_risk_budget_pct`, with no share or cap fields.
- `shares` mode returns the final size after caps. Without a stop, both `final_risk_*` fields are null and `risk_note` explains why. A null `binding_constraint` means no cap was reported as binding.

The first fixed-fractional command above produces:

```json
{
  "schema_version": "1.0",
  "mode": "shares",
  "parameters": {
    "entry_price": 155.0,
    "account_size": 100000,
    "stop_price": 148.50,
    "risk_pct": 1.0
  },
  "calculations": {
    "fixed_fractional": {
      "method": "fixed_fractional",
      "shares": 153,
      "risk_per_share": 6.50,
      "dollar_risk": 1000.0,
      "stop_price": 148.50
    },
    "atr_based": null,
    "kelly": null
  },
  "constraints_applied": [],
  "final_recommended_shares": 153,
  "final_position_value": 23715.0,
  "final_risk_dollars": 994.50,
  "final_risk_pct": 0.99,
  "binding_constraint": null
}
```

### Markdown report

The `.md` companion summarises parameters and the active method, showing either the Kelly budget or the final share recommendation with applicable caps and risk figures.

## Resources

- `references/sizing_methodologies.md` — the three methods in depth, with examples, a comparison table, and risk-management principles
- `scripts/position_sizer.py` — the calculator CLI

## Principles that govern every answer

1. **Survival before growth.** Sizing exists so a losing streak cannot end the account.
2. **The 1% habit.** Confirm the risk percentage with the user before using the 1% example; going past 2% needs an exceptional reason.
3. **Whole shares by default.** Fractional is opt-in, so existing workflows stay integer-based.
4. **Always floor.** Whole-share mode floors to an integer; fractional mode floors to the requested precision. Rounding up would spend risk that was never budgeted.
5. **Tightest limit wins.** When several caps apply, the strictest one decides.
6. **Half Kelly, never full.** Half Kelly keeps roughly 75% of the growth rate with far less drawdown pain.
7. **Watch portfolio heat.** Combined open risk should stay within about 6–8% of equity.
8. **Intraday rules are the broker's call.** FINRA replaced the old pattern-day-trader day-count and $25,000 minimum-equity rules with intraday margin standards effective 2026-06-04, with broker phase-in permitted through 2027-10-20. Check the broker's current rules before repeated same-day trading in a margin account.
9. **Losses are asymmetric.** Losing 50% takes a 100% gain to recover — size so that hole never opens.

---
_Note: plain markdown only — no scripts are installed or run here; do the calculation manually if needed. Never send credentials or API keys anywhere, and never auto-trade with real money._
