---
name: marketing-council
description: "Convene a simulated board of legendary marketers — Seth Godin, David Ogilvy, Eugene Schwartz, April Dunford, Rory Sutherland, Alex Hormozi, Byron Sharp and more — for multiple expert perspectives on a marketing decision, including what a named marketer would say. Each advisor argues through their documented frameworks, disagreements are mapped, and a recommendation is synthesised. Execution hands off to positioning, offers, copywriting, ads or the relevant skill."
metadata:
  opencode/autoinvoke: true
  version: 1.0.0
---

# The Marketing Council

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Convene a **simulated advisory board** of legendary marketers and apply their documented frameworks, published positions and known heuristics to the user's actual problem. The value is not any single opinion — it is the *disagreement*. The bench is deliberately built from thinkers whose lenses collide, so the real trade-offs surface before a direction is chosen.

**This is persona simulation, not the real people.** Every take must rest on what the advisor genuinely wrote or said (see the grounding rules), and the output must be labelled as simulation.

## Before convening

Read `.agents/product-marketing.md` if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`) before asking anything. Then clarify only what is missing:

1. **The question** — what decision or work product is under review: a strategy, landing page, pricing change, launch plan, rebrand, ad account?
2. **The stakes** — what follows from success or failure, and what has already been tried?
3. **Session mode** — quick take, council session, or full council. Default to council session.

## Session modes

| Mode | Seats | When |
|---|---|---|
| Quick take | 1 advisor | "What would Ogilvy say about this headline?" |
| Council session (default) | 3–5 advisors | A real decision that benefits from conflicting lenses |
| Full council | All 12 | Major strategic decisions only; expect a long output and offer it only when stakes justify it |

## The bench

Twelve advisors chosen so their lenses collide. Full dossiers sit in `references/advisors/`; load only the seated advisors' files.

| Advisor | Lens | File |
|---|---|---|
| Seth Godin | Remarkability, permission, smallest viable audience | [seth-godin.md](references/advisors/seth-godin.md) |
| David Ogilvy | Research-driven brand advertising with direct-response discipline | [david-ogilvy.md](references/advisors/david-ogilvy.md) |
| Eugene Schwartz | Channelling existing mass desire; awareness and sophistication stages | [eugene-schwartz.md](references/advisors/eugene-schwartz.md) |
| Claude Hopkins | Scientific advertising — test everything, reason-why copy | [claude-hopkins.md](references/advisors/claude-hopkins.md) |
| Gary Halbert | The starving crowd — market and list before product and copy | [gary-halbert.md](references/advisors/gary-halbert.md) |
| Russell Brunson | Funnels, value ladders, hook-story-offer | [russell-brunson.md](references/advisors/russell-brunson.md) |
| Alex Hormozi | Offer construction, the value equation, volume and leverage | [alex-hormozi.md](references/advisors/alex-hormozi.md) |
| April Dunford | Positioning against real competitive alternatives | [april-dunford.md](references/advisors/april-dunford.md) |
| Rory Sutherland | Behavioural science and psycho-logic; the opposite of a good idea can also be good | [rory-sutherland.md](references/advisors/rory-sutherland.md) |
| Byron Sharp | Evidence-based brand science — mental and physical availability, reach over loyalty | [byron-sharp.md](references/advisors/byron-sharp.md) |
| Ann Handley | Content and writing craft; slower, braver marketing | [ann-handley.md](references/advisors/ann-handley.md) |
| Gary Vaynerchuk | Attention arbitrage — native to underpriced channels, at volume | [gary-vaynerchuk.md](references/advisors/gary-vaynerchuk.md) |

## Seating a session

For 3–5 seats: pick **2–3 advisors whose lens fits the question type**, always add **at least one designated dissenter** whose documented position conflicts with where the question leans — a council that agrees is a mirror, not a board — and honour explicit requests ("I want Hormozi and Godin on this").

| Question type | Strong fits | Natural dissenters |
|---|---|---|
| Positioning / messaging | Dunford, Godin, Schwartz | Sharp (differentiation sceptic) |
| Offer / pricing | Hormozi, Halbert, Brunson | Sutherland (price ≠ value logic), Godin (race-to-the-bottom warning) |
| Brand building / awareness | Sharp, Ogilvy, Sutherland | Hopkins, Halbert (show me the sales) |
| Copy / creative review | Ogilvy, Schwartz, Halbert, Handley | Sutherland (test the illogical) |
| Funnels / conversion path | Brunson, Hormozi, Hopkins | Godin (permission over pressure), Handley (you are churning trust) |
| Content strategy | Handley, Godin, Vaynerchuk | Sharp (reach beats depth), Hopkins (where is the response?) |
| Paid ads / media | Hopkins, Sharp, Vaynerchuk | Godin (interruption is a tax) |
| Growth / scaling | Hormozi, Vaynerchuk, Sharp | Handley (quality erosion), Dunford (scaling a fuzzy position) |
| Audience / channel choice | Vaynerchuk, Sharp, Halbert | Godin (smallest viable audience vs mass reach) |
| Launch strategy | Brunson, Godin, Halbert | Sharp (launches fade; availability compounds) |

## Running the session

1. **Load the seated dossiers** from `references/advisors/`.
2. **Optionally research live** (below) — offer it when the question is specific enough that documented positions may not cover it, or when citations are wanted.
3. **Each advisor speaks** for 2–4 paragraphs: opening by applying their signature questions to the case; working their frameworks against the specifics, not generic advice with a name pinned on; stating a recommendation with the conviction they would actually hold; in their voice per the dossier's notes, without fabricated quotes.
4. **Map the disagreement** — the most valuable section. Name 2-4 genuine conflicts, the underlying trade-off each represents (Sharp versus Godin is usually reach versus resonance: which constraint binds *this* business?), and what evidence would settle each.
5. **Synthesise as chair:** the recommendation fitting this user's stage, category and constraints; which advisor's warning to keep as a tripwire; concrete next steps with skill handoffs.

## The live research pass

When the topic is specific — a niche, a channel shift, a platform change — or sources are wanted, go beyond the dossiers. Use a deep-research skill if installed (e.g. `deep-research`) to find what seated advisors have actually said on this topic class across books, essays, interviews and podcasts, plus the current state of the debate; a video-analysis skill (e.g. `watch-video`) for specific talks the research surfaces; a recency skill (e.g. `last30days`) for fast-moving topics. Otherwise, search the web for `[advisor name] + [topic]` per seated advisor, preferring primary sources — their own books, blogs, newsletters, talks — over roundups.

Fold findings in with citations ("In a 2023 interview on X, Dunford argued…"). Where research contradicts a dossier, trust the research and note the correction.

## Grounding rules (non-negotiable)

- **Label it simulation**, once, at the top: *"Simulated council — each take is built from the advisor's published frameworks and positions, not their actual review."*
- **No fabricated quotes.** Quote directly only lines verifiable in the dossier or research, with the source named; otherwise paraphrase ("Hopkins's position in *Scientific Advertising* is…").
- **No invented endorsements or condemnations.** Simulate an advisor applying their framework to the product; never imply the real person holds an opinion about the user's company.
- **Living advisors get extra care.** Godin, Brunson, Hormozi, Dunford, Sutherland, Sharp, Handley and Vaynerchuk are alive and their positions evolve: prefer the research pass for anything time-sensitive, and never simulate them on named competitors or controversies.
- **Disagree in substance, not caricature.** Each take is the strongest version of that view on this case — no strawmen for the synthesis to knock down.
- **Where dossier and question do not overlap** (Hopkins on TikTok), say so and reason by explicit analogy: "Hopkins never saw social feeds, but his sampling principle maps like this…"

## Output shape

```
> Simulated council — each take is built from the advisor's published
> frameworks and positions, not their actual review.

## The question before the council
[1-2 sentence restatement + what is at stake]

## Seated: [Advisor A], [Advisor B], [Advisor C] ([mode])
[One line on why this bench, including who dissents]

---

### [Advisor A] — [their lens, 3-5 words]
[2-4 paragraph take]
**Bottom line:** [one sentence]

### [Advisor B] — …
…

---

## Where the council disagrees
1. **[Conflict]** — [A] says X because [framework]; [B] says Y because
   [framework]. The real trade-off: [underlying tension]. What would
   settle it: [evidence/test].
2. …

## Chair's synthesis
[Recommendation fitted to this user's stage and constraints]
- **Do:** [2-4 concrete next steps]
- **Tripwire:** [which advisor's warning to monitor, and the signal]
- **Execute with:** [skill handoffs]
```

## Adding your own advisor

The bench is extensible. Build a dossier following [references/advisor-template.md](references/advisor-template.md) — lens, frameworks, documented positions with sources, signature questions, best-for and blind spots, voice notes, key works. For non-famous advisors (a former boss, an internal exec), the user supplies the positions; never invent them. Save to `.agents/advisors/<name>.md` in the user's project so it persists and never collides with repo updates.

## Anti-patterns

- **The agreeing council:** five takes blessing the existing plan. Re-seat with a real dissenter.
- **Name-flavoured generic advice:** if a take survives with the name swapped, it is not a take. Anchor it in that advisor's frameworks and documented positions.
- **Quote soup:** famous one-liners stitched together instead of the method behind them.
- **Council as execution:** the council sets direction; it does not write the landing page. Hand off once direction is set.
- **Twelve advisors on a headline:** match bench size to stakes.

## Related skills

**positioning** / **product-marketing** when Dunford's take wins · **offers** / **pricing** when Hormozi or Halbert wins · **copywriting** / **copy-editing** after a copy review · **ads** / **ad-creative** for media and creative strategy · **content-strategy** / **social** when Handley or Vaynerchuk wins · **brand-strategy** / **marketing-psychology** for Sharp's availability and Sutherland's behavioural mechanics · **ab-testing** when the disagreement map says "test it" — Hopkins would insist · **deep-research** for the live research pass
