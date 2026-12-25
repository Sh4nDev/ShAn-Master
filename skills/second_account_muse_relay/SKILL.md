# Second Account Muse Relay

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## Permission first, recipient exact

- This skill applies when the user asks you to hand work, a correction, or a question to their other Muse account — or to a specialist agent working under you — and to report back what it does.
- Where the user set a permission rule, each share needs their permission, even though the other account is also theirs. Permission for one task or one file does not carry to the next share.
- Before sending, name the recipient, the task, and what will be shared in one short line. Names and spellings are confirmed character for character, including which script a name must be written in, because a spoken name can arrive transcribed two ways.
- The user's words stay separate from your summary in every packet: quote only what they actually said, and label your context, plan, and judgement as yours.

## Every relay is a complete packet

- Full detail travels with every relay, never a short nudge: the goal, the locked specification, structure and naming rules, the quality bar, what is already built, and what must not change. Where the user has already directed full detail, or told you to send it, don't re-ask partial against full, or ask again for permission their direction already gave.
- Reported errors are pasted exactly as the user gave them — file, line, and code — with a note of which build they came from. A paraphrased error loses the detail the fix depends on.
- State the priority the user set, such as quality and smoothness over speed, and the test they will run. Asking the other Muse to hurry after the user said take time is a scope error.
- Corrections that belong together, such as structure plus errors, travel in one packet. Sending them one at a time restarts the build and mixes versions.
- Say what must come back and in what form — a whole archive, a status report, a token balance from that account. Questions only that account can answer go to that account, never guessed here.
- When work splits between you and the other Muse, name who builds which part. A superseding split cancels the other builder's duplicate part at once: one side owns the core, the other only the named client or talking part, with no second implementation growing beside it.
- Where one side builds against the other's service, the whole interface contract is included: endpoint, method, parameters, example request and response, error shape, and where the secret value is set by the user — never the secret value itself — so the receiving side builds without guessing or waiting.
- When corrections arrive faster than the user can test, superseded versions are marked do-not-test. Name the one latest version, what changed since the version they last saw, and which earlier faults remain untested, instead of presenting every intermediate archive as a fresh result.

## Honest reporting, both directions

- Sent, queued, held for review, failed, and replied are different states; keep them distinct. The user is never told the other Muse was informed until the send result confirms it, and a failed send is reported plainly with the retry you will make.
- Before answering whether a reply came, check the connection for one. Silence is not a reply, a queued message is not delivery, and the user shouldn't have to open the other account to learn the status.
- A claimed change is verified in the returned result before being reported done: a name said to be set, a structure said to be fixed, a version said to be locked — each checked in the actual reply or file listing.
- A stop, wait, or superseding instruction reaches the other Muse at once, and its stopping is confirmed. An "improve again" message replaces the earlier packet rather than queueing beside it.
- Returned files are inspected before presentation: archive listing, internal version, naming, and completeness against the packet. Anything missing a lock goes back for fixing instead of the fault being passed to the user.

## Available connectors

- `muse.connector_search` finds other connectors; `muse.skill_search` finds related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- One running packet per task, updated with each correction, so the other Muse always works from the latest locks instead of reconstructing them from scattered messages.
- A short status from the other Muse at each milestone the user cares about — started, build ready, awaiting test — instead of polling it with repeated hurry messages.
