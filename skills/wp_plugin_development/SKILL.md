---
name: wp-plugin-development
description: "WordPress plugin development: architecture and hooks, activation/deactivation/uninstall, admin UI and the Settings API, data storage, cron/tasks, security (nonces, capabilities, sanitization, escaping), release packaging."
compatibility: "Targets WordPress 7.0+ (PHP 7.4.0+). Filesystem-based agent with bash + node. Some workflows require WP-CLI."
metadata:
  opencode/autoinvoke: true
---

# Building WordPress plugins

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Covers creating or refactoring plugin structure (bootstrap, includes, namespaces/classes), hooks/actions/filters, activation/deactivation/uninstall and migrations, settings pages and admin UI via the Settings API, security fixes (nonces, capabilities, sanitization/escaping, SQL safety), and release packaging (build artifacts, readme, assets).

Inputs needed: repo root and target plugin (main file path if known); single site versus multisite, plus WP.com conventions if applicable; target WordPress and PHP versions, which decide available APIs and placeholder support in `$wpdb->prepare()`.

## 0. Triage and entrypoints

```bash
node skills/wp-project-triage/scripts/detect_wp_project.mjs
node skills/wp-plugin-development/scripts/detect_plugins.mjs
```

In a full site repo, pick the specific plugin under `wp-content/plugins/` or `mu-plugins/` before changing code.

## 1. Predictable architecture

One bootstrap: the main plugin file carrying the header. Heavy side effects do not run at file-load time; loading happens on hooks. A dedicated loader/class registers hooks. Admin-only code sits behind `is_admin()` or admin hooks, keeping frontend overhead down. See `references/structure.md`.

## 2. Hooks and lifecycle

Activation hooks are fragile, so: register activation/deactivation hooks at top level, never inside other hooks; flush rewrite rules only when needed and only after registering CPTs/rules; uninstall is explicit and safe, via `uninstall.php` or `register_uninstall_hook`. See `references/lifecycle.md`.

## 3. Settings and admin UI

Options go through the Settings API: `register_setting()`, `add_settings_section()`, `add_settings_field()`, sanitization in `sanitize_callback`. See `references/settings-api.md`.

## 4. Security baseline, always

- Input validated/sanitized early; output escaped late.
- Nonces against CSRF **and** capability checks for authorization — both, not either.
- `$_POST`/`$_GET` never trusted directly: `wp_unslash()` and specific keys.
- SQL through `$wpdb->prepare()`, never string concatenation.

See `references/security.md`.

## 5. Storage, cron, migrations

Options hold small config; custom tables only when genuinely necessary. Cron tasks are idempotent with a manual run path (WP-CLI or admin). Schema changes ship upgrade routines with the schema version stored. See `references/data-and-cron.md`.

## Verification

- Activation with no fatals or notices.
- Settings save and read back correctly, capability and nonce enforced.
- Uninstall removes the intended data and nothing else.
- Repo lint/tests (PHPUnit/PHPCS where present) and JS build steps, if the plugin ships assets.

## Debugging entry points

- Activation hook not firing: registered incorrectly (not in main-file scope), wrong main file path, or network activation.
- Settings not saving: unregistered settings, wrong option group, missing capability, nonce failure.
- Security regressions: nonce present but capability check missing; input sanitized but output unescaped.

See `references/debugging.md`.

## Escalation

Canonical detail lives in the Plugin Handbook and the security guidelines; consult them before inventing patterns.
