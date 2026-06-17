# Design Language

Captured from the Double A Brand Visual Identity Guidelines 2023. This is the "feel"
that makes a page recognizably Double A beyond just colors and fonts.

## Brand personality (let it guide tone & layout)

- **Active Attitude** — premium global brand that goes "beyond paper," supporting both
  work and play.
- **Younger** — bright, smart, witty, positive.
- **Active** — frictionless, smooth experience.
- **Modern** — minimalism, but in a popular/approachable way.

Translate that to UI: clean, confident, lots of white space, crisp blue accents, quick
and frictionless interactions, nothing fussy or heavy.

## Core Signature 1 — the triangle / diagonal motif

The brand's signature graphic element is an **angular, diagonal composition** built
from the three blues:

- a large **brand-blue** (`#004DF4`) block,
- a **cyan** (`#00E5F9`) triangle cutting across it,
- a smaller **light-blue** (`#467DFA`) triangle.

It appears as banner headers, corner accents (e.g. top-left of a page or header bar),
and section dividers. It's what the eye reads as "Double A" instantly. Use it:

- as a **header/hero accent** (a diagonal blue shape with the cyan spark),
- as a **corner flourish** (top-left triangle, as on the corporate website),
- as a **band/divider** between sections.

Keep it as flat color shapes with clean diagonal edges — no gradients, no noise.

### Reusable CSS for the corner motif

```css
/* Top-left diagonal "Core Signature" corner flourish */
.da-corner { position: relative; overflow: hidden; }
.da-corner::before {
  content: ""; position: absolute; top: 0; left: 0;
  width: 160px; height: 120px; pointer-events: none;
  background:
    linear-gradient(135deg, var(--da-cyan) 0 38%, transparent 38%),
    linear-gradient(125deg, var(--da-blue) 0 60%, transparent 60%);
}
```

### Header band with the motif (inline SVG, scales cleanly)

```html
<svg class="da-band" viewBox="0 0 1200 120" preserveAspectRatio="none" aria-hidden="true">
  <polygon points="0,0 520,0 360,120 0,120" fill="var(--da-blue)"/>
  <polygon points="360,0 560,0 460,120 300,120" fill="var(--da-cyan)"/>
  <polygon points="300,120 460,120 360,120" fill="var(--da-blue-light)"/>
</svg>
```

## Layout principles

- **Generous white space.** White (or cloud `#F4F7FC`) dominates; blue is the accent.
- **HEADLINE + SUB-HEADLINE pattern.** Bold blue headline, smaller semibold
  sub-headline, then body — straight from the guideline's content layouts.
- **Two surface modes:**
  - *Light* — white background, ink/blue text, blue accents (default for most pages).
  - *Blue* — solid `#004DF4` (or the motif) background, white text (for heroes,
    feature bands, footers, CTAs).
- **Premium minimalism.** Flat color, soft shadows, rounded corners (`--radius-*`),
  no heavy borders, no clutter. Echo the cleanliness of a fresh sheet of paper.

## Corporate vs Advertising

- **Corporate / product / about (Brand C.I.):** blues only, very clean.
- **Campaign / promo (Advertising C.I.):** may add one accent color (pink/orange/
  yellow/mint/indigo) for energy. Still anchored by the blues.
