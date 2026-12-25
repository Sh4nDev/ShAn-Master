---
name: changelog-video
description: Turn a weekly changelog .md into a finished branded changelog video — square 1080, roughly 45–60s, Annie voiceover, animated brand background, mock-UI visualisations, lowkey captions. Use it when the user hands over a changelog or digest markdown and wants the weekly video, or says "changelog video". Self-contained: fonts, background, lexicon and scripts ship inside the skill.
metadata:
  internal: true
---

# Changelog → Branded Video

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

<!-- skill-scripts: relative-ok, runs from the HyperFrames repo root -->

Input is a changelog .md — themes plus items, like the weekly HyperFrames digest. Output is a lint-clean, seam-gate-green HyperFrames project at `projects/active/weekly-changelog-<range>/`. Render only when asked.

**Load first, no exceptions:** `motion-doctrine` (plus `cut-the-curve`, `oversized-cursor` if a cursor appears, and `seam-craft`) and `captions-overlay`. This skill supplies the changelog pipeline; the doctrine supplies the motion law.

## The prime directive: show it, don't list it

Each theme gets an **animated mock of the real UI, or a faithful analog**, acting out how the experience changed — never text bullets. Route every theme and item through `references/visualization-registry.md` before scripting; the registry decides between ui-recreate, ui-analog, terminal and checklist. A text checklist is the last resort, kept for genuinely non-visual material such as reliability fix lists.

## Pipeline

### 0 · Bootstrap from this skill's own assets — non-negotiable

**Do this before writing any composition HTML. Skipping it reliably produces a video that resembles some earlier project instead of this skill's brand — the single most common way this skill goes off-brand.** The assets, fonts and scaffold are the skill; this file is only a router.

```bash
mkdir -p project/assets/fonts
cp <SKILL_DIR>/assets/fonts/*.woff2 project/assets/fonts/
cp <SKILL_DIR>/assets/bgm.mp3 project/bgm.mp3
ffmpeg -y -stream_loop 15 -i <SKILL_DIR>/assets/bg-pattern.mp4 -t <TOTAL> \
  -vf "scale=1080:1080,fps=30,eq=saturation=0.72,drawbox=c=black@0.5:t=fill" \
  -an -c:v libx264 -crf 20 -pix_fmt yuv420p project/assets/bg-pattern-<TOTAL>s.mp4
cp <SKILL_DIR>/examples/master-skeleton.html project/index.html
```

Then **read `references/build-spec.md` end to end** — not skimmed. It defines the brand tokens every scene inherits from the scaffold: TT Norms Pro, ABC Solar Display and TT Norms Mono; cream `#f5f6f4`; rationed green `#5ef17c`; glass cards with green-tinted borders; the kicker/sec-chip pill shape; a 32px caption rail at `top: 990`.

Only then start steps 1–6. Steps 1–4 (parse, route, script, voiceover) plan what goes into the scaffold; step 5 fills placeholders (`<RANGE>`, `<TOTAL>`, `<CUT_N>`, `<DUR_N>`, scene bodies) inside the already-copied `project/index.html`. You do not rewrite the scaffold's chrome, fonts, palette or layout shell.

Catch yourself reaching for a prior video's `index.html`, writing your own `@font-face` declarations, or designing a WebGL shader background instead of the encoded bg-pattern MP4 above? Stop. Delete the current `index.html` and restart from the master-skeleton copy. Rebuilding scene content on the right scaffold is cheaper than retrofitting brand into the wrong one.

### 1 · Parse and cut editorially

- Pull out the week range, headline stats (releases, commits), themes and items.
- **Budget 45–60s total:** title ≤2s, outro ≤3.5s, four themes at roughly 9–12s each.
- Per theme, one hero visualisation and at most three spoken items. Everything else survives only as the outro's "full digest" pointer. Cutting is the job: a 30-item changelog still yields ≤14 spoken beats.
- Order themes as a story — marquee feature, product surface, performance, reliability; the digest usually already reads that way.

### 2 · Route each theme to a visualisation

For every theme, choose the surface from `references/visualization-registry.md` and write one line: `theme → surface → the 2–4 sequenced actions the mock performs, each tied to a script phrase`. If no registry surface fits and no faithful analog exists, it becomes a checklist scene — do not invent fake UI for something that cannot be represented honestly.

### 3 · Script in two layers (spoken vs display)

Write **token lines** per `references/script-voice.md`: conversational register, every technical term carrying a `spoken` phonetic form from `references/lexicon.json` while `display` keeps standard spelling. Captions show `display`; the voiceover reads `spoken`. A term missing from the lexicon means stop, ask the user how it is pronounced, then add it. Save the result as `script-tokens.json` in the project.

### 4 · Voiceover — Annie (HeyGen, pinned)

```bash
# spoken-layer text only; words JSON = ground-truth timestamps of the SPOKEN text
# Repo-native path: the changelog-video skill runs from the hyperframes repo root,
# so it uses the tracked hyperframes-media TTS helper directly (no `npx hyperframes
# skills` install step). If you've copied the skill into another repo, swap in
# your own path to the media-use / hyperframes-media heygen-tts.mjs.
node skills/media-use/audio/scripts/heygen-tts.mjs ./vo-spoken.txt \
  -o voiceover.mp3 --words vo-words.json \
  --voice 330290724a1b470fb63153f34d4c0183   # Annie — lifelike (do not substitute)
```

This needs the `heygen` CLI ≥0.3.0 authenticated (`heygen auth login --oauth`). **Check the word timings before aligning.** Open the file `--words` wrote: its root must be a nonempty array of spoken words with `text` and numeric `start`/`end` in seconds; HeyGen also includes an `id`.

```json
[{ "id": "w0", "text": "This", "start": 0, "end": 0.3 }]
```

Valid timings go straight to alignment. Audio with missing or invalid timings goes through local Whisper instead; flatten its `segments[].words[]` into the same array, renaming `word` to `text`:

```bash
uvx --from openai-whisper whisper voiceover.mp3 \
  --model base.en --language en --word_timestamps True \
  --output_format json --output_dir . &&

node --input-type=module <<'JS'
import { readFileSync, writeFileSync } from "node:fs";
const { segments } = JSON.parse(readFileSync("voiceover.json", "utf8"));
const words = segments.flatMap(segment => segment.words).map(({ word, start, end }) => ({
  text: word.trim(), start, end
}));
if (!words.length || words.some(w => !w.text || !Number.isFinite(w.start) || !Number.isFinite(w.end))) {
  throw new Error("Whisper returned missing or invalid word timings");
}
writeFileSync("vo-words.json", JSON.stringify(words));
JS
```

Stop if either command fails. Once timings pass the check, align spoken timestamps to the display spelling in `script-tokens.json`:

```bash
node .claude/skills/changelog-video/scripts/align-captions.mjs \
  --tokens script-tokens.json --words vo-words.json --out captions.json
```

Resolve every `MISMATCH` before building. Whisper mishears names and TTS can split a lexicon entry into several words, so check spoken tokens against the recording and correct transcription errors before realigning. **The audio is the clock** — every beat uses word timings, and regenerating the voiceover means re-checking every seam.

### 5 · Build

Follow `references/build-spec.md` exactly: brand tokens and fonts (bundled in `<SKILL_DIR>/assets/`), the animated background encode, scene scaffold, chrome, caption rail, one rationed green moment per scene. Then the doctrine order: `ledger.json` (all ordinary seams cut-the-curve LEFT), seam-stamp, internal beats on voiceover words, seam-gate verify.

**Captions are not optional.** The master skeleton ships a caption-rail IIFE reading a `LINES` array; leaving it empty is a shipped bug, not a style choice. Populate it from `captions.json` before step 6, copying only the `lines` array into `LINES` and leaving the enclosing object out:

```javascript
// paste in place of "const LINES = /* … */ []" in the caption-rail IIFE:
const LINES = /* captions.json lines */ [
  { id: 0, end: 2.74, w: [["This", 0.0], ["week,", 0.30], …] },
  …
];
```

If `align-captions.mjs` was skipped or `LINES` is `[]`, step 6's frame check will fail — do not paper over it by removing `#cap-line` from the scaffold.

### 6 · Gates — all green before presenting

1. `node packages/cli/bin/hyperframes.mjs check --caption-zone "x0=0;y0=.90;x1=1;y1=1;severity=error;seek=.02,.06,.10,.14,.18,.22,.26,.30,.34,.38,.42,.46,.50,.54,.58,.62,.66,.70,.74,.78,.82,.86,.90,.94,.98"` (or the installed `hyperframes` CLI from the repo-local `skills/hyperframes-cli/` skill) — 0 errors. Keep dim text at ≥ .66 alpha. At every sampled frame, each scene text box's bottom edge sits at y ≤ 972 px across the full 1080 px width; imagery may extend behind the captions. Never reach for `npx hyperframes@latest` — the tracked repo-local CLI is the source of truth for the composition contract this skill produces against.
2. `seam-gate.mjs verify` — 0 fail.
3. Restart the preview server (it caches the bundle) and spot-check 3–4 beats via `await __player.seek(t)` on the raw comp page; it resolves async.
4. Do not render unless the user asks. After a requested render, verify MP4 frames (`ffmpeg -ss <t> … -frames:v 1`): captions present, background video not black, no tiny or frozen frames.
5. **Caption presence gate — hard fail.** Sample 3–4 frames across the voiceover's spoken window (say `t=3`, `t=15`, `t=30`, `t=42` for a 48s voiceover) and confirm the caption rail at `top: 990` renders visible text on each. Any spoken-interval frame without captions means the build ships uncaptioned: treat it as a red gate and re-check step 5's `LINES` population. This is exactly what went wrong on the Jul 13–20 v4 build.

## Project layout

```
projects/active/weekly-changelog-<range>/
├── index.html            # single-doc master (scenes as slides, stamped seams)
├── ledger.json           # vector ledger (seam-stamp input)
├── script-tokens.json    # two-layer script (source of truth for VO + captions)
├── vo-spoken.txt         # generated: spoken layer, one line
├── voiceover.mp3 + vo-words.json + captions.json
├── bgm.mp3               # copy from <SKILL_DIR>/assets/bgm.mp3 (the house track) unless the user supplies one
└── assets/fonts/ + assets/bg-pattern-<dur>s.mp4
```

## Anti-patterns

| Don't | Instead |
|---|---|
| Bullet-point slides for UI changes | Mock the surface acting out the change |
| Fake UI for un-representable items | An honest checklist scene |
| Plain "JSON"/"CLI" in the TTS text | Lexicon spoken forms; display stays standard |
| Phonetic spellings in captions | Captions always render the display layer |
| Guessing an unknown term's pronunciation | Ask, then grow the lexicon |
| Speaking every changelog item | ≤3 per theme; the digest link carries the rest |
| Green accents everywhere | One green moment per scene (#5ef17c) |
| Starting from a prior video's index.html | Step 0 — always copy `examples/master-skeleton.html` from this skill into `project/index.html` |
| Hand-crafted `@font-face` / WebGL shader / custom BGM | Step 0 — copy this skill's `assets/` verbatim; the assets are the brand |
| Delivering without CloudFront invalidation | After any S3 replace, run `aws cloudfront create-invalidation` on distribution `E2BSLVSZ7FG3U0` for the exact path — the CDN caches the old file otherwise |
| Shipping with the scaffold's `LINES` array empty | Step 4 must produce timed captions; in step 5 paste only the `lines` array into the caption rail; in step 6 gate 5 confirm captions on rendered frames for each scene before delivery |
| Missing timings, so skip captions and ship | Convert Whisper word timings as in step 4; captions are non-optional |
