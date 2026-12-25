---
name: android-aso
description: Optimise a Google Play listing — title, short and full descriptions, keyword coverage, ratings, feature graphic, and Play experiments. Use whenever Google Play, Android, Play Console, or Play-specific ASO comes up. For iOS metadata rules, use the aso and metadata-optimization skills instead.
metadata:
  version: 1.0.0
---

# Google Play ASO

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Play Store optimisation is its own discipline, and importing iOS habits is the fastest way to waste effort. Three structural facts drive everything below: the full description is indexed for search, there is no hidden keyword field to stuff terms into, and ratings accumulate forever instead of resetting with each version.

## Play versus Apple, side by side

| Factor | Google Play | Apple App Store |
|--------|------------|----------------|
| Keyword indexing | Title, short description, and full description all count | Title, subtitle, and keyword field only |
| Hidden keyword field | None | 100 characters |
| Description indexed | Yes, all 4000 characters | No |
| Ratings | Continuous, never reset | Can reset per version on request |
| A/B testing | Play Store Experiments, built in | Product Page Optimization |
| Screenshots | 2–8 per language | Up to 10 per language |
| Feature graphic | Required, 1024×500px | Not applicable |
| Ranking signals | Installs, engagement, ratings, keywords | Keyword match, ratings, conversion |
| Reviews indexed | Reviews and replies both indexed | Not indexed |

## Field limits and weight

| Field | Limit | Indexed | Weight |
|-------|-------|---------|--------|
| Title | 30 chars | Yes | Highest |
| Short description | 80 chars | Yes | High |
| Full description | 4000 chars | Yes | Medium |
| Developer name | — | Yes | Low |

## Start by asking

1. Is there an `app-marketing-context.md` to read first?
2. Does the user have Play Console access? That is where real keyword and performance data lives.
3. What are the current title and short description?
4. Which three keywords matter most?
5. What category is the app in?

## Writing the metadata

### Title — 30 characters

Open with whichever is stronger, the brand or the primary keyword, and work one high-volume keyword in naturally, in the shape `Brand – Keyword Descriptor`. "Headspace: Meditation & Sleep" does this well; "Best Meditation App for You" wastes the space on a claim nobody searches for.

### Short description — 80 characters

This is the first text a searcher reads, so it has to sell and rank at once: one compelling sentence carrying the two or three most important keywords, e.g. "Guided meditation, sleep sounds & breathing exercises for stress relief". Do not spend it repeating the title's primary keyword — that slot is better used on new terms.

### Full description — 4000 characters, fully indexed

Structure it for the algorithm and the human at the same time:

```
[Hook — 2–3 sentences]
Core value proposition up front, primary keyword inside the first
167 characters, which is what shows above the fold.

[Features — 5–8 bullets]
• [Feature]: [Benefit]
Keywords woven in naturally, phrasing varied rather than repeated.

[Social proof]
User counts, awards, press mentions.

[Call to action]
Download [App Name] today — [value proposition].

[Closing paragraph]
Keyword variants, synonyms, and long-tail phrases in natural prose.
```

Density discipline: the target keyword should land roughly 3–5 times across the whole description, mixing exact match with variants. Beyond that it reads as stuffing and helps nobody.

### Localisation

Play indexes each language separately, so every locale is a fresh keyword surface. Properly localise — keyword choices differ by market — instead of machine-translating the English text.

## Keyword research for Play

Appeeky-style keyword endpoints, adapted to Play:

```bash
GET /v1/keywords/metrics?keywords=meditation,mindfulness,sleep sounds&country=us
GET /v1/keywords/suggestions?term=meditation&country=us
```

Play-specific angles to exploit:

- Long-tail phrases pay off because the full description gives them room to live.
- Google understands synonyms semantically, so natural variation beats exact-match repetition.
- Reviews and Q&A are indexed too; words users repeat in reviews can themselves become keyword signals.

## Feature graphic — 1024×500px

This banner is mandatory and sits at the top of the listing whenever no video is present. Show the core use case in a single image, keep any text large and legible, stay visually consistent with the screenshots, and design it to work with no text at all, since some surfaces truncate it.

## Ratings: the long game

Because Play ratings never reset, every score ever given still counts. Improvement is therefore about flow, not amnesty:

1. Reply to every 1–3 star review — responding lifts the score algorithmically on its own.
2. A reply also invites the user to re-rate, and reviews can be updated.
3. Use the `review-management` skill for reply templates.
4. When you fix what a low review complained about, go back and say so: "Fixed in version X.X".

For prompting, ask after a clear success moment rather than on cold open, and use the Play In-App Review API (`ReviewManager.requestReviewFlow()`) — see the `rating-prompt-strategy` skill for timing detail.

## Experiments

Play Console's store listing experiments natively A/B test the icon, feature graphic, screenshots (up to 3 variants), short description (up to 3 variants), and full description (up to 3 variants). Find them under Play Console → Store listing experiments. Change one element per test, and let each run at least 7 days or 1,000 impressions before calling a winner.

## Before launch

Early Access is worth using: it gathers reviews ahead of the public launch, gets the listing indexed by Google early, and puts the app in line for editorial consideration.

## Output shapes

### Listing draft

```
Title (30):     [text]
Short desc (80): [text]

Full Description:
[Hook — 2–3 sentences, primary keyword in first 167 chars]

✨ Features:
• [Feature]: [Benefit]
• [Feature]: [Benefit]
• [Feature]: [Benefit]
• [Feature]: [Benefit]
• [Feature]: [Benefit]

[Social proof paragraph]

[CTA sentence]

[Keyword-rich closing paragraph]

Keywords targeted: [primary keywords used]
```

### Audit scorecard

Score each element out of 10:

```
Title:             [N]/10 — [note]
Short description: [N]/10 — [note]
Full description:  [N]/10 — [note]
Screenshots:       [N]/10 — [note]
Feature graphic:   [N]/10 — [note]
Ratings:           [N]/10 — [note]
Overall:           [N]/60

Top 3 improvements:
1. [specific change with expected impact]
2. [specific change with expected impact]
3. [specific change with expected impact]
```

## Related skills

- `aso` — the iOS-focused audit, useful for contrast
- `metadata-optimization` — iOS metadata, where the field rules differ
- `review-management` — replying to Play reviews to recover rating
- `rating-prompt-strategy` — In-App Review API timing
- `ab-test-store-listing` — experiment methodology
- `localization` — per-language listing work

<!-- Plain markdown only; no scripts were copied or run. the user's rules take precedence: draft-first, permission before posting, sending, or applying changes. -->
