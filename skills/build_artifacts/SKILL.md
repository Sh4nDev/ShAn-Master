---
name: shipping-build-artifacts
description: Turning the build step into a genuine gate over what actually ships — build scripts that warn yet exit 0 when an input is missing, size checks with only a ceiling, hand-kept file lists drifting away from the entrypoints they must cover, committed bundles going stale when only source changes, GNU-only shell in release scripts aborting on the other OS, and checks run against the source tree rather than the artifact. Use when writing or reviewing a build/package script, a `dist/` copy step, a release workflow uploading a zip or installer, or a committed compiled asset.
---

# Making the build gate what ships

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Lint, type-checks and tests all run over the source tree. What users
install is a *different* set of bytes: assembled by a script most gates
never inspect, then uploaded by a workflow that trusts whatever the
script left behind. Every failure below ships a broken or stale
artifact under fully green CI.

## A warning plus exit 0 is not a gate

The pattern repeats everywhere: a declared input list, a copy loop, a
friendly warning when something is missing.

```js
for (const f of DIST_FILES) {
  if (!fs.existsSync(f)) {
    console.warn(`Warning: ${f} not found, skipping`);   // build "succeeds"
    continue;
  }
  fs.copyFileSync(f, path.join("dist", f));
}
```

Move one required file aside and the script prints a line nobody reads,
exits 0, and leaves a `dist/` without it. Nothing downstream notices:
tests ran against the source tree, and the release job zips `dist/`
onto a public release. The artifact cannot work at all — its entrypoint
imports a file that is not there — and users are the ones who find out.

```js
const missing = DIST_FILES.filter((f) => !fs.existsSync(f));
if (missing.length) {
  console.error(`Missing build inputs: ${missing.join(", ")}`);
  process.exit(1);
}
```

The rule: inside a build script, `warn` may only describe something the
artifact survives without. If you cannot say what still works when that
file is absent, it is an error and the process exits non-zero.

## Bound the size from both sides

A packaging check with only a ceiling — "fail if the zip exceeds
500 KB" — guards cost, not correctness. A build that silently dropped
half its files is *smaller*, so it passes the only check that exists.

```js
assert(bytes < 500 * 1024, "package too large");
assert(bytes > 20 * 1024, "package suspiciously small — inputs likely missing");
assert(entries.length === DIST_FILES.length, "package entry count mismatch");
```

Better yet, assert on contents instead of a proxy: list the archive's
entries and compare them with the set the entrypoints require.

## Derive the file list, or check it against the entrypoints

`DIST_FILES` — like a build backend's `only-include`, or a hand-written
`package_data` — is a *second* copy of "what this app consists of". The
first copy is the manifest, the entry HTML and the import graph. They
drift in one direction: someone adds `utils.js`, references it from the
popup, and forgets the copy list. The build stays green while the
feature is dead in the packaged app.

Either derive the list (bundle from the real entrypoints) or add a
check that every path referenced by the manifest and by
`<script src>` / `importScripts` exists in `dist/` after the build. A
hand-maintained allowlist with no such check is a bug scheduled for a
future commit.

The same applies wherever dependency or asset metadata is restated by
hand — a standalone launcher whose inline dependency header duplicates
the project manifest's `dependencies`, for example. When duplication is
unavoidable, add a test that normalises both lists and compares them,
so drift fails in CI instead of at a user's install.

## Committed outputs go stale in silence

When a compiled or minified bundle is committed and served directly,
*the bundle is the program* and its source is a comment until somebody
rebuilds. Editing only the source ships nothing; the page keeps serving
the previous bundle, and no test or linter says a word.

- Rebuild in CI and `diff` against the committed output; fail on drift.
- Pin the builder to an exact version — the diff means anything only if
  output is byte-deterministic.
- Confirm that determinism once across the environments people actually
  use (native toolchain versus container image), so the check also runs
  locally.

```bash
npx -y esbuild@0.24.2 src/app.jsx --jsx=transform --minify --outfile=/tmp/app.js
diff /tmp/app.js web/app.js
```

Rebuild and commit the output in the **same commit** as the source
change. A "rebuild bundles" follow-up means every commit in between
shipped code that does not match its source.

## Release scripts run on an OS you did not write them on

Build scripts are written on a developer machine and executed on the
runner. GNU-only tooling is the usual break, and `set -e` turns it into
a total abort on a line that merely reads a version number:

```bash
# Breaks under BSD grep (macOS): -P / lookbehind are GNU extensions.
VERSION=$(grep -Po '(?<=^version = ")[^"]+' pyproject.toml)
```

Read structured metadata with a parser rather than a regex, preferring
a runtime you already depend on:

```bash
VERSION=$(python -c 'import tomllib;print(tomllib.load(open("pyproject.toml","rb"))["project"]["version"])')
VERSION=$(jq -r .version package.json)
```

Then pin it with a test: the version the build script extracts must
equal the version declared in the project manifest. Without that, the
failure mode is a release tagged `v1.4.0` whose artifact reports
`1.3.2`, with nothing in the pipeline disagreeing.

## Verify, then publish — that order, that job

Attaching a file to a public release, pushing a tag, uploading to a
registry: these are the least reversible steps in the project.
Verification must sit between build and upload, inside the same job. A
separate green "test" job proves nothing about the artifact, because it
ran against the source tree.

Minimum ordering:

1. Build.
2. List every entry in the artifact and assert the entrypoints are
   present.
3. Install or load it **from a directory where the source tree is not
   on the load path**, and exercise one real symbol or command — not
   merely that a top-level name resolves.
4. Only then upload.

Step 3 is the one that gets skipped, and the only one separating "the
archive has files in it" from "the thing runs". Run it somewhere else
on disk, or it passes against the sources and proves nothing.

## Checklist

```
Build script:
- [ ] Missing declared input → non-zero exit, not a warning
- [ ] Size assertions have a floor as well as a ceiling
- [ ] File list derived, or checked against manifest/entry-HTML references
- [ ] Duplicated dependency metadata has a drift test
- [ ] No GNU-only flags (grep -P, sed -i'' semantics) in scripts CI also runs
- [ ] Version extracted with a parser, asserted equal to the declared version

Committed build outputs:
- [ ] CI rebuilds and diffs; drift fails
- [ ] Builder pinned exactly; output confirmed deterministic
- [ ] Output committed with the source change, not in a follow-up

Release:
- [ ] Artifact contents listed and asserted before upload
- [ ] Artifact installed/loaded from outside the repo and exercised
- [ ] Verification in the same job as the upload, before it
```

## Note for this repository (ffmpeg-skill)

Here, `package.json`'s `"files"` list plays the `DIST_FILES` role: it
must name exactly what ships (`bin/`, `scripts/`, `templates/`, `mcp/`,
the shipped `references/*.md` files one by one, `docs/contract.md`,
`SKILL.md`, `README.md`, `LICENSE`), and `.claude/` — this file
included — must NEVER appear in it. `npm publish --dry-run` is the
"list every entry and assert the entrypoints" step (step 2 above); run
it before every publish, watching for stray `__pycache__`/`.pyc` files
sneaking into the tarball from a local test run, which has genuinely
happened and was caught by exactly this check. The "install from
outside the repo and exercise a symbol" step is
`npm run release-check` (`tests/release_check.sh`): it packs the
tarball, installs from it into a temp HOME, and asks the installed copy
for its contract, its MCP tool list and `doctor`.
