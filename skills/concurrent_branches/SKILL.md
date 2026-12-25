---
name: concurrent-branches
description: Resolving conflicts and merges when several branches are open against one repo at once — the hotspot files every change must touch (registry manifests, a single version field, shared tool config, one aggregated test module, tracked build output), union versus recompute versus rebuild as three distinct correct resolutions, generated artifacts that must never be merged, non-deterministic serialisation making every branch conflict, renumbered identifiers git cannot show you, and why a clean auto-merge is not a passing test. Use when rebasing or merging a long-lived branch, resolving conflict markers, reviewing a merge commit, deciding what a repo commits versus generates, or setting up a repo for parallel contributions.
---

# Merging branches that ran in parallel

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

With several branches open against one repo, conflicts rarely land in
the code you were thinking about. They land in a small, predictable set
of **hotspot** files nearly every change touches: a registry manifest,
a version field, shared tool config, one aggregated test module, a
tracked build output.

Each hotspot has exactly one correct resolution, and the rules differ.
"Take ours" or "take theirs" is right for almost none of them. Worse,
getting one wrong is silent: the dropped entry, the collided version,
the stale bundle all merge green and surface later, found by someone
who cannot reproduce them.

## Find the hotspots before resolving anything

The files most commits touch are the files your branch will conflict on:

```bash
# the 15 files most commits touch — your hotspot list
git log --format= --name-only -n 200 | sort | uniq -c | sort -rn | head -15
```

Write each one's resolution rule into the contributing docs. Under
conflict pressure, with a stale branch and a red CI run, nobody
re-derives "the version field is recomputed, not merged" correctly.

## Additive registries: union, never choose

A manifest listing every component — plugin entries, module paths,
exported names, a feature list. Two branches each append an entry, and
the conflict spans both additions:

```jsonc
<<<<<<< HEAD
    "./components/exporter",
    "./components/importer"        // theirs, already merged to main
=======
    "./components/exporter",
    "./components/validator"       // yours
>>>>>>> feature/validator
```

Both sides are correct; neither substitutes for the other. Keep
**every** entry from both. Taking one side deletes a component still
fully present in the tree: code compiles, tests pass, and the component
is simply never registered or installed.

Only checking the registry against the filesystem catches that:

```bash
# every registered path exists
jq -r '.plugins[].components[]' manifest.json | while read -r p; do
  [ -e "${p#./}" ] || echo "registered but missing: $p"
done
# every component on disk is registered
for d in components/*/; do
  grep -q "\"./${d%/}\"" manifest.json || echo "present but unregistered: $d"
done
```

Run that as a repo test, not a merge-day ritual. It is the only thing
between a mis-resolved conflict and a component that quietly does not
ship.

## Single-value counters: recompute from the integration branch

A version field, a sequence number, a "latest migration" pointer. Both
branches bumped `2.17.0` to `2.18.0`, and both are wrong now, because a
third branch merged meanwhile and main sits at `2.18.0` too.

Union is meaningless here; picking a side reintroduces the collision.
**Recompute from the current integration branch**, not from either side
of the conflict — every change merged since you branched consumed one
increment:

```bash
git fetch origin main
git show origin/main:manifest.json | jq -r '.metadata.version'   # -> 2.18.0
# your branch takes 2.19.0, whatever it said before
```

Do this as the *last* step before pushing, not during the merge. If
another branch lands while you resolve, you redo one line.

## Generated artifacts: rebuild, never merge

A committed minified bundle, a built PDF, a compiled schema, a
checked-in snapshot. Git happily merges the text ones and forces a
binary choice on the rest — and **every** such result is wrong, because
a derived file's only correct content is whatever the merged sources
generate.

Resolve the sources, then regenerate:

```bash
git checkout --merge -- src/ ui/app.jsx   # resolve the real inputs first
make build                                 # regenerate the artifact
git add dist/bundle.js docs/handbook.pdf
```

Two things make this reviewable rather than a leap of faith:

- **Pin the generator version.** A pinned bundler or typesetter produces
  byte-identical output anywhere, so a reviewer can regenerate and
  `diff` to confirm the artifact matches the source. Unpinned, the
  artifact diff mixes your change with a tool upgrade, inseparably.
- **Confirm only the expected regions moved.** A rebuilt document
  reflows: a one-paragraph edit typically spreads across two or three
  consecutive pages. Raster-diff or `diff` the rebuilt artifact against
  one built from the base commit in the same environment, and state in
  the PR which regions changed and why. Anything else that moved is
  your merge, not your edit.

## Non-deterministic serialisation conflicts every branch

Write a tracked file by iterating a map, set or dict with unstable
order and the whole file rewrites on every run. Then every branch
conflicts on every line, diffs become unreviewable, and real conflicts
hide inside the churn.

Sort before writing:

```python
# BAD — map iteration order; rewritten differently every run
records = [to_record(k, v) for k, v in index.items()]

# GOOD — a stable key. ISO-8601 dates sort chronologically as plain
# strings, so no date parsing is needed for a deterministic file.
records = sorted((to_record(k, v) for k, v in index.items()), key=lambda r: r["date"])
```

This covers *any* code path rebuilding a committed file from an
unordered collection, including ones added later. One path forgetting
makes the file churny again.

## Shared tool config: base file plus your delta

`pyproject.toml`, `package.json`, lint config, a CI workflow — files
where your branch added three lines and four others added theirs.
Reconciling hunks by hand is where dev-dependency pins and tool
sections silently drop.

Take the integration branch's copy wholesale — it already carries
everything that landed while you were away — then re-add only your
branch's lines:

```bash
git checkout origin/main -- pyproject.toml
# re-add just your delta, then confirm nothing else moved
git diff origin/main -- pyproject.toml
```

That final `git diff` should show your addition and nothing else. A pin
reverting or a tool section vanishing means you took a side by
accident.

## Aggregated test modules: union, then check shadowing

Two branches append cases to one test file. Union them — but a union
can yield two tests sharing a name, and in Python and JavaScript the
later definition simply replaces the earlier. The file looks longer,
the suite count plausible, and one branch's case never runs.

```bash
grep -oE '^\s*(def test_[A-Za-z0-9_]+|it\(.[^,]*|test\(.[^,]*)' tests/test_thing.py \
  | sort | uniq -d
```

Production code suffers the same shape: two branches independently add
the same module-level helper, the resolution keeps both, and the second
shadows the first.

## Append identifiers; never renumber

Repos carrying stable identifiers cited from elsewhere — claim IDs in a
source ledger, migration numbers, fixture keys, snapshot names — break
in ways conflict markers cannot show. Renumbering `C7`-`C12` to make
room is a clean, conflict-free edit invalidating every citation of
those IDs in files your merge never touched.

New identifiers continue past the highest existing anywhere; never
reuse or renumber one. If two branches both claimed `C17`, renumber
**yours** and fix your own references — never the side already merged.

## A clean auto-merge verifies nothing

Branches editing distant regions of one large file merge cleanly yet
can be semantically wrong: one side depends on a helper the other
removed, both added equivalent logic under different names, or one
edit now sits inside a branch the other made unreachable.

After any non-trivial merge, confirm both sides survived by grepping
the merged tree for a distinctive string from each:

```bash
git grep -n "computes the retry budget"     # a phrase only their change added
git grep -n "REDACTION_PLACEHOLDER"         # a symbol only yours added
```

Present *and consistent*, not merely present. Then read the two regions
together.

## Match the integration style; rerun the real gate

```bash
git log --graph --oneline -20    # merge commits, or linear rebased history?
```

Follow whichever the history already uses. Then run the repo's actual
CI commands locally before pushing: **a resolved merge is code that has
never existed anywhere before**, and neither branch's CI run covered
it. Green on your branch plus green on main says nothing about their
union. See **reproducing-ci-locally** for deriving the commands the
runner actually uses.

## Checklist

- [ ] Hotspots identified from `git log --name-only` before branching
- [ ] Registry/manifest conflicts unioned; every entry from both sides
  kept
- [ ] Registry checked against the filesystem both ways, in CI
- [ ] Version/counter fields recomputed from `origin/main`, taken from
  neither side
- [ ] Generated artifacts rebuilt from merged sources, never merged as
  text or binary
- [ ] Generator version pinned, so reviewers can regenerate and diff
- [ ] Files serialised from maps/sets sorted by a stable key
- [ ] Shared tool config taken from base, delta re-applied, `git diff`
  showing only your lines
- [ ] Merged test modules checked for duplicate test names
- [ ] New shared identifiers appended; none reused or renumbered
- [ ] A distinctive string from each side found in the merged tree
- [ ] The repo's real CI gate run locally on the merged result before
  pushing

## Note for this repository (ffmpeg-skill)

This is exactly the pattern across the PR #28-#37 merge cascade for the
0.10.0 release: `CHANGELOG.md` was the hotspot nearly every PR touched,
and the correct resolution every time was "union both sides, never
choose one" — keep every bullet, verify no conflict markers remain.
`package.json`'s `version` field is the single-value-counter case:
recompute it once, after all merges land, rather than carrying it
through each individual merge.

## Learn more

- **reproducing-ci-locally** (also in this repo's `.claude/skills/`) —
  running the runner's real commands on the merged tree
