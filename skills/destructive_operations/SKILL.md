---
name: guarding-destructive-operations
description: Put hard preconditions in front of anything that deletes, overwrites, rewrites history, or turns a caller-supplied name into a file path — refuse rather than warn, guard before the first mutation, classify paths structurally instead of by string prefix, and treat name validation and resolved-path containment as two separate checks. Use for --rebuild/--reset/--purge commands, bulk deletes, history rewrites, rm -rf-shaped steps, and any argument-to-path code.
---

# Guarding Destructive Operations

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Some operations can't be undone: rewriting history onto an orphan branch, recursively deleting every tracked file, overwriting a stored artifact, a `DROP`/`purge` path. The code is usually short, and usually right — *for the setup its author pictured*. The failure is almost never the deletion itself; it's that nothing verified the target actually was what the author imagined.

Two failure shapes keep recurring, and both yield to the same fix:

- **Blast radius** — correct only in a dedicated, single-purpose target; catastrophic in a mixed one.
- **Boundary escape** — a caller-supplied name joined onto a base directory lands outside it.

## Refuse outright: no warning, no override flag

When a destructive operation finds its precondition violated, it should error out and change nothing. Warnings get ignored, and a `--force` escape hatch quietly converts the guard into documentation.

```go
// This rebuild does `checkout --orphan` then `rm -rf --ignore-unmatch .`,
// keeping only the state files it rewrites. Fine in a dedicated mirror repo
// whose ONLY tracked content is `.state/`. Run it where source code also
// lives and the new branch loses that source code.
func (e *Engine) rebuild() error {
    if err := e.ensureDedicatedRepo(); err != nil {
        return err   // nothing mutated yet
    }
    ...
}
```

Why no override is the honest design: there is no real situation where the operator wants this command to delete unrelated tracked files. If such a situation ever appears, it deserves its own differently-named command, not a boolean bolted onto this one.

## The guard goes before the first mutation

"Refuses" only means something if the refusal happens before anything changed. Walk the function and find the *first* statement with an effect — often it isn't the obvious deletion. Clearing in-memory state, checking out a branch, and read-then-rewriting the very files you're preserving all count.

```go
// Safe ordering:
//   1. reject detached HEAD / ambiguous state
//   2. ensureDedicatedRepo()          <-- guard here; nothing mutated yet
//   3. read the state files to preserve
//   4. CheckoutOrphan()
//   5. RemoveAllTrackedFiles()
//   6. ClearAllProgressCounts()
```

Step 3 doesn't mutate, but it's where the "what to preserve" snapshot is taken, so a guard placed after it has already committed you to a shape. Put the guard at step 2 and a rejected run leaves the working tree byte-identical.

Ambiguous state gets refused too: a history rewrite that assumes a named branch should reject detached HEAD up front instead of silently recreating the wrong ref.

## Classify paths structurally, never by bare prefix

The guard must answer "is every tracked path inside the directory this command owns?" A `HasPrefix`/`startswith` test on the bare directory name answers a different question — and passes every test you'd naturally write.

```go
// Bad — `.state-backup/notes.md` and `.stateful.txt` both pass, so a repo
// full of unrelated content sails through the guard and gets deleted.
func owned(path string) bool {
    return strings.HasPrefix(path, ".state")
}

// Good — the directory itself, or genuinely underneath it.
func owned(path string) bool {
    return path == ".state" || strings.HasPrefix(path, ".state/")
}
```

Python equivalent: `Path(p) == base or base in Path(p).parents`, not `p.startswith(str(base))`. Whenever paths are compared as strings, ask what a sibling with a longer name does to the check.

## Name validation and containment are two checks, not one

When a public argument picks a file — a baseline name, template id, report slug — run both checks, in this order:

```python
NAME_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._-]*$")

def _validate_name(name: str) -> str:
    if ".." in name or not NAME_RE.match(name):
        raise ValueError(f"invalid name: {name!r}")
    return name

def _resolve(name: str, base: Path) -> Path:
    candidate = (base / f"{_validate_name(name)}.json").resolve()
    if not candidate.is_relative_to(base.resolve()):
        raise ValueError(f"name escapes {base}: {name!r}")
    return candidate
```

The containment half is **not** redundant with the regex. The regex blocks `..` segments and absolute paths; only `resolve()` plus containment blocks a *symlink inside the directory pointing out of it* — a name matching `^[A-Za-z0-9]` throughout can still resolve anywhere. Route every entry point through both checks: loader, saver, and any path-building helper a public method calls directly. One unrouted helper reopens the whole hole.

Skip this and an implicit suffix (`name + ".json"`) combined with an absolute-path argument reads any file on disk ending in that suffix.

## The preview can't see a guard on the destructive path

If the real run hits the guard but `--dry-run` short-circuits before it, the preview cheerfully describes an operation the real run will refuse. That's defensible — the destructive path is the one that must be safe — but say so explicitly:

- The preview will show a full rebuild in a repo where rebuilding is forbidden; only the real invocation errors.
- Anything meant to warn the operator *earlier* belongs in the preview stage or the CLI argument-validation layer, duplicated on purpose rather than moved.

State which you chose in the PR description; from the diff alone, a reviewer can't tell whether the dry-run gap is intentional.

## Check what the caller does with your refusal

Tighter validation only helps if the new error reaches somebody. A broad `except Exception` a couple of frames up converts a hard refusal into an ordinary result:

```python
try:
    features = self._load(baseline)
except Exception as e:                       # pre-existing; catches your ValueError
    return {"error": f"Analysis failed: {e}", "features": {}, "flags": {...}}
```

Often that's fine — an API boundary that never raises is a real contract, and the refusal surfaces as a normal error-shaped response instead of a protocol error. But verify it deliberately: if that shape is what callers see, the integration test should assert on `result["error"]`, not `pytest.raises`.

## Testing the guard

- **Mutate each half separately.** Neuter only the regex and confirm a `..` fixture fails; neuter only containment and confirm a *symlink* fixture fails. A single combined test passes with either half deleted and proves neither.
- **Write the sibling-name fixture explicitly.** A repo tracking `.state/data.json` passes even against `HasPrefix(path, ".state")`. The discriminating test tracks `.state-backup/old.json` and asserts refusal.
- **Assert nothing mutated on refusal** — branch unchanged, tracked file list unchanged, in-memory counters unchanged — not merely that an error came back. That unchanged-ness is the actual claim.
- **Old fixtures become the rejected shape.** Earlier tests for the destructive path were often built loosely (a repo tracking `app.txt` next to the state directory, because nothing cared). After the guard, such a test stops reaching the code it was written for and only exercises the refusal. Tighten those fixtures to the allowed shape and add the refusal case as a *new* test, or coverage of the destructive path silently evaporates.
- **Fail narrowly when testing recovery.** To make one specific operation fail, target it precisely; a blanket hook rejecting every operation of that kind aborts the run earlier than the path you meant to reach, and the test proves something else.

## Checklist

- [ ] Every irreversible operation states its precondition in code, not in a doc
- [ ] Violation returns an error — no `--force`, no warn-and-continue
- [ ] Guard runs before the first statement with an effect
- [ ] Ambiguous state (detached HEAD, missing target, multiple candidates) rejected up front
- [ ] Path/ownership classification is structural, never a bare string prefix
- [ ] Caller-supplied names are validated *and* resolved-path contained
- [ ] Every entry point routes through both checks, internal helpers included
- [ ] The dry-run/preview gap is intentional and stated
- [ ] Tests mutate each half of the guard independently
- [ ] Sibling-name (`x-backup/`) and symlink fixtures both exist
- [ ] Refusal tests assert the target is unchanged, not just that an error was raised

## Note for this repository (ffmpeg-skill)

Exposure here is far narrower than the examples: no `--rebuild`/`--purge`-shaped command, no history rewriting, and "keep originals" is already a stated design principle (`README.md` design principle #10: no tool overwrites its input; a test hashes every input after every run — see the input-hash checks in `tests/test_contract.py`). The nearest analogue is `-o`/output-path handling, since every tool takes a caller-supplied output path. Since 2.0.0, an existing output is refused before ffmpeg runs unless the caller passes `--overwrite` (`_common._check_existing_output()`, `kind: input`, reason `output_exists`); that refusal is the Python guard, not an ffmpeg option (`ffmpeg_base()` passes `-y` either way). With `--overwrite`, an existing output is written via a hidden sibling temp file that replaces it only on success (`_stage_existing_output()`); a brand-new output is written straight to its path, so a partial file can be visible there mid-run. (Before 2.0 every tool passed `-y` and replaced existing files silently, which is what this note used to report.) Because this is a local CLI invoked directly by a human or agent — not a server resolving untrusted network input against a base directory — the boundary-escape half is low-stakes here; the halves that matter are "refuse before the first mutation" and "the existing input-hash tests still prove nothing was touched".

Source: [wdm0006/python-skills](https://github.com/wdm0006/python-skills) (MIT).
