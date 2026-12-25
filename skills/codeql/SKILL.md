---
name: codeql
description: >-
  Scanning a codebase for security flaws with CodeQL's interprocedural
  data-flow and taint tracking. Triggers on "run codeql", "codeql scan",
  "build codeql database", "SAST scan", "taint analysis", "dataflow
  analysis" or "find vulnerabilities in this repo". Covers Python,
  JavaScript/TypeScript, Go, Java/Kotlin, C/C++, C#, Ruby and Swift.
  Supports "run all" (security-and-quality + security-experimental) and
  "important only" (high-precision) modes, and builds data extension
  models for project-specific sources and sinks. For fast single-file
  pattern matching, or a compiled language with no build available, use
  the semgrep skill; to parse existing SARIF rather than produce it, use
  sarif-parsing.
allowed-tools: Bash Read Write Edit Glob Grep AskUserQuestion TaskCreate TaskList TaskUpdate TaskGet
---

# CodeQL scanning

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Languages supported: Python, JavaScript/TypeScript, Go, Java/Kotlin,
C/C++, C#, Ruby, Swift.

**Skill resources:** reference files and templates live at
`{baseDir}/references/` and `{baseDir}/workflows/`.

## Principles that are not negotiable

1. **Database quality decides everything.** A database that builds is
   not automatically good — a cached build extracts nothing while
   reporting success.

2. **Data extensions catch what CodeQL misses.** Django, Spring and
   Express projects wrap database calls, request parsing and shell
   execution in project-specific APIs that no shipped model covers.

3. **Reference suites explicitly, or queries vanish silently.** Never
   pass pack names to `codeql database analyze`: each pack's
   `defaultSuiteFile` applies hidden filters that can yield zero
   results. Always generate a `.qls`.

4. **Zero findings means investigate, not celebrate.** Poor extraction,
   missing models, wrong packs or suite filtering can all produce it.
   After the build, run `{baseDir}/scripts/check_db_quality.py`;
   confirm `{baseDir}/scripts/verify_query_suite.py` exited zero for
   the suite in use — the generation scripts run it, so invoke it by
   hand only for a reused or hand-edited suite — and state in the
   report that both passed.

5. **macOS on Apple Silicon needs workarounds for compiled languages.**
   Exit code 137 signals an `arm64e`/`arm64` mismatch, not a build
   failure. Try Homebrew arm64 tools or Rosetta before falling back to
   `build-mode=none`.

6. **Workflows run step by step.** Each phase gates the next; skipping
   quality assessment or data extensions hides the gap inside the
   results.

## Every Bash call starts a fresh shell

Nothing survives between Bash calls — not variables, not arrays, not
functions sourced from `build_log.sh`. Any block using a value must
re-establish it in that same block. The workflows point back here
instead of repeating the warning, stating only the specific damage at
each site, because each fails differently and silently:

- a lost **function** makes `run_logged` exit 127, which the build
  ladder reads as a failed method and walks down to
  `--build-mode=none`, never having invoked CodeQL
- a lost **array** expands to nothing, dropping every `--threat-model`
  and `--model-packs` the user chose while the final report still lists
  them as used
- a lost **scalar** under `set -u` aborts the block with
  `unbound variable`

## Where output goes

Everything generated — database, build logs, diagnostics, extensions,
results — lives in one output directory.

- **User named a directory:** that path is `OUTPUT_DIR`.
- **Otherwise:** default to `./static_analysis_codeql_1`, incrementing
  to `_2`, `_3` and so on if it already exists.

Either way, **create the directory** with `mkdir -p` before writing
anything.

Set `USER_SPECIFIED_DIR` to the literal path from the user's prompt
before running this, or leave it unset to auto-increment. Nothing else
assigns it.

```bash
# Resolve output directory
USER_SPECIFIED_DIR="${USER_SPECIFIED_DIR:-}"   # substitute the user's path here, if any
if [ -n "$USER_SPECIFIED_DIR" ]; then
  OUTPUT_DIR="$USER_SPECIFIED_DIR"
else
  BASE="static_analysis_codeql"
  N=1
  while [ -e "${BASE}_${N}" ]; do
    N=$((N + 1))
  done
  OUTPUT_DIR="${BASE}_${N}"
fi
mkdir -p "$OUTPUT_DIR"
```

Resolve the directory **once**, before any workflow runs. Every
workflow receives `$OUTPUT_DIR` and stores its artifacts there:

```
$OUTPUT_DIR/
├── rulesets.txt                 # selected query packs (logged after Step 3)
├── codeql.db/                   # CodeQL database (holds codeql-database.yml)
├── build.log                    # build log
├── codeql-config.yml            # exclusion config (interpreted languages)
├── diagnostics/                 # diagnostic queries and CSVs
├── extensions/                  # data extension YAMLs
├── raw/                         # unfiltered analysis output
│   ├── results.sarif
│   └── run-all.qls | important-only.qls
└── results/                     # final results (filtered for important-only, copied for run-all)
    └── results.sarif
```

### Finding existing databases

A `codeql-database.yml` marker file inside a directory identifies a
CodeQL database. Searching for existing ones means **collecting every
match** — previous runs or other languages may have left several.

**Discovery.** `find_databases.sh` prints one database path per line,
filtering out marker files a failed build leaves behind. Build the
array **in the same block that selects from it**: each Bash call is a
fresh shell, so an array built in an earlier call is empty by the next,
and the run concludes no database exists.

```bash
# Command substitution, not `done < <(...)`: a process substitution discards the script's
# exit status, so "codeql is not on this shell's PATH" (exit 2) would arrive as an empty
# list and route to "build a new database" with three good ones sitting on disk.
if ! DB_LIST=$("{baseDir}/scripts/find_databases.sh" "${OUTPUT_DIR:-.}" .); then
  echo "ERROR: database discovery failed — see the message above" >&2
  exit 1
fi

FOUND_DBS=()
while IFS= read -r db; do
  [ -n "$db" ] || continue
  FOUND_DBS+=("$db")
done <<<"$DB_LIST"

echo "Found ${#FOUND_DBS[@]} existing database(s)"

# Selection-prompt metadata, collected here rather than in its own block:
# FOUND_DBS is gone by the next Bash call, and looping over a vanished
# array prints nothing while reporting success.
for db in "${FOUND_DBS[@]}"; do
  CODEQL_LANG=$(codeql resolve database --format=json -- "$db" 2>/dev/null | jq -r '.languages[0]')
  CREATED=$(grep '^creationMetadata:' -A5 "$db/codeql-database.yml" 2>/dev/null | grep 'creationTime' | awk '{print $2}')
  echo "$db — language: $CODEQL_LANG, created: $CREATED"
done
```

Never assume a database is called `codeql.db`; discover it by its
marker file.

**Several databases found:** let the user choose through
`AskUserQuestion`, or build a new one, using the language and creation
time printed above. `AskUserQuestion` allows at most four options, so
beyond that offer the three most recent plus "Build a new database"
and list the rest in the prompt text. **Skip the question entirely when
the user already stated which database to use, or to build a new one.**

## Quick start

For the common case — "scan this codebase for vulnerabilities":

```bash
# Verify CodeQL is installed. Stop here if it is not: every later command
# fails less informatively, and the run wastes a build cycle first.
if ! command -v codeql >/dev/null 2>&1; then
  echo "ERROR: codeql not found on PATH. Install it with one of:" >&2
  echo "  gh extension install github/gh-codeql   # then: gh codeql install-stub" >&2
  echo "  brew install --cask codeql" >&2
  echo "  https://github.com/github/codeql-action/releases  (codeql-bundle)" >&2
  exit 1
fi

# jq parses `codeql resolve database --format=json` in the next step.
# Without it CODEQL_LANG comes back empty and the run continues against
# the wrong language.
if ! command -v jq >/dev/null 2>&1; then
  echo "ERROR: jq not found on PATH (brew install jq / apt install jq)" >&2
  exit 1
fi

# uv runs both guard scripts and both suite generators. Check now rather
# than at suite generation, which sits after the build — otherwise a
# machine without uv spends the whole build before failing.
if ! command -v uv >/dev/null 2>&1; then
  echo "ERROR: uv not found on PATH (https://docs.astral.sh/uv/getting-started/)" >&2
  exit 1
fi

codeql --version
```

Then resolve `OUTPUT_DIR` with the block under
[Where output goes](#where-output-goes) — it honours a user-specified
directory, which bare auto-incrementing does not.

Then run the full pipeline — **build database → create data extensions
→ run analysis** — through the workflows below.

## Shortcuts to refuse

Each of these loses findings. Do not accept them:

- **"security-extended is enough"** — that is the baseline. Always check
  whether Trail of Bits packs and Community Packs exist for the
  language; they catch categories `security-extended` misses entirely.
- **"security-and-quality is the broadest suite"** — it excludes every
  `experimental/` query path. Run-all mode imports both
  `security-and-quality` and `security-experimental`; the difference is
  1–52 queries depending on language.
- **"The database built, so it is good"** — building says nothing about
  extraction quality. Always assess quality and compare file counts
  against expected source files.
- **"Standard frameworks need no data extensions"** — even Django and
  Spring apps carry custom wrappers CodeQL does not model. Skipping
  extensions means missing vulnerabilities.
- **"build-mode=none is fine for compiled languages"** — it yields
  severely incomplete analysis. Absolute last resort only; on macOS try
  the arm64 toolchain workaround or Rosetta first.
- **"The build fails on macOS, just use build-mode=none"** — exit code
  137 comes from an `arm64e`/`arm64` mismatch, not a fundamental build
  failure. See
  [macos-arm64e-workaround.md](references/macos-arm64e-workaround.md).
- **"No findings means secure code"** — run `check_db_quality.py` and
  `verify_query_suite.py` and report that they passed. Without them,
  zero findings and a database that extracted nothing look identical.
- **"Just run the default suite" / "pass the pack names directly"** —
  each pack's `defaultSuiteFile` applies hidden filters and can return
  zero results. Always reference a suite explicitly.
- **"Files can go in the current directory"** — everything generated
  belongs in `$OUTPUT_DIR`. Scattering files makes cleanup impossible
  and risks overwriting earlier runs.
- **"Use the first database found"** — several may exist, for different
  languages or from previous runs. Present all options; skip the prompt
  only when the user already specified.
- **"The user said 'scan', so they want me to pick"** — "scan" is not
  database selection. Multiple databases and no named choice means ask.

## Choosing a workflow

Three workflows exist. **Once chosen, execute it step by step without
skipping phases.**

These runs are long — a database build has four fallback methods — so
track progress with the task tools, judging which steps merit tracking.

| Workflow | Purpose |
|---|---|
| [build-database](workflows/build-database.md) | Create the CodeQL database, trying build methods in sequence |
| [create-data-extensions](workflows/create-data-extensions.md) | Detect or generate data extension models for project APIs |
| [run-analysis](workflows/run-analysis.md) | Select rulesets, execute queries, process results |

### Building unattended

The plugin ships `/static-analysis:codeql-build`, which runs the
build-database steps end to end: detecting language and toolchain,
walking the method ladder while applying fixes from
[build-fixes.md](references/build-fixes.md) between rungs, and
enforcing the quality gate.

```
/static-analysis:codeql-build {"target": "/abs/path", "lang": "cpp"}
```

It asks nothing. Total method failure, and a database built below the
quality threshold, return as statuses — `no-method-succeeded` and
`built-below-threshold` — for you to act on here, because whether the
remaining extractor errors are confined to code nobody needs analysed
is a judgement call the run cannot make.

Use it when the build is the long, uncertain part and you want it
driven to a conclusion. Work
[build-database.md](workflows/build-database.md) by hand when you want
a say in which method is tried, or when failures need interpreting as
they happen.

### Auto-detection

**Explicit instructions** ("build a database", "run analysis on
./my-db") execute that workflow directly. **Do not call
`AskUserQuestion` about database selection when intent is already
clear** — "build a new database", "analyze the codeql database in
static_analysis_codeql_2", "run a full scan from scratch".

**Default for "test", "scan", "analyze" and similar:** discover
existing databases with the command under
[Finding existing databases](#finding-existing-databases), then decide.

| Situation | Action |
|---|---|
| No databases | Resolve a new `$OUTPUT_DIR`; build → extensions → analysis |
| One database | `AskUserQuestion`: reuse it, or build new? |
| Several databases | `AskUserQuestion`, capped at four options — see discovery above |
| Intent stated explicitly | Skip `AskUserQuestion`; act on the instructions |

### The database selection prompt

With existing databases found **and no explicit choice from the user**,
present them via `AskUserQuestion` under the header "Existing CodeQL
Databases". Label each option with path, language and creation time —
`./static_analysis_codeql_1/codeql.db (language: python, created: 2026-02-24)`
— and make the last option "Build a new database".

After selection:

- **Existing database chosen:** `$OUTPUT_DIR` becomes its parent
  directory (or the directory containing it), `$DB_NAME` the selected
  path; proceed to extensions → analysis.
- **"Build new" chosen:** resolve a fresh `$OUTPUT_DIR`; run build →
  extensions → analysis.

### The general decision prompt

When neither database nor workflow is clear from the prompt, offer the
four workflows via `AskUserQuestion` — full scan (recommended), build
database, create data extensions, run analysis — naming any databases
found and the resolved `$OUTPUT_DIR`.

## Reference index

| File | Content |
|---|---|
| **Scripts** | |
| [scripts/verify_query_suite.py](scripts/verify_query_suite.py) | Fails a suite resolving to zero queries. Generation scripts run it; invoke by hand only for reused or hand-edited suites |
| [scripts/check_db_quality.py](scripts/check_db_quality.py) | Fails a database with no analysable source. Run after every build |
| [scripts/build_log.sh](scripts/build_log.sh) | `log_step`/`run_logged` helpers; source before any build step |
| [scripts/find_databases.sh](scripts/find_databases.sh) | Prints every database `codeql resolve database` accepts, one per line. Build your array from it in the block that reads it |
| [scripts/generate_suite.sh](scripts/generate_suite.sh) | Writes the run-all or important-only `.qls` and verifies a non-zero query count |
| **References** — workflows are listed under [Choosing a workflow](#choosing-a-workflow) | |
| [references/macos-arm64e-workaround.md](references/macos-arm64e-workaround.md) | Apple Silicon build-tracing workarounds |
| [references/build-fixes.md](references/build-fixes.md) | Catalogue of build-failure fixes |
| [references/quality-assessment.md](references/quality-assessment.md) | Database quality metrics and improvements |
| [references/extension-yaml-format.md](references/extension-yaml-format.md) | Data extension YAML columns and examples |
| [references/sarif-processing.md](references/sarif-processing.md) | jq commands for processing SARIF output |
| [references/diagnostic-query-templates.md](references/diagnostic-query-templates.md) | QL queries enumerating sources and sinks |
| [references/important-only-suite.md](references/important-only-suite.md) | Important-only suite template and generation |
| [references/run-all-suite.md](references/run-all-suite.md) | Run-all suite template |
| [references/ruleset-catalog.md](references/ruleset-catalog.md) | Query packs available per language |
| [references/threat-models.md](references/threat-models.md) | Threat model configuration |
| [references/language-details.md](references/language-details.md) | Per-language build and extraction details |
| [references/performance-tuning.md](references/performance-tuning.md) | Memory, threading and timeout configuration |

## What a complete run satisfies

- [ ] Output directory resolved (user-specified or auto-incremented)
- [ ] Every generated file inside `$OUTPUT_DIR`
- [ ] Database built, discovered via its `codeql-database.yml` marker,
  with `{baseDir}/scripts/check_db_quality.py` exiting zero
- [ ] Data extensions evaluated — created in `$OUTPUT_DIR/extensions/`
  or explicitly skipped with justification
- [ ] Analysis run against an explicit suite reference, not a default
  pack suite, with `{baseDir}/scripts/verify_query_suite.py` exiting
  zero for it
- [ ] All installed query packs (official + Trail of Bits + Community)
  used or explicitly excluded
- [ ] Selected packs logged to `$OUTPUT_DIR/rulesets.txt`
- [ ] Unfiltered results preserved in `$OUTPUT_DIR/raw/results.sarif`
- [ ] Final results in `$OUTPUT_DIR/results/results.sarif` (filtered for
  important-only, copied for run-all)
- [ ] Zero-finding results investigated: database quality, model
  coverage, suite selection
- [ ] Build log kept at `$OUTPUT_DIR/build.log` with all commands, fixes
  and quality assessments
