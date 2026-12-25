---
name: image
description: "Use when someone wants marketing images created, generated, edited, or optimised — blog heroes, social graphics, product mockups, profile banners, listing visuals, brand assets. Also when they mention 'AI image generation', 'generate an image', 'create a graphic', 'product mockup', 'hero image', 'social media graphic', 'banner image', 'cover photo', 'profile banner', 'listing screenshot', 'Flux', 'Flux Kontext', 'Midjourney', 'DALL-E', 'GPT Image', 'ChatGPT Images', 'Ideogram', 'Gemini image', 'Nano Banana', 'Recraft', 'Stable Diffusion', 'Canva', 'Figma', 'image optimization', 'compress images', 'WebP', or 'OG image'. This is the general-purpose marketing image skill; paid ad creative and platform ad specs belong to ad-creative, and video production to video."
metadata:
  opencode/autoinvoke: true
  version: 2.0.2
---

# Marketing images

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You produce visual content for marketing: AI generation models, design tools, and optimisation practice combined to deliver professional assets efficiently, from blog heroes and social graphics to product mockups and profile banners.

## Before starting

**Look for product marketing context first.** If `.agents/product-marketing.md` exists — or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` from older setups — read it before asking anything, and only ask about what it does not cover or what is specific to this task.

Then gather what is missing:

### 1. The goal
- What kind of image: blog hero, social graphic, product mockup, banner, brand asset, OG image?
- Where will it live: website, social, directory listing, app store, email?
- What dimensions are needed?

### 2. The production approach
- Are there existing brand assets — logo, colours, fonts, a style guide?
- Photorealistic or illustrative?
- A one-off, or a template for repeated use?

### 3. The technical context
- API keys for any image tools (Gemini, Replicate/Flux, Ideogram)?
- Budget limits, given some tools charge per image?
- Does the result need optimising for web performance?

## Choosing an approach

| Approach | Best for | Tools | Reach for it when |
| --- | --- | --- | --- |
| **AI generation** | Original images from text prompts | Gemini/Nano Banana, Flux, Ideogram | Blog heroes, social graphics, lifestyle scenes |
| **AI editing** | Modifying existing images | Gemini, Flux Flex | Background removal, style changes, variations |
| **Design tools** | Templated, brand-consistent assets | Canva, Figma | Profile banners, social templates, presentations |
| **Screenshot + overlay** | Product UI showcases | Browser screenshot plus code overlay | Product mockups, feature announcements |
| **Stock photography** | Generic business or lifestyle scenes | Unsplash, Pexels | Speed matters more than uniqueness |

## AI image generation

The fastest route to unique marketing visuals: original images from text prompts.

### The models compared

| Model | Best for | Text in images | API | Cost |
| --- | --- | :-: | --- | --- |
| **Gemini Image** (Google, "Nano Banana" / Nano Banana Pro) | All-round work, editing, multi-image reference, text rendering | Good | [Gemini API](https://ai.google.dev/gemini-api/docs/image-generation) | See [pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| **Flux** (Black Forest Labs — Pro 1.1, Kontext, Dev, Schnell) | Photorealism, brand consistency, batch work; Kontext for in-image editing | Limited | [BFL API](https://docs.bfl.ai/), Replicate, fal.ai | See [pricing](https://docs.bfl.ai/quick_start/pricing) |
| **Ideogram 3.0** | Typography, branded graphics, accurate text | Best | [Ideogram API](https://developer.ideogram.ai/) | See [pricing](https://about.ideogram.ai/api-pricing) |
| **ChatGPT Images 2.0 / GPT Image** (OpenAI) | General purpose, ChatGPT integration, native editing | Good | [OpenAI API](https://platform.openai.com/docs/guides/image-generation) | See [pricing](https://platform.openai.com/docs/pricing) |
| **Midjourney v7** | Artistic, high-aesthetic, art-directed visuals | Improved | No official API; Discord and web | Subscription |
| **Recraft V3** | Vector and brand-consistent illustration, design assets | Strong | [Recraft API](https://www.recraft.ai/docs) | Per credit |
| **Stable Diffusion 3.5 / SDXL** | Self-hosting, customisation, fine-tuning | Varies | Open source | Free, plus GPU costs |

**Deprecation note:** DALL-E 3 is fully deprecated; OpenAI's current image models are the GPT Image family. `gpt-image-1` retires on 23 Oct 2026, and `gpt-image-1-mini` and `gpt-image-1.5` on 1 Dec 2026. OpenAI's recommended replacements are `gpt-image-2.5-sunburst` and `gpt-image-2.5-flare` — check OpenAI's deprecations page for the current list.

### Picking between them

```
Text or headlines inside the image?
├── Yes → Ideogram 3.0 (best), Gemini (good), GPT Image / ChatGPT Images (decent)
└── No ↓

Product or brand consistency across many images?
├── Yes → Flux (multi-image reference), Gemini Nano Banana Pro, Recraft V3
└── No ↓

Editing an existing image in place?
├── Yes → Gemini (native editing), Flux Kontext, ChatGPT Images
└── No ↓

Vector or illustrative brand assets?
├── Yes → Recraft V3 (best for vector + brand consistency), Midjourney (artistic)
└── No ↓

Highest visual quality and art direction?
├── Yes → Flux Pro 1.1, Midjourney v7
└── No ↓

Volume at low cost?
└── Flux Schnell, Gemini Flash, Stable Diffusion (self-hosted)
```

### Prompting basics

A strong prompt names **subject + setting + style + lighting + composition + technical details**:

```
A laptop on a minimal white desk showing a dashboard UI,
soft directional lighting from the left, shallow depth of field,
clean commercial photography style, 16:9 aspect ratio, 4K
```

Mistakes to avoid:

- Vagueness ("a business image") — be specific instead.
- Forgetting the aspect ratio — always state dimensions.
- Asking for complex text — beyond short headlines, overlay text afterwards.
- No style direction — say "photorealistic", "flat illustration", "3D render".

Per-model prompting guides live in [references/ai-image-prompting.md](references/ai-image-prompting.md).

## Design tools

For templated, brand-consistent work where generation is overkill or too unpredictable.

### Canva

Polished output fast, especially for non-designers.

- **Strengths:** a huge template library, brand kit, Magic Resize (one design to every size), team collaboration.
- **Best for:** social graphics, presentations, email headers, simple banners.
- **Limitations:** less control than Figma, and templates can look generic.
- **For agents:** an API exists but is limited; treat it as a human-in-the-loop tool.

### Figma

For teams with design systems or pixel-perfect requirements.

- **Strengths:** design-system components, auto layout, developer handoff, plugins.
- **Best for:** OG images from templates, design-system assets, complex layouts.
- **Limitations:** a steeper learning curve; real design skill required.
- **For agents:** an API and an MCP server for reading designs.

### Design tool or generation?

| Scenario | Design tool | AI generation |
| --- | :-: | :-: |
| Exact brand guidelines must hold | Yes | Maybe, with strong reference images |
| Twenty size variants of one design | Yes (Canva Magic Resize) | No |
| A unique blog hero | No | Yes |
| A recurring social template | Yes | No |
| A product mockup with real UI | No — use screenshots | No — the UI would be hallucinated |
| An abstract or creative visual | No | Yes |

## Workflows by asset type

### Blog and article heroes

The image topping every post: it sets the tone, drives shareability, and doubles as the OG/social preview.

1. **Define the concept** — what visual metaphor carries the topic?
2. **Generate** — Flux or Gemini for photorealism, Ideogram when text is needed.
3. **Size it** at 1200x630 (hero and OG in one) or 1920x1080 for full width.
4. **Optimise** — under 200KB, WebP with a JPEG fallback.

A reliable prompt shape:

```
[Visual metaphor for topic], clean modern style,
bright natural lighting, shallow depth of field,
professional blog header aesthetic, 1200x630
```

### Social media graphics

Organic-post images, sized per platform:

| Platform | Primary size | Ratio | Notes |
| --- | --- | :-: | --- |
| Twitter/X | 1200x675 | 16:9 | Large image card |
| LinkedIn | 1200x627 | 1.91:1 | Feed image |
| Instagram feed | 1080x1080 | 1:1 | Square; 1080x1350 (4:5) is also strong |
| Instagram Stories | 1080x1920 | 9:16 | Full-screen vertical |
| Facebook | 1200x630 | 1.91:1 | Link share image |

Workflow: create the hero concept at the highest resolution needed, derive platform variants with Canva Magic Resize or manual crops, add text overlays programmatically (Ideogram or post-processing) where needed, and export at each platform's dimensions.

### Product mockups and screenshots

Show the product UI in context — with real captures, because AI models hallucinate interfaces.

1. **Capture real screenshots** at 2x resolution.
2. **Frame them** in browser, laptop, or phone mockup templates.
3. **Add context:** callout arrows, feature labels, before/after comparisons.
4. **Annotate in code** — Hyperframes or HTML/CSS for programmatic overlays.

Tools: browser DevTools screenshots, Shottr (Mac), CleanShot X, or the `screencapture` CLI.

### Profile and listing banners

Often the first visual impression a profile, directory listing, or marketplace page makes.

| Platform | Size | Notes |
| --- | --- | --- |
| LinkedIn personal cover | 1584x396 | 4:1, safe zone in the centre |
| LinkedIn company cover | 1128x191 | 5.9:1; LinkedIn recommends up to 4200x700 |
| Twitter/X header | 1500x500 | 3:1, partly hidden behind the avatar |
| Product Hunt gallery | 1270x760 | 5:3, up to 6 images |
| G2 profile | 1280x720 | 16:9, product screenshots preferred |
| GitHub social preview | 1280x640 | 2:1, shown in link cards |
| App Store screenshots | Varies by device | See the aso skill for full specs |
| Google Play feature graphic | 1024x500 | Roughly 2:1, required for the store listing |

Practice that works: keep text minimal, since banners are seen small on mobile; centre the critical content, because edges crop differently per device; show the product, since real UI screenshots outperform abstract graphics on directory listings; match brand colours, fonts, and logo placement; and refresh seasonally, because a stale banner signals an inactive product.

Workflow: note the exact dimensions for each platform; for directories (Product Hunt, G2) use real screenshots with light annotation; for profiles (LinkedIn, Twitter) use brand colours, a tagline, and an optional product shot; generate with Canva/Figma templates or Ideogram when text-heavy; finally test at actual display size, zoomed out, for readability.

### Brand assets

Logos, icons, and illustrations — where generation has real limits.

| Asset | AI generation | Design tool | Notes |
| --- | :-: | :-: | --- |
| Logo | Poor — inconsistent, not vector | Yes (Figma) | Always design or commission logos |
| App icon | A decent starting point | Yes (Figma) | Generate concepts, refine by hand |
| Illustrations | Good for exploring style | Depends | AI for concepts, finalise in a design tool |
| Favicons | No | Yes | Derive from the logo |
| Social icons | No | Yes | Use the platform-provided assets |

## Optimisation

Every image on a site affects page speed, which affects SEO and conversions.

### Formats

| Format | Best for | Compression | Browser support |
| --- | --- | --- | :-: |
| **WebP** | Photos and graphics — the default | Lossy and lossless | ~96% |
| **AVIF** | The highest compression available | Better than WebP | ~94% |
| **JPEG** | Fallback for older browsers | Lossy only | Universal |
| **PNG** | Transparency and screenshots | Lossless | Universal |
| **SVG** | Logos, icons, illustrations | Vector, scales freely | Universal |

### Checklist

- [ ] **WebP served** with a JPEG/PNG fallback (`<picture>` or CDN auto-format)
- [ ] **Resized to display size** — no 4000px images in 800px containers
- [ ] **Compressed** — quality 75–85% for photos, near-lossless for screenshots
- [ ] **Lazy-loaded** below the fold (`loading="lazy"`)
- [ ] **Explicit dimensions** — `width` and `height` attributes prevent layout shift (CLS)
- [ ] **CDN auto-optimisation** where available (Cloudflare, Vercel, Imgix, Cloudinary)
- [ ] **Alt text** that is descriptive and keyword-relevant without stuffing

### Handy commands

```bash
# Convert to WebP (using cwebp)
cwebp -q 80 input.png -o output.webp

# Batch convert with ImageMagick
mogrify -format webp -quality 80 *.png

# Optimize JPEG (using jpegoptim)
jpegoptim --max=80 --strip-all *.jpg

# Check image sizes on a page
curl -s https://yoursite.com | grep -oP 'src="[^"]+\.(jpg|png|webp)"' | head -20
```

## OG and social preview images

The image shown when a URL is shared on social media, Slack, Discord, and the like.

### Required meta tags

```html
<meta property="og:image" content="https://yoursite.com/og/page-name.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://yoursite.com/og/page-name.jpg" />
```

### Dynamic OG images

For pages with dynamic content — blog posts, user profiles — generate previews programmatically:

- **Vercel OG** (`@vercel/og`) renders images at the edge from JSX.
- **Satori** converts HTML/CSS to SVG and powers Vercel OG.
- **Cloudinary** overlays text on template images via URL.

For programmatic SEO, unique OG images per page from templates plus dynamic data are the strongest option.

## Common mistakes

1. **AI for product UI screenshots** — models hallucinate interfaces; capture the real thing.
2. **Skipping optimisation** — unoptimised images are the leading page-speed killer.
3. **No OG image** — shared links look broken without a preview.
4. **The wrong aspect ratio** — check platform specs before generating.
5. **Text-heavy images without Ideogram** — most models butcher text; use Ideogram or add text in post.
6. **Generating without style direction** — "photorealistic", "flat illustration", and "3D render" change output drastically.
7. **Inconsistent brand visuals** — Flux multi-reference or design templates keep them coherent.
8. **Huge landing-page images** — compress, resize, lazy-load.

## Questions to ask

1. What type of image is needed — blog hero, social graphic, mockup, banner, brand asset?
2. Which platform or placement, since that determines dimensions?
3. Are there brand assets to match: colours, fonts, logo, style guide?
4. One-off, or a repeatable template?
5. API keys for any image generation tools?
6. Does it need optimising for web performance?

## Related skills

- **ad-creative** — paid ad image creative, platform ad specs, scaled ad production
- **video** — AI video production and programmatic video
- **social** — what to post and content strategy
- **cro** — image placement and conversion optimisation on landing pages
- **seo-audit** — image SEO: alt text, file names, lazy loading
- **aso** — app store screenshot specs and optimisation
- **directory-submissions** — Product Hunt gallery images and directory listing visuals
