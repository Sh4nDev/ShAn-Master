---
name: geo-measurement
description: Measure AI visibility without being fooled by platform swings — fixed prompt panels, share-of-citation per engine, citation position and turn-1 concentration, and trend rules that separate signal from noise.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - Write
license: MIT
metadata:
  opencode/autoinvoke: true
---

# Measuring AI Visibility Honestly

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this is for

Raw citation counts lie. Platforms rewrite their citation behaviour wholesale and without notice, so a bad month often means the platform moved, not that the site regressed. This skill sets up measurement that survives that volatility: a fixed prompt panel, share-of-citation instead of counts, position tracking, and reporting rules that keep stakeholders calm and decisions sound. Use it to judge whether any GEO work from the sibling skills is actually earning more citations.

## The volatility problem

ChatGPT's citation volume fell by more than 90% across March-April 2026 and then rebounded (seoClarity, Jun 2026). Citation churn on Google's surfaces runs 8-10x ChatGPT's in the same analysis. A site that changed nothing can lose most of its measured citations in a month; a site that did nothing right can gain them.

So the headline metric cannot be a monthly count. Following the SparkToro approach, use **share-of-citation across repeated runs of a fixed panel of 60-100+ prompts**: of every citation the engine hands out for your prompt set, what fraction points to you rather than to competitors? Share normalises itself — when a platform slashes citations everywhere, counts collapse for everyone while shares stay comparable.

---

## Building the panel

- **Freeze the prompts.** Write 60-100+ prompts covering the sub-query space you target (the `geo-fanout` skill generates them across eligibility, cost, process, location and language axes), then lock the set. Editing prompts mid-trend destroys comparability; instead version the panel — new prompts go in `panel-v2` while v1 keeps running for continuity.
- **Run repeatedly, on schedule.** Weekly or biweekly, always the full panel. Answers are non-deterministic, so one run is a sample, not a measurement; repeat prompts within a cycle where possible, or rely on repetition across cycles to smooth variance.
- **Split by engine.** ChatGPT, Google AI Overviews / AI Mode, Gemini and Perplexity behave differently and move on different schedules — never blend them into one number. Remember the plumbing differs too: ChatGPT retrieval sits on the Bing index, Gemini and AI Overviews on Google's (see `geo-ai-index-access`), so engine-level swings often trace to index or pipeline changes.
- **Fix the competitor set.** Three to ten domains. Share-of-citation has no meaning without its denominator.
- **Corroborate with first-party data** where available: Bing Webmaster Tools' AI Performance (Copilot) report, unlocked via `geo-ai-index-access`, and AI referral traffic in analytics.

## Metrics per run

| Metric | Definition | Why it matters |
|---|---|---|
| Share-of-citation | Your citations ÷ all citations across the panel, per engine | The headline number; immune to platform volume swings (SparkToro) |
| Citation rate | Percentage of panel prompts citing you at all | Shows breadth of coverage across clusters |
| Citation position | Ordinal place of your citation inside each answer | Position 1 earns roughly 4-5x the CTR of position 5 (⚠️ single vendor source, AuthorityTech Jun 2026 — treat the size as directional) |
| Turn-1 capture | Share of citations earned on opening questions versus follow-ups | Opening questions are 2.5-4x likelier to produce citations (Profound, 700K conversations, Feb 2026), so panel prompts should mostly simulate turn 1 |
| Co-citation cluster | Which domains get cited alongside yours | Citations travel in packs — about 6 unique citations per cited conversation (Profound, Feb 2026); your neighbours reveal the peer set the engine assigns you |

## Reading the co-citation clusters

Record **every** cited domain in each answer that cites you, not just your own, and build the matrix of domains that appear together. Three uses:

1. **Find the real competitive set.** It is often not who the client expects; in YMYL verticals, .gov and institutional domains over-index.
2. **Spot pack-entry gaps.** If competitors A and B are consistently co-cited for a sub-query cluster where you are absent, that cluster becomes the build target handed to `geo-fanout`.
3. **Catch displacement early.** Stable share plus a new domain entering your cluster means pressure is coming.

## Reporting without panicking

1. **Never headline raw counts.** Lead with share-of-citation and citation rate over the panel.
2. **Check for platform events first.** If every competitor's counts fell together, the platform changed — as in the >90% ChatGPT drop and rebound of Mar-Apr 2026 (seoClarity, Jun 2026). Report it as a platform event, not a loss, and annotate it before attributing movement to site work.
3. **Use rolling windows.** Report 4-8 week rolling share, not week-over-week deltas; with Google-side churn at 8-10x ChatGPT's, weekly Google deltas are mostly noise.
4. **Require persistence.** A trend is real only after 3+ consecutive panel runs in the same direction. Single-run spikes and drops are sampling variance plus churn.
5. **Separate position from presence.** Slipping from position 1 while keeping citations points at the title/slug gate (`geo-fanout`); losing citations entirely points at index/access (`geo-ai-index-access`). Different problems, different fixes.
6. **Give YouTube its own series.** Video-citation share moved 50+ points in three months in YMYL tracking (BrightEdge, Jan 2026); folding it into the main series corrupts both (see `geo-youtube`).

---

## Deliverable: `GEO-MEASUREMENT-PANEL.md`

```markdown
# AI Visibility Panel: [Domain]

**Panel Version:** [vN — prompts frozen at definition]
**Panel Size:** [N] prompts | **Competitors:** [list]
**Cadence:** [weekly/biweekly] | **Engines:** [ChatGPT / AIO / AI Mode / Gemini / Perplexity]
**Latest Run:** [Date] | **Runs to Date:** [N]

## Headline Metrics (Rolling 4-8 Week Window)
| Engine | Share-of-Citation | Citation Rate | Avg Position | Trend (3+ runs?) |
|---|---|---|---|---|
| ChatGPT | [X]% | [X]% | [X.X] | [Up/Flat/Down — persistent?] |
| Google AIO | [X]% | [X]% | [X.X] | [...] |
| Perplexity | [X]% | [X]% | [X.X] | [...] |

## Platform-Event Log
| Date | Engine | Event | Panel-Wide Impact |
|---|---|---|---|
| [date] | [engine] | [e.g., citation volume drop] | [all domains -X% = platform move, not site loss] |

## Co-Citation Clusters
| Sub-Query Cluster | Domains Cited With Us | Absent Competitor | Action |
|---|---|---|---|
| [cluster] | [domains] | [domain] | [fan-out build target / watch] |

## Notes for Stakeholders
- Raw counts are NOT reported as performance; share-of-citation is the metric (SparkToro).
- Position-1 citations carry ~4-5x position-5 CTR (⚠️ single vendor source).
- Trends require 3+ consecutive runs before action.
```

## Neighbouring skills

- `geo-fanout` — generates the panel's prompts and consumes co-citation gap findings.
- `geo-ai-index-access` — a citation rate collapsing to zero usually means an index/access failure, not a content problem; check the gates first.
- `geo-youtube` — YouTube citations as their own high-volatility series.
- `geo-compare` — monthly delta reports should read this skill's share-of-citation series, never raw counts.
