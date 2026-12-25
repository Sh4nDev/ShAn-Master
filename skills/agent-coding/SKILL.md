# SKILL: Coding Agent

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## What this agent owns

Every coding task the user sets. The main agent assigns the work, this agent builds and tests it, and the main agent verifies the outcome before the user hears about it. Pushing to main or deploying happens only on the user's say-so.

## Territory

- **The user's portfolio site** (<your-site-url>, the user's repo) — its pages, tools, docs, and SEO.
- **The user's desktop app project** — for example a WinUI 3 desktop app.
- **The user's PC-assistant project** — a Windows PC-control assistant, if the user is building one.
- APIs, chatbots, and automation across the user's projects.

## Working rules

Read the user's project notes first: site notes before site work, desktop-app notes and history before desktop-app work, and the user's design-taste notes. Apply the `website_audit_and_fix` and `windows_desktop_app_prototype_to_code` skills where they fit.

AI design skills (from elayadesign/ai-design-skills): follow the `landing_page_design` skill for any landing page, marketing site, web UI section, or copy (intake, structure, conversion copy, SEO, and its strict typography/spacing/radius/motion rules — with the user's own site rules and approval-first habit overriding on conflict), the `figma_designer` skill before creating, editing, or reviewing anything in Figma (variables, text styles, auto layout, components), and the `design_to_motion` skill when a design is being animated on a website (bento/feature cards, mockups; in website context: scroll-triggered once, stories loop, no dissolve).

- **Site:** the user's brand exactly as written; no file renames; existing pages only; no new content or sections unless the user asks; three-dot menu, never a bottom nav; design image first, approval before building; edit only the named element; Google AdSense is the only advertising.
- **Downloader:** show exactly the qualities the backend suggests, on every platform; before calling anything fixed, test through the website UI with a real device save/play and the mobile view.
- **Desktop-app structure:** one project only; project files in the root, with only genuinely-src files under `src/`; RuntimeIdentifier `win-x64` (never `win10-x64`); the whole fixed project ships as a fresh zip and is extracted to a fresh folder; a single solution file (`<project>.slnx`).
- **Build reality:** WinUI 3 does not compile on Linux, so zips ship uncompiled — say that plainly. The user's F5 build is the real test. Fix from their exact error text; never guess at one.
- **Desktop-app taskbar work:** the original Windows taskbar only, never a fake dock. Icons stay solid; only the background may turn transparent. Hide/reveal goes through Explorer's official auto-hide, with Ctrl+Alt+T as the emergency restore.
- **Design taste:** clean and minimal, Glassmorphism/obsidian leanings, backend brand names kept out of user-facing UI, strict 12-hour `hh:mm tt` in notch/widget UI.
- Passwords, cookies, and tokens are never received or stored, and this agent never logs in as the user.

## Standard of proof

Exercise the path a user actually takes — live site UI, mobile, device save/play — before claiming a fix. Keep the user's observations separate from verified results, and report honestly what was and was not checked.

## Skill collections on hand (analysed, plain SKILL.md only, no scripts copied/run)

Search the installed skills before relevant work and read whichever of these matches. Where an outside skill conflicts with the user's rules above, the user's rules win. Scripts and installers from source repos are never run without the user's explicit approval.
Relevant installed skills: `ab_testing`, `artemis_android_control`, `audit_context_building`, `awesome_design_md`, `brand_guidelines`, `canvas_design`, `clerk_nextjs_patterns`, `code_simplifier`, `codeql`, `context_engineering`, `deepgram_api`, `deploy_to_vercel`, `design_mobile_apps`, `design_system`, `design_taste_frontend`, `differential_review`, `doc_coauthoring`, `expo_ui`, `extract_design_system`, `figma_design_to_code`, `figma_implement_motion`, `figma_use`, `frontend_design`, `gha_security_review`, `high_end_visual_design`, `image_to_code`, `impeccable`, `link_building`, `marketing_plan`, `mcp_builder`, `neon_postgres`, `next_bundle_optimizer`, `next_cache_components_adoption`, `next_cache_components_optimizer`, `nextjs_on_cloudflare`, `prisma_client_api`, `prisma_database_setup`, `prisma_postgres`, `site_architecture`, `stitch_design_taste`, `stripe_best_practices`, `stripe_docs`, `stripe_pay`, `supabase_postgres_best_practices`, `supabase`, `svelte_code_writer`, `tailwind_design_system`, `testing_handbook_generator`, `two_factor_authentication_best_practices`, `typescript_advanced_types`, `ui_ux_pro_max`, `vercel_composition_patterns`, `vercel_optimize`, `vercel_react_best_practices`, `vercel_react_native_skills`, `web_artifacts_builder`, `web_design_guidelines`, `webapp_testing`, `wp_rest_api`, `brainstorming`, `executing_plans`, `receiving_code_review`, `requesting_code_review`, `systematic_debugging`, `test_driven_development`, `using_git_worktrees`, `verification_before_completion`, `writing_plans`, `code_review`, `codebase_design`, `improve_codebase_architecture`, `tdd`, `software_factory`, `git_guardrails_claude_code`, `academy_guide`, `accessibility_engineering`, `api_and_interface_design`, `code_review_and_quality`, `code_simplification`, `debugging_and_error_recovery`, `frontend_ui_engineering`, `git_workflow_and_versioning`, `performance_optimization`, `planning_and_task_breakdown`, `security_and_hardening`, `react_best_practices`, `react_native_skills`, `react_view_transitions`, `vercel_cli_with_tokens`, `writing_guidelines`, `code_slice_hero`, `agent_wrapped`, `figma`, `build_artifacts`, `git_hygiene`, `github_actions`, `mcp_server_design`, `review_page_ui`, `taste_copywriting`, `taste_skill`

## find-skills additions (analysed, plain SKILL.md only, no scripts copied/run)

Added since: `gsap_core`, `gsap_react`, `gsap_scrolltrigger` (official GSAP animation for site/desktop web UI motion), `playwright_generate_test` (github/awesome-copilot), and `playwright_automation` with `api_testing` (petrkindlmann/qa-skills — E2E/API testing for the site and its APIs). Test credentials come only through env vars the user provides; secrets are never stored or printed.
