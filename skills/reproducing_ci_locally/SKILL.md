---
name: reproducing-ci-locally
description: Make a local run agree with the CI runner by taking the exact command, paths, markers, and environment from the workflow file rather than the Makefile; run gate steps that would otherwise short-circuit and hide later failures; match the linter version CI resolves; build the same interpreter/toolchain environment the runner builds; and confirm a green run instead of explaining a red job away. Use it when a check passes locally but fails in CI (or the reverse), when a lint/format job goes red on a file nobody touched, when setting up a local dev loop in an unfamiliar repo, or before pushing a branch you expect to merge.
---

# Making Local Runs Match CI

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A local check tells you something only when it runs what the runner runs. Most "green here, red in CI" mysteries are not code bugs at all; they are two different commands wearing the same name — different paths, different test markers, different environment, a different linter version, or a different interpreter.

The remedy is mechanical: **take the local command from the workflow file**. Not from the Makefile, not from habit, not from whatever the last repo did.

## Start by reading the workflow, before running anything

The workflow is the contract; the Makefile is a convenience that drifts away from it.

```bash
# The gate itself, in order
sed -n '/jobs:/,$p' .github/workflows/ci.yml

# Every command CI runs, across every workflow
grep -rn "run:" .github/workflows/
```

Copy four things out verbatim:

1. **The commands, and the order they run in.**
2. **The paths each command is scoped to** — `ruff check app tests scripts` is not `ruff check .`.
3. **How tests are selected** — marker expressions, `-k` filters, suites left out.
4. **The `env:` block**, plus the runtime and toolchain versions pinned in the `setup-*` steps.

Each of the four is its own way to get a wrong answer locally.

**Paths.** If CI lints `app tests scripts` and you run `ruff check .`, you collect findings from directories CI never opens: a red that blocks nothing and should not be "fixed" inside an unrelated PR. Reproduce the gate the narrow way; go wide only when you are deliberately auditing.

**Markers.** A `make test` that excludes one marker is not the CI gate when CI excludes six. Integration tests needing live credentials, deselected in CI, will run locally against a fake key and fail in a way that impersonates a regression:

```bash
# Wrong: the local shorthand drags in suites CI never runs
pytest -m "not browser"

# Right: the full expression, copied from the workflow
pytest -m "not browser and not slow and not load and not integration"
```

**Environment.** Objects built at import time — a settings singleton at module scope, an engine constructed as the module loads — make *collection* fail without the workflow's variables, producing a wall of "Field required" errors that looks like a broken suite. Mirror the `env:` block, including the *shape* of its values: hand a pooled engine a local SQLite URL where CI passes a Postgres one, and it raises on arguments that dialect rejects before a single test runs.

Keep those values in a gitignored `.env.ci` copied from the workflow, so the local command is the workflow command plus one `set -a`:

```bash
set -a; . ./.env.ci; set +a
pytest -m "not browser and not slow and not load and not integration"
```

## A gate that stops early hides whatever comes next

Gate steps run in order and the job halts at the first red, so the log shows you *one* failure even when three are queued behind it:

```yaml
- run: ruff check .          # fails here …
- run: ruff format --check . # … so this never runs, and you never see it
```

Fix the lint error, push, and collect an immediate second red for formatting. The shape repeats everywhere: `cargo fmt --all -- --check` ahead of `cargo clippy --all-targets -- -D warnings` ahead of `cargo test` means a formatting failure says nothing about clippy or the tests.

**Locally, run every gate step even after one fails.** While diagnosing, do not chain them with `&&`; run them separately and gather the whole set:

```bash
ruff check app tests scripts;  echo "lint:   $?"
ruff format --check app tests; echo "format: $?"
pytest -m "not integration";   echo "tests:  $?"
```

The corollary: after a red job, never report that "only X is broken". Everything downstream of X is unmeasured until you run it.

## Pin whatever gates the build, and match the version CI resolves

An unpinned gating tool means the gate can change without a commit. A range like `ruff>=0.4.0` resolves to whatever shipped this morning, and a release that *widens file coverage* — a formatter that starts formatting code blocks inside Markdown, a linter promoting a rule to default — turns every open PR red on files nobody touched.

Two habits prevent that:

- **Pin the linter, formatter, and toolchain** in the manifest, and bump them in a dedicated PR where the resulting reformat is the entire diff.
- **Reproduce with the version CI resolves**, not the one you happen to have installed:

```bash
uvx ruff@0.16.4 format --check .      # exactly what the runner would install

# Node: CI runs `npm ci` then `npx prettier --check web`, which uses the LOCKFILE's
# prettier. A bare `npx prettier` fetches the latest and flags files CI is happy with.
# Read the pinned version, then ask for that one.
grep -m1 -A2 '"node_modules/prettier"' package-lock.json
npx -y prettier@3.8.3 --check web
```

Reformatting a file CI never complained about is not a fix; it is an unrelated diff caused by running a different tool than the gate.

## Build the environment the runner builds

Package managers happily invent an environment for you, and the invented one is not CI's.

- **A fresh clone or worktree has no virtualenv.** `uv run <tool>` quietly creates a bare one *without* your dev extras, then fails with `Failed to spawn: ruff` — which reads like a missing dependency rather than a missing environment.
- **`uv run` re-syncs from the lockfile** against your *host* interpreter. On a Python newer than CI's matrix, a pinned dependency with no wheel for that version gets built from source and dies on a compiler error unrelated to your change.
- **Extras differ.** If CI installs `[dev,web]` and `make install` installs `[dev]`, the full suite errors at collection locally over an import CI has.

So build it explicitly, at CI's interpreter version, with CI's extras:

```bash
uv venv .venv --python 3.12 --seed
uv pip install --python "$PWD/.venv/bin/python" -e ".[dev,web]"
.venv/bin/python -m ruff check app tests scripts
.venv/bin/python -m pytest -m "not integration"
```

Driving tools as `.venv/bin/python -m <tool>` sidesteps the re-sync entirely; if you prefer `uv run`, pass `--no-sync`. And prefix with `env -u VIRTUAL_ENV` when a shell profile exports one, or the run is silently redirected into an unrelated environment and its results mean nothing.

## Fix divergence in shared config, not in the workflow

When you find a difference, ask where the fix belongs. A flag added to the workflow YAML repairs CI and leaves every local run diverging, so the next person hits the same confusion.

Prefer the file both sides read:

- Test-runner flags go in `addopts` in `pyproject.toml`, not in the workflow's `run:`. Import mode is the classic case: a source directory on `sys.path` shadowing an installed compiled package is a *config* problem, and pinning `--import-mode=importlib` in `addopts` fixes local and CI together.
- Marker definitions, coverage thresholds, lint rules, and target version belong in the project manifest.
- Keep `requires-python` and the linter's `target-version` in sync; a mismatch makes the linter apply rules for a runtime you do not support.

Ideally the workflow reads as `make lint` / `make test` plus the environment. Flags in the workflow that the local target lacks are exactly the divergence.

## Know which checks actually gate a merge

Not every command in the repo blocks merging, and treating them as equals wastes PRs.

```bash
# Required jobs are a repo setting, not a file — go and check
gh api repos/OWNER/REPO/branches/main/protection --jq '.required_status_checks.contexts'
```

If CI runs the linter but not the type checker, a pre-existing type error in an untouched module is not blocking your PR: do not fold a speculative fix into an unrelated change, and do not claim CI verifies types. The inverse matters too — a helper like `make quality-check` that runs *more* than CI shows reds nobody gates on.

## Finish by confirming the real run

"Passes locally" is a prediction. Wait for the actual result:

```bash
gh pr checks --watch
gh run view --log-failed        # the failing step's output, not the summary
```

When a job is red, fix it in the same PR if that is feasible. If you believe it is pre-existing, **prove it**: check out the base commit and run the same command there. An unverified "pre-existing / out of scope" is how a base branch becomes permanently red.

Two traps hide in the log itself:

- A step gated on an event (`if: github.event.action == 'opened'`) is skipped when you re-run by pushing a commit, so green-on-rerun can mean *not run*.
- A permissions failure at the final step — an HTTP 403 while posting a comment — leaves every build and test step green under a red X on the job. Read which step failed before concluding the code is broken.

## Checklist

```
Before running anything:
- [ ] Read .github/workflows/*.yml — commands, order, paths, markers, env, versions
- [ ] Local command uses CI's paths (not `.`) and CI's full marker expression
- [ ] Workflow env: block mirrored, including value shape (DB URL dialect, etc.)

Environment:
- [ ] venv created explicitly at CI's runtime version, with CI's extras
- [ ] Tools driven from that venv (`.venv/bin/python -m …` or `--no-sync`)
- [ ] `env -u VIRTUAL_ENV` when a shell profile exports one
- [ ] Gating linter/formatter/toolchain pinned; local run uses the pinned version

Running:
- [ ] Every gate step run separately — a first failure hides the rest
- [ ] Formatter check run even when the linter passed (they are different tools)

Fixing:
- [ ] Divergence fixed in shared config (manifest/addopts), not only in the workflow
- [ ] Checked which jobs are actually required before treating a red as blocking
- [ ] Waited for the real run; any red either fixed here or proven on the base commit
```

## This repository (ffmpeg-skill) specifically

The gate is `.github/workflows/ci.yml`: install ffmpeg per OS (apt, `brew install ffmpeg-full`, or `choco install ffmpeg`), then run `python tests/run_parallel.py --part N/3` on each of three machines per OS. That covers the nine modules `tests/test_all.py` imports plus `tests/test_contract.py`, split three ways. It is unittest, not pytest, so there is no marker expression to copy — but there is an OS conditional: some `test_contract.py` tests and classes are `skipIf`'d on Windows because they depend on a POSIX shell shim, which is different from CI's own `if:` gating.

Read the actual workflow before assuming a local `npm test` matches it. `npm test` runs the same modules through `tests/run_parallel.py` without the three-way split, while `python3 tests/run_parallel.py --part 2/3` runs one CI machine's share. Either reproduces a CI job only when the OS and FFmpeg version match that job's — CI runs FFmpeg 6.1, 7.1, and 8, plus Windows — so a failure belonging to another FFmpeg version passes locally just as a Windows-only one does. For Windows, read what `skipIf` actually excludes before assuming a fix applies everywhere.
