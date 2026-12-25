---
name: semgrep
description: >-
  Runs a Semgrep security scan over a codebase: works out which languages are present,
  selects rulesets, presents the plan for explicit approval, then runs every approved
  ruleset through scripts/run-scans.sh, which batches the semgrep processes, writes
  scans.json, and merges the output to SARIF. Two modes: "run all" for full ruleset
  coverage, and "important only" for security findings at medium-to-high confidence and
  impact. Uses Semgrep Pro for cross-file taint analysis when available. Use it when
  asked to scan code for vulnerabilities, run a security audit with Semgrep, find bugs,
  or perform static analysis. For the same scan without the approval gate, use the
  /static-analysis:semgrep-scan workflow.
allowed-tools: Bash Read Glob AskUserQuestion TaskCreate TaskList TaskUpdate
---

# Scanning a Codebase with Semgrep

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A Semgrep scan with automatic language detection, parallel execution, and one merged SARIF file at the end.

## Principles that are not negotiable

1. **Every command carries `--metrics=off`.** Semgrep sends telemetry by default, and `--config auto` phones home as well. During a security audit, no `semgrep` invocation goes out without `--metrics=off`.
2. **The user approves the scan plan; Step 3 is a hard gate.** The original "scan this codebase" request is not approval. Present the exact rulesets, target, engine, and mode, and wait for an explicit "yes" or "proceed" before spawning any scanner.
3. **Third-party rulesets are required, not optional.** Trail of Bits, 0xdea, and Decurity rules catch vulnerabilities the official registry misses. Include them whenever the detected language matches.
4. **`scripts/run-scans.sh` generates the commands; you do not write them.** It builds every `semgrep` line from the approved list, which is what turns `--metrics=off`, the `--include` scoping rule, and the parallel dispatch into properties of the code rather than instructions someone might drop. Hand it the approved rulesets and let it run.
5. **Check for Semgrep Pro before scanning, every time.** Pro enables cross-file taint tracking and catches roughly 250% more true positives. Skipping the check means silently missing critical inter-file vulnerabilities.
6. **Report what did not run.** `scans.json` carries `failed` and `skipped` alongside `scans`. A ruleset whose repo would not clone, or whose scan exited non-zero, belongs in the report. A partial scan presented as a complete one is worse than no scan.

## Use it for

- A security audit of a codebase
- Hunting vulnerabilities ahead of code review
- Scanning for known bug patterns
- A first pass of static analysis

## Not for

- Binary analysis — use binary analysis tools
- A repo that already has Semgrep CI configured — use the existing pipeline
- Cross-file analysis with no Pro licence — consider CodeQL instead
- Writing custom Semgrep rules — that is the `semgrep-rule-creator` skill
- Porting existing rules to other languages — that is `semgrep-rule-variant-creator`

## Where output goes

Everything — results, SARIF files, temporary data — lives in one output directory.

- A directory the user named in their prompt becomes `OUTPUT_DIR`.
- Otherwise default to `./static_analysis_semgrep_1`, incrementing to `_2`, `_3`, and so on if that already exists.

Either way, create it with `mkdir -p` before writing anything:

```bash
# Resolve output directory
if [ -n "$USER_SPECIFIED_DIR" ]; then
  OUTPUT_DIR="$USER_SPECIFIED_DIR"
else
  BASE="static_analysis_semgrep"
  N=1
  while [ -e "${BASE}_${N}" ]; do
    N=$((N + 1))
  done
  OUTPUT_DIR="${BASE}_${N}"
fi
mkdir -p "$OUTPUT_DIR/raw" "$OUTPUT_DIR/results"
```

Resolve the directory once, at the start of Step 1, and use it throughout:

```
$OUTPUT_DIR/
├── rulesets.json                # The approved plan (Step 3), read by run-scans.sh (Step 4)
├── scans.json                   # What ran, failed, skipped, and covered nothing (Step 4)
├── raw/                         # Per-scan raw output (unfiltered)
│   ├── python-python.json        # <language>-<ruleset> for language-scoped rules
│   ├── python-python.sarif
│   ├── python-django.json
│   ├── python-django.sarif
│   ├── all-security-audit.json   # all-<ruleset> for cross-language rules, run once
│   ├── all-security-audit.sarif
│   └── ...
└── results/                     # Final merged output
    └── results.sarif
```

## Prerequisites

**Required:** the Semgrep CLI — check with `semgrep --version`. Installation guidance is in the [Semgrep installation docs](https://semgrep.dev/docs/getting-started/).

**Optional:** Semgrep Pro, which adds cross-file taint tracking, inter-procedural analysis, and extra languages (Apex, C#, Elixir). Check for it like this:

```bash
# --metrics=off because Principle 1 has no exceptions, and this is the first semgrep command
# of a run. stderr is kept because "OSS only" has several causes (logged out, no subscription,
# registry blocked) and the run downgrades silently for all of them.
if PRO_ERR=$(semgrep --pro --validate --metrics=off --config p/default 2>&1); then
  echo "Pro available"
else
  echo "OSS only"
  echo "  reason: $(printf '%s' "$PRO_ERR" | tail -n 3)"
fi
```

**Limitations:** OSS mode cannot track data flow across files. Pro mode runs with `-j 1` for cross-file analysis — slower per ruleset, compensated by running rulesets in parallel.

## The two scan modes

Mode is chosen in Step 2 and shapes both the scan flags and the post-processing:

| Mode | Coverage | Findings reported |
|------|----------|-------------------|
| **Run all** | Every ruleset, every severity | Everything |
| **Important only** | Every ruleset, filtered before and after | Security vulnerabilities only, at medium-high confidence and impact |

**Important only** filters twice:

1. **Before the scan:** `--severity WARNING --severity ERROR` on the command line.
2. **After it:** JSON metadata, keeping only `category=security` with `confidence` and `impact` each in {MEDIUM, HIGH}.

Metadata criteria and the jq filter commands are in [scan-modes.md](references/scan-modes.md).

## How the pieces fit together

```
┌──────────────────────────────────────────────────────────────────┐
│ MAIN SESSION (this skill)                                        │
│ Step 1: Detect languages + check Pro availability                │
│ Step 2: Select scan mode + rulesets (ref: rulesets.md)           │
│ Step 3: Present plan + rulesets, get approval [⛔ HARD GATE]     │
│ Step 4: Run scripts/run-scans.sh with the approved rulesets      │
│ Step 5: Post-filter, merge, report, delete repos/                │
└──────────────────────────────────────────────────────────────────┘
         │ Step 4: Bash
         ▼
┌──────────────────────────────────────────────────────────────────┐
│ scripts/run-scans.sh                                             │
│   clone       each third-party repo once, into repos/            │
│   generate    one semgrep command per ruleset                    │
│                ├── python     p/python, p/django   --include=*.py│
│                ├── javascript p/javascript         --include=*.js│
│                ├── docker     p/dockerfile                       │
│                └── cross-language  p/security-audit, p/secrets,  │
│                                    the cloned repos  (no filter) │
│   run         in batches of --jobs, exit code read per process   │
│   write       scans.json — scans, failed, skipped                │
└──────────────────────────────────────────────────────────────────┘
```

The approval gate stays in the session; the script only executes and asks nothing. The approved list reaches it as a JSON file, so the scan cannot wander into a ruleset the user declined.

Cross-language rulesets run as one shared unit instead of once per language. `p/security-audit`, `p/secrets`, and the third-party repos scan the whole target unscoped, so repeating them per language ran the identical command N times and left the SARIF merge to deduplicate the copies.

## Running it as a workflow instead

This plugin also ships `/static-analysis:semgrep-scan`, which runs the whole scan end to end: detect languages and Pro, select rulesets from [rulesets.md](references/rulesets.md), run `scripts/run-scans.sh`, merge, and report. Pass it a JSON object, not prose:

```
/static-analysis:semgrep-scan {"target": "/abs/path", "mode": "run-all"}
```

**It does not stop for ruleset approval.** Invoking it with a target is the opt-in, the same way `/variant-analysis:variants` works. That is safe because the scan is read-only over the target — no `--autofix`, every write inside the output directory — so the approval gate below is a scope confirmation rather than a safety one. Either way, what ran is recorded in `rulesets.json` and `scans.json`.

Use the workflow when you simply want the scan run. Work the five steps below when the ruleset selection itself matters and you want to see and edit the list first.

## The five steps

**Follow the detailed workflow in [scan-workflow.md](workflows/scan-workflow.md).** In summary:

| Step | Action | Gate | Key reference |
|------|--------|------|---------------|
| 1 | Resolve output dir, detect languages and Pro availability | — | Use Glob, not Bash |
| 2 | Select scan mode and rulesets | — | [rulesets.md](references/rulesets.md) |
| 3 | Present the plan, get explicit approval | ⛔ HARD | AskUserQuestion |
| 4 | Run the scans | — | `scripts/run-scans.sh` |
| 5 | Post-filter, merge, report, clean up | — | Merge script (below) |

**Task enforcement:** on invocation, create five tasks with blockedBy dependencies, each step blocking the previous. Step 3 is a HARD GATE — mark it complete only after the user explicitly approves.

**Merging in Step 5:**

```bash
# run-all
uv run --no-project {baseDir}/scripts/merge_sarif.py "$OUTPUT_DIR/raw" "$OUTPUT_DIR/results/results.sarif" \
  --scans "$OUTPUT_DIR/scans.json"

# important-only, once the JSON post-filter has run over every file in raw/
uv run --no-project {baseDir}/scripts/merge_sarif.py "$OUTPUT_DIR/raw" "$OUTPUT_DIR/results/results.sarif" \
  --important --scans "$OUTPUT_DIR/scans.json"
```

`--scans` drops the output of scans listed under `.failed`. A scan that died part-way may still have written a `.sarif`, and under `--important` that file has no post-filter beside it, which is an error rather than an empty filter. Without the flag, one dead scan denies every healthy scan a merged result. The excluded files are named on stdout so they can go in the report.

The post-filter reads metadata SARIF does not carry, so it cannot be re-run against the merged file; `--important` instead keeps the findings the JSON filter kept, matched on `(rule, file, line)`. Without it, `results.sarif` is unfiltered while the JSON side is not.

## Who runs what

| Component | Purpose |
|-----------|---------|
| `scripts/run-scans.sh` | Builds every scan command from the approved rulesets, runs them in batches, and writes `scans.json` |

Step 4 is a Bash call. No subagent runs any part of the scan: exit codes and finding counts are read from the processes and the JSON they wrote.

## Shortcuts to refuse

| Shortcut | Why it fails |
|----------|--------------|
| "User asked for a scan, that's approval" | The original request is not plan approval. Present the plan, use AskUserQuestion, await an explicit "yes". |
| "Step 3's task is blocking, just mark it complete" | Lying about task status defeats the enforcement. Complete it only after real approval. |
| "I already know what they want" | Assumptions scan the wrong directories with the wrong rulesets. Present the plan for verification. |
| "Just use default rulesets" | The user must see and approve the exact rulesets before anything runs. |
| "Add extra rulesets without asking" | Changing the approved list without consent breaks trust. |
| "Third-party rulesets are optional" | Trail of Bits, 0xdea, and Decurity catch vulnerabilities absent from the official registry. They are required. |
| "Use --config auto" | It sends metrics and gives up control over rulesets. |
| "I'll run the semgrep commands myself" | `run-scans.sh` is what enforces `--metrics=off`, the `--include` rule, and the output-directory `--exclude`. Hand-written commands drop them silently. |
| "The script failed, I'll run semgrep directly to get something" | A non-zero exit means no scan succeeded. Report that and stop; a hand-run subset reads as a full scan. |
| "Some scans failed but the run finished" | `failed` and `skipped` are part of `scans.json`. Report them, or the user reads a partial scan as a clean one. |
| "Pro is too slow, skip --pro" | Cross-file analysis catches around 250% more true positives; it is worth the time. |
| "Semgrep handles GitHub URLs natively" | URL handling fails on repos with non-standard YAML; always clone first. |
| "Cleanup is optional" | Cloned repos pollute the user's workspace and accumulate across runs. |
| "Use `.` or a relative path as the target" | Absolute paths avoid ambiguity for subagents. |
| "Let the user pick an output dir later" | The output directory is resolved at Step 1, before any files exist. |

## Reference index

| File | Contents |
|------|----------|
| [rulesets.md](references/rulesets.md) | The full ruleset catalog and the selection algorithm |
| [scan-modes.md](references/scan-modes.md) | Pre/post-filter criteria and jq commands |

| Workflow | Purpose |
|----------|---------|
| [scan-workflow.md](workflows/scan-workflow.md) | The complete five-step scan execution process |
| `scripts/run-scans.sh` | The scan runner Step 4 calls |

## Done means

- [ ] Output directory resolved — user-specified, or the auto-incremented default
- [ ] Every generated file stored inside `$OUTPUT_DIR`
- [ ] Languages detected with file counts; Pro status checked
- [ ] Scan mode chosen by the user (run all / important only)
- [ ] Rulesets include third-party rules for every detected language
- [ ] The user explicitly approved the scan plan (Step 3 gate passed)
- [ ] `run-scans.sh` exited 0 and wrote `$OUTPUT_DIR/scans.json`
- [ ] `failed` and `skipped` in `scans.json` are empty, or listed in the report
- [ ] Scans marked `partial` in `scans.json` are none, or listed in the report — they ran with some rules failing to compile
- [ ] Every `semgrep` command used `--metrics=off`
- [ ] The approved plan was written to `$OUTPUT_DIR/rulesets.json` at the Step 3 gate and passed to the scanner unchanged
- [ ] `coveredNothing` in `scans.json` is empty, or listed in the report
- [ ] `oversized` in `scans.json` is empty, or listed in the report — those files exceed `--max-target-bytes` and no ruleset opened them
- [ ] Raw per-scan outputs stored in `$OUTPUT_DIR/raw/`
- [ ] `results.sarif` exists in `$OUTPUT_DIR/results/` and is valid JSON
- [ ] Important-only mode: post-filter applied before merging, merge run with `--important`, unfiltered results preserved in `raw/`
- [ ] Results summary reported with a severity and category breakdown
- [ ] Cloned repos, if any, cleaned up from `$OUTPUT_DIR/repos/`
