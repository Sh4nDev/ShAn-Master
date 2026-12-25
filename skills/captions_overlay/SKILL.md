---
name: captions-overlay
description: How captions behave in HyperFrames videos — the drop / rail / embed model, and the principle that captions composite over the film as an overlay instead of occupying a reserved bottom band that pushes content up. Load it when captioning a talking-head or launch video, when deciding whether a phrase gets dropped, rides the verbatim rail, or earns promotion to a scarce embedded climax, when laying out a composition that will carry captions (reserve no keep-out band), or when centring a composition on the true frame centre beneath captions. It sits on top of the `/hyperframes` skill's references/captions.md.
metadata:
  internal: true
---

# Captions as an Overlay

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

> **This doctrine supplements the upstream `/hyperframes` skill's `references/captions.md` and applies on top of it; do not expect it merged into that skill.**

Two principles work together. The first is a **model** for sorting speech: every phrase is `drop`, `rail` or `embed`, and embed is a rare, earned peak rather than the default. The second is the **overlay principle**: a caption line composites on top of the film; it is not a reserved zone, so content never shifts up and no dead band is left to "make room". They reinforce each other — because captions ride as layers (the verbatim rail in front, the occasional embed behind the subject), the composition keeps its whole frame and centres on the true vertical middle.

## Sorting speech: drop, rail, embed

|           | What it is                                       | How it appears                                                                                                                                                    |
| --------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **drop**  | filler — um/uh, stutters, self-corrections       | not shown at all                                                                                                                                                  |
| **rail**  | the default — ordinary spoken content, verbatim  | a clean lower-third subtitle **in front**, readable; a punch word may carry an inline `emphasis` highlight (accent colour / active-word pop) while staying on the rail |
| **embed** | a promoted peak — the headline beat              | one big word composited **behind the subject** with matte occlusion, with a designed entrance and exit                                                            |

**Most text belongs on the rail; embed is the scarce peak** — at most one per beat, never two adjacent or co-visible, spaced at least a beat apart. A short clip usually gets a single embed; a long explainer gets roughly one per section. Embedding every word is the standard mistake.

That is the default shape: rail for the verbatim lower-third, embed for the climax behind the subject. A purely cinematic treatment may drop the rail and make everything embed-style, but only when pure cinema is what was asked for — never for explainers or voiceover, where the words have to be read.

### The load-bearing rules

- **Rail first for talking-head and explainer work.** Do not embed the whole transcript; embed only the peaks.
- **Embeds stay scarce and spaced.** No more than one per sentence or beat, never two adjacent or co-visible, at least a beat apart, at most one `apex`. A climax is a per-beat peak, not "the single payoff of the entire clip".

## The overlay principle: no reserved band

With captions on, the caption is a **small, minimal word-by-word line** laid over the whole film — one text line, bottom-centred, occupying roughly the bottom 5–8% of canvas height. It is a layer, not a zone:

- **Centre the composition on the true vertical centre, y = H / 2** (540 in landscape, 960 in portrait). Shifting content up to "make room" — centring at 0.42 × H over a dead lower band — is the bug, not the fix.
- Content may run right down to the canvas bottom: full-bleed subjects, rails and backgrounds are all welcome.
- **One soft courtesy:** keep critical small readable text — a URL line, legal copy, a sub-caption — out of the bottom ~80px centre span where the caption line sits, or the overlay will fight it. Large imagery, cards and ambient content beneath captions are fine; the caption skin is built to read over content.
- No machine keep-out gate exists any more (the old `captions.mjs keepout` check is retired); snapshot review judges caption-over-content legibility by eye.

**Captions off** changes nothing about positioning — the overlay simply is not there.

## Why this is one doctrine, not two

The model puts the rail **in front** and an occasional embed **behind the subject**: both are layers added to footage that ships untouched. The overlay principle puts the caption line **on top** of the finished film rather than carving a band out of the layout. Over footage or over a composed film alike, captions are something you add, not space you reserve:

- Keep the full frame, centre on the true centre, let content reach the edges.
- Let the rail (or the small overlay line) carry the verbatim words.
- Promote a word to an embed only at a genuine peak — scarce, spaced, never two at once.
- Reserve nothing; judge legibility over content visually, not with a keep-out gate.
