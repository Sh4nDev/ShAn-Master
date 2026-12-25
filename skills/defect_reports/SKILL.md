---
name: writing-defect-reports
description: Establishing a finding before publishing it, and correcting it afterwards — headlines overstating what reproduces at the layer a user sees, code no entry point can reach or that is already dead, caveats the project's own records already answered, re-verifying prior notes against the tree rather than against the note, choosing the narrowest injection point that reproduces a failure without breaking the run first, capturing probe output a harness swallows, and withdrawing a published claim in the thread where it was published. Use when filing an issue, writing a PR or code-review body asserting a defect, triaging someone else's report, or deciding whether a suspicious observation is reportable at all.
---

# Writing defect reports that hold up

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A report is a claim, read by people who will not re-derive it. An
overstated one costs more than embarrassment: a maintainer spends an
afternoon on a premise that does not hold, or a "fix" lands for a
failure mode that never occurred. Techniques for *finding* defects live
in **verifying-external-behavior** (also in this repo's
`.claude/skills/`); this skill covers the step between finding one and
publishing it.

Underneath everything: **publish the claim you actually measured, at the
layer you measured it.**

## The anomaly is real; the headline may not be

The usual failure is no fabricated bug — it is a genuine internal
oddity promoted one layer too far.

A helper returns a degenerate value for a small sample; you trace it
into a scoring path and headline the report *"short inputs are wrongly
flagged."* Then real short inputs through the public entry point never
set the flag — a downstream threshold absorbs the degenerate value, and
the only visible effect is noise in a secondary per-feature list. The
internal oddity merits fixing; the headline was false, and a reviewer
testing it will say so.

**Before writing the title, reproduce at the outermost layer the title
names.** Then pick one of three honest framings:

| Measured | File it as |
|---|---|
| Reproduces end to end | The user-visible symptom |
| Reproduces internally, absorbed downstream | The internal defect, stating the absorption |
| Does not reproduce at all | Do not file; record the probe and move on |

The middle row is a good report, not a weak one. "This helper returns a
value it should not; today a threshold masks it, so no user-visible
symptom yet" tells a maintainer exactly how to prioritise. Keeping the
dramatic title because the underlying issue is real is what burns
credibility.

## Confirm the code is reachable before calling it broken

Three shapes look like defects and are not — or are, but not the one
you were about to describe:

**A branch that cannot execute.** An early return guarding a lookup
already returning the same value on the missing case; a condition a
preceding gate already implies. That is dead code, and "dead code" is
the accurate report. Filing it as a correctness bug, or naming a test
as though it exercises the branch, misleads everyone downstream.
Confirm liveness by deleting the line and watching the suite, not by
reading it.

**A guard whose pattern only matches your fixture.** A validity check
written against a hand-typed sample can be structurally unable to fire
on real input: a single-line pattern against a generator wrapping output
across indented lines, an exact-string check against a source varying
whitespace. Verify guards against captured real input, not the fixture.
It shapes the fix too: replacing synthetic fixtures with real captures
deletes that guard's only coverage, so fix and fixture change belong in
one change, not two.

**A file nothing invokes.** Repos accumulate scripts referencing paths
the repo does not contain and toolchains it does not depend on. Before
reporting one broken, find its caller — task runner, workflow, entry
point. None means the report is "this is dead, delete it": cheap and
uncontroversial, where "the build is broken" is simply wrong.

## Search the project's records before filing a caveat

The most avoidable report is one the project already answered. Two
figures looking inconsistent are usually inconsistent *definitions*,
and the definition is usually written down: a claim-ledger row, a
docstring, a design note, a closed issue.

Grep the term before writing "these two numbers do not appear to
compute the same quantity." A record pinning the definition gets cited;
the caveat you nearly published reads as an open question already
closed, which a maintainer must re-close.

Quoted numbers need the same discipline. Figures in an older issue may
not reproduce because an unpinned dependency's installed version moved.
Re-measure before restating, recording command, output and date — see
**verifying-external-behavior** for why undated measurements cannot be
re-checked, and **cross-surface-changes** for choosing between two
records covering one fact.

**Quote the protocol beside the figure**, not only in the artifact that
produced it: split, warmup, seed, version. Two documents quoting one
metric under different protocols read as a regression to anyone
comparing them, with no way to tell they are incomparable.

## Earlier notes are claims, not evidence

Working notes, scratch findings and your own prior comments are
secondary sources. They described a tree that has since moved, or were
wrong when written.

Note versus code: code settles it. Re-derive from the integration
branch directly, not a checkout possibly behind:

```bash
git show origin/main:path/to/file.py | grep -n 'the_symbol'
```

Two notes contradicting each other get neither averaged nor resolved by
recency. Re-check the tree, then correct the wrong note in place,
saying it was wrong. A knowledge base recording both readings unresolved
is worse than one recording neither — the next reader picks at random.

## Inject failure at the narrowest point

Exercising a failure path by hand means breaking something. Break the
smallest possible thing, or the run dies before reaching the path you
care about.

The classic miss is a blanket hook or global monkeypatch:

```bash
# Too broad — rejects EVERY commit, including the unrelated bookkeeping
# commit the process makes first. The run fails before the path under
# test, reproducing a different bug.
echo 'exit 1' > .git/hooks/pre-commit

# Narrow — fails exactly the operation whose failure you want to see.
cat > .git/hooks/commit-msg <<'EOF'
grep -q 'sync from source-b' "$1" && exit 1
exit 0
EOF
```

Same rule elsewhere: fail one HTTP host, not the network; make one file
unreadable, not the directory; raise from one call, not the module.
**Afterwards, confirm it failed where intended** — otherwise you
measured your instrumentation.

**Check where probe output actually goes.** Harnesses commonly replace
the global logger or console at setup, and verbosity flags do not undo
that. A probe printing nothing should append to a file outside the
harness's reach, read afterwards, rather than concluding the path never
ran.

## Report checks modelling real regressions

Mutation evidence in a report includes only mutations that (a)
plausibly model how an implementation would actually regress and (b)
demonstrably turn a named test red. A mutation nothing catches is a
coverage gap worth reporting; one nobody would write is noise making
the rest look padded.

State which test each mutation trips, and which assertion inside it — a
guard often proves load-bearing at a different layer than assumed, and
the assertion name reveals it.

## A red gate is never an aside

Whether a red check is pre-existing gets answered by running it on the
base commit — see **reproducing-ci-locally** (also in this repo's
`.claude/skills/`). Here, the question is where that answer goes in the
write-up. A red check is never a parenthetical under a "done" claim:
give it its own statement naming what is red, what makes it red, and
whether you fixed it. **Confirm green after the run finishes** instead
of writing "should be green" — a prediction stated as outcome is the
overstated headline again, one artifact over.

## Withdraw claims where you published them

A wrong claim already read does not become unwritten by stopping
repeating it. A published caveat, number or framing turning out wrong
or already-answered means:

- Say so in the same thread, naming what was wrong and what holds
  instead.
- Never quietly delete and re-file a corrected version elsewhere;
  readers of the first are never routed to the second.
- Keep it to the correction: one or two sentences — what was claimed,
  what is actually the case, what changes as a result.

Inherited claims count too. Repeating someone else's figure that fails
to reproduce makes correcting it part of your report, not a separate
errand.

## Checklist

```
Before publishing a defect report:
- [ ] Reproduction run at the outermost layer the title names; title
      matches what reproduced there, not the internal finding
- [ ] Absorbed-downstream findings filed as internal defects with the
      absorption stated, not promoted to user-visible symptoms
- [ ] Code reachable: an entry point calls it, the branch is live
      (checked by deletion, not reading)
- [ ] Guards verified against captured real input, not the fixture
      written alongside them
- [ ] Project records (ledger, docstrings, design notes, closed issues)
      searched for a definition already resolving the discrepancy
- [ ] Every quoted number re-measured with version, command and date;
      protocol stated beside the figure
- [ ] Prior notes re-verified against the integration branch; wrong
      notes corrected in place
- [ ] Failure injected at the narrowest point; run confirmed to have
      failed where intended
- [ ] Mutation evidence limited to plausible regressions, each tied to
      a named test and assertion
- [ ] No red check called pre-existing under a "done" claim; green
      confirmed after the run, not predicted
- [ ] Earlier wrong claims withdrawn in their original thread
```

## Note for this repository (ffmpeg-skill)

The same discipline sits behind this repo's 0.9.1/0.10.0 "honesty fix"
pattern: `cut.py`'s `mode`/`keyframe_snapped`/`duration_delta_seconds`
fields, `check.py`'s `reason` field and `render.py`'s check-stage exit
code were added because an earlier report — "the cut is lossless", "the
check passed", "the render succeeded" — was true at one layer and
silently false at the layer callers actually read results from. That is
the "genuine internal oddity promoted one layer too far" pattern,
discovered after shipping rather than before. Investigating a new claim
about this codebase means reproducing it with real media through the
test fixtures (`tests/_fixtures.py`) before reporting, the way
`test_cut_copy_keyframe_snap_reports_a_real_nonzero_delta` measured an
actual 1.24s divergence rather than assuming one.
