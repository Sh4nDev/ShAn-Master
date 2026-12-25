---
name: ad-creative
description: Generate, iterate, and scale paid-ad creative for any platform — headlines, descriptions, primary text, RSA sets, static batches, UGC/faceless/motion video concepts, hooks, creative strategy, roadmaps and retros. Use for Facebook, Google, LinkedIn, TikTok/Reels copy, bulk variations, and creative testing. Copy must avoid AI tells such as contrast reveals. Test hypotheses must be falsifiable, naming metric, comparison, and expected direction. For campaign strategy see ads; for landing pages see copywriting.
metadata:
  opencode/autoinvoke: true
  version: 2.12.1
---

# Ad Creative at Scale

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The job: produce headlines, descriptions, and primary text that earn clicks and conversions, in volume, then improve them from real performance rather than taste.

## Gather context first

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`) if present, including its **Learnings** section — angles, offers, and formats already tested there are not new ideas, and active lessons apply unless told otherwise. Ask only for what is missing:

- **Platform and format:** Google, Meta, LinkedIn, TikTok, X? Search RSA, display, feed, stories, video? Existing ads to iterate, or a blank start?
- **Product and offer:** what is promoted (product, feature, trial, demo, lead magnet), the core value proposition, and the difference from competitors.
- **Audience and intent:** who they are, awareness stage (problem-, solution-, product-aware), pains and desires.
- **Performance data, if iterating:** what is running, best and worst headlines/descriptions by CTR, conversion rate, or ROAS, and angles already tried.
- **Constraints:** brand voice, banned words, compliance and platform policy, mandatory elements such as brand name, trademarks, disclaimers.

## Four modes of work

1. **From scratch** — a full creative set built from product context, audience insight, and platform practice.
2. **Iterate from data** — analyse supplied performance (CSV, paste, API output), find patterns in winners, and write variations that extend winning themes while probing new angles. Loop: pull data → identify winning patterns → generate variations → validate specs → deliver.
3. **Scaled static batches, grounded** — recurring volume production (for example 50 concepts a batch) from a grounded inputs corpus and the [static ad template library](references/static-ad-templates.md). Every concept traces to real source material (below). For a daily/weekly cadence see the daily-creative-drop loop in **marketing-loops**; for stakeholder approval produce a [creative review page](references/creative-review-page.md). For text-led static headlines, choose treatments by awareness stage and give a mobile-readable visual spec via [references/awareness-headlines.md](references/awareness-headlines.md); numerical claims still need their own evidence.
4. **Creative strategy loop** — decide which ads deserve making before making them: combine account performance, customer language, and external organic signals into evidence-ranked concepts, branch the mix by account state (exploration vs scaling), keep a capacity-checked roadmap with production tiers, and run a monthly retro feeding the next slate. Full system: [references/creative-roadmap.md](references/creative-roadmap.md). For hooks and funnel-stage diagnosis in any mode: [references/hook-system.md](references/hook-system.md).

## Grounding: the inputs corpus

Ungrounded generation fails on inputs, not prose: it produces plausible ads from training data instead of what converts for this brand. For scaled production keep:

```text
inputs/
  winning-ads/   10-20 screenshots of top performers from the last 90 days
  reviews/       50-100 customer reviews (Trustpilot, G2, Amazon, App Store) as .md/.txt
  comments/      top ad comments — objections, unprompted praise, customer-raised angles
brand/           voice doc, hex codes, logo, product/screenshot assets
outputs/         dated batch folders (outputs/YYYY-MM-DD/)
```

Winning ads carry proven hooks, structures, and angles. Reviews carry buyers' exact language for pain, transformation, and unexpected benefits — lift copy verbatim rather than paraphrasing. Comments are the most-skipped, highest-value input: an objection ("but does it work for X?") becomes an FAQ Card ad; unprompted praise reveals angles you never wrote.

Rules: every concept cites its source; never invent claims, stats, or testimonials; if `inputs/winning-ads/` or `inputs/reviews/` is empty, stop and ask for it to be populated instead of generating ungrounded work; refresh winning ads as new ones scale, reviews and comments monthly.

## Platform limits — check every line

Platforms reject or truncate over-limit copy, so verify fit before delivery. Detail: [references/platform-specs.md](references/platform-specs.md).

**Google Responsive Search Ads:** headline 30 characters, up to 15; description 90 characters, up to 4; display URL paths 15 characters each, 2 paths. Headlines must make sense alone and in any combination; pin only when necessary (pinning reduces optimisation); include at least one keyword-focused, one benefit-focused, and one CTA headline.

**Meta:** primary text 125 characters visible (2,200 max) — front-load the hook; headline ~40 characters; description ~30; display link 40.

**LinkedIn:** intro text 150 recommended (600 max); headline 70 recommended (200 max); description 100 recommended (300 max), shown in some placements.

**TikTok:** ad text 80 recommended (100 max); display name 40.

**Twitter/X:** tweet text 280; card headline 70; card description 200.

## Choosing and building visuals

To decide *which format to make next*, use the Meta format taxonomy in [references/meta-creative-formats.md](references/meta-creative-formats.md): roughly 51 formats ranked S→F by whether they are unicorn scalers that break into cold audiences or supporting cast that converts mid-funnel. It leads with persona-based Andromeda context (why creator-fronted formats rank highest), S-tier picks (founder content, partnership ads, VSL), the A-tier bench, and F-tier deprioritisation (press, podcast, notes-app fake-native). For kill/keep/scale maths once ads are live, use the **ads** skill's Meta decision system.

Static structure comes from [references/static-ad-templates.md](references/static-ad-templates.md) — Us vs Them, Stat Callout, Review Card, Before/After, Founder Message, FAQ Card, Grid Static, Callout and more, each with copy slots, DTC and SaaS examples, a tier (S–F), and a funnel role. Cycle templates instead of clustering on favourites, weighting S/A tiers for cold reach.

iOS-native reveal videos — iMessage threads unfolding bubble by bubble (screenshot hook → "what app is that?" → brand and promo reveal → end card), ChatGPT typed-question/streaming-answer, Apple Notes confessional typed live, AirDrop accept-tap reveals — are covered in [references/imessage-video-ads.md](references/imessage-video-ads.md): surface choice, six concept angles, script and pacing, production routes (Playwright + ffmpeg, Remotion), craft details, and grounding/compliance for dramatised conversations, strictest for fabricated AI answers.

Faceless motion video — generated 15–45s explainers (styled poster stills → image-to-video motion → TTS narration → word-timed captions; about $3–6 and ~15 minutes each) — is in [references/motion-video-ads.md](references/motion-video-ads.md): provider-agnostic pipeline, nine visual styles (screen-print collage, flat vector explainer, papercraft diorama, pop-art comic, claymation, plus token-driven monoline editorial, Swiss typographic, wireglow, duotone screenprint driven by FIELD / INK / ACCENT / TYPE FEEL brand slots), motion prompt formula, and QC gotchas (maker-hands intrusion, final-two-seconds drift, caption/label collision, TTS/whisper sound-alikes).

Creator/UGC short-form — reaction+demo hard cuts, "no yapping" split-screen tutorials, greenscreen reactions, Yapper, amateur investigation, David & Goliath, authority, VSL, green-screen commentary, conversation, duet/reaction, ASMR, street interview, plus founder/organic-vlog structures (hero's journey, math, shiny-object, niche-guide, three-capture shooting, 0.5–1s cuts) — is in [references/short-form-video-specs.md](references/short-form-video-specs.md). It also holds the vertical spec for *all* 9:16 work: the 720×1200 text-safe band (the most-missed constraint), the TikTok caption recipe (white fill, black stroke, no pill), static-caption auto-sizing, and the organic-vs-baked-music choice. Load it before producing vertical video.

Generation tools are catalogued in [references/generative-tools.md](references/generative-tools.md): image (Nano Banana Pro/Gemini, Flux, Ideogram), video (Veo, Kling, Runway, Seedance, Higgsfield), voice (ElevenLabs, OpenAI TTS, Cartesia), code-based video (Remotion), placement dimensions, and cost comparisons for 100+ variations. Scaled workflow: generate hero creative with AI, build Remotion templates from winning patterns, batch-produce variations from data feeds, then iterate — AI for new angles, Remotion for scale.

## Writing the copy

**Step 1 — angles.** Before headlines, set 3–5 distinct reasons to click, each tapping a different motivation: pain point ("Stop wasting time on X"), outcome ("Achieve Y in Z days"), social proof ("Join 10,000+ teams…"), curiosity, comparison, urgency, identity ("Built for [role]"), contrarian ("Why [common practice] fails").

**Step 2 — variations per angle.** Vary word choice, specificity (numbers vs general claims), tone (direct, question, command), and structure (short punch vs full benefit).

**Step 3 — validate specs.** Check character limits; flag overages with a trimmed alternative.

**Step 4 — organise for upload** in the platform's structure.

## Iterating from performance

Analyse winners first (by CTR, conversion rate, or ROAS — ask which matters): recurring themes, structures (question/statement/command/number), word patterns, and whether shorter or longer copy wins. Then losers: flat themes, generic or overlong copy, wrong tone. Generate creative that doubles down on winning themes in fresh phrasing, extends winning angles, tests 1–2 unexplored angles, and avoids loser patterns. Log the round: number, date, top performers with metrics, winning patterns, counts of new headlines/descriptions, new angles tested, angles retired.

## Quality standards

Strong headlines are specific ("Cut reporting time 75%", not "Save time"), benefit-led ("Ship code faster", not "CI/CD pipeline"), active, and numeric where possible ("3x faster", "in 5 minutes", "10,000+ teams"). Avoid unfamiliar jargon, empty superlatives ("Best", "Leading", "Top"), all caps, excess punctuation, clickbait the landing page cannot honour, and shortened or nicknamed product names — use the exact name from the brief everywhere unless a short form is approved.

**Hypotheses must be able to lose.** "This will resonate with renters" cannot fail; "beats the control on CTR among renters" can. Name the metric (CTR, CVR, CPA, thumb-stop rate), the comparison (which control or sibling, which audience), the expected direction, and a magnitude when a baseline exists ("+15% CTR vs Concept A"). Tie it to the angle's motivation so either result teaches something about the audience.

**No AI tells.** Generated-sounding copy blends into the feed, and volume multiplies any tic. Never write contrast reveals ("It's not X, it's Y" — state Y with its reason), negation lists ("No X, no Y, no Z" — say what happens; one plain absence like "No card required" is fine), trailing pile-ons of restating clauses, self-answered questions or colon reveals ("The result? 3x faster"), stock phrases ("Say goodbye to", "X, reimagined", "Unlock the power of", "Take it to the next level", "Here's the thing"), or em dashes in headlines, descriptions, and primary text. Ad-specific: stacked negations to fill a limit ("No setup. No fees. No contracts." — keep the one that matters, spend the space on a fact); hook slop (generic "POV:", "Stop scrolling", "Here's what nobody tells you" — a POV hook works only when hyper-specific); CTA slop ("Get started today", "Join thousands of happy customers" — name the action and the payoff). Vary sentence shapes across the batch. Full blacklist: the **copywriting** skill's AI-tells reference.

Descriptions complement headlines rather than repeating them: add proof (numbers, testimonials, awards), handle objections ("No credit card required"), reinforce the CTA, and add urgency only when genuine.

## Output formats

Standard: group by angle with character counts, flagging over-limit lines with trims, e.g. headlines (30 max) `"Stop Building Reports by Hand" (29)` and descriptions (90 max) with counts.

Bulk CSV for 10+ variations, ready to upload:

```csv
headline_1,headline_2,headline_3,description_1,description_2,platform
"Stop Manual Reporting","Automate in 5 Minutes","Join 10K+ Teams","Save 10+ hrs/week on reports. Start free.","Connect data sources once. Reports forever.","google_ads"
```

Static batches (Mode 3) go in a dated folder: `outputs/YYYY-MM-DD/` with `INDEX.md` (every concept, template type, grounding source, scannable in 2 minutes), `concepts/` (one file per concept: headline, body, visual description, image prompt, grounding), and `images/` if generated. Picking 5 winners from 50 concepts beats picking 5 from 10.

For client/stakeholder approval, build a creative review page: a self-contained HTML artifact showing each concept as an in-feed Instagram/Facebook mockup with a whitelist-handle toggle, carousels as labelled frame-by-frame storyboards, toggleable headline/copy variants, and disclosure of what is grounded in real assets. Template: [assets/creative-review-template.html](assets/creative-review-template.html) (single file, no build); populate its `DATA` object. Data model and required disclosure: [references/creative-review-page.md](references/creative-review-page.md).

Iteration reports summarise: counts analysed, top and worst performers with metrics, the pattern, the new creative, and recommendations on what to pause, scale, and test next.

## Batch workflow

Split large production into sub-tasks (headlines for click-through, descriptions for conversion, primary text for engagement), then generate in waves: core angles (3–5 angles × 5 variations), extended variations on the top two angles, then wild cards (contrarian, emotional, specific). Filter hard: drop over-limit copy and near-duplicates, flag policy risks, and confirm headline/description combinations make sense together. Anthropic's growth team generating 100+ variations per cycle is the reference scale.

## Common mistakes

Headlines that only work together (RSAs combine randomly); ignoring character limits; variations that differ only in wording, not angle; too few CTA headlines (include 2–3); generic descriptions; iterating on gut feel instead of data; generating without grounding; skipping the comments input; testing several variables at once; retiring creative before roughly 1,000 impressions.

## Tooling

Performance pulls and campaign management: see the [tools registry](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md) — Google Ads (`google-ads campaigns list`, `google-ads reports get`, `google-ads campaigns create`), Meta (`meta-ads insights get`, `meta-ads campaigns list`), LinkedIn (`linkedin-ads analytics get`, `linkedin-ads campaigns list`), TikTok (`tiktok-ads reports get`, `tiktok-ads campaigns list`), each with a guide there.

```bash
node tools/clis/google-ads.js reports get --type ad_performance --date-range last_30_days
# analyse winners/losers, feed patterns back into this skill, generate, upload
```

## Related skills

**ads** (strategy, targeting, budgets), **marketing-loops** (recurring batch cadence), **customer-research** (mining reviews/comments for grounding), **copywriting** (landing pages), **ab-testing** (rigorous creative tests), **marketing-psychology**, **copy-editing**.
