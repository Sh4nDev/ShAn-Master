---
name: keeping-git-repos-clean
description: Prevent, detect, and clean up files that should never be committed — secrets (.env, API tokens, hardcoded credentials) and dev artifacts (build output, scratch databases, editor/OS files). Covers .gitignore (and why it doesn't untrack), git rm --cached, auditing tracked files, history scrubbing, and credential rotation. Use when a repo contains committed secrets or junk, when setting up a new repo's ignore rules, or when reviewing what a repo actually tracks.
---

# Keeping Git Repos Clean

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Two kinds of files keep ending up in repos: **secrets** and **dev artifacts**. Both are cheap to prevent and expensive to remove afterward, because git history is forever and public repos publish everything in them.

## The rule everyone forgets

**`.gitignore` does NOT untrack files that are already committed.** An ignore rule only stops *future untracked* files from being staged; anything git already tracks keeps being committed. This bites constantly: a `.env` listed in `.gitignore` but committed before the rule existed keeps shipping.

To stop tracking a file while keeping your local copy:

```bash
git rm --cached path/to/file        # untrack; working-tree copy stays
git rm -r --cached some/dir/        # directory version
echo "path/to/file" >> .gitignore   # ignore it so it doesn't return
git commit -m "Stop tracking <file>; add to .gitignore"
```

`--cached` is the flag that matters — plain `git rm` deletes the working copy too.

## Audit what the repo actually tracks

Don't trust `.gitignore` to tell you what's clean; read the index directly:

```bash
git ls-files | grep -iE '\.(env|pem|key|p12|profraw|log|bak|db|sqlite3?)$'
git ls-files | grep -iE '(^|/)(\.DS_Store|~\$|todo\.db|node_modules/|__pycache__/)'
git ls-files '*.db' '*.sqlite*'                 # scratch databases
git ls-files | xargs -I{} du -h {} | sort -rh | head   # surprisingly large tracked files
```

The usual suspects across real repos:

- **Secrets:** a `.env` holding a live token; hardcoded `AWS_*`/DB credentials in a settings module; `SECRET_KEY = "CHANGEME"` / `"foobar"` placeholders shipped to prod.
- **Build artifacts:** LaTeX `.aux/.toc/.log/.synctex.gz/.pdf`, LLVM `*.profraw`, compiled binaries, `htmlcov/`, `dist/`, `*.egg-info/`.
- **Scratch and personal artifacts:** `todo.db` and other tool-local SQLite scratch DBs, editor backups (`*.backup`, `*.bak`, `~$*.docx` Word lock files), stray `*.log`.
- **OS noise:** `.DS_Store`, `Thumbs.db`.

## Secrets need more than `git rm`

Deleting a secret from `HEAD` leaves it in history — `git log -p` and the introducing commit still expose it. Three things must happen, in order, and only the first actually protects you:

1. **Rotate the credential.** Any secret that ever touched a remote is compromised: issue a new token/key/password and revoke the old one. First, before anything else — the leaked value became public the moment it was pushed.
2. **Untrack going forward** — `git rm --cached`, a `.gitignore` entry, and a `.env.example` documenting the required vars with placeholder values only.
3. **Scrub history if required** (`git filter-repo --invert-paths --path .env`, or BFG) and force-push. That rewrites SHAs and disrupts collaborators, so it's normally a deliberate maintainer step after rotation, not an automated PR.

A PR doing (2) and (3) while skipping (1) offers false comfort: the value stays valid and lives on in clones and forks. Always call out rotation as the required human follow-up.

## "Committed" means "published"

In public repos — especially static sites deployed with `path: '.'`, where GitHub Pages uploads the entire repo — every tracked file is fetchable at a public URL. A scratch `todo.db` at a brochure site's root is served at `/todo.db`. Before committing to any public repo, assume anyone can download the file.

## Prevention: global ignore plus a secret scanner

Per-developer noise — editor files, OS files, tool scratch DBs like `todo.db` — belongs in a **global** ignore, not repeated in every project's `.gitignore`, so it never lands anywhere:

```bash
git config --global core.excludesFile ~/.gitignore_global
printf '%s\n' '.DS_Store' '*.swp' 'todo.db' '*.profraw' >> ~/.gitignore_global
```

Block secrets at commit time with a pre-commit hook, before they reach history:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks: [{id: gitleaks}]
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.5.0
    hooks: [{id: detect-secrets, args: ["--baseline", ".secrets.baseline"]}]
```

And a starter project `.gitignore`, committed to the repo:

```gitignore
# Secrets / local config
.env
.env.*
!.env.example
*.pem
*.key

# Python build/test artifacts
__pycache__/
*.py[cod]
build/
dist/
*.egg-info/
.coverage
htmlcov/
.pytest_cache/

# Scratch / OS / editor
*.db
*.sqlite
*.sqlite3
*.profraw
*.log
*.bak
*.backup
.DS_Store
~$*
```

## Verification can dirty the tree

Compilers, test runners, and asset pipelines often write into the checkout even when the command only meant to verify a change — unignored cache files, or a regenerated tracked distributable like a PDF or compiled CSS. A green command doesn't prove the working tree still holds only your change.

Bracket verification with status checks, and stage only reviewed paths:

```bash
git status --short
make test                         # or the project's real build command
git status --short
git diff -- path/you/changed
git add path/you/changed          # never sweep generated files in with git add -A
git diff --cached --check
git diff --cached --stat
```

When a tool necessarily produces noisy output, run it in a disposable copy of the checkout — a real build, with generated files kept away from the patch:

```bash
scratch_dir=$(mktemp -d)
rsync -a --exclude .git ./ "$scratch_dir/"
(cd "$scratch_dir" && make build)
```

Verification modified a tracked generated output that's intentionally out of scope? Restore **that exact path only, after reviewing its diff**:

```bash
git diff -- docs/manual.pdf
git restore -- docs/manual.pdf
```

Never clean up with a broad restore/reset — the checkout may contain someone else's work. And don't lean on `git stash` for untracked artifacts: ordinary stashes omit them, and even `--include-untracked` can collide with files regenerated before `stash pop`. Prevent or remove known generated paths explicitly instead.

## Checklist

```
Audit:
- [ ] `git ls-files` reviewed for secrets, build output, scratch DBs, OS files
- [ ] No live credentials in tracked source or .env
- [ ] No surprisingly large/binary tracked files

Remediate (if dirty):
- [ ] Secret rotated/revoked FIRST (history is public the moment it was pushed)
- [ ] `git rm --cached` + .gitignore entry for each offending file
- [ ] .env.example documents required vars with placeholder values only
- [ ] History scrub flagged as a maintainer follow-up if the secret is in history

Prevent:
- [ ] Project .gitignore covers secrets, build artifacts, OS/editor noise
- [ ] Global core.excludesFile catches per-developer scratch files
- [ ] gitleaks / detect-secrets pre-commit hook installed
- [ ] Verification bracketed by `git status --short`; only reviewed paths staged
```

For scanning source code for vulnerabilities and hardcoded-secret *patterns* — as opposed to what git tracks — use the `/security-review` skill already available in this session.

## Note for this repository (ffmpeg-skill)

`.gitignore` already covers `__pycache__/`, and `package.json`'s `"files"` list is the real publish gate — but this session hit exactly the "verification dirties the tree" case: running `python3 scripts/proxy.py` and the test suites locally created `__pycache__/*.pyc` files that surfaced in an `npm publish --dry-run` listing before being deleted. The concrete fix is the `git status --short` bracket-and-check habit above (or, cheaper here, re-running the dry-run after deleting stray `__pycache__/` directories). This repo holds no secrets or `.env`-shaped files — no cloud/API keys by design — so the credential-rotation half doesn't currently apply; the dev-artifact half is the one to watch.

Source: [wdm0006/python-skills](https://github.com/wdm0006/python-skills) (MIT).
