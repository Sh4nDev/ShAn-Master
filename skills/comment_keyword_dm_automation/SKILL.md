# Comment Keyword DM Automation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## Pin down trigger, promise, and surfaces first

- Before comparing providers or changing anything, state the exact account, channel, keyword, message or link to send, follow condition, and post scope. One named post, every post, and a story reply are three different automations — echo the chosen scope in one short line.
- Name each surface in plain words before acting on it: the social account, the Page, the business portfolio, the developer app, the user's website. A shared word like "portfolio" or "app" does not make two surfaces the same place.
- Echo an ambiguous transcribed verb before acting. A word heard as "wait" can mean add the automation; acting on the stop reading when the user meant add (or the reverse) wastes the round, so confirm add, pause, or remove in one line whenever the sentence could carry either.
- Send exactly the link the user named, character for character. Never append a path, page, or tracking part to a main link they gave; a standing link stays the same on every post until they change it.
- Spell similar-sounding provider, product, and route names and confirm which is meant when transcription could have altered it. Keep the provider name attached to every feature and limit reported, so no limit floats between providers.
- Use an official or approved route and check platform rules. Do not promise the DM in a post or video until the automation is published and tested; flag plainly before posting if it is still inactive.

## Compare providers inside the real account

- Verify each candidate in the user's actual account and plan before recommending it: free-limit amount with unit and period, whether contacts or messages are counted, and whether the follow condition, specific-post selection, story triggers, and a public comment reply work on that plan — a comment reply can be a separate paid feature from the DM.
- Check connection requirements in the account too: professional account status, linked Page, Messenger availability, follower/audience minimums, app review, hosting, subscription, region limits. Check minimums before creating a provider account so signup does not end at a connection the account cannot make. A marketing-page feature is not evidence this account can use it.
- Treat self-hosting as its own cost and risk decision. Confirm app review, hosting cost and uptime, webhook reachability, permissions, and maintenance before calling it unlimited — no tool limit does not remove platform limits.
- Compare on the criteria the user asked about (features, limit, risk, follow condition), provider by provider. When they ask about another provider, answer for that one instead of repeating the previous list.
- Say plainly when a limit or feature is unverified, has changed, or differs between public page and account. Correct an earlier claim in one plain line rather than defending it.

## Set up with least privilege and exact scope

- Explain each approval, invite, and permission in one plain line before it appears — what it grants and why this step needs it — without internal vocabulary.
- Grant the least role that does the work, inside the approved scope. Never grant admin or advanced roles when a tester or limited role was agreed; ask before wider access.
- Verify an invite was actually sent and where it arrives before telling the user to accept it. If they cannot find it, open the exact page or hand them control there instead of repeating menu names.
- Typing, saving, publishing, and deleting are separate approvals. On "type only" or "do not save", type and hand control back unsaved; never close a browser the user is controlling.
- Keep a user-entered name exactly as entered, including a short form. If a form rejects it, stop and ask rather than expanding or replacing it; admit at once, plainly, if you already changed it.
- A "no" for a specific post or surface cancels work already queued or delegated for it, not only future work. Stop that work, verify nothing attached to the named post, and delete the attachment first if one was made.
- Stop before saving when the user reverses a name or setting they gave. If a save already happened, say so plainly, verify what the surface now shows, and let the user decide the correction.
- Do only the named work on the account: no following, liking, or messaging anyone, no adding links or content to unnamed surfaces.
- If something landed on the wrong surface, stop, name the exact addition, delete that first at the user's direction, and verify it is gone before continuing. Confirm the exact Page or asset before any irreversible deletion.
- Warn before disconnecting an account to work around a block, and verify reconnection in the same business or portfolio afterwards — a reconnect in the wrong portfolio fails later steps in unrelated-looking ways.
- Claim parallel work is running only when it actually is. Check real status before a progress line; one plain update at each stage boundary, no repeated filler.
- Stop when the user says wait or stop, including delegated browser work, and hold any result that completes anyway. Resume only on their direction, restating the exact surface and step.

## Test end to end before calling it active

- Keep states separate in every report: connected, draft created, published, tested, active. A connected account or saved draft is not a working automation.
- Test the real path where the platform allows: exact keyword on the intended post, follow and non-follow paths, message content and link arriving, any promised comment reply appearing, and a second post confirming scope. Check the usage counter moved as the provider counts it.
- Report a failed test by its exact blocker — unpublished flow, missing Page link, unaccepted invite, plan limit. Never present the automation as ready while part of the promised path is untested.
- Recheck at posting time when a post or video tells viewers to comment the keyword. If inactive, offer the explicit choice: fix it first, change the call to action, or post knowing the message will not arrive.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) — professional account, posts, and comments the automation attaches to.
- [Instagram Messages](/opt/hatch/connectors/instagram_messages/CONNECTOR.md) — checking DMs the automation should have sent.
- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) — linked Page and its posts where supported.
- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) — listing business portfolios, Pages, and professional accounts to choose between.
- Find others with `muse.connector_search` and related skills with `muse.skill_search`.
- If nothing fits, look for a maintained API or MCP server and set it up via [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Meta Business Suite](https://business.facebook.com/) — platform-native automation and account linking. Carry exact account, Page, keyword, and post scope into `browser.browse`; verify trigger, follow condition, and specific-post selection exist there before recommending it.
- [ManyChat](https://manychat.com/) — hosted comment automation. Carry exact account, keyword, message, and follow condition into `browser.browse`; verify plan-limit unit, follow-condition availability, and publish state in the user's account, not from pricing pages.
- [n8n](https://n8n.io/) — self-hosted workflow route. Carry trigger, message, and permission scope into `browser.browse`; verify app review, hosting, and webhook requirements before presenting it as the no-limit option.

## Alternatives for better results

- Prefer platform-native automation when it meets trigger, scope, and follow condition — it removes a third-party permission from the account.
- Use a pinned comment or description link while approval is pending, keeping the post's promise true meanwhile.
- Test on one post before widening to every post, containing any wrong message or limit surprise.
