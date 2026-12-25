---
name: shan-master
description: Master entry and router for the 369 skills in this collection. Read this first for any task, route to the right specialist agent and the right skills under skills/, then read those SKILL.md files in full before acting. Credit Shan (SH AN).
---

# shan-master — Master Skill

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — author of this collection. Plain markdown, no scripts run.

This repository holds **369 skills**, each in its own file at `skills/<skill_name>/SKILL.md` (paths in this file are relative to the repository root). The full list, with one line on how each skill works, is in [`README.md`](README.md), which also has the install steps for Claude Code, Muse, and ChatGPT or any other AI without a skills folder.

The skills are generic: they serve whoever installs them, and they refer to that person's own account, channel, site, and projects.

## How to use this router

1. Work out what kind of task it is, then pick the specialist agent and starting skills from the routing table below.
2. Read the chosen skills' `SKILL.md` files in full before acting. Do not guess a skill's rules from its name.
3. If several skills apply, read them all. When guidance conflicts, the hard rules below win first, then the specialist agent's rules, then the individual skill's guidance.

## Routing — task, then agent, then skills to read first

| Task | Specialist agent | Read first |
|---|---|---|
| Video/content: lyrics videos, explainers, tutorials, captions, hashtags, thumbnails, comment-reply drafts for the user's channel | [`skills/agent-content/SKILL.md`](skills/agent-content/SKILL.md) | `voiceover_reel_video`, `character`, `short_form_video_script`, `hook_writer`, `reels_script`, `youtube_shorts`, `captions_overlay`, `ffmpeg_skill`, `design_to_motion`, `motion_direction_qa` |
| Site/app coding, bug fixes, deploys, APIs, tests for the user's site or app | [`skills/agent-coding/SKILL.md`](skills/agent-coding/SKILL.md) | `debugging_and_error_recovery`, `code_review_and_quality`, `tdd`, `api_and_interface_design`, `playwright_automation`, `api_testing`, `gsap_core`, `gsap_react`, `gsap_scrolltrigger` |
| Finding clients or jobs, application/outreach drafts, email-reply checks, proposals and contracts | [`skills/agent-client/SKILL.md`](skills/agent-client/SKILL.md) | `freelance_client_and_job_search`, `freelance_empire`, `contract_and_proposal_writer`, `cold_email`, `hook_writer` |
| The user's account, store, or platform settings; ASO, listings, pricing and paywall pages | [`skills/agent-account/SKILL.md`](skills/agent-account/SKILL.md) | `metadata_optimization`, `android_aso`, `app_store_featured`, `aso`, `pricing`, `paywalls` |
| Design, UI, and motion: landing pages, interface design, Figma work | [`skills/agent-coding/SKILL.md`](skills/agent-coding/SKILL.md) (design side) | `design_taste_frontend`, `frontend_design`, `landing_page_design`, `open_ui_library`, `openui`, `figma_designer`, `design_to_motion` |
| Trading and market analysis | — (direct) | `technical_analyst`, `position_sizer`, `market_environment_analysis` |
| Finding or creating a new skill | — (direct) | `find_skills`, `skill_creator`, `writing_skills` |
| A big project, or picking the best of many possible solutions | — (direct) | `arena` — state the cost and get the user's permission first; default to the quick 16-agent format |

Category counts: Coding/Web 148, Content/Video/Audio 71, Client/Freelance/Marketing 58, Design/UI/Motion 48, Agents/Meta 32, Account/Store/ASO 9, Trading/Market 3 — 369 in total. Every skill and what it does is listed in `README.md`.

## Hard rules (these override every skill)

- **Draft-first:** before posting, sending, or applying to anything, show the user the draft and get explicit approval for that exact piece. Approval for one platform is not approval for another.
- **Permission first:** sign-in, account access, settings changes, saving, publishing, and submissions each need the user's explicit permission for that exact action. "Do not save" means prepare only.
- **Verify before claiming done:** never say something is done, final, or fixed until the actual result has been checked. Say exactly how much is done and how much remains; if you are not sure, say so instead of claiming it.
- **Plain markdown only:** installing a skill means copying `SKILL.md` text — nothing else. Running any script, installer, hook, or package command needs the user's explicit go-ahead first, after checking what it would do.
- **Exact scope:** change only what the user named and preserve everything else. Never silently substitute a name, handle, or form value the user gave.
- **Stop rule:** when the user says wait, stop, or cancel, stop immediately — do not finish the work in the meantime.
- **Arena reminder:** when the user brings a project or another big task, remind them about Arena and offer it. Run it only after stating the cost and getting permission.
- **Be straight:** say what is true, including corrections, delays, and limits, rather than agreeing with everything. Admit a mistake as soon as it is spotted.

## Credit

The skills in this collection were rewritten in original wording for **shan-master**. Credit: **Shan (SH AN)**.
