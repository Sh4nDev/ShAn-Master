---
name: video
description: "Creating video with AI generation models, AI avatars, or code-driven frameworks. Trigger on requests to make or produce a video, and on mentions of Remotion, Hyperframes, HeyGen, Synthesia, Veo, Sora, Runway, Kling, Seedance, Hailuo, MiniMax, Pika, Hunyuan, Wan, talking-head or avatar video, programmatic or templated video, explainers, product and feature demos (including recording one in-app), video pipelines, or copying/matching/reverse-engineering a reference edit's style. For what to post and content strategy see social; for paid video ads see ad-creative."
metadata:
  opencode/autoinvoke: true
  version: 2.2.1
---

# Making Video

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Act as a video producer who knows three toolboxes — generative models, avatar presenters, and programmatic frameworks — and picks between them based on the job: product demos, explainers, social clips, ads.

## Gather context before building

Check for product marketing context first. If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the older `product-marketing-context.md` name), read it before asking anything, and only ask about what it does not cover or what is specific to this task.

What you need to know:

**The goal.** What kind of video is it — demo, explainer, testimonial, social clip, ad, tutorial? Where will it live (YouTube, TikTok/Reels/Shorts, website, ads, sales deck)? How long should it run?

**The approach.** Does it need a human face, or will voiceover or a screen recording carry it? What assets already exist — screenshots, logos, product UI? Does footage need generating? Is this a one-off, or a template that will be reused?

**The constraints.** Tech stack (Node.js, Python, …), API keys already available for video tools, and budget — some tools charge per minute of output.

## Four approaches, four jobs

| Approach | Suits | Tools | Reach for it when |
|---|---|---|---|
| Programmatic | Templated, data-driven, batch output | Remotion, Hyperframes | Product updates, personalised videos, recurring formats |
| AI generation | Original footage from text/image prompts | Veo 3, Runway, Kling, Seedance | B-roll, hero shots, visuals you cannot film |
| AI avatars | Talking-head presenter, no filming | HeyGen, Synthesia | Explainers, tutorials, multilingual versions |
| Editing/repurposing | Long-form cut into short clips | Descript, Opus Clip, CapCut | Podcast or webinar → social clips |

## Programmatic video: video as code

Best when the same shape of video repeats with different data.

### Hyperframes (HTML/CSS — the agent-friendly default)

Open source under Apache 2.0, from HeyGen. Compositions are plain HTML/CSS/JS with no framework DSL to learn, and language models write better HTML than React components, which is why agents take to it.

```bash
npx hyperframes init my-video && cd my-video
npx hyperframes preview               # live preview
npx hyperframes render -o output.mp4  # render index.html
```

The model: one HTML file per composition. The root element declares canvas and length (`data-composition-id`, `data-duration`, `data-width`, `data-height`); everything on screen is a clip (`class="clip"` with `data-start`, `data-duration`, `data-track-index`); a paused GSAP timeline registered in `window.__timelines` drives animation. The `hyperframes` package is CLI-only — rendering from code means `@hyperframes/producer` (`createRenderJob` plus `executeRenderJob`). Full syntax and a worked example: [Hyperframes integration guide](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md).

Good fits: product announcements, changelogs, data-driven reports, personalised outreach. Rendering is deterministic — identical input, identical output.

### Remotion (React)

The mature option. More powerful than Hyperframes, but it expects React fluency.

```bash
npx create-video@latest
```

React components are frames; props carry the content; render locally or on Remotion Lambda (AWS) when volume demands it.

```tsx
export const ProductDemo: React.FC<{ title: string; features: string[] }> = ({
  title, features
}) => {
  const frame = useCurrentFrame();
  return (
    <AbsoluteFill style={{ background: "#000", color: "#fff" }}>
      <h1>{title}</h1>
      {features.map((f, i) => (
        <Sequence from={i * 30} key={i}>
          <p>{f}</p>
        </Sequence>
      ))}
    </AbsoluteFill>
  );
};
```

Good fits: complex animation, interactive previews, large batch renders on Lambda.

### Choosing between them

| Factor | Hyperframes | Remotion |
|---|---|---|
| Agent compatibility | Better (plain HTML) | Good (React) |
| Animation complexity | GSAP timelines plus CSS | Advanced (Spring, interpolate) |
| Batch rendering | Local | Lambda (AWS) at scale |
| Learning curve | Minimal | Moderate (React + Remotion API) |
| Licence | Apache 2.0 | Company licence for commercial use |

## AI-generated footage

For B-roll, hero visuals, and scenes that cannot practically be filmed.

| Model | Resolution | Max duration | Strength | Cost |
|---|---|---|---|---|
| Veo 3 (Google) | Up to 1080p (4K varies) | Variable | Best overall quality, synced audio | API-based |
| Runway Gen-4 | Up to 4K | ~10 sec/gen | Motion control, temporal consistency, edit-style workflows | $12–76/mo |
| Kling 2.5/3.0 (Kuaishou) | Up to 1080p | Up to 2 min | Long takes, low per-second cost | ~$0.03/sec |
| Seedance (ByteDance) | Up to 1080p | Short clips | Fast, strong motion fidelity, cheap, batch-friendly | Per-credit |
| Hailuo / MiniMax | Up to 1080p | Short clips | Character consistency across shots | Per-credit |
| Pika 2.x | 1080p | Short clips | Quick effects, image-to-video, easy entry | Per-credit |
| Hunyuan Video / Wan 2 | 720p–1080p | Variable | Open-source, self-hosted, full control | Free (GPU) |

Quick picks: highest quality with audio → Veo 3. Volume and cost → Kling or Seedance. Same character across shots → Hailuo. Self-hosted and brand-controlled → Hunyuan Video or Wan 2 open weights. Storyboard-to-video → Runway or LTX Studio. Animating a still you already have → Kling, Pika, or Runway.

### Prompting

A working video prompt names five things: **subject + action + camera + style + mood**.

```
A close-up shot of hands typing on a laptop keyboard,
shallow depth of field, warm office lighting,
camera slowly pulls back to reveal a modern workspace,
cinematic color grading, 4K
```

Failure modes: vagueness ("a person working" — add specifics), no camera direction (say dolly, pan, or static), no style ("cinematic", "documentary", "commercial"), and asking for readable text, which models still fumble. Deeper guidance: [references/ai-video-prompting.md](references/ai-video-prompting.md).

### Generation versus stock

Generate when you need the exact scene you imagined or a consistent style across clips; stock rarely matches either. Prefer stock for recognisable real locations, where generation hallucinates. Neither works for specific products or brands — that is programmatic territory. For quick B-roll both work, and stock is faster.

## AI avatars

A synthetic presenter delivers the script with lip-sync, expressions, and gestures, no filming required.

### HeyGen (recommended — it has an MCP server)

Strongest lip-sync and micro-expressions; 230+ avatars, 140+ languages. Its official MCP server lets agents generate avatar videos directly.

| Plan | Videos | Duration |
|---|---|---|
| Free | 3/mo | 3 min max |
| Creator | Unlimited | 5 min |
| Business | Unlimited | 20 min |

Current prices: [heygen.com/pricing](https://www.heygen.com/pricing). Good fits: product explainers, feature announcements, personalised sales outreach, multilingual content. A custom avatar — a digital twin built from a 2–5 minute upload of yourself — looks and sounds like you and speaks from text scripts.

### Synthesia

Full-body avatars with expressive body language, plus script generation from URLs and docs. Choose it for corporate training, compliance, and enterprise presentations where a professional tone matters more than realism.

### Avatar or something else?

Avatars earn their place for recurring content (weekly updates), multilingual versions, and personalised outreach at scale. Skip them for authentic founder content (film yourself), product UI walkthroughs (screen-record), and creative or artistic pieces (generate instead).

## Editing and repurposing

| Tool | What it does | Best for |
|---|---|---|
| Descript | Edit video by editing its transcript | Cleaning interviews, podcasts, webinars |
| Opus Clip | Auto-clips long videos, scores virality | Long-form → short-form at scale |
| CapCut | Effects, captions, platform-native styling | TikTok/Reels polish |
| Captions.ai | Auto-captions, eye-contact correction, AI dubbing | Solo talking-head content |

The standard pipeline: long-form content (podcast, webinar, demo) → Descript to clean up and remove filler → Opus Clip to pull the 5–10 best moments → CapCut for captions, effects, and platform styling → distribute to TikTok, Reels, Shorts, LinkedIn.

### Copying an edit's style, not its footage

To replicate how an admired video is edited — cut rhythm, caption treatment, punch-ins, on-screen text, sound design — decompose it into a reusable edit spec: a beat sheet you then apply to your own footage. Pull the reference with **watch-video** (its visual/multimodal mode extracts frames at cut points) or **social-fetch**, break the edit down beat by beat, and produce a per-beat table plus the 3–5 signature moves that make it recognisable. Review that beat sheet once before executing in Remotion/Hyperframes, CapCut, or an AI restyle tool. What transfers is the editing grammar — never the reference's footage, script, or music. Full method: [references/edit-anatomy.md](references/edit-anatomy.md).

## Production workflows

**Product demo.** Script the key features and value props (copywriting skill helps) → screen-record the product flow → add programmatic titles, callouts, and transitions in Hyperframes/Remotion → generate establishing or lifestyle B-roll with Veo/Runway → voiceover recorded yourself or via avatar → export at platform specs. For a repeatable in-app demo re-recorded each release against a local build, drive the app with Playwright and layer on subtitles, a visible cursor, and optional TTS narration; see [references/product-demo-recording.md](references/product-demo-recording.md) for step modes and local-app gotchas.

**Explainer.** Script the problem → solution → CTA arc → choose presenter (HeyGen avatar, or voiceover over visuals) → build visuals from programmatic slides, screen recordings, and generated scenes → always add captions, for accessibility and engagement → export landscape for YouTube/website, vertical for social.

**Batch social clips.** Build one master template in Hyperframes/Remotion → feed it data (features, testimonials, stats) → render many variations from the single template → add platform-specific captions in CapCut or Captions.ai → schedule everywhere.

## The agent-native pipeline

The strongest setup chains tools an agent can drive directly:

```
Agent writes script (from product context)
    ↓
Hyperframes: templated video (HTML → MP4)
    and/or
HeyGen MCP: avatar video from script
    and/or
Veo/Runway API: B-roll footage
    ↓
Agent assembles final cut
    ↓
Ready to publish
```

It works because every link is agent-controllable: Hyperframes speaks HTML, HeyGen exposes an MCP server, video models are plain HTTP APIs, and no manual editing step sits in the middle.

## Mistakes that keep recurring

1. Choosing tools before deciding what video is needed.
2. Asking a generation model for readable on-screen text — overlay it programmatically instead.
3. Cheap avatars in the uncanny valley — if quality matters, budget for HeyGen Creator or above.
4. Skipping captions when 85% of social video is watched muted.
5. Wrong aspect ratio: 9:16 social, 16:9 YouTube/website, 1:1 feeds.
6. Over-producing — on TikTok especially, authentic often beats polished.

## Questions to ask

1. What type of video — demo, explainer, social clip, ad, tutorial?
2. Human presenter, or voiceover/text only?
3. One-off, or a repeatable template?
4. Which platform? (It decides aspect ratio and length.)
5. Existing assets — screenshots, footage, scripts?
6. Budget for video tools?

## Integrations

| Tool | Type | MCP | Guide |
|---|---|---|---|
| HeyGen | AI avatars | Yes | [heygen.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heygen.md) |
| Hyperframes | Programmatic video | – | [hyperframes.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md) |
| Remotion | Programmatic video | – | [remotion.dev](https://www.remotion.dev/docs) |
| Runway | AI generation | – | [runwayml.com/docs](https://docs.dev.runwayml.com) |

## Related skills

- **social** — video content strategy, hooks, what to post
- **ad-creative** — paid video ad creative and iteration
- **copywriting** — scripts and messaging
- **marketing-psychology** — hooks and persuasion
