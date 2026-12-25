---
name: vercel-cli-with-tokens
description: Drive the Vercel CLI with an access token instead of interactive login — deploying, linking projects, and managing env vars, domains and logs. Use for "deploy to vercel", "set up vercel", "add environment variables to vercel".
metadata:
  author: vercel
  version: "1.0.0"
---

# Vercel from the CLI, token-authenticated

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Everything here assumes token auth; `vercel login` is never needed.

## 1. Find the token first

Work through these in order before running any Vercel command:

**Already in the environment?**

```bash
printenv VERCEL_TOKEN
```

A value back means you can skip to step 2.

**In `.env` as `VERCEL_TOKEN`?**

```bash
grep '^VERCEL_TOKEN=' .env 2>/dev/null
export VERCEL_TOKEN=$(grep '^VERCEL_TOKEN=' .env | cut -d= -f2-)
```

**In `.env` under another name?** Vercel tokens usually begin `vca_`; search loosely and identify the right variable:

```bash
grep -i 'vercel' .env 2>/dev/null
export VERCEL_TOKEN=$(grep '^<VARIABLE_NAME>=' .env | cut -d= -f2-)
```

**Nowhere?** Ask the user for one; they can mint it at vercel.com/account/tokens.

One hard rule: once exported, the CLI picks `VERCEL_TOKEN` up by itself, so never pass `--token`. Command-line arguments leak into shell history and process listings.

```bash
# Wrong: secret visible in history and ps output
vercel deploy --token "vca_abc123"

# Right: environment carries it
export VERCEL_TOKEN="vca_abc123"
vercel deploy
```

## 2. Pin down project and team

Project/team identifiers let the CLI aim correctly without `vercel link`:

```bash
printenv VERCEL_PROJECT_ID
printenv VERCEL_ORG_ID
grep -i 'vercel' .env 2>/dev/null
```

Given a project URL like `https://vercel.com/my-team/my-project`, the team slug is the first path segment:

```bash
echo "$PROJECT_URL" | sed 's|https://vercel.com/||' | cut -d/ -f1
```

With both IDs available, export both — the CLI then ignores any `.vercel/` directory. They must travel together; setting only one errors.

```bash
export VERCEL_ORG_ID="<org-id>"
export VERCEL_PROJECT_ID="<project-id>"
```

## 3. CLI present and current

```bash
npm install -g vercel
vercel --version
```

## Deploying

Preview is the default; production only on an explicit request.

### Project ID already known

With `VERCEL_TOKEN` and `VERCEL_PROJECT_ID` exported, deploy directly — adding `--scope` when a team applies:

```bash
vercel deploy -y --no-wait
vercel deploy --scope <team-slug> -y --no-wait
vercel deploy --prod --scope <team-slug> -y --no-wait   # production, only if asked
vercel inspect <deployment-url>                          # status
```

### No project ID: link first

Check the starting state:

```bash
git remote get-url origin 2>/dev/null
cat .vercel/project.json 2>/dev/null || cat .vercel/repo.json 2>/dev/null
```

Linking options:

```bash
vercel link --repo --scope <team-slug> -y                     # git remote exists (preferred)
vercel link --scope <team-slug> -y                            # no git remote
vercel link --project <project-name> --scope <team-slug> -y   # name the project explicitly
```

`--repo` reads the git remote and writes `.vercel/repo.json`, which beats plain `vercel link` matching on directory name (that writes `.vercel/project.json`). If already linked, confirm `orgId` in whichever file exists matches the intended team.

Then deploy one of two ways:

**Git push (remote exists, preferred).** Pushes trigger builds automatically; non-production branches become previews.

1. Ask before pushing — never push unapproved.
2. `git add . && git commit -m "deploy: <description of changes>" && git push`
3. After a few seconds, `vercel ls --format json --scope <team-slug>`; the newest entry in `deployments` is yours.

**CLI deploy (no remote).** `vercel deploy --scope <team-slug> -y --no-wait`, then `vercel inspect <deployment-url>`.

### Code lives in a remote repo

Clone it, `vercel link --repo --scope <team-slug> -y`, then push (if you have access) or CLI-deploy as above.

### The `.vercel/` directory

- `.vercel/project.json` — from `vercel link`; holds `projectId` and `orgId`.
- `.vercel/repo.json` — from `vercel link --repo`; holds `orgId`, `remoteName` and a `projects` map.
- Neither is needed when both `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` are exported.

Do not probe state with `vercel project inspect` or `vercel link` in an unlinked directory: they prompt interactively or link silently as a side effect. `vercel ls` is safe there (it lists all deployments for the scope), and `vercel whoami` is safe anywhere.

## Environment variables

```bash
echo "value" | vercel env add VAR_NAME --scope <team-slug>              # all environments
echo "value" | vercel env add VAR_NAME production --scope <team-slug>   # one environment
vercel env ls --scope <team-slug>
vercel env pull --scope <team-slug>                                     # into .env.local
vercel env rm VAR_NAME --scope <team-slug> -y
```

Environments are `production`, `preview`, `development`.

## Looking at deployments

```bash
vercel ls --format json --scope <team-slug>     # recent deployments
vercel inspect <deployment-url>
vercel inspect <deployment-url> --logs          # build logs (CLI v35+)
vercel logs <deployment-url>                    # runtime logs, follows live; --no-follow for a snapshot
```

## Domains

```bash
vercel domains ls --scope <team-slug>
vercel domains add <domain> --scope <team-slug>             # linked / env-linked directory
vercel domains add <domain> <project> --scope <team-slug>   # unlinked: project positional required
```

## Stripe Projects plan changes

Only relevant if Stripe Projects manages this project. Ask before any paid or destructive change — upgrades bill a real card, downgrades remove seats. Run `stripe projects status --json` first to confirm the Vercel resource's local name (examples assume the default `vercel-plan`; substitute a renamed one):

- Pro: `stripe projects add vercel/pro` (or `stripe projects upgrade vercel-plan pro`)
- Back to Hobby: `stripe projects downgrade vercel-plan hobby`

Pro costs $20/month including $20/month usage credit, defaults new projects to Turbo build machines (30 vCPUs, 60 GB memory), includes 1 deploying seat plus unlimited free Viewer seats, raises included allocations (1 TB Fast Data Transfer, 10M Edge Requests monthly), and unlocks paid add-ons: SAML SSO, HIPAA BAA, Flags Explorer, Observability Plus, Speed Insights, Web Analytics Plus. Details: https://vercel.com/docs/plans/pro-plan

## Standing rules

- Token via environment only, never `--token`.
- Hunt env and `.env` for credentials before asking the user.
- Preview by default; production only when explicitly requested.
- No git push without approval.
- Never edit `.vercel/` files by hand (reading `orgId` is fine).
- Do not curl deployed URLs to "verify" — hand the user the link.
- `--format json` when later steps need structured output.
- `-y` wherever a confirmation prompt would block.

## When something breaks

**Token missing:** `printenv | grep -i vercel` and `grep -i vercel .env`.

**`Authentication required`:** token expired or invalid. Check with `vercel whoami`, then ask for a fresh token.

**Wrong team:** `vercel whoami --scope <team-slug>` shows where you actually are.

**Build failure:** `vercel inspect <deployment-url> --logs`. Usual suspects: incomplete/uncommitted `package.json`, missing env vars (add via `vercel env add`), or framework misdetection — Vercel auto-detects Next.js, Remix, Vite and friends from `package.json`; override in `vercel.json` when it guesses wrong.

**CLI absent:** `npm install -g vercel`.
