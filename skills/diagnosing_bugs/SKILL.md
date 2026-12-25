---
name: diagnosing-bugs
description: A phased diagnosis loop for hard bugs and performance regressions. Use when asked to diagnose or debug something, or when something is reported broken, throwing, failing, or slow.
---

# Diagnosing Bugs

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A discipline for bugs that don't yield to a quick look. Phases may be skipped only with an explicit reason.

While exploring, read `GLOSSARY.md` if the repo has one — it gives you the project's own names for its modules — and check any ADRs covering the area you're touching.

## Redact before you show anything

This process has you displaying commands, outputs, and captured artifacts. **Strip every secret first**, writing `<REDACTED>` in its place. Build loops that read credentials from env vars so the secret stays in the environment and never enters what you print. Captured artifacts carry auth headers; quote only the lines that carry signal.

If redaction removes too much to diagnose from, say that plainly and ask the user.

## Phase 1: Build a feedback loop

**This phase is the whole skill.** Everything after it is mechanical. With a **tight** pass/fail signal — one that goes red on *this* bug — you will find the cause; bisection, hypothesis-testing, and instrumentation merely consume that signal. Without one, staring at code won't save you.

Invest disproportionately here. Be aggressive, be creative, refuse to give up.

### Ways to build one, roughly in order of preference

1. **A failing test** at whatever seam reaches the bug — unit, integration, or e2e.
2. **A curl/HTTP script** against a running dev server.
3. **A CLI invocation** with fixture input, diffing stdout against a known-good snapshot.
4. **A headless browser script** (Playwright/Puppeteer) driving the UI and asserting on DOM, console, and network.
5. **Replay of a captured trace** — save a real request, payload, or event log to disk and run it through the code path in isolation.
6. **A throwaway harness** — a minimal slice of the system (one service, mocked deps) exercising the bug path with a single call.
7. **A property/fuzz loop** — for "sometimes wrong output", run 1000 random inputs and hunt the failure mode.
8. **A bisection harness** — if the bug appeared between two known states (commit, dataset, version), automate "boot at state X, check, repeat" so `git bisect run` can drive it.
9. **A differential loop** — same input through old vs new version (or two configs), diff the outputs.
10. **A HITL bash script** — last resort; if a human must click, drive *them* with `scripts/hitl-loop.template.sh` so the loop stays structured and captured output flows back to you.

Get the loop right and the bug is 90% fixed.

### Then tighten it

Treat the loop as a product and improve it:

- **Faster?** Cache setup, skip unrelated init, narrow the test scope.
- **Sharper signal?** Assert on the specific symptom, not "didn't crash".
- **More deterministic?** Pin time, seed the RNG, isolate the filesystem, freeze the network.

A 30-second flaky loop is barely better than none; a 2-second deterministic one is a debugging superpower.

### Non-deterministic bugs

The goal shifts from a clean repro to a **higher reproduction rate**: loop the trigger 100×, parallelise, add stress, narrow timing windows, inject sleeps. A bug that flakes 50% of the time is debuggable; at 1% it isn't — keep raising the rate until it is.

### If a loop genuinely can't be built

Stop and say so explicitly, listing what you tried. Ask the user for one of: (a) access to an environment that reproduces it, (b) a redacted captured artifact (HAR file, log dump, core dump, timestamped screen recording), or (c) permission for temporary production instrumentation. Do **not** drift into hypothesising without a loop.

### Phase 1 is done when…

You can name **one command** — a script path, test invocation, or curl — that you have **already run at least once** (show the invocation and its redacted output) and that is:

- [ ] **Red-capable** — drives the actual bug code path and asserts the **user's exact symptom**, so it can go red on this bug and green once fixed; "runs without erroring" doesn't qualify
- [ ] **Deterministic** — same verdict every run (for flaky bugs, a pinned high reproduction rate)
- [ ] **Fast** — seconds, not minutes
- [ ] **Agent-runnable** — runs unattended; a human participates only via `scripts/hitl-loop.template.sh`

Reading code to form a theory before that command exists? **Stop.** Jumping straight to a hypothesis is precisely the failure this skill exists to prevent. No red-capable command, no Phase 2.

## Phase 2: Reproduce, then minimise

Run the loop and watch it go red as the bug shows itself. Confirm:

- [ ] The failure matches what the **user** described, not a different nearby failure — wrong bug, wrong fix
- [ ] It reproduces across runs (or, for non-deterministic bugs, at a rate high enough to debug against)
- [ ] The exact symptom is captured — error message, wrong output, slow timing — so later phases can prove the fix addresses it

Then shrink the repro to the **smallest scenario that still goes red**. Remove inputs, callers, config, data, and steps **one at a time**, re-running after each cut, keeping only what's load-bearing. A minimal repro shrinks the hypothesis space in Phase 3 and later becomes the clean regression test in Phase 5.

You're done minimising when **every remaining element is load-bearing**: removing any one turns the loop green. Don't move on until you've both reproduced and minimised.

## Phase 3: Hypothesise

Before testing anything, generate **3–5 ranked hypotheses**. A single hypothesis anchors you on the first plausible idea.

Each one must be **falsifiable** — it states a prediction:

> "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

Can't state the prediction? The hypothesis is a vibe; discard or sharpen it.

**Show the ranked list to the user before testing.** Their domain knowledge often re-ranks instantly ("we just deployed a change to #3") or rules some out from memory. It's a cheap checkpoint with a big payoff — but don't block on it; if the user is AFK, proceed with your ranking.

## Phase 4: Instrument

Every probe maps to a specific Phase 3 prediction. **Change one variable at a time.**

Tool preference:

1. **Debugger / REPL inspection** where the environment supports it — one breakpoint beats ten logs.
2. **Targeted logs** at the boundaries that distinguish hypotheses.
3. Never "log everything and grep".

**Tag every debug log** with a unique prefix such as `[DEBUG-a4f2]`; cleanup then becomes a single grep. Untagged logs survive; tagged logs die.

**Performance branch:** for regressions, logs are usually the wrong tool. Establish a baseline measurement first (timing harness, `performance.now()`, profiler, query plan), then bisect. Measure first, fix second.

## Phase 5: Fix, with a regression test

Write the regression test **before** the fix — but only if a **correct seam** exists for it. A correct seam exercises the **real bug pattern** as it occurs at the call site. If the only seam is too shallow (a single-caller test for a bug needing multiple callers; a unit test that can't replicate the triggering chain), a test there manufactures false confidence.

**No correct seam is itself a finding.** Note it: the architecture is preventing the bug from being locked down. Flag it for the next phase.

When a correct seam exists:

1. Turn the minimised repro into a failing test at that seam.
2. Watch it fail. If you forced the red by mutating code or a fixture, `diff` against a pristine copy to prove the mutation actually landed before trusting it.
3. Apply the fix.
4. Watch it pass.
5. Re-run the Phase 1 loop against the original, un-minimised scenario.

## Phase 6: Cleanup

All required before calling it done:

- [ ] Original repro no longer reproduces (Phase 1 loop re-run)
- [ ] Regression test passes, or the missing seam is documented
- [ ] All `[DEBUG-...]` instrumentation removed (`grep` the prefix)
- [ ] Throwaway prototypes deleted, or moved somewhere clearly marked as debug
- [ ] The hypothesis that proved correct is stated in the commit/PR message, so the next debugger learns from it
