# Website Audit, Fix, Tools, Redesign, Route Docs and Search

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## Test first, label the evidence

Use this whenever the user asks to open, strictly test, audit, fix, extend, redesign, push or deploy their own site or web app — including when they hand over a plan file listing changes.

- The live site gets tested before any plan is written. A plan built from reading code, guessing routes or repeating the user's report is not an audit, and the user can tell when no testing happened.
- Inventory what a visitor can actually reach first: navigation and overflow menus, every page and tool, signed-out and signed-in states, empty and error states. Note the account and viewport behind each check.
- Every finding carries an evidence label: reproduced by you (steps and result), reported by the user and not yet reproduced, or not tested. A user report or a code reading is never presented as a verified result.
- The user's own test link, screenshot and device result are evidence to reproduce from. When your desktop check disagrees with their phone, that gap is itself a finding — viewport, account, network or caching — not grounds to tell them it works.
- On long audits, checkpoint at each stage boundary: tested so far, still remaining, next step. He should not have to ask how far testing has got.
- The plan file is written only after the testing it summarises. Each item gives page/route, reproduction steps, viewport and account, evidence label, user-visible effect and proposed change. Untested areas stay listed as untested.

## Stages and names stay literal

- Audit, plan, fix, isolated build, integration, push, merge and deploy are separate stages. Permission for one is not permission for the next; stop where the user stopped and ask before crossing.
- A replacement they want built in isolation is proven standalone first; integration into its page or route needs its own permission.
- Before a long build, echo the scope in one short line: repository, branch, file or route, the service involved, and what will not change — especially when a name arrived by voice transcription.
- Similar-sounding names are different things until the user confirms spelling. A branch is not a banner; one downloader/extraction service is not another with a similar name; a route they spell character by character overrides your hearing.
- Architecture words are literal. Direct means that route/service directly, no fallback, no cache layer. Fallback means the old path stays behind the new one. Removing the old path means removing it, not leaving it quietly wired in.
- Push only to the branch named. "Main" means push to main and create no branch; asked how many branches exist, check and answer before creating or deleting any.
- Before deleting a file, name its full path, what replaces it, and how the replacement flow works end to end — and confirm that understanding when they ask which file, or how you are building it.
- Show exactly the options the backend returns: one suggested quality/format/choice means one shown, many means many, across every category and platform covered. Never hardcode a count that happened to work once.

## Redesign from an approved image, content unchanged

- New look requested: design image first, shown for approval, code afterwards. Image approval is the stage gate.
- Inventory the existing site before drawing: real names, headings, sections, navigation items, the photo and its existing image address, scroll structure. Carry those into the mockup; invent no name, section, label or substitute photo.
- A redesign improves the design of what exists. Content, section order and named navigation placement stay unless the user names a change; a page that scrolled through its sections keeps scrolling through the same sections.
- Fix one design and edit that same image each revision. Regenerating for a one-element change moves everything else; change only the named element (photo zoom, badge position, menu place) and verify the rest stayed put before showing it.
- Inspect the generated image yourself before sending: every word and name, photo identity and crop, any bottom bar or extra section they never asked for. Image generation adds plausible text and layout unprompted.
- Page-by-page staging means image and approval per page, build only the approved page, then stop for their look. Rename no file unless the build truly needs it and they agree.
- Compare the built page against the approved image element by element, not by resemblance: header spacing and solidity, menu count and names, badge placement against its ring/anchor, photo crop and centring, title text, section order. List every difference before calling it matched.
- An "improve what exists" preview starts from a screenshot of the real page and its current style values, matching the page they name as reference. Claiming only styling changed requires verifying layout, content and navigation in the preview are the existing ones.
- Removals apply at the scope named: preview and main code are two scopes; "both" means both. An image the user supplies goes exactly where they name it, never a generated substitute.

## New tools inside the existing structure

- Suggestions come as a short numbered set; when they prune by number, restate what each number was. Build only survivors, and state beforehand how many pages, routes and APIs the set needs.
- Follow the site's existing route/folder structure, and show that structure when they ask where a route lives. A new namespace beside the existing one is a scope change, not a detail.
- Each named input route (link, direct upload) is an alternative; only one is required. Test each alone, plus neither and both, through the live page and through the API another app will call.
- Place the tool where they name it in the existing navigation. Reuse the site's sign-in gate by adding the route to it rather than building a second mechanism; verify on the live site that signed-out visitors land on sign-in and signed-in visitors reach the tool.
- Documented APIs get response examples from real calls, for every platform/input type claimed, calling the API itself when they will use it from another app. Intermittent support is labelled intermittent, unsupported labelled unsupported — never settled by one test.
- An ambiguous transcribed term (a search term heard as a vehicle, a file type) gets confirmed in one short line before building for it.

## Route documentation from the route files

- Inventory the route files before writing docs: every route with method, parameters, request example and response, so coverage matches what the code exposes, not what earlier work remembers.
- Test each documented example against the live route; where example and live response disagree, fix the document. An example returning a different shape, or a send test failing from the docs page itself, is a fault in the document or its loader until proven otherwise.
- A new access gate must not break the site's own pages: test the docs loader, the site interface and every internal caller against it.
- Copy an exact gate value character for character — stylised letters, symbols, spacing — and return the exact error body and status the user specifies. Never record that value in memory, notes or the document. Test both the accepted value and a wrong one live.
- Features that learn or save input are exercised with ordinary test content: no agent or product name in test entries, normal conversation they approve, and results reported by type (saved vs failed), not one blanket verdict.

## Ads approval, SEO and indexing, honestly

- Read the actual rejection notice in the account before proposing fixes. A generic notice (program policies, low content, no specific cause) means saying the exact cause is unstated and labelling likely causes as your inference.
- Show the change list and get approval before changing any page for an approval fix, even when they said "fix it": each new page, its route with a link example, what stays unchanged (such as the homepage), where links to new pages will sit.
- Compliance/content pages they want previewed are previewed before building, checked against real site data (contact address, dates) — a preview with wrong details approves the wrong page.
- Never promise every provider condition is met or approval will follow. Name remaining risk plainly (a tool/downloader site can still be rejected for thin original content despite policy pages) and give review timing as an uncertain range.
- Explain a search verification tag before adding it, in one line: what it proves, which property and host it verifies, that visitors see no change. The approval card must not be the first explanation.
- Submitting a sitemap means listing its contents and exclusions unprompted: public canonical pages in, each excluded route named with its reason (e.g. a login-gated page a crawler cannot open), so omission reads as decision, not oversight.
- Check the canonical host before sitemap/indexing requests. If Search Console treats www as canonical and apex as duplicate (or the reverse), diagnose both hosts first; requests split across hosts verify nothing cleanly.
- Diagnose duplicate-canonical notices from the actual hosts: user-selected canonical, search-engine-selected canonical, last crawl date, canonical tag and sitemap host on every affected page, live status of apex and www.
- Before pushing redirect code, confirm the redirect host can route to the app. App config runs only when that host is attached to the deployment, and a www name under a platform-owned subdomain may be unattachable; verify attachment first and say plainly when a pushed redirect cannot fire.
- A correct canonical awaiting recrawl is not a fixed duplicate. Validate Fix and Request Indexing merely ask for a recheck; where the platform subdomain blocks attachment, a custom domain is the only host-level fix. Promise no result or date.
- Submitted, indexed and ranking are three states. A submitted sitemap plus indexing request does not put the site in search that day; indexing can take days, so give the query forms worth testing later and promise no position.

## Approvals explained, secrets out of chat

- Each approval is explained before it appears, in one plain line: what it allows, which repository/account/deployment it touches, what happens after. Internal words like "parent agent" stay out.
- When a fix needs a password, cookie, token or env var, give one clear secure path up front: exact variable or card name, the format the provider expects, the provider page where the user pastes it themselves — before they go looking for a way to send it to you.
- Never ask them to extract a cookie/token, log in as them to take one, or paste a secret into chat. A secret that arrives in chat anyway is not used; tell them plainly to sign out or rotate it and enter a fresh one directly in provider settings.
- Test accounts use secure password entry only: never ask for the password in chat, repeat it, or store it in memory/notes. Record only that the account exists and where its login is kept.

## Verify on the live user path

- Fixes are verified where the user will meet them: deployment finished, their live site open, the failing steps repeated through its interface. A passing API call, merged PR or successful build does not prove the page works.
- Download/file features are clicked through the site interface and the arriving file checked: right type and name on the device, opens or plays. A saved error page or data file is a failed download even on a success response.
- Every platform, input type and quality they named gets tested, not only the one that already worked, with results reported separately — intermittent failures and unsupported platforms included.
- Changed pages are checked at mobile, tablet and desktop widths: cut-off banners/ads, horizontal overflow, covered titles/buttons, controls that only fit at desktop width.
- True phone width and browser are different checks; say which width you actually verified. A narrow desktop window is not the phone view, and a fault seen before deployment finished proves nothing about the live page — confirm deployment, then retest before reporting fault or fix.
- Fixing an ad and removing an ad are different instructions. Fixing means verifying the ad fills, stays in its slot at mobile width and covers no title, content or button; a script in the page is not a working ad.
- "Remove ads and store them" means scripts out of live code into a clearly named stored file with a restore note, only the named ad network left, and any ads.txt/verification file checked at its live address after deployment.
- The finish is reported in the plan's evidence terms: verified live and how, still failing, still untested — with pushed, merged and deployed as separate facts.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) — repositories, files, branches, pull requests.
- [Vercel](/opt/hatch/connectors/vercel/CONNECTOR.md) — projects, deployments, env vars, domains, when the site deploys there.
- `muse.connector_search` finds other connectors; `muse.skill_search` finds related skills.
- Nothing fitting? Look for a maintained API or MCP server and set it up via [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When many platforms/pages fail at once, reproduce one failing case end to end, fix that path, then run the same check across the rest before claiming the feature works.
- Keep a running test matrix in the plan file — one row per page, platform or quality, with its evidence label — updated whenever a later check changes a result.
