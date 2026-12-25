---
name: metadata-optimization
description: Write and refine App Store metadata — title, subtitle, keyword field, description, promotional text — within each field's limits. Use for title/subtitle drafting, keyword-field packing, character-limit questions, or description rewrites. Keyword discovery belongs to keyword-research; full audits to aso.
metadata:
  version: 1.0.0
---

# App Store Metadata Writing

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Metadata has two jobs at once: get found in search, and convince the person who found you. Every field below is written against both jobs, inside hard character limits that punish waste.

## Start by asking

1. Read `app-marketing-context.md` if present, for positioning and audience.
2. What is the App ID, so current metadata can be seen?
3. Which keywords are targeted — or should `keyword-research` run first?
4. Which platform: iOS, Android, or both?
5. Which country, defaulting to the US?

## The limits, per platform

### Apple App Store

| Field | Limit | Search-indexed | Notes |
|-------|-------|----------------|-------|
| Title | 30 chars | Yes | Heaviest keyword weight |
| Subtitle | 30 chars | Yes | Second-heaviest weight |
| Keyword field | 100 chars | Yes | Hidden, comma-separated |
| Description | 4000 chars | No | Conversion only |
| Promotional text | 170 chars | No | Changeable without review |
| What's New | 4000 chars | No | Shown on update |

### Google Play

| Field | Limit | Search-indexed | Notes |
|-------|-------|----------------|-------|
| Title | 30 chars | Yes | Heaviest keyword weight |
| Short description | 80 chars | Yes | Visible on the listing |
| Full description | 4000 chars | Yes | Keyword density matters |

## Field by field

### Title

The aim is the number-one target keyword sitting naturally beside the brand. Shapes that work:

- `[Brand] - [Primary Keyword]` — "Calm - Sleep & Meditation"
- `[Brand]: [Benefit Phrase]` — "Duolingo: Language Lessons"
- `[Primary Keyword] [Brand]` — "Headspace: Mindful Meditation"

Lead with the brand when it is well known, with the keyword when it is not. Do not cram several keywords in unnaturally; the title appears in search results and must read like language. Use the full 30 characters, and skip space-wasting symbols such as ™ and ®. Deliver **3 title options**, each with its character count and a short keyword analysis.

### Subtitle (iOS)

The subtitle adds secondary keywords that complement the title rather than echoing it. Never repeat title keywords here. Sell benefits over features, use all 30 characters, and a call-to-action flavour is welcome. Deliver **3 subtitle options** with character counts.

### Keyword field (iOS)

Pack maximum coverage into 100 characters:

- Comma-separated with **no spaces** after commas — spaces are wasted characters
- No word already used in the title or subtitle
- Singular forms only; Apple indexes both singular and plural
- No app name, no category name, no "app", no "free"
- No competitor brand names — that is a policy violation
- Order by volume × relevance

Output shape:

```
keyword1,keyword2,keyword3,keyword4,...
Characters used: [X]/100
```

### Description on iOS — pure conversion

Apple does not index it, so structure it to persuade:

1. **Hook in the first 3 lines** — all most users see before "more"
2. **Social proof** — awards, press, user count, rating
3. **Key features** — 4–6 bullets framed as benefits
4. **How it works** — a simple 3-step explanation
5. **A testimonial or review quote** in a real user's voice
6. **Call to action** — a clear invitation to download

The first 170 characters are the critical ones, visible without tapping "more". Line breaks and emoji help scannability. Write benefits ("Sleep better tonight"), not feature names ("White noise generator"), and put social proof early.

### Description on Android — SEO plus conversion

Keep the iOS structure, then add the search layer: target keywords woven naturally throughout at roughly 2–3% density, keywords front-loaded in the first paragraph, and variations and synonyms used instead of exact repetition. Stuffing is penalised by Google, so natural prose wins.

### Promotional text (iOS)

This 170-character field changes without app review, which makes it the home for anything timely: seasonal offers ("New Year, New You — 50% off Premium"), feature launches ("Now with AI-powered recommendations"), awards and milestones ("Apple Design Award Winner 2026"), and event coverage ("Live coverage of WWDC starts Monday").

## Output shape

### Metadata package

For every field, give three versions: the **recommended** one, **Alternative A** with a different keyword emphasis, and **Alternative B** from a different positioning angle. Each version carries its character count as `[X]/[limit]`, the keywords it covers, and the reasoning behind it.

### Keyword coverage matrix

| Keyword | Title | Subtitle | Keyword Field | Total Coverage |
|---------|-------|----------|---------------|----------------|
| [kw1] | ✓ | | | Title |
| [kw2] | | ✓ | | Subtitle |
| [kw3] | | | ✓ | Keyword Field |

### Before and after

| Field | Current | Recommended | Improvement |
|-------|---------|-------------|-------------|
| Title | [current] | [new] | +[N] keywords covered |

## Mistakes to catch and flag

- The same keyword repeated across title, subtitle, and keyword field
- Plurals in the keyword field, burning characters for nothing
- Spaces after keyword-field commas
- The brand name sitting in the keyword field
- Stuffing so heavy the text stops reading naturally
- Characters left unused in any field
- A description opening with "Welcome to..." instead of a hook

## Related skills

- `keyword-research` — run first to choose target keywords
- `aso` — the broader audit that includes metadata quality
- `localization` — adapting metadata for other markets
- `ab-test-store-listing` — testing metadata variants
- `competitor-analysis` — how competitors write theirs

<!-- Plain markdown only; no scripts were copied or run. the user's rules take precedence: draft-first, permission before posting, sending, or applying changes. -->
