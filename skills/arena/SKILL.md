# SKILL: Arena — competing subagents tournament (Muse adaptation)

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This is a Muse version of the arena idea: rather than accepting the first decent answer to a hard task, several subagents solve it independently under different briefs and then eliminate each other in judged head-to-head matches. No upstream script is bundled with this file — copying or running outside code needs the user's explicit go-ahead first — so the coordinator keeps its own bookkeeping in `arena.json` as described below, and the tournament runs fine without any external tooling.

## The idea in brief

One answer is sometimes not enough, and simply retrying tends to reproduce the same thinking. Instead, N competitor subagents receive the identical task, each carrying a different strategy card (a reasoning mode, a workflow, and a strategy). They are paired in a single-elimination bracket. In every match, each side attacks the other's solution, then defends and revises its own, and a separate judge scores both against the rubric below. The loser leaves; rounds continue until a single solution remains. When an earlier answer was rejected, that baseline gets one final blind comparison against the champion.

Two separations are absolute: the main agent never competes and never judges, and the main agent never picks the winner either. Judges decide; arithmetic records.

## What counts as a trigger

- The user says something like "run an arena", "arena", "make them compete", or "try it with 100 agents" — or they reject an answer and demand better ("that's not good, do it again", "bad answer", "do better").
- If they name no task, the task is their most recent request, and the main agent's latest answer to it becomes the baseline to beat.
- If they merely sound unhappy without asking for an arena, offer it once — quick, full, or an ordinary retry — and wait for their choice. An arena never starts on its own.

## Size, cost, and permission

The permission-first rule governs the whole run. Before anything spawns, state the size in one line and get an explicit yes, even if the user already said "run an arena". The default is **quick = 16 agents**. **Full = 100 agents happens only when the user explicitly asks for 100/full.** Sizes such as 8, 32, or 64 run only when they name them.

Call count = N spawns + 5 per match (2 attacks + 2 defences + 1 judge), plus 1 final blind check when a baseline exists:

| agents | rounds | subagent calls | alive path |
| --- | --- | --- | --- |
| 8 | 3 | 43 | 8 → 4 → 2 → 1 |
| **16 (default quick)** | 4 | **91** | 16 → 8 → 4 → 2 → 1 |
| 32 | 5 | 187 | 32 → 16 → 8 → 4 → 2 → 1 |
| 100 (only on explicit ask) | 7 | 595 | 100 → 50 → 25 → 13 → 7 → 4 → 2 → 1 |

The warning is given plainly: every call reads the task plus one or two solutions, so token cost scales with task size, and 100 agents means a lot of tokens and a long run. Quick is the everyday setting. Collect the yes with `muse.create_options` (for example "Start quick 16" / "Start full 100" / "No arena, normal retry").

## How it runs in Muse: the coordinator pattern

Depth shapes the design. The main agent (depth 0) spawns **one coordinator subagent** (depth 1) carrying the whole tournament brief; the coordinator spawns competitors, attackers, defenders, and judges (depth 2, the maximum) via `subagent.spawn`. Competitors cannot spawn children of their own, so every job brief must be fully self-contained.

- The main agent handles size, cost, and permission, writes the task file (below), spawns the coordinator, and checks its final report before the user sees anything.
- The coordinator deals the cards, pairs the rounds, runs the waves, keeps `arena.json` state on disk, collects verdicts, advances rounds, and reports the champion. It never competes, attacks, or judges.
- **Wave limit: at most 8 concurrent spawns.** Launch one wave, wait for all its results — they arrive automatically, so never busy-poll — then launch the next. A 16-agent run takes roughly 12 waves; a 100-agent run, 75 or more. That belongs in the cost warning.
- After each round the coordinator reports a single line ("Round 2 done: 4 of 16 left"). Pairings, attacks, and solutions stay out of chat.
- Stop, wait, or cancel from the user means no new waves, immediately. State stays on disk, progress is reported, and resuming happens only on their word, from `arena.json`.

## Files: a sealed run folder

Everything for a run lives in `~/workspace/arena/<run>/`, where `<run>` is `YYYYMMDD-HHMMSS-<slug>`:

```
~/workspace/arena/<run>/
  task.md          # the standalone task, identical for everyone
  baseline.md      # rejected answer verbatim, only if one exists
  arena.json       # coordinator bookkeeping: cards, pairings, verdicts
  prompts/         # one brief file per job
  r0/a001.md ...   # spawn solutions
  r<round>/        # attacks, defenses, revised solutions, verdict JSON
  scratch/<agent>/ # per-agent scratch, if needed
  winner.md        # champion solution copy + report
```

Competitors, attackers, defenders, and judges write **only inside the run folder**. They may read files the task points to, but nothing in the user's projects, their site repo, or elsewhere in the workspace is created, edited, or deleted. Code answers return as complete files or a diff inside the solution — never applied. If any subagent did write outside the run folder, the user is told plainly. Whether the winning solution gets applied is the user's call: ask first, with draft-first rules still in force.

## Step 1: the task file decides the result

Subagents cannot see the conversation, so `task.md` has to stand alone:

- The user's request, in their own words where possible.
- Every requirement and constraint they stated: audience, length, format, tone, stack, deadline, what must not change.
- The context a stranger needs: absolute paths, pasted data, product facts, codebase conventions, relevant facts from memory files.
- What "done" looks like, if the user said.
- With a baseline: what the user disliked about it, in their words, and the baseline itself verbatim in `baseline.md`.

Requirements the user never gave are not invented, and the main agent's own preferred answer is not written into the task — that would push every competitor the same way and defeat the point of the arena.

## Step 2: dealing strategy cards

Each competitor receives one card — one reasoning mode, one workflow, one strategy — with no two competitors sharing the same full card. The deal is spread as evenly as possible across all three lists via a seeded shuffle, and the seed is recorded in `arena.json` so the deal can be reproduced.

Reasoning modes (15): first principles, inversion, analogy, adversarial, constraint first, worked example, Socratic, contrarian, systems thinking, decomposition, working backwards, probabilistic, dialectical, evidence first, expert panel.

Workflows (12): draft-critique-rewrite, outline first, test first, research then synthesise, three drafts pick one, requirements checklist, iterative deepening, build then break, smallest version first, options matrix, open questions first, write then restructure.

Strategies (12): simplest thing that works, maximal rigour, user empathy first, edge cases first, speed, defensive, clarity above all, completeness, fewest moving parts, explicit trade-offs, built to last, concrete specifics.

A card name alone is not a brief: each brief spells the card out in a sentence or two per part — how to think, steps to follow, what settles trade-offs. Judges never see the cards.

## Step 3: the loop

Phases run in order: **spawn** once, then per round **attack → defend → judge**, then a **final** blind check only when a baseline exists.

Every job is one `subagent.spawn` with a self-contained brief. The task text is byte-for-byte identical for everyone; it is never paraphrased, and no agent gets an extra hint. Briefs are also saved under `prompts/` so the run survives compaction. Each job writes its output file(s) in the run folder and replies with one short line (done plus word count, attacks count, or winner plus score). The coordinator reads receipts and verdict JSON rather than hundreds of solution files.

- **Spawn:** the competitor genuinely solves the task through its card, meets every stated requirement, states assumptions where the task is ambiguous, and closes obvious attack holes before submitting. The solution file says nothing about the arena or its card, since judges score blind. With a baseline, the brief points to `baseline.md`: read why it fell short and beat it — polishing it is not enough.
- **Attack:** each side attacks the other's current solution through its own card's lens. Attacks are specific and checkable: WRONG (factual, logic, or bug), MISSING (a stated requirement skipped — quote it), BREAKS (a concrete counterexample), VAGUE (the user would have to guess). At most 7, strongest first, each labelled FATAL, MAJOR, or MINOR. No praise, no style nitpicks, no invented requirements.
- **Defend:** each side answers every attack with CONCEDE (fix it) or REBUT (show evidence it is wrong — insisting is not rebutting), then writes a complete standalone revised solution with the conceded points fixed. The competitor keeps its own approach: no copying the opponent, no restarting from scratch.
- **Judge:** one fresh judge per match reads the rubric, both revised solutions in full, the attacks each received, and each defence. Every attack is verified by the judge itself: FIXED, correctly REBUTTED, or still STANDING. The judge also hunts for flaws the attackers missed, scores both sides on the rubric, and writes verdict JSON — scores, fatal flags, winner, a one-sentence reason, attacks the winner survived, attacks still standing.
- **Collect/advance:** the coordinator applies the rubric arithmetic to each verdict. Scores decide, even when a judge's named winner disagrees with its own scores — that discrepancy is noted. Losers are eliminated; winners' revised solutions carry into the next round. An odd pool means one bye, rotated so nobody collects two byes while others wait. Where possible, different reasoning modes are paired against each other.
- **Final (baseline only):** one blind judge receives champion and baseline as X/Y, order randomised and identities hidden, attacks both itself, scores both on the rubric, and writes verdict JSON.

Failures: a missing output is re-run once. A solution that fails twice loses its match; an attack that fails twice counts as no attacks; a judge that fails twice is replaced by a third fresh judge — the coordinator never decides a match itself. `NO OUTPUT` is recorded in `arena.json` and the run moves on.

## Rubric (judges score 0–10 per criterion)

| criterion | weight | question |
| --- | --- | --- |
| Correctness | 30 | Is it right? No false claims, logic errors, bugs. |
| Completeness | 25 | Every stated requirement met, judged against the task text. |
| Robustness | 20 | Holds up against this match's attacks: fixed / rebutted / standing. |
| Specificity | 15 | The user can act on it now without guessing: exact steps/values. |
| Clarity | 10 | Easy to read and use, length fits the task. |

Weighted total = (30·correctness + 25·completeness + 20·robustness + 15·specificity + 10·clarity) / 10, giving 0–100.

Anchors: 10 means nothing wrong, every requirement fully met, every attack fixed or correctly rebutted, immediately actionable, obvious to use. 7 means minor slips, one thin requirement, one MINOR attack standing, a guess or two needed, some padding. 4 means a real error, a missing requirement, a MAJOR attack standing, much generic advice, the answer must be dug for. 0–2 means wrong at the core, a different question answered, a FATAL attack standing, fits any task, hard to follow. A 7 is not a polite default — the whole scale gets used.

Fatal rule: `fatal` is marked only for a verified flaw that makes the solution wrong or unusable — code that cannot work, a false central claim, a broken hard constraint, the wrong question answered. A fatal solution cannot beat a non-fatal one whatever the totals say; if both are fatal, totals decide.

Ties: there are no draws. An exact tie goes to fewer standing attacks, then higher correctness, then the judge picks and says why.

Judges give no credit for length, confidence, the approach or card, talking about quality, or agreement with their own taste where the task doesn't ask for it.

## Step 4: reporting to the user

The main agent checks the coordinator's report, then gives the user, concisely:

1. **The winning solution**, in full, or as a file link if it is long.
2. **Why it won:** a short list of the attacks it survived, and its card in one line (reasoning + workflow + strategy).
3. **Rounds:** for example "4 rounds, 16 agents in, 1 left", with calls used.
4. **Against the rejected answer**, when a baseline existed: the final blind scores, honestly. If the old answer scored higher, that is said plainly and both are shown. The champion is never claimed as proven best — it is the strongest this tournament found.
5. Where the full record lives: `~/workspace/arena/<run>/`.

If the winner would change project files, it is not applied. The user is asked — apply, change, or leave it — and draft-first/permission-first applies as usual.

## Hard rules

- Permission and a cost warning before every run; default quick 16; 100 only on the user's explicit ask. Unhappy but didn't say arena: offer, then wait.
- The main agent and the coordinator never compete, attack, judge, or pick winners.
- Identical task text for every competitor; no per-agent hints.
- Writes only inside `~/workspace/arena/<run>/`; project files untouched.
- Wave limit of 8 concurrent spawns; wait for the wave, never busy-poll.
- Stop means stop; state stays on disk for a possible resume.
- Report winner, attacks survived, and rounds — plus the baseline comparison — honestly, including when the baseline wins.
