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

## Core Signature 1 — the crossing-lines motif

The brand's signature graphic is **two straight lines that cross**, cutting a surface
into four flat fields. It's what the eye reads as "Double A" instantly.

- A **steep line** at 70° from horizontal, running top-left → bottom-right.
- A **shallow line** at 30° from horizontal, running bottom-left → top-right.
- They cross at **60% of the surface's height**. Where they cross horizontally is free —
  slide the crossing sideways to make room for content.

The four fields are always colored the same way:

| Field | Color |
|-------|-------|
| Top (above the crossing) | Cyan — `--da-cyan` |
| Bottom (below the crossing) | Light blue — `--da-blue-light` |
| One side | Brand blue — `--da-blue`, the big block |
| The other side | Open — white, or whatever the page background is |

Two variants, both in the guideline: **blue on the right** (open white on the left) and
**blue on the left** (open white on the right). Everything else stays identical.

Because the angles are fixed, the motif **scales with the height** of the surface, not
its width: a taller surface gets bigger triangles. Never stretch it to fit — move the
crossing instead.

Where the guideline uses it:

- **Wide banners** — the crossing sits 30–70% across; copy goes on the blue block or on
  the open side.
- **Header bars** of content pages — a blue block at one end, the logotype at the other
  (blue logo on the white end, white logo on the blue end).

Rules:

- Flat color only — no gradients, shadows, noise, or transparency on the fields.
- Don't change the angles, rotate, or flip the motif; every guideline example uses this
  one orientation.
- Text and logos sit on the blue field or the open side, never across the cyan or
  light-blue fields.
- One Core Signature per surface.

Ready-to-use CSS (`.da-signature`) and the header-bar and banner recipes are in
`references/graphics.md`.

## Core Signature 2 — the pinwheel

The guideline's second signature graphic: translucent shards arranged like a pinwheel
around a calm, empty centre on a full brand-blue surface. Each shard glows cyan at one
corner and fades into the blue at the other. Unlike Core Signature 1 it uses soft
gradients, and it fills a whole surface instead of cutting it into fields. The
guideline's PowerPoint cover and divider pages are built on it, with the title placed in
the calm centre.

Use it for surfaces that are entirely blue and carry little text: a sign-in brand panel,
a cover or divider section, a full-height hero. Text sits only in the calm centre. The
artwork (portrait and landscape) and its rules are in `references/graphics.md` → Core
Signature 2.

| Use | Graphic |
|-----|---------|
| Header bar, banner on white, content-page header | Core Signature 1 |
| Full-bleed blue panel, cover, divider, sign-in brand panel | Core Signature 2 |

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
