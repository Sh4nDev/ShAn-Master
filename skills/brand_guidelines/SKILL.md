---
name: brand-guidelines
description: Dress an artifact in Anthropic's official colours and typefaces. Use whenever Anthropic brand colours, house style, visual formatting or company design standards are in play.
license: Complete terms in LICENSE.txt
metadata:
  opencode/autoinvoke: true
---

# Anthropic house style

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Reach for this when a deliverable should carry Anthropic's recognisable look: the warm
neutrals, the three muted accents, and the Poppins/Lora pairing.

**Keywords**: branding, corporate identity, visual identity, post-processing, styling,
brand colours, typography, Anthropic brand, visual formatting, visual design

## The palette

**Core neutrals**

- Dark `#141413` — main text and dark backgrounds
- Light `#faf9f5` — pale backgrounds, and text sitting on dark
- Mid Gray `#b0aea5` — secondary elements
- Light Gray `#e8e6dc` — quiet background fills

**Accents**

- Orange `#d97757` — the primary accent
- Blue `#6a9bcc` — secondary
- Green `#788c5d` — tertiary

## Typefaces

- **Headings** in Poppins, falling back to Arial
- **Body copy** in Lora, falling back to Georgia
- Results are best when both fonts are already installed in the environment

## How the styling behaves

### Choosing fonts automatically

- Headings at 24pt and above get Poppins
- Running text gets Lora
- Missing fonts degrade gracefully to Arial for headings and Georgia for body
- Readability is preserved whatever the host system has installed

### Text treatment

- 24pt+ headings: Poppins; body: Lora
- Text colour is picked to suit the background behind it
- Existing hierarchy and formatting survive the restyle

### Shapes and accents

- Non-text shapes take accent colours
- Orange, blue and green rotate so the piece stays lively
- The rotation keeps everything recognisably on-brand

## Implementation notes

### Font handling

- Uses locally installed Poppins and Lora when they exist
- Falls back to Arial (headings) and Georgia (body) automatically
- Nothing needs installing; it works with the fonts already present
- Pre-installing Poppins and Lora gives the closest match

### Colour handling

- Colours are specified as RGB values for exact brand matching
- In Python decks they are applied through python-pptx's `RGBColor`
- The same values hold their fidelity across different machines
