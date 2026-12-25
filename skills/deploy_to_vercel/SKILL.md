---
name: deploy-to-vercel
description: Put an app or site on Vercel — preview by default, production only when asked. Covers linked projects, git-push deploys, CLI deploys, and no-auth fallbacks for sandboxes.
metadata:
  opencode/autoinvoke: true
  author: vercel
  version: "3.0.0"
---

# Deploying to Vercel

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Two rules govern everything below:

1. **Preview unless production is named.** A plain "deploy this" or "give me the link" means a preview deployment. Only pass `--prod` when the user says production/live explicitly.
2. **Steer toward the durable setup.** The end state worth aiming for is a project linked to Vercel whose deploys happen on git push. Whichever route you take today should leave the user closer to that, not further away.

## First: find out where things stand

Before choosing a route, collect four facts:

```bash
git remote get-url origin 2>/dev/null                       # is there a git remote?
cat .vercel/project.json 2>/dev/null || cat .vercel/repo.json 2>/dev/null   # already linked?
vercel whoami 2>/dev/null                                    # CLI installed + signed in?
vercel teams list --format json 2>/dev/null                  # which teams exist?
```

What the link files mean:

- `.vercel/project.json` comes from `vercel link` and holds `projectId` plus `orgId` — one directory tied to one project.
- `.vercel/repo.json` comes from `vercel link --repo` and holds `orgId`, `remoteName`, and a `projects` array mapping directories in the repo to project IDs.

Either file present = linked. When linked, the `orgId` inside already settles which team owns the deploy, so don't ask again.

**Careful in unlinked directories:** `vercel project inspect`, `vercel ls`, and `vercel link` are not safe probes there — they prompt interactively, and with `--yes` they quietly create a link as a side effect. `vercel whoami` is the one command that's harmless anywhere.

### Picking a team

When the account belongs to several teams and the project isn't linked yet, list the team slugs as bullets and ask which one should receive the deploy. The moment the user answers, move on — no second confirmation round. From then on, attach `--scope <team-slug>` to every CLI call (`deploy`, `link`, `inspect`, …):

```bash
vercel deploy [path] -y --no-wait --scope <team-slug>
```

One team only, or just a personal account? Skip the question and use it.

## Route A — linked, with a git remote: push

This is the healthy state; the git integration does the work.

1. **Get permission before pushing.** Pushing is never assumed:
   > This project is connected to Vercel through git. I can commit and push to trigger a deployment — shall I?
2. **Commit and push:**
   ```bash
   git add .
   git commit -m "deploy: <what changed>"
   git push
   ```
   Vercel builds from the push automatically. The production branch (normally `main`) produces a production deployment; any other branch produces a preview.
3. **Fetch the preview URL.** With an authenticated CLI:
   ```bash
   sleep 5
   vercel ls --format json
   ```
   Look at the newest entry in the `deployments` array; its `url` is the link to hand over. Without CLI auth, point the user at the Vercel dashboard or the commit status checks on their git host instead.

## Route B — linked, no git remote: deploy from the CLI

```bash
vercel deploy [path] -y --no-wait
```

`--no-wait` matters: the command returns the deployment URL right away rather than blocking for the whole build. Follow up with `vercel inspect <deployment-url>` to report build status. Production, only when explicitly requested:

```bash
vercel deploy [path] --prod -y --no-wait
```

## Route C — not linked, CLI authenticated: link, then deploy

This is the chance to set the user up properly.

1. Ask which team (bulleted slugs from the checks above); skip if there's only one.
2. Once chosen, announce and proceed — no extra confirmation:
   > Linking this project to <team name> on Vercel. That creates the Vercel project to deploy to and turns on automatic deploys for future git pushes.
3. Link the right way for the situation:
   - **Git remote present** → `vercel link --repo --scope <team-slug>`. This reads the remote URL and matches it against Vercel projects already deploying from that repo, writing `.vercel/repo.json`. Prefer it: plain `vercel link` guesses from the folder name and breaks whenever the local folder and the Vercel project are named differently.
   - **No remote** → `vercel link --scope <team-slug>`, which walks through picking or creating a project and writes `.vercel/project.json`.
4. Deploy by whichever route now applies: git push if there's a remote, otherwise `vercel deploy [path] -y --no-wait --scope <team-slug>` followed by `vercel inspect <url>`.

## Route D — CLI missing or signed out: install, sign in, link, deploy

1. Install if needed: `npm install -g vercel`
2. Sign in: `vercel login` — the user finishes auth in their browser. In a non-interactive environment where that can't happen, drop to the no-auth fallback below.
3. Ask for the team (bulleted slugs from `vercel teams list --format json`), skipping the question for a single team/personal account, and proceed as soon as it's answered.
4. Link with the team scope — `--repo` when a git remote exists, plain otherwise:
   ```bash
   vercel link --repo --scope <team-slug>   # git remote exists
   vercel link --scope <team-slug>          # no git remote
   ```
5. Deploy via git push or `vercel deploy -y --no-wait --scope <team-slug>` + `vercel inspect <url>`, as above.

## No-auth fallback — claude.ai sandbox

Last resort when the CLI can't be installed or authenticated inside the claude.ai sandbox. No credentials needed; you get back a **Preview URL** (the live site) and a **Claim URL** (to transfer it into the user's Vercel account).

```bash
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh [path]
```

`path` is a directory or a `.tgz` file; omitted, it means the current directory:

```bash
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh /path/to/project
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh /path/to/project.tgz
```

The script works out the framework from `package.json`, bundles the project while leaving out `node_modules`, `.git`, and `.env`, uploads it, and waits for the build. Report both links: "Your deployment is ready at [previewUrl]. Claim it at [claimUrl] to manage your deployment."

## No-auth fallback — Codex sandbox

Codex runs sandboxed by default, so try the CLI first and only fall back if auth isn't there.

1. Check for the CLI (no escalation needed for the check): `command -v vercel`
2. Installed? Try `vercel deploy [path] -y --no-wait`.
3. Missing, or it fails with "No existing credentials found"? Use the bundled script:
   ```bash
   skill_dir="<path-to-skill>"
   bash "$skill_dir/resources/deploy-codex.sh"                    # current directory
   bash "$skill_dir/resources/deploy-codex.sh" /path/to/project   # specific project
   bash "$skill_dir/resources/deploy-codex.sh" /path/to/project.tgz
   ```
   It detects the framework, packages, deploys, waits for the build, and returns JSON containing `previewUrl` and `claimUrl`. Give the user both.
4. Escalate network access (`sandbox_permissions=require_escalated`) only for the actual deploy command if the sandbox blocks it — never for the `command -v vercel` check.

## Which environment am I in?

- **Claude Code / terminal agents:** full shell access — ignore the `/mnt/skills/` path and drive the CLI directly. For the no-auth fallback, run the script from wherever the skill is installed, e.g. `bash ~/.claude/skills/deploy-to-vercel/resources/deploy.sh [path]`.
- **Sandboxed claude.ai:** `vercel login` and `git push` probably won't work; go straight to the claude.ai no-auth fallback.
- **Codex:** probe the CLI first, then the Codex fallback.

## Reporting back

The user always gets the deployment URL:

- **Git push:** from `vercel ls --format json`; if the CLI isn't authenticated, send them to the dashboard or commit status checks.
- **CLI deploy:** the URL `vercel deploy --no-wait` returned, plus build status from `vercel inspect <url>`.
- **No-auth fallback:** both URLs, e.g.
  ```
  Deployment successful!

  Preview URL: https://my-app-abc123.vercel.app
  Claim URL:   https://vercel.com/claim-deployment?code=...

  View your site at the Preview URL.
  To transfer this deployment to your Vercel account, visit the Claim URL.
  ```

Don't curl or fetch the deployed URL to "verify" it — just hand over the link.

## When it breaks

**Network egress blocked (claude.ai):** tell the user to open https://claude.ai/settings/capabilities, add `*.vercel.com` to the allowed domains, and retry.

**Sandbox network failures (Codex etc.):** timeouts, DNS errors, or connection resets mean rerunning the deploy with escalated permissions (`sandbox_permissions=require_escalated`). Ask first, in plain terms: "The deploy needs escalated network access to reach Vercel. I can rerun it with escalated permissions — want me to proceed?" Never escalate the initial CLI-availability check.

**CLI auth failure:** if `vercel login` or `vercel deploy` dies on authentication, switch to the no-auth script for whichever environment you're in.
