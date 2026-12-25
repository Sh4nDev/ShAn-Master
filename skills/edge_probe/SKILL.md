---
name: probing-edge-values
description: Hunt for the values an ffmpeg-skill tool accepts even though nobody decided what they should mean — zero, a negative, something far beyond any real frame or clip — by running tests/edge_values.py across every numeric option in the contract, reading each call that ran or hung against that option's help, and checking the handful of properties a tool ought to keep (repeating it changes nothing further, an inverse restores the source's shape, the output matches what probe.py reports). Reach for it when searching for unreported defects, before a tool graduates from beta to stable, after adding a numeric option, or when a report says a tool "hung", "wrote a strange file" or "accepted nonsense".
---

# Probing Edge Values

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Tests feed each option the values its author had in mind. Unreported defects mostly live just outside that set: a 0 one option treats as "off" and another as "no limit", a negative length, a count of a billion. The first round (2026-11-20) made 558 such calls. The tools refused 344. One hung (`cropdetect.py --samples 1000000000`); of the 213 that ran in a dry run, a second, real run showed `graphics.py --from 1000000000` hanging as well, and `caption.py --size -1` plus `overlay.py --font-size 1000000000` writing files.

`.claude/skills/first-try-probe/SKILL.md` asks whether an agent can find the right option. This one asks what the tool does once the option is right and the value is wrong.

## The loop

1. **Run the sweep.** `python3 tests/edge_values.py` hands every integer and number option of every tool in `tests/sweep.py`'s table the values 0, -1 and 1000000000, one at a time, on that tool's minimal call, with `--dry-run`. It prints which calls ran and which hung; `--json` returns all of them with the option's help and the tool's last line. A refusal is the good outcome.

2. **Discard what is already decided.** Most rows that ran are fine, and the help tells you: 0 is the documented default (`--crop-x=0` is the left edge), -1 sits inside the range (`--exposure` spans -3..3), or the option does nothing without another flag (`--lut-strength` without `--lut`). Before labelling anything else a defect, read `docs/design-decisions.md` and `docs/design-decisions.d/` — a value that looks wrong may be a decision backed by a test.

3. **Run the remainder for real** — no `--dry-run`, on a short clip, under `timeout 40`. A dry run never reaches the checks ffmpeg itself makes. Sort what happens:

   | Outcome | Class | What it needs |
   |---|---|---|
   | no answer within 40 s | unbounded | a refusal naming the largest sensible value |
   | a file was written and the value lies outside the help's range | numeric | a refusal that names the range |
   | ffmpeg failed in its own words (out of memory, out of range) | a refusal without a way out | the tool's own refusal, before ffmpeg runs |
   | the tool refused and named the range | (fine) | nothing |
   | 0 or a negative ran and the help never says what it means | claim | the help explains it, or the value is refused |

4. **Check the cheap properties.** No library needed; each takes two or three calls plus `probe.py`:
   - *Doing it again changes nothing more.* `loudness.py` on its own output, `fit.py` to the size it already has, `export.py --preset copy` twice — the second result carries the first's facts.
   - *An inverse restores the shape.* `reverse.py` twice, `straighten.py` by +N then -N, `speedramp.py` by 2 then 0.5 — duration, frame count and stream layout come back.
   - *The result is what the tool claimed.* `probe.py` on the output agrees with the result document's duration, size and streams.
   - *One more input changes one thing.* `join.py` of N+1 clips runs longer than N by the last clip (less the transition), and nothing else differs.
   A failing property is a finding whose reproduction is already written.

5. **Sweep before fixing.** A value that hangs one tool usually hangs its siblings that take a count or a length. Name the class without the tool, run `tests/sweep.py` and the checks in `.claude/skills/sibling-sweep/SKILL.md`, and either fix the shared step or file the siblings in a single issue.

6. **Fix by refusing, and count the lines.** Keep fixes small — each PR's shipped-code change is reported in the CI job summary — so prefer one bound in a shared place (`finite_float` in `runner.py` is the model: one registered type covers every tool) over a check per tool. Since #645 a range is one such bound: `apply_common` refuses a number outside the `a..b` its option's help states, a negative the help does not name, and anything past a million. Most findings are therefore fixed by writing the range into the help, with no new check at all. Every fix adds an entry under `docs/defect-ledger/` and a test that passes the edge value and reads the refusal.

## What a round must not do

- Do not report a row merely because it ran. 213 ran in round one; only a handful were defects.
- Do not add a bound the help does not state. Decide the range, write it in the help, then refuse outside it — in that order.
- Never run the real calls without a timeout or on a long clip: an accepted value can fill the disk before it fails.
- Do not widen the probe to floats, strings and paths in the same round. Path and name handling has its own audit (#558) and its own checks in `code-review`.

## Reference

- `tests/edge_values.py`: the runner (`--only`, `--json`, `--clip`); it reads options from `scripts/_contract.py --json --static` and minimal calls from `tests/sweep.py`.
- `docs/defect-ledger/` (and the older `docs/defect-ledger.jsonl`): classes `unbounded`, `numeric`, `claim`.
- The method follows two published skills — Trail of Bits' `sharp-edges` (probe what zero, empty and negative mean; an easy wrong call is the design's fault) and `property-based-testing` (the properties in step 4), both CC BY-SA 4.0 at github.com/trailofbits/skills. No text is taken from them and there is no dependency: this repository's tests use the standard library only.
