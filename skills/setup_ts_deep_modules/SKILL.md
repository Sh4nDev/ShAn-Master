---
name: setup-ts-deep-modules
description: Set up dependency-cruiser in a TypeScript codebase so packages expose only their root files and keep everything in subfolders private. Invoke manually.
disable-model-invocation: true
---

# Deep Modules for TypeScript Packages

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The goal is a codebase where each package carries substantial behaviour yet presents a narrow face to the rest of the system. Files sitting directly at a package's root form that public face. Anything nested below the root belongs to the package alone. This procedure adds [dependency-cruiser](https://github.com/sverweij/dependency-cruiser), encodes the boundary as lint rules, and then demonstrates — with a deliberate violation — that the rules actually fire.

When you need the underlying vocabulary (depth, seam, interface, deep module), load the `codebase-design` skill and stay with its terms.

## The layout being enforced

```
src/packages/
  <name>/
    index.ts        ← public entry point; outsiders import this
    client.ts       ← a second entry point is perfectly normal
    lib/            ← private implementation; files here may import each other
    tests/          ← private too, because it is a subfolder
```

Notice that publicity comes from position, not from a special filename. Every root-level file is reachable from outside; no subfolder content is. The `lib/` + `tests/` pairing is a convention for consistency, but the rule does not name those folders — any subfolder is private, so inventing a new one never requires a config edit.

Four error-level rules carry the design:

1. **Boundary at the root.** From outside a package — whether app code or a sibling package — imports may land only on that package's root files.
2. **Freedom inside.** Within its own borders, a package's files reference one another without restriction.
3. **Tests go through the front door.** A file under `<pkg>/tests/` may use any package's entry points plus its own test fixtures, but may not reach into subfolder internals — including its own package's. Cross-package integration tests stay legal; deep imports do not.
4. **Acyclicity.** Dependency cycles are forbidden outright.

**Several small doors beat one big barrel.** Since every root file is public, prefer a handful of focused entry points (`index.ts`, `client.ts`, `server.ts`) over a single index that re-exports an entire subtree. Entry points should stay thin; the weight lives in subfolders.

Which packages are allowed to depend on which others is a separate layering question. The config leaves a commented placeholder for the repo to fill in later.

## Procedure

### 1. Survey the repo

- **Package manager:** `pnpm-lock.yaml` means pnpm, `yarn.lock` means yarn, `bun.lockb` means bun; otherwise assume npm. Every later command uses that manager (`pnpm`, `yarn`, `npm run`, `bunx`).
- **Packages root:** `src/packages` when a `src/` directory exists, otherwise plain `packages`. If the repo already follows some other obvious convention, confirm with the user before proceeding.
- **Pre-existing config:** look for `.dependency-cruiser.*`. If one is present, merge the four rules and options into it rather than replacing it, and report what you added.

**Checkpoint:** manager, root, and config status are all established.

### 2. Add the tool

Install `dependency-cruiser` as a devDependency using the detected manager.

**Checkpoint:** it appears under `devDependencies`.

### 3. Install the rules

Copy [`dependency-cruiser.config.cjs`](./dependency-cruiser.config.cjs) into the repo root under the name `.dependency-cruiser.cjs`, and set `PACKAGES_ROOT` to the root found in step 1. Because the rules key off path depth and ignore file extensions, nothing else needs tailoring.

**Checkpoint:** `.dependency-cruiser.cjs` exists, points at the right root, and contains all four forbidden rules.

### 4. Hook it into the normal checks

- Add a `lint:boundaries` script running `depcruise <packages-root>` (or `depcruise src`).
- Attach it to whatever umbrella command already runs typechecking (`check`, `ci`, `validate`, …) so boundaries are verified on every normal pass. Leave `tsconfig` alone and add no path aliases.
- With no umbrella script available, still add `lint:boundaries` and tell the user it belongs in CI.

**Checkpoint:** the boundary check runs alongside typecheck under one command.

### 5. Leave a worked example

Commit a starter package at `<packages-root>/example/` that future packages can copy:

- `index.ts` exports one function that delegates into an internal file, so the example visibly has depth rather than merely forwarding.
- `lib/impl.ts` holds that internal logic inside a subfolder, imported by `index.ts` and unreachable from outside.
- `tests/example.test.ts` imports only `../index` and asserts on the public function.

Tell the user the example is a template to copy or delete.

**Checkpoint:** the example works through its root entry point while `impl` stays hidden.

### 6. Prove enforcement

A boundary config that never fails is decoration. This step is the real completion test:

1. Run `lint:boundaries` — the clean example must pass.
2. Temporarily add a deep import to `tests/example.test.ts`, e.g. `import { thing } from "../lib/impl"`, and rerun — it must now fail with `tests-through-entrypoints`.
3. Remove the deep import and run a third time — back to passing.

**Checkpoint:** you have personally seen pass → fail → pass. If step 2 passes, the wiring is wrong; fix it before finishing. A report of 0 modules cruised usually means dependency-cruiser cannot parse the project's TypeScript version; `npx depcruise --info` lists the supported range.

### 7. Write the convention down

Place a `README.md` inside the packages folder itself (`<packages-root>/README.md`), beside the code it governs. Cover the `src/packages/<name>/` layout, the rule "import only through root-level entry points", and how to run `lint:boundaries`. Say plainly that barrel files are discouraged in favour of several small entry points. A copy-me snippet plus one short paragraph per rule is enough.

Then leave a pointer where agents will find it: one line in `CLAUDE.md` if present, else `AGENTS.md`, creating `AGENTS.md` when neither exists — for example, `Packages are deep modules: see [src/packages/README.md](./src/packages/README.md) before adding or importing one.` That pointer is what stops the next agent from tripping over the boundary blind.

**Checkpoint:** the packages README exists and warns against barrels, and the agent-instructions file links to it.

## Implementation notes

- The `$1` back-references in the config (dependency-cruiser's group matching) are the mechanism that lets a package reach its own internals while outsiders cannot. Do not flatten them into per-package rules.
- Public versus private is purely a matter of depth: root files are entry points, subfolder files are private. `lib/` and `tests/` are conventions, not hardcoded names, so a new subfolder needs no config change, and a new entry point is just a new root file.
- Packages form a single flat tier directly under the root. Internals may nest arbitrarily deep, but a package never contains another package.
- Keep the `.cjs` extension so `module.exports` keeps working in repos with `"type": "module"`.
