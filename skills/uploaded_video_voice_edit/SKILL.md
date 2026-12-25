# Editing Voices in an Uploaded Video

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## Pin down whose voice, and which edit

This skill applies when someone uploads a clip and asks for its voices or its format to change — one speaker muted, another kept, a voice swapped, or the frame fitted to a story or reel.

Voice language in an upload request describes the clip until the user says otherwise. "Mute the voice", "adjust the voice", "make it cuter" all point at the uploaded audio, not at your own speaking voice or persona. When a request could be read either way, confirm the referent in a single line before doing anything.

An uploaded character or voice is never an invitation to adopt it as your persona. Editing the clip is the job; taking on that avatar or voice yourself is a separate request needing its own explicit yes.

Before rendering, name every speaker in the clip and lock the decision per speaker. Keep, mute, lower, and replace are four different outcomes, and they apply voice by voice. Silencing the whole track when only one person was named is a failed edit — and so is keeping both voices when one was meant to go.

Inspect before promising. Report the clip's duration and dimensions, who speaks when, and whether voices overlap, because cleanly removing one speaker depends on separation the recording may or may not allow.

## Doing the audio work honestly

Name the separation method and its limits before rendering. Muting the stretches where one person talks, ducking by loudness, and true source separation produce noticeably different results. Where speech overlaps, expect either traces of the muted voice remaining or holes cut into the voice that stays.

Replacing a voice over a visible speaking face needs a warning first: the new voice will not match the lip movement. Offer keeping the original or muting instead, and only replace once the user accepts the mismatch.

Fit the format to the surface named, and state what changed — output dimensions, duration, any trim or crop. Check that faces and on-screen text survive inside the new frame rather than being sliced by a centre crop.

Listen to the entire edited file before showing it. Go through every segment where the muted speaker talked, every overlap, and the start and end of the kept voice. If a trace of the muted voice is still audible, say so plainly instead of claiming a clean removal.

Present the result as a draft for the user to hear and judge: which voice was kept, which was muted, the format and duration, and an invitation to flag any remaining trace. Nothing gets published until they approve the exact file and the exact destination.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) — publishing an approved edit to a Facebook surface the connector supports.
- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) — publishing an approved edit as a story or reel.
- `muse.connector_search` finds other connectors; `muse.skill_search` finds related skills.
- If nothing fits, look for a maintained API or MCP server on the web and set it up via [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## When the result could be better

If separating voices from the mixed audio leaves audible traces, ask for a clip where the speakers do not overlap, or for the separate voice track. And when the user is unsure which version they want, offer a fully muted cut alongside the one-speaker-muted cut, so they choose by listening rather than by description.
