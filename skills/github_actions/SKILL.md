---
name: running-github-actions-efficiently
description: Spend fewer GitHub Actions minutes and less wall-clock time while keeping the same verification — runner-OS multipliers (macOS 10x, Windows 2x, Linux 1x), triggers that avoid push plus pull_request duplication, cancellation of outdated runs, lockfile-keyed dependency caches, sane matrices, and an audit of always-on scheduled jobs. Reach for it when included minutes are draining, runs drag, a new repo needs workflows, or an existing workflow needs a waste review.
---

# Spending GitHub Actions Minutes Wisely

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

On **private** repositories, Actions time draws down a monthly allowance; public repositories cost nothing. That is why the bill almost always traces back to a small number of private-repo workflows. Work through the checks below to locate the waste and remove it. Nothing here weakens what CI proves — coverage stays intact throughout.

## Start with the multiplier

Billing happens **per job**, rounded up to whole minutes, then scaled by the runner's operating system:

| Runner | Multiplier |
|--------|-----------|
| Linux (`ubuntu-*`) | **1x** |
| Windows (`windows-*`) | **2x** |
| macOS (`macos-*`) | **10x** |

Sixty seconds on macOS therefore costs what ten Linux minutes cost. That ratio should drive every decision that follows: a handful of macOS jobs can easily outspend a far larger Linux pipeline. Inventory the macOS jobs first and interrogate each one — does this work truly require macOS?

- Building or testing Apple platforms with `xcodebuild`: yes, there is no substitute.
- Linting and formatting (SwiftLint and SwiftFormat included), unit tests that touch no Apple frameworks, packaging, documentation builds: generally **no**. Moving these to `ubuntu-latest` makes them roughly ten times cheaper.

Keep the genuinely macOS-bound portion in its own job and shift the rest to Linux. A job that mixes both — say SwiftLint alongside an Xcode build — should become two jobs: an inexpensive Linux `lint` job and the macOS `build` job. Linters only read source text, so the Linux side needs a checkout and the tool, nothing more.

Both SwiftLint and SwiftFormat publish standalone Linux builds, which dismantles the assumption that anything Swift-shaped belongs on macOS:

```yaml
  lint:
    runs-on: ubuntu-latest        # 1x, not 10x
    steps:
      - uses: actions/checkout@v4
      - name: Install SwiftLint & SwiftFormat (Linux)
        run: |
          set -euxo pipefail
          curl -fsSL -o /tmp/sl.zip https://github.com/realm/SwiftLint/releases/download/0.65.0/swiftlint_linux_amd64.zip
          unzip -oq /tmp/sl.zip -d /tmp/sl
          sudo install -m0755 /tmp/sl/swiftlint-static /usr/local/bin/swiftlint
          curl -fsSL -o /tmp/sf.zip https://github.com/nicklockwood/SwiftFormat/releases/download/0.62.1/swiftformat_linux.zip
          unzip -oq /tmp/sf.zip -d /tmp/sf
          sudo install -m0755 /tmp/sf/swiftformat_linux /usr/local/bin/swiftformat
      - run: swiftlint lint
      - run: swiftformat . --lint
```

Pick SwiftLint's **`swiftlint-static`** build; the plain `swiftlint` binary is dynamically linked and expects a Swift runtime a bare runner does not provide. SwiftFormat's equivalent is `swiftformat_linux`. Both run as-is on `ubuntu-latest`. Pin the version inside each URL, keep `curl -f` so a failed download fails loudly, and name the binaries explicitly instead of hunting for them with `find`.

**Where Linux genuinely will not work.** A SwiftPM target builds on Linux only when its own code and every dependency do too. Warning signs: the package declares `platforms: [.macOS(...)]` and nothing else, or it pulls in an Apple-centric library such as `SQLite.swift` or anything importing `AppKit`, `SwiftUI`, or `CloudKit`. Do not gamble a repository's sole build job on such a move. A quick scan — `grep -rE 'import (AppKit|SwiftUI|Cocoa|CloudKit|CoreData)'` across the target's sources — tells you most of what you need before trying.

## Triggers: never pay twice for one commit

The classic silent leak is a workflow configured to fire **twice per change**:

```yaml
on:
  push:            # no branch filter: every push to every branch
  pull_request:    # and again for the PR containing those commits
```

Push to a branch with an open PR and both events launch a complete run against identical code. On a 10x macOS runner, that doubles your priciest resource.

**Restrict `push` to the branches you actually gate:**

```yaml
on:
  push:
    branches: [main]   # post-merge commits only
  pull_request:        # pre-merge validation lives here
```

Branch work now gets checked once, through the PR; `main` gets checked once, after merging. No commit is built twice for the same purpose.

Path filters stop irrelevant changes from starting a runner at all:

```yaml
on:
  pull_request:
    paths-ignore: ['**.md', 'docs/**', '.github/ISSUE_TEMPLATE/**']
```

One caution: attaching `paths` to a required status check can strand PRs that touch nothing in scope. For documentation, `paths-ignore` is safer, or drop the required flag on that check.

## Concurrency: cancel runs that are already obsolete

Push three commits in quick succession without a `concurrency` block and three full runs execute to completion, even though only the newest matters.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

A newer run on the same ref now cancels the older one mid-flight. For anyone who pushes iteratively or force-pushes during review, this is probably the highest-value few lines in the whole workflow. Put it at the top level everywhere.

The exception: workflows that must finish once started — deploys, releases, anything mutating external state — should not carry `cancel-in-progress: true`. Give those their own group and let them queue instead.

## Caching dependencies against the lockfile

Downloading and resolving the same dependency tree on every run is wasted time. Cache the dependency directory with a key derived from the **lockfile**, so invalidation happens exactly when dependencies change, and add `restore-keys` so a near-miss still yields a partial hit.

Where a `setup-*` action already knows how to cache, use that rather than hand-rolling `actions/cache`:

```yaml
# Python (uv)
- uses: astral-sh/setup-uv@v6
  with:
    enable-cache: true
    cache-dependency-glob: "uv.lock"

# Python (pip)
- uses: actions/setup-python@v5
  with: { python-version: '3.12', cache: 'pip' }

# Node
- uses: actions/setup-node@v4
  with: { node-version: '20', cache: 'npm' }

# Go
- uses: actions/setup-go@v5
  with: { go-version: '1.22', cache: true }   # module + build cache
```

Elsewhere, `actions/cache` directly:

```yaml
# Rust (cargo registry + build)
- uses: actions/cache@v4
  with:
    path: |
      ~/.cargo/registry
      ~/.cargo/git
      target
    key: ${{ runner.os }}-cargo-${{ hashFiles('Cargo.lock') }}
    restore-keys: ${{ runner.os }}-cargo-

# SwiftPM (build + package repository cache)
- uses: actions/cache@v4
  with:
    path: |
      .build
      ~/Library/Caches/org.swift.swiftpm
    key: ${{ runner.os }}-spm-${{ hashFiles('Package.resolved') }}
    restore-keys: ${{ runner.os }}-spm-

# Docker layers (buildx / build-push-action)
- uses: docker/build-push-action@v6
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

Aim the cache at the **dependency graph** — packages as downloaded and resolved. Compiler output tied to absolute paths, such as the whole of Xcode's `DerivedData`, can restore into flaky or outright wrong builds. Dependencies are the safe, high-return target.

On macOS runners, one more saving:

```yaml
# Avoid the multi-minute `brew update` when only a tool or two is needed
- run: brew install swiftlint swiftformat
  env:
    HOMEBREW_NO_AUTO_UPDATE: "1"
    HOMEBREW_NO_INSTALL_CLEANUP: "1"
```

## Keeping matrices under control

Matrices multiply. `os: [ubuntu, macos, windows] × python: [3.10, 3.11, 3.12, 3.13]` is **12 jobs per run**, with the macOS and Windows cells billed at 10x and 2x. Broad testing is good; accidental breadth is not.

- Reserve the **full matrix** for `main` and nightly runs. On PRs, a **reduced matrix** — one OS, oldest and newest supported versions — catches nearly everything. Gate the expensive cells with `if: github.event_name == 'push'`.
- Leave `fail-fast: true` (the default) on unless you truly need every cell's verdict; it halts the matrix at the first failure.
- Only test versions you support. Retiring an end-of-life runtime is free minutes.
- Default to Linux cells. Add macOS or Windows only where the code is genuinely OS-specific.

## Scheduled jobs bill around the clock

A `schedule:` trigger fires whether or not anyone touched the repository. It bills continuously, indefinitely, and is the easiest cost to forget. Audit each one:

```yaml
on:
  schedule:
    - cron: '*/15 * * * *'   # every 15 minutes ≈ 2,880 runs a month; rarely justified on Actions
```

- **Uptime and health checks** do not belong here. A `*/5` or `*/15` cron is a meter running unattended; a dedicated external monitor, many with free tiers, does this properly.
- **Rebuilding unchanged static content on a timer** — redeploying a site daily, for instance — burns runs for nothing. Deploy on push and keep `workflow_dispatch:` for manual rebuilds.
- **Timezone workarounds** that register two crons and gate one out still pay runner spin-up (checkout, toolchain setup) for the run that does nothing. Gate before any setup step, or arrange the schedule so only one cron exists.
- Genuinely periodic work, like a real nightly build, is legitimate — size its frequency to how often its inputs actually change.

Find every scheduled workflow in a repo with:

```bash
grep -rl "schedule:" .github/workflows/
```

## Failed and hung runs bill too

- A job dying at minute 9 of 10 still bills those 9 minutes. Sequence steps from cheap to expensive, with lint and typecheck ahead of the long build, so bad commits fail fast and cheaply.
- Give every job a `timeout-minutes:` so a hung step cannot consume the platform's 6-hour maximum.
- Flaky tests that trigger whole-workflow retries multiply spend. Fix the flake instead of rerunning around it.

## Measure, then fix, then measure again

Guessing which workflow is expensive wastes effort. Look at the numbers:

- **Billing view:** Settings → Billing shows the month's Actions minutes with a per-repository split.
- **Per-run timing API:** `/repos/{owner}/{repo}/actions/runs/{id}/timing` reports billable milliseconds broken out by OS multiplier.
- **Run volume API:** `/repos/{owner}/{repo}/actions/runs?created=>=YYYY-MM-DD` lets you count runs per workflow and inspect the triggering `event`. Far more runs than merges means double-firing or over-scheduling.

Attack the worst one or two offenders first; the cost distribution is almost always long-tailed.

## Review checklist

```
Audit:
- [ ] Every macOS/Windows job (10x/2x) justified, or relocated to Linux
- [ ] Every schedule: cron listed and confirmed worth running continuously
- [ ] Runs per workflow compared with merge frequency (excess implies double-fire or over-scheduling)

Triggers:
- [ ] push limited to gated branches such as [main]; pull_request covers pre-merge
- [ ] No commit built by both push and pull_request
- [ ] paths-ignore excludes documentation-only changes

Concurrency:
- [ ] CI workflows carry concurrency with cancel-in-progress
- [ ] Deploy/release workflows use separate groups and never cancel mid-run

Caching and speed:
- [ ] Dependencies cached on a lockfile key with restore-keys fallback
- [ ] Built-in setup-* caching used wherever it exists
- [ ] Lint/typecheck before the long build; timeout-minutes on every job
- [ ] macOS brew steps skip auto-update (HOMEBREW_NO_AUTO_UPDATE)

Matrix:
- [ ] Full matrix on main/nightly, reduced matrix on PRs
- [ ] Only supported versions, only necessary operating systems
```

## A note on the ffmpeg-skill repository

Its `.github/workflows/ci.yml` already follows the trigger rule: `push: branches: [main]` beside an unscoped `pull_request:` means no commit is built twice for one reason. There is no Python dependency installation to cache — standard library only — so the caching guidance barely applies.

One previously reported gap has since closed: `ci.yml` now declares a `concurrency:` block with `cancel-in-progress: true`, grouped per PR or ref, so a fresh push cancels the superseded run of the 3-OS matrix. The other gap remained open when checked at version 3.6.6: **no workflow sets `timeout-minutes:`**, leaving a hung `ffmpeg`, `choco`, or `brew` step to run until the platform's multi-hour default kills it. `release.yml` and `pages.yml` each use their own concurrency groups; the release workflow does not cancel in progress, and `pages.yml` is additionally dispatched by `release.yml` after each release because the version-bump commit carries `[skip ci]`.
