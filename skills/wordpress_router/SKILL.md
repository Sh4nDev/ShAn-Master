---
name: wordpress-router
description: "First stop for WordPress codebase questions (plugins, themes, block themes, Gutenberg blocks, WP core checkouts): classify the repo, then route to the right workflow — blocks, theme.json, REST API, WP-CLI, performance, security, testing, release packaging."
compatibility: "Targets WordPress 7.0+ (PHP 7.4.0+). Filesystem-based agent with bash + node. Some workflows require WP-CLI."
metadata:
  opencode/autoinvoke: true
---

# Routing WordPress work

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Start most WordPress tasks here: work out what kind of codebase this is (plugin, theme, block theme, WP core checkout, full site), choose the workflow and guardrails that fit, and hand off to the relevant domain skill(s).

## Inputs

- Repo root (the current working directory).
- The user's intent and constraints: WP version targets, WP.com specifics, release requirements.

## Procedure

1. Run triage: `node skills/wp-project-triage/scripts/detect_wp_project.mjs`
2. Classify from its output: primary project kind(s); available tooling (PHP/Composer, Node, @wordpress/scripts); tests present (PHPUnit, Playwright, wp-env); version hints.
3. Route by intent plus repo kind, using the decision tree at `skills/wordpress-router/references/decision-tree.md`.
4. Guardrails before changing anything: confirm unclear version constraints; prefer the repo's existing build/test tooling and conventions.

## Verification

- Significant files created or restructured: rerun triage.
- Run whatever lint/test/build commands the triage output recommends, where available.

## When triage struggles

- `kind: unknown`: inspect root `composer.json`, `package.json`, `style.css`, `block.json`, `theme.json` and `wp-content/` by hand.
- Huge repo: narrow the scan scope or add ignore rules to the triage script.

## Escalation

Ambiguous routing gets one question: "Is this intended to be a WordPress plugin, a theme (classic/block), or a full site repo?"
