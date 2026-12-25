---
name: ci-pipeline-synthesizer
description: Generating GitHub Actions CI/CD workflows that build and test library and package projects automatically. Use when creating or updating CI for npm packages, Python packages, Go modules, Rust crates or similar library projects needing automated build and test pipelines. Includes templates for common ecosystems with dependency caching, matrix testing and artifact publishing done properly.
---

# Synthesising a CI pipeline

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What you produce

Production-ready GitHub Actions workflow files for library and package
projects: automated build and test stages, dependency caching, and
matrices that test across several versions.

## Steps

### 1. Work out the project type

Read the ecosystem off the files present:

- **Node.js/npm**: `package.json`
- **Python**: `setup.py`, `pyproject.toml` or `requirements.txt`
- **Go**: `go.mod`
- **Rust**: `Cargo.toml`

### 2. Pick the template

From `assets/`, matched to the project type:

- `github-actions-nodejs.yml` — Node.js/npm packages
- `github-actions-python.yml` — Python packages
- `github-actions-go.yml` — Go modules
- `github-actions-rust.yml` — Rust crates

### 3. Adapt it to the project

**Test commands** — match what the project actually runs:

- Node.js: `npm test`, `npm run test:coverage`
- Python: `pytest`, `python -m unittest`
- Go: `go test ./...`
- Rust: `cargo test`

**Build commands** — adjust where a build step exists:

- Node.js: `npm run build`
- Python: `python -m build`
- Go: `go build`
- Rust: `cargo build --release`

**Version matrix** — follow the project's support policy:

- Node.js: LTS lines (16.x, 18.x, 20.x)
- Python: supported releases (3.9, 3.10, 3.11, 3.12)
- Go: recent releases (1.21, 1.22)
- Rust: stable, plus beta if wanted

**Triggers** — when the pipeline runs:

- Default: pushes to main/master and every pull request
- Custom: particular branches, paths or schedules

### 4. Place the file

The workflow lands at `.github/workflows/ci.yml` in the project root.
Create `.github/workflows/` first if it does not exist.

### 5. Check the result

Confirm the generated workflow:

- Uses sensible action versions (`actions/checkout@v4`,
  `actions/setup-node@v4`)
- Caches dependencies so builds stay fast
- Triggers on the right events (push, pull_request)
- Tests across the relevant version matrix
- Names jobs and steps clearly

## What every template includes

- **Dependency caching** for the package manager, to speed builds up
- **Matrix testing** across language/runtime versions
- **Parallel execution**, so versions test concurrently
- **Clear naming** on jobs and steps, for painless debugging
- **Recommended actions and configuration** throughout

## Common additions

**Coverage reporting:**

```yaml
- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v3
  with:
    file: ./coverage.xml
```

**A lint step:**

```yaml
- name: Run linter
  run: npm run lint  # or: pylint, golangci-lint, cargo clippy
```

**Limiting branches:**

```yaml
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
```

**Scheduled runs:**

```yaml
on:
  schedule:
    - cron: '0 0 * * 0'  # weekly, on Sunday
```

## Practical tips

- Start from the template and customise in small steps
- Exercise the workflow via a pull request or a push to a test branch
- Cache dependencies with `actions/cache` to cut build time
- Keep matrix versions in step with language support policies
- Add a status badge to README.md:
  `![CI](https://github.com/user/repo/workflows/CI/badge.svg)`

## Note for this repository (ffmpeg-skill)

These generic templates assume ordinary language-toolchain dependencies
(pip/npm/go/cargo). They do not model this repo's real CI needs —
installing an actual `ffmpeg` binary per OS (apt/brew
ffmpeg-full/choco), capturing its `-filters`/`-encoders`/`-bsfs`
listings as an artifact, or the `skipIf`-based Windows test coverage in
`tests/test_contract.py` — all of which `.github/workflows/ci.yml`
already handles and the templates would not reproduce. Treat this skill
as scaffolding for a plain Python/Node/Go/Rust package elsewhere, not a
drop-in replacement for this repo's own workflow.
