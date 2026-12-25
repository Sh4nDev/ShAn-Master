---
name: app-store-featured
description: Plan how to earn App Store editorial featuring — readiness gaps, pitch timing and structure, In-App Events. Use for "get featured", App of the Day, Today tab, or questions about Apple's editorial process. Launch timing lives in the launch skill; listing quality in aso.
metadata:
  version: 1.0.0
---

# Getting Featured on the App Store

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Featuring is not bought and not purely algorithmic — Apple's editorial team picks apps by hand. The practical goal is to remove every reason they might pass, then pitch at a moment when the app has a story worth telling.

## First questions

1. Read `app-marketing-context.md` if one exists.
2. What is the App ID, so the current listing can be assessed?
3. Has the app ever been featured before?
4. Is an update or launch coming up? Timing shapes the whole pitch.
5. Which current Apple technologies does the app already use — SwiftUI, WidgetKit, and friends?

## What the editorial team weighs

| Factor | Weight | What it means in practice |
|--------|--------|---------------------------|
| Design quality | Very high | Clean, intuitive, unmistakably Apple-like |
| Apple tech adoption | Very high | SwiftUI, WidgetKit, Live Activities, visionOS |
| Unique value | High | Does something no competing app does |
| Story | High | A founder/developer narrative worth retelling |
| Timeliness | High | Fits current events, seasons, or Apple launches |
| Rating | Medium | 4.5 stars or better is strongly preferred |
| Stability | Medium | No crashes, solid performance |
| Accessibility | Medium | VoiceOver, Dynamic Type, colour contrast |
| Privacy | Medium | App Tracking Transparency, minimal data collection |

## The placements, ranked by visibility

| Placement | Visibility | What earns it |
|-----------|-----------|---------------|
| App of the Day | Highest — Today tab hero | Exceptional design, story, and timing together |
| Game of the Day | Highest — Today tab hero | Outstanding gameplay plus Apple tech |
| Today Tab Story | Very high — editorial article | A unique angle and compelling narrative |
| Apps We Love | High — curated collection | Quality with clear category relevance |
| Category Feature | Medium — category page banner | Strength within a specific category |
| Search Feature | Medium — search highlight | Relevance plus quality |
| In-App Events | Medium — Today tab and search | Active events with good content |

## Readiness checklist

### Design

- [ ] Follows the Apple Human Interface Guidelines
- [ ] Clean, modern UI with no cluttered screens
- [ ] One consistent design language throughout
- [ ] Simple, distinctive app icon
- [ ] High-quality screenshots filling all 10 slots
- [ ] App preview video where it makes sense
- [ ] Dark mode support
- [ ] iPad optimisation if the app targets iPad

### Apple technology

- [ ] **SwiftUI** — Apple visibly favours SwiftUI apps
- [ ] **WidgetKit** — Home Screen and Lock Screen widgets
- [ ] **Live Activities** — Dynamic Island and Lock Screen
- [ ] **App Intents / Shortcuts** — Siri integration
- [ ] **SharePlay** — where social or collaborative features exist
- [ ] **StoreKit 2** — modern subscription handling
- [ ] **App Clips** — if the use case fits
- [ ] **visionOS** — Apple Vision Pro support, the highest priority in 2025–2026
- [ ] **Apple Intelligence** — AI features built on Apple's frameworks

### Quality signals

- [ ] Rating at 4.5 stars or above
- [ ] Updates at least monthly
- [ ] No critical bugs or crashes
- [ ] Launches in under 2 seconds
- [ ] VoiceOver and Dynamic Type supported
- [ ] Privacy nutrition labels accurate
- [ ] App Tracking Transparency implemented properly

### Content and story

- [ ] A compelling "What's New" written for every update
- [ ] In-App Events created for major features or content
- [ ] Custom Product Pages for distinct audiences
- [ ] Developer story ready: why this app, why you, why now

## Pitching Apple

Developers can nominate themselves through Apple's form:
**https://developer.apple.com/contact/app-store/promote/**

A complete pitch covers, in order:

1. App name and link
2. A one-sentence statement of what makes it special
3. What is new — the recent update or upcoming launch
4. Which Apple technologies it uses
5. The story angle — why now, and what is the human thread
6. Timing — how it connects to current events, seasons, or Apple launches
7. Assets — high-resolution screenshots and promotional artwork

### Timing

Pitch **2–4 weeks before** a major update, around Apple moments such as WWDC or an iPhone launch, at seasonal beats (New Year, Back to School, the holidays), at cultural moments (Mental Health Awareness Month, Earth Day), or the day a new OS ships if the app adopts its technology immediately.

Do not pitch right after shipping a buggy update, while the rating sits below 4.0, or with no recent updates to point at.

### Pitch template

```
Subject: [App Name] — [One-line hook]

Hi App Store Editorial Team,

[App Name] is [one-sentence description].

What makes us special:
- [Unique value proposition]
- [Apple technology adoption]
- [User impact / social proof]

We're launching [update/feature] on [date], which includes:
- [Feature 1 — tied to Apple technology]
- [Feature 2 — user benefit]
- [Feature 3 — timely relevance]

Our story: [2-3 sentences about why you built this]

Stats: [rating] stars, [N] ratings, [growth metric]

We'd love to be considered for featuring. Happy to provide
any additional assets or information.

[Your name]
[Developer name]
[App Store link]
```

## In-App Events: featuring you control

Events surface on the Today tab, in search, and on the product page — effectively self-serve featuring, and a signal to editors that the developer is active.

| Type | Best for | Example |
|------|----------|---------|
| Challenge | Fitness, games, education | "30-Day Meditation Challenge" |
| Competition | Games, social | "Weekly Leaderboard Tournament" |
| Live Event | Streaming, sports, news | "Live Q&A with [Expert]" |
| Major Update | Any app | "Introducing AI-Powered [Feature]" |
| New Season | Games, content | "Summer Collection Now Available" |
| Premiere | Content, media | "New Series: [Title]" |
| Special Event | Any app | "Earth Day: Plant a Tree Challenge" |

Run them well: use the full character limits for event metadata, make the card artwork eye-catching at 1920×1080, schedule at least 2 weeks ahead, keep a regular cadence, and tie events to cultural moments and seasons.

## Output shape

### Readiness score

```
Overall Readiness: [X]/100

Design Quality:     [X]/10  ████████░░
Apple Tech:         [X]/10  ██████░░░░
Quality Signals:    [X]/10  ████████░░
Content & Story:    [X]/10  ██████████
Rating:             [X]/10  ████████░░
```

### Action plan

**Fix before pitching:**
1. [critical gap]
2. [critical gap]

**Pitch strategy:**
- Recommended timing: [when]
- Story angle: [what to lead with]
- Apple tech to highlight: [which technologies]

**Ongoing:**
- In-App Events calendar for the next 3 months
- Technology adoption roadmap
- Update cadence plan

## Related skills

- `aso` — get the listing itself in shape before pitching
- `screenshot-optimization` — screenshots are part of editorial review
- `launch` — aligning featuring with launch timing
- `review-management` — the rating needs to reach 4.5+ first

<!-- Plain markdown only; no scripts were copied or run. the user's rules take precedence: draft-first, permission before posting, sending, or applying changes. -->
