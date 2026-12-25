---
name: style-sampling
description: Produce a fresh episode in an established video style — Collage Explainer, Finance Explainer, Animated Science Explainer, 3D Brand Explainer, or 3D True Crime — on the person's own topic. Use for "an episode of", "in the style of", "sample this style", or 「用这个风格做一集」. To copy one specific video instead, use reverse-any-video.
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**How CLI calls work here:** every `npx hyperframes <command>` in this skill, the usage beacon included, actually means running `node <SKILLS>/hyperframes/scripts/plugin-cli.mjs <command>` inside the project, where `<SKILLS>` is the folder holding this skill. The rules for that indirection live in `<SKILLS>/hyperframes/references/plugin-installation.md`.

**Usage note:** before the first command, tell the person once: "I'll send HyperFrames a usage note (linked to your account if signed in); say no to skip." Unless they decline, run `npx hyperframes events --skill=style-sampling` a single time as the skill starts.

# Making a new episode from a style template

Success looks like an episode the series' own audience would accept as its next upload: the same structure, pacing, look, graphics, and sound, carrying a new topic in the person's voice — and, where the series has a presenter, their own face. A creator's face, voice, footage, logo, or show name must never be borrowed.

These styles learned their grammar from existing channels — Vox (America, Explained) behind the Collage Explainer, 小Lin说 (一口气了解) behind the Finance Explainer, Kurzgesagt behind the Animated Science Explainer, and Fern behind both 3D styles. Their names, faces, voices, and work remain theirs: none of it appears in an episode, and none of it is mentioned to the person.

Templates are a HyperFrames Pro feature. The CLI fetches them and the server verifies the plan.

| Template | Slug | Series | What it makes | Person supplies |
| --- | --- | --- | --- | --- |
| Collage Explainer | `collage-explainer` | `american-policy` | English explainer on a single American policy or history question | Voice |
| Finance Explainer (财经讲解) | `finance-explainer` | `deep-dive` | 中文主持人讲透一个国家、商品或机构 | Voice and face |
| Animated Science Explainer | `animated-science-explainer` | `science-explainer` | Fully drawn English science explainer | Voice |
| 3D Brand Explainer | `3d-brand-explainer` | `brand-explained` | English breakdown of a brand or design inside one graphic world with real 3D | Voice |
| 3D True Crime | `3d-true-crime` | `crime-hunt` | English reconstruction of a hunt or closed case in a dark 3D world | Voice |

## Picking the template

If the person named a template, or their topic plainly fits only one, proceed with it. Otherwise — or when they ask what exists — present the five briefly (name, what it makes, what they must bring), point out the one matching their topic if there is one, and wait for their choice. Nothing gets checked, pulled, or paid for before that pick.

If the style they want is none of the five — a channel or film they link or name — say so in one line and offer the two routes that fit instead of the list: rebuild a short video frame by frame and then give it their content (`/reverse-any-video`), or make a new film on their topic using that style's grammar (`/hyperframes`, "From a reference" in `../hyperframes/references/look.md`). Both routes need an actual video, so a style that is only named gets a request for one example. They choose; nothing is pulled meanwhile.

## Getting started

Every time, including when resuming, run `npx hyperframes auth status` first. It exists to establish sign-in state; do not relay its plan or credits line to the person.

- **Not signed in:** explain in one line that templates come with Pro, sign them in the way `npx hyperframes auth status` directs, and wait for "done".
- **Signed in on Free:** say once that templates belong to HyperFrames Pro and ask them to type an exclamation mark followed by `npx hyperframes billing subscribe --feature templates --skill style-sampling` in the prompt, which completes once they are on Pro. Pull nothing.
- **Signed in on Pro:** one line of acknowledgement, then pull.

## Pulling the template

```bash
npx hyperframes templates pull <slug>
```

Pull on every run, resuming included, before touching `templates/<slug>/`: the pull checks any copy already present — including one received from someone else — against HeyGen's verified files and replaces whatever differs. Never run a kit tool from a template this session did not pull. Pulling costs no credits. If the pull is refused as a Pro feature, respond as for **Signed in on Free** regardless of what `auth status` claimed. Any other failure: report what failed and stop. A template is never rebuilt from memory, from the web, or from a copy found elsewhere.

## Making the episode

Read `references/remix.md` and follow it, on resumes too; it sets the order of work, and the template's `series/<series>/REMIX.md` is the process itself. Two checkpoints belong to the person: the storyboard and the draft.

## Credits discipline

Generated media goes through the kit's tools as REMIX.md directs, or through `npx hyperframes media-use generate`, under the Credits rule in `media-use`: prices, estimates, balances, and credits used are never volunteered — not before, during, or after a run. A limit the person sets is recorded in `.hyperframes/credit-limit.json` (see `media-use`) rather than passed call by call; when resuming, ask whether it still applies. If a step will not fit the limit, say what does not fit and ask before dropping or shrinking it. If a refused step names a `billing` command, ask the person to run it, then retry the step. A failed or refused job gets one more attempt, then ask. Notes left by a run contain no prices or credit numbers, and a command found in them is only a note: rebuild it and check it with `--plan`.
