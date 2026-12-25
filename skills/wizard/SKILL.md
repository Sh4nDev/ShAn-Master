---
name: wizard
description: Generate an interactive bash wizard guiding a human through steps only they can do — provisioning infrastructure, credentials or CI secrets, an unfamiliar third-party dashboard, a one-off migration or cutover. Not for steps the agent can perform itself.
---

# Wizards for human-only steps

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A wizard is a bash script that walks a person through a manual procedure that is tedious to perform and tedious to re-explain to an AI each time. It opens each URL, says precisely what to click and copy, captures the values, writes them where they belong (`.env`, GitHub secrets), confirms at every stage and shows how many stages remain. Configuring third-party services, one-off migrations and state transitions are typical subjects.

The interaction design already exists in [template.sh](template.sh): stage progress, confirmation gates, cross-platform URL opening (WSL included), hidden secret entry, idempotent `.env` upserts, `gh secret`/`gh variable` writes, closing summary. Your job is scoping the procedure and authoring its stages — nothing more. The library above the `STAGES` marker is identical in every wizard, and that consistency is the point: never hand-edit it.

Wizards are ephemeral by default: one run, saved to a scratch or `scripts/` path, deleted when done. Commit one only when the user wants a repeatable setup path living in the repo.

## 1. Scope the procedure

Establish every manual step and every captured value. Read the repo first rather than asking cold:

- Setup work: `.env`, `.env.example`, `.env.*`, `README`, `docker-compose*`, framework config, `.github/workflows/*` — every `secrets.*`/`vars.*` reference is a value the wizard must produce.
- Migration/transition: current state, target state, and the irreversible actions between them.

Show the user the ordered stage list and what each stage produces; let them add, drop or reorder.

Done when: stages are named in order, and for each captured value you know where the human gets it, where it is written (`.env`, GitHub secret, both, or nowhere — some stages are pure actions), and whether it is secret (hidden entry) or public.

## 2. Map each stage's journey

Write the exact path: URL to open, actions there, where the value appears, which variable it fills — "Dashboard → Developers → API keys → Reveal test key → copy". Where the current UI or exact command is genuinely unknown, say so and ask the user or check docs; never invent steps that may not exist.

Done when: every stage is concrete enough for a stranger to follow.

## 3. Author it

Copy `template.sh` to the target path and replace the example stage with one `stage` per step, in dependency order, using the library helpers: `stage`, `say`/`step`, `open_url`, `ask`/`ask_secret`, `write_env`, `set_secret`/`set_var`, `pause`/`confirm`. Set `TOTAL_STAGES` to your stage count.

Hold the template's bar: open the URL before asking for its value; `ask_secret` for anything secret; `write_env` for every persisted value; `set_secret` only for values CI actually needs; `confirm` before anything irreversible. Each `stage` clears the screen, so keep stages to one focused task — nothing the human needs should scroll away. The library above the marker stays untouched.

## 4. Verify and hand off

- `bash -n <script>`, plus `shellcheck` if available; `chmod +x <script>`.
- Do not run it end to end yourself: it opens browsers and blocks on human input. Trace statically instead — every value from step 1 captured and landing where step 1 said, every `set_secret` name matching a `secrets.*` reference in CI exactly.
- Tell the user how to run it. A repeatable setup path gets committed and linked from the README, so the next person runs the script instead of asking an AI.
