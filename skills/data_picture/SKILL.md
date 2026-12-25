---
name: taste-data-picture
description: Turn a page's claim into something visible — a time trace, comparison, range, schedule or meter — for when the reader needs to grasp how quantities or events relate.
---

# Drawing a data picture

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

1. **Start from the sentence** "in one second I should see …" and finish it with a change,
   a difference, a span or a limit. Put the figure next to the decision it supports. A
   lone number belongs in ordinary text; exact lookups belong in a table.
2. **Let that sentence choose the geometry.** Releases and rollbacks share the same clock
   as a latency line, with the budget drawn horizontally. Pure sequence goes on one time
   rail. Comparisons — same room, dates, fees, terms — become bars starting at zero on a
   single scale, each price printed at its bar's tip; if the claim is savings, bracket the
   gap between tips. A measuring range sits on a proportional ruler with named references
   spread across the span, every tick one unit apart and round values marked longer; stems
   stay fixed even when narrow-screen labels centre or stagger. Opening hours map onto
   segments of a 24-hour rail, closed stretches included. A usage meter fills to
   used ÷ capacity and prints both amounts.
3. **Write down units, interval, reference values and origin before drawing anything.**
   Supplied measurements stay untouched. Demonstration data is labelled as a sample beside
   the figure. For a series, fix the normal level, the minute of change, the peak and the
   recovery first; a fixed seed is only for small correlated wobble inside those phases,
   and rates and limits should be sensible round numbers. Coincidence in time supports
   "after" — to claim "because", name the mechanism in a trace or incident log.
4. **Map values to positions exactly once.** Units and direct labels live in HTML or SVG,
   set in tabular numerals with the page's type, spacing, ground, ink and muted tokens.
   One accent, spent on the point being made; axes only where they help a reading.
   Working standalone, sample those tokens from the existing page. On a trace, label the
   before-level and the peak at their own points. Text stays sized in CSS pixels as the
   plot narrows. Accent is reserved for the stretch over budget, grid lines stay quieter
   than the signal, and the key distinction is also carried by text or geometry, never
   colour alone.
5. **Ship a complete static figure first.** Optional detail comes through a native
   disclosure, button or range input that works by click and keyboard; anything a hover
   reveals must also appear on focus and click. No pointer tracking, no drag-only
   controls, no autoplay. When a control changes the readout, drive it with `--m-state`
   and `--m-ease`, and show the still version under reduced motion.
6. **Finish against the craft references** — `references/craft.md` (Data pictures) and
   `assets/craft/pairs/data-picture.html`. **Direct labels:** every series named at its
   end with its value, no legend. **One emphasised series:** 2.5–3px in the accent, the
   rest under 2px in grey. **Annotate the point:** a leader note on the one or two points
   carrying the claim, with the finding as a headline figure above the plot. The plot
   occupies at least 70% of its frame's width — three thin bars marooned in a corner are
   not a picture.

**Reject** unexplained squiggles, invented production numbers, bars with clipped origins,
coloured legends that send the reader hunting away from the marks, and decorative charts
repeated from section to section.

**Deliver** a small HTML/CSS figure or inline SVG, plus the fixture or build source behind
any generated marks. Wrap it in `<figure data-picture>`, put the takeaway in the heading
or nearby copy, name the figure, and expose the values in text or an accessible
description. Geometry already described by the text gets `aria-hidden="true"`. Each source
file stays under 60 KB.

**Check** with `node check.mjs path/to/index.html` (figure name, text values, SVG sizing,
accessible names); `node check.mjs --sample` additionally compares the saved example
against its seeded figure. Inspect the real marks and labels at 1440 and 390 CSS pixels
with the page at rest, read the claim back off the picture, verify endpoints against the
source, and drive any controls from the keyboard. `example/` holds a worked incident.
