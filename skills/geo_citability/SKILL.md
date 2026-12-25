---
name: geo-citability
description: Score how likely ChatGPT, Claude, Perplexity or Gemini are to quote a page, on a 0-100 scale, and turn weak passages into extractable answer blocks with concrete rewrites.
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

# Scoring a Page for AI Citation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea in one paragraph

Answer engines do not lift whole articles; they lift passages. Work published in 2024 by teams at Princeton, Georgia Tech and IIT Delhi reported visibility gains of roughly 30-115% when pages were shaped for that behaviour. The passages that get picked tend to share a shape: about 134-167 words, readable on their own, carrying concrete numbers, dates or named things, and answering the implied question right at the start rather than after a warm-up.

That is a different target from classic SEO writing, where keyword coverage and engagement signals dominate. Here the prize is extractability — how cleanly a model can take a block out of your page and present it, unchanged, as the answer.

---

## The rubric (0-100)

Five weighted categories. Score each content block, then average.

### 1. Answer-block quality — 30%

Can a reader (or a model) find a quotable answer immediately?

- **90-100:** Nearly every section leads with a one- or two-sentence answer, often in a definitional shape ("X is…", "X refers to…"). The opening 40-60 words alone would satisfy the question.
- **70-89:** Most sections open clearly; a few need light context before they make sense alone.
- **50-69:** Answers exist but are frequently buried mid-paragraph; definitional phrasing is rare.
- **30-49:** Narrative first, answer eventually, if at all. No consistent pattern.
- **0-29:** Nothing that reads as a standalone answer; purely conversational or fragmented text.

Look for: definitions stated outright; answer first, support after; numbers instead of hedges ("averages $Y" beats "many factors affect cost"); comparisons made explicit ("X differs from Y in three ways: …").

A strong block, for contrast:

```
Content delivery networks (CDNs) are distributed server systems that cache and serve
web content from locations geographically close to end users. A CDN reduces latency
by 50-70% on average by serving assets from edge servers rather than a single origin
server. The three largest CDN providers as of 2025 are Cloudflare (serving approximately
20% of all websites), Amazon CloudFront, and Akamai Technologies.
```

58 words, names its subject, carries three checkable facts, opens with a definition.

A weak one:

```
If you've ever wondered why some websites load faster than others, the answer might
surprise you. There's this amazing technology that has been around for a while now.
It's changed the way we think about web performance. Let me explain how it works and
why you should care about it for your business.
```

Similar length, but the topic is never named, no fact appears, and nothing can be lifted.

### 2. Self-containment — 25%

If this passage were pasted into an answer with no surrounding page, would it still work?

- **90-100:** At least 80% of blocks stand alone; subjects are named, not pointed at with pronouns; facts live inside the passage.
- **70-89:** 60-79% stand alone; occasional pronoun references need the previous section.
- **50-69:** 40-59%; a mix of explicit subjects and dangling references.
- **30-49:** 20-39%; pronouns and back-references dominate.
- **0-29:** Under 20%; one continuous narrative that falls apart when cut.

Check each passage against five questions: Is the subject named rather than called "it" or "this"? Does the main point survive in isolation? Is there at least one specific fact, statistic or named entity? Is it roughly 50-200 words? Does it avoid opening with a connective ("But", "However", "And") that presupposes earlier text?

### 3. Structural readability — 20%

Formatting is how a model segments your page; sloppy structure means sloppy extraction.

- **90-100:** Clean H1 > H2 > H3 nesting, question-shaped headings where the content is informational, paragraphs of 2-4 sentences, tables for comparisons, ordered lists for steps and unordered lists for sets.
- **70-89:** Sound hierarchy with minor skips; some question headings; mostly short paragraphs; tables and lists appear.
- **50-69:** Hierarchy exists but wobbles; few question headings; long and short paragraphs mixed; sparse tables/lists.
- **30-49:** Thin heading structure, no question headings, long paragraphs, tables/lists rare.
- **0-29:** Broken or absent hierarchy and walls of text.

Practical rules: never skip a heading level; phrase informational headings as the question a user would ask ("What is X?", "How does X work?"); keep paragraphs to 2-4 sentences; tabulate any comparison of three or more items, since table cells extract accurately; bold a key term on first use to help entity recognition.

### 4. Statistical density — 15%

Models prefer sources that give them something checkable to repeat.

- **90-100:** Five or more concrete statistics per 500 words, claims tied to named sources or dates, exact figures throughout — percentages, money, timeframes, named studies.
- **70-89:** Three to four per 500 words; most claims sourced; occasional vague quantifier.
- **50-69:** One to two per 500 words; sourcing patchy; specific and vague numbers mixed.
- **30-49:** Under one per 500 words; few sourced claims; vagueness is the norm.
- **0-29:** No statistics at all; everything is "many", "most", "a lot".

Counts as a statistic: "73% of marketers report…", "averages $4,500 per month", "takes 6-8 weeks", a named report with a year, "integrates with 340+ tools", "40% faster than the industry average". Does not count: "many companies use…", "a significant percentage…", "studies show…" with no study named, "experts agree…" with no expert named.

### 5. Uniqueness and original data — 10%

If the same facts are everywhere, the model has no reason to pick you.

- **90-100:** First-party research, proprietary data, an original survey or dataset, analysis found nowhere else, method described.
- **70-89:** Some original insight or a fresh reading of existing data, with examples of your own.
- **50-69:** Mostly synthesis, with a little unique commentary.
- **30-49:** Largely restated common knowledge.
- **0-29:** Fully derivative; better-covered elsewhere, sometimes word for word.

Signals worth rewarding: "our analysis of X found…", "we surveyed N professionals…", experience quantified across clients, custom charts, case studies with named outcomes, an original framework or taxonomy.

---

## Running the analysis

**Fetch and clean.** Retrieve the URL with WebFetch. Keep the main content only — drop navigation, footer, sidebar and ads — while preserving heading levels, paragraph breaks, lists and tables. Record the main-content word count.

**Segment.** Split at H2/H3 headings. For every block note its heading, full text, word count, paragraph count, number of lists and tables, number of statistics, whether a definition pattern appears, and whether the first 60 words already answer the section's question.

**Score each block** in all five categories, then combine:

```
Block score = Answer×0.30 + SelfContain×0.25 + Structure×0.20 + Stats×0.15 + Unique×0.10
```

**Roll up to the page.** Average the block scores. Name the three strongest blocks as assets to protect and the three weakest as rewrite priorities. Also report citability coverage: the share of blocks scoring above 70.

**Prescribe rewrites.** For every block under 60, name the main defect (buried answer, no facts, poor structure), draft a replacement opening in answer-first or definitional form, suggest the specific statistic or fact to add, and recommend structural fixes such as a comparison table, a list, or splitting a long paragraph.

---

## Deliverable: `GEO-CITABILITY-SCORE.md`

```markdown
# AI Citability Analysis: [Page Title]

**URL:** [URL]
**Analysis Date:** [Date]
**Overall Citability Score: [X]/100**
**Citability Coverage:** [X]% of content blocks score above 70

## Score Summary
| Category | Score | Weight | Weighted |
|---|---|---|---|
| Answer Block Quality | [X]/100 | 30% | [X] |
| Passage Self-Containment | [X]/100 | 25% | [X] |
| Structural Readability | [X]/100 | 20% | [X] |
| Statistical Density | [X]/100 | 15% | [X] |
| Uniqueness & Original Data | [X]/100 | 10% | [X] |
| **Overall** | | | **[X]/100** |

## Strongest Content Blocks
### 1. "[Heading]" — Score: [X]/100
> [First 2 sentences of the block]
**Why it works:** [Explanation]

## Weakest Content Blocks (Rewrite Priority)
### 1. "[Heading]" — Score: [X]/100
**Current opening:** > [First 2 sentences as they exist]
**Problem:** [Buried answer / no facts / etc.]
**Suggested rewrite:** > [Answer-first opening with facts]
**Additional improvements:**
- [Add table comparing X, Y, Z]
- [Include statistic about ...]
- [Split long paragraph into 2-3 shorter ones]

## Quick Win Reformatting Recommendations
1. **[Recommendation]** — Expected citability lift: +[X] points
... (five items)

## Per-Section Scores
| Section Heading | Words | Answer Quality | Self-Contained | Structure | Stats | Unique | Overall |
|---|---|---|---|---|---|---|---|
| [H2 heading] | [N] | [X] | [X] | [X] | [X] | [X] | [X] |
```

---

## Reference numbers

- Passages cited in AI Overviews cluster around **134-167 words** (Bortolato's 2025 analysis).
- Definitional phrasing was associated with about a **2.1x** citation rate (Georgia Tech, 2024).
- Adding statistics lifted citation by roughly **40%** in the Princeton GEO study (2024).
- Quoting recognised authorities lifted it by up to **115%** in some categories (IIT Delhi, 2024).
- Fluency improvements alone averaged about **+30%** visibility across query types.
- Pages that cite their own sources are themselves cited **20-25%** more often by Perplexity and ChatGPT search.

## How each engine tends to choose

| Engine | Preference |
|---|---|
| ChatGPT (Search) | Explicit definitions, named sources, recent dates; typically 2-4 sources per answer. |
| Perplexity | Fact-dense passages with statistics; 4-8 sources; recency weighted heavily. |
| Claude | Well-structured, comprehensive passages; nuance and accuracy over brevity. |
| Gemini (AI Overviews) | Concise 40-60 word answer blocks. A top-10 organic rank helps but no longer gates inclusion — only 38% of AIO citations came from top-10 pages in an Ahrefs study of 863K SERPs (Mar 2026); covering fan-out sub-queries matters more (see `geo-fanout`). |
| Copilot (Bing) | Similar to Gemini; favours high-authority domains making clear factual claims. |
