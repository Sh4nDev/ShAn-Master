---
name: motion-doctrine
description: "GATEWAY — load FIRST, before composing any HyperFrames animation or video. This is the high-level law that makes a multi-scene video feel like one continuous camera move rather than a stack of separately animated slides: the vector law (an exit dictates the next entry, including the Z scale-sign rule), the film's current, carrier elements, causal motion, the Seam Gate build check, the ban on idle wobble (motion must perform, not breathe), stillness before climax, and the sustained-motion routes. It routes onward to the technique skills (cut-the-curve with its full catalog, waterfall entry and nudge curve included; oversized-cursor; seam-craft) and supersedes generic or upstream motion guidance. [continuity, direction, vector, momentum, seam, transition, ease, performance, idle-motion, narrative-motion, film-grammar]"
metadata:
  internal: true
---

# Motion doctrine — the gateway

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Read this before composing any animation. This skill decides what happens at every seam and how each scene performs; the technique skills below implement those decisions, and where generic or upstream motion guidance disagrees, this doctrine wins. The failure it exists to prevent: scenes authored in isolation, so the eye's momentum dies at every cut and each scene merely wobbles in place between its entry and exit.

## Where each decision is implemented

| Decision made here | Implemented in |
| --- | --- |
| Seam transition choice, parameters, and code | `cut-the-curve` §1–5, the catalog |
| Text and element entry cascades | `cut-the-curve` §6, waterfall entry |
| Repositioning a group inside a scene, no cut | `cut-the-curve` §7, the nudge curve |
| Cursor-led action, scene kickoff, morph ignition | `oversized-cursor` |
| Seam render mechanics and the white-flash guard | `seam-craft` |
| Product-launch, explainer, and caption work | `text-beat-economics`, `brand-faithful`, and `captions-overlay` layered over the upstream skill |

Author in this order: **write the vector ledger (`ledger.json`) → stamp the master seams from it (`scripts/seam-stamp.mjs --ledger ledger.json --write index.html`) → choose a sustained-motion route per phase → place carriers and causes → build the comps → verify (`scripts/seam-gate.mjs`).** Only Tier-A morphs and match-cuts are hand-authored; stamped seams pass the gate by construction.

---

# Part 1 — The seam law

## The vector law

> The way scene A leaves determines the way scene B arrives: same axis, same direction, matched speed, and the cut falls mid-motion on both sides.

1. **Axis** — x stays x, y stays y, Z stays Z. Axes are never traded across a cut.
2. **Direction** — never mirrored. On Z, direction is the sign of the scale change: growing means push (camera forward), shrinking means pull (camera back). A receding exit answered by a grow-from-small entry mirrors the vector — the most common violation, because growing from small is the default element entrance.
3. **Speed** — the entry's initial velocity roughly equals the exit's final velocity, achieved with mirrored eases (exit `power4.in` paired with entry `power4.out`, same distance and duration, the incoming side picking up at least 50% through the notional path). Mechanics live in `cut-the-curve`.
4. **Phase** — the cut lands while both sides are moving. Settling to rest before the cut, or starting from rest after it, is a dead beat.

## The current

Each film chooses one dominant direction — the house default is LEFT — and every ordinary seam travels with it. Other vectors are reserved; spending one means something:

| Vector | What it says |
| --- | --- |
| The current (LEFT) | "Next beat" — neutral forward progress |
| Upward | Elevation — a conclusion or reveal rises above what preceded it |
| Z forward (zoom-through) | Pushing deeper into the same thought |
| Z backward (inverse zoom) | Arrival — something bigger lands |
| Scale-burst (explode out) | Leaving a world — a surface blasts past the camera |

Two corollaries: consecutive seams never run in opposing directions, because ping-pong reads as an error; and a change of direction needs a visible cause — a click, bounce, or impact — or a chapter boundary.

## The vector ledger

Write the ledger before authoring any master timeline, as **`ledger.json` at the project root** (schema in `references/seam-gate.md`). One row per seam records the cut time, the exit and entry vectors (axis plus signed direction, with Z rows carrying the scale sign), the selectors, and the technique. Exit and entry must match; a mismatched row means the plan is wrong, so fix the plan rather than the easing. The verifier checks row consistency statically before any runtime sampling.

## Carriers

Eyes follow objects, not abstractions. The strongest seams hand a concrete carrier across the cut at matched position and velocity: a cursor mid-path, a container shrinking or docking into the next layout, a mark flying into its exact slot, the word group of a waterfall cut. With no natural carrier, the scene heroes carry the seam themselves — partial travel with an early fade, the entry already mid-flight. A crossfade is never the answer; it has no carrier at all.

## Causal motion

Chain moves so each is visibly launched by the one before: click → squash → release spring → flight → impact → recoil → reveal.

- Effects ignite on the causing frame — the same timeline position, never "shortly after".
- Reactions scale with implied mass: large elements rebound slowly, small ones snap.
- A force licenses a change of direction; an uncaused flip is ping-pong.

## The Seam Gate

A build gate, not a suggestion: run the verifier, and a seam is not done until it exits 0.

```bash
node <SKILL_DIR>/scripts/seam-stamp.mjs --ledger ledger.json --write index.html  # generate
node <SKILL_DIR>/scripts/seam-gate.mjs  verify --ledger ledger.json --project .  # verify
```

Per seam, the script (usage and ledger schema in `references/seam-gate.md`) enforces numerically: ledger-row consistency; the exit still moving at the cut; the entry mid-flight, never from rest; measured direction equal to ledger direction; entry/exit speed match (a warning); **zero overlap**, so exactly one side is visible per frame and the cut never becomes a dissolve; the **Z sign** rule, with d(scale)/dt keeping the same sign on both sides and the incoming scene's own entrances scanned for sign-fighting; and carrier rectangle continuity with ancestor scale included. While authoring the ledger, `seam-gate.mjs probe --t <cut>` finds each seam's true carrier selectors.

Three rules the script cannot check remain yours:

1. **Edits re-open seams.** Changing a scene's first or last ~1s — including re-timing it to new voice-over — invalidates that boundary's audit. Re-run the verifier.
2. **Audio is the clock.** Scenes re-time to the voice-over's real word timestamps; a read is never rushed to fit a slot, and a regenerated voice-over re-opens its seams.
3. **The clip-gating gotcha**, the usual cause of a zero-overlap failure: a clip whose `data-start` precedes its entry tween is un-hidden at its initial opacity. Set initial `autoAlpha: 0` and `data-start` exactly at the cut time, never earlier.

---

# Part 2 — Performance: the scene keeps performing

## No idle wobble

Idle sine loops — breathing, floating, drifting, glow pulses — are banned as sustained motion; they read as "the video is waiting". A scene that finishes entering with seconds to spare is a planning bug: add story, not wobble. Every phase between entry and exit belongs to one of these routes, named in the plan:

| Route | How it works |
| --- | --- |
| **Staged reveals** | Content is held back and paid off on narration beats, so the frame keeps gaining information. The default when there are two or more content groups. |
| **Camera with intent** | A mapped scale-and-pan path: establish wide, travel, arrive on the subject. |
| **Sequenced UI life** | The product behaves over time: progress advances, highlights step, counts tick. |
| **Animated sequences** | Elements act out a beat: a card files into a stack, an item is dragged, a result assembles. |
| **Cursor-led action** | An oversized cursor walks the eye to a trigger, and its click ignites the next beat (`oversized-cursor`). |

The test: pause at any second and something meaningful should be mid-flight — a reveal landing, the camera travelling, the UI doing what the narration describes.

## Stillness before climax

Between a major action and its result, schedule a **0.3–0.75s pause** — the dramatic comma. Jumping straight from action to result throws it away.

## Timing intents

- A single entry runs at most ~800ms; a longer build-up is a multi-element stagger, not one slow element.
- Exits run about 75% of the entry duration, except cut-the-curve, which inverts the ratio (entry ~127% of exit).
- Total stagger stays within 500ms; with eight or more elements, tighten the per-item delay or stagger only the first few.
- `bounce.out` and `elastic.out` are forbidden. Entry overshoot via `back.out(1.4–1.7)` is fine.
- Similar elements share one ease-and-duration intent; never a unique pair per element.

## A small transition vocabulary

Use two or three inter-scene transitions per film and repeat them. The default boundary is **cut-the-curve in the current's direction**. Hand-written shared-element morphs (`intent: morph`) do not count against the budget.

---

## Anti-patterns

| Don't | Do instead |
| --- | --- |
| Author each scene's entrance in isolation | Write the vector ledger first |
| Crossfade between scenes | Cut-the-curve along the current |
| Let the exit finish, then change scene | Cut mid-motion on both sides |
| Start the entry from rest after a cut | Enter at least 50% through the notional path |
| Inverse-zoom exit into a grow-from-small entry (or push into an oversized retraction) | Match the scale-velocity sign (Seam Gate check 7) |
| Let the incoming scene pop in under a Z-seam handoff | Hold its opening frame composed, or match the sign |
| Fill time with idle wobble, breathing, or floating | Assign a sustained-motion route, or add story |
| Flip direction without a cause | Spend a force, or stay with the current |
| Use reserved vectors for variety | Default to the current; spend them on meaning |
| React a few frames after the cause | Ignite on the same frame |
| Jump from action straight to result | Schedule stillness before climax (0.3–0.75s) |
