---
name: doublea-brand-guidelines
description: Official Double A (Advance Agro) brand design system for building on-brand websites, web apps, landing pages, dashboards, and UI components. Based on the Double A Brand Visual Identity Design Guidelines 2023. Use this skill whenever you are designing or coding ANY user-facing web interface, page, or component for Double A — even when the request just says "build a website / landing page / dashboard / form / UI" without naming the brand explicitly. It supplies the approved blue color palette, logos, typography (Poppins / Prompt), the Core Signature graphic motif, and component patterns so everything everyone in the company ships looks consistent. Trigger it for new builds, redesigns, restyling existing pages, or any time someone asks "make this look like Double A / make this on-brand / apply our branding."
---

# Double A Brand Guidelines

Single source of truth for how Double A web interfaces should look, derived from the
official **Brand Visual Identity Design Guidelines 2023**. Goal: anyone in the company
can ask Claude to build a page and the result is consistent with everyone else's — same
blues, same logo usage, same typography, same component feel.

When you build any web UI, you do not invent colors or fonts. You read the tokens here
and apply them.

## Brand at a glance

- **Colors:** Brand Blue `#004DF4` (primary), Cyan `#00E5F9`, Light Blue `#467DFA`,
  on clean white. Five accent colors exist but are for **advertising/lifestyle only**.
- **Type:** Poppins (English) + Prompt (Thai). Both free on Google Fonts.
- **Signature look:** the "Core Signature 1" angular **triangle/diagonal motif** in the
  three blues — used as corner flourishes, header bands, and dividers.
- **Personality:** Active Attitude — premium, beyond paper; Younger, Active, Modern.
  Clean, minimal, lots of white space (like a fresh sheet of paper).

## How to use this skill (workflow)

Follow these every time you build or restyle a Double A web interface:

1. **Load the design tokens.** Copy `assets/tokens.css` into the project (or inline the
   `:root` variables). Every color, font, radius, and shadow comes from these — never
   hardcode a hex not defined here. This is what keeps every page consistent.
2. **Place the logo correctly.** Use `assets/logo-primary.svg` (blue, light bg),
   `assets/logo-white.svg` (white, blue/dark bg), or `assets/logo-mark.svg` (square mark,
   tight spaces). Read `references/logos.md` for clear-space, sizing, and the 9 misuse
   rules — including the key one: **never combine the Square Mark with the Brand Logotype.**
3. **Apply typography.** Read `references/typography.md` — Poppins for English, Prompt
   for Thai, with the HEADLINE / SUB-HEADLINE hierarchy.
4. **Use the signature motif & layout language.** Read `references/design-language.md`
   for the Core Signature triangle motif (ready-to-use CSS/SVG) and the light/blue
   surface modes.
5. **Build components from the patterns** in `references/components.md`.
6. **Sanity-check against the rules below** before finishing.

User content/layout/product requirements always win on *what* the page says; this skill
governs the *look*. If the two conflict (e.g. a request for a hot-pink corporate hero),
flag that it's off-brand and offer the on-brand equivalent, but do what they confirm.

## Reference files — read what you need

Loaded on demand so this file stays short:

- `references/colors.md` — full palette (HEX + Pantone/CMYK), accent rules, tint ladder, contrast.
- `references/typography.md` — Poppins + Prompt, type scale, weights, Thai handling.
- `references/logos.md` — logo variants, clear space, sizing, the 9 improper-use rules.
- `references/design-language.md` — the Core Signature motif, brand personality, layout modes.
- `references/components.md` — buttons, badges, cards, stat/KPI cards, inputs, navbar,
  **sidebar**, dropdown, tabs, breadcrumbs, pagination, tables, alerts, toasts, modal,
  accordion, footer.
- `references/layouts.md` — full-page skeletons: marketing/landing page, **dashboard app
  shell (sidebar + topbar)**, content/article page, auth/login screen, responsive rules.
- `references/graphics.md` — visual graphics: Core Signature motif variants, section
  dividers, watermarks, **data-visualization palette**, iconography, photo treatment.

## Assets

- `assets/tokens.css` — canonical CSS custom properties. Drop this in first.
- `assets/logo-primary.svg` / `logo-white.svg` / `logo-mark.svg` — logo variants.
- `assets/example-landing.html` — a complete, correct reference page (blue theme,
  Core Signature corner, "Better Paper, Better World" hero). Match its structure/spacing.
- `assets/example-dashboard.html` — a dashboard reference (sidebar app shell, topbar,
  KPI/stat cards, brand-blue mini chart, table). Use it as the model for internal tools.

## Core brand rules (the short version)

These cover ~90% of on-brand pages:

- **Blue is the accent on a white canvas.** Brand blue for primary buttons, headlines,
  key links, active states; cyan for the signature triangle and small sparks. Aim ~60%
  white / 30% neutral & soft blue / 10% saturated blue. A page drowning in blue looks
  heavy — let white space breathe.
- **Accent colors (pink/orange/yellow/mint/indigo) are advertising-only.** Corporate,
  product, about, and contact pages stay on the blues.
- **Use the logo from `assets/`** — never retype "Double A" as styled text, never
  recolor/stretch/rotate it, never combine the Square Mark with the wordmark, never put
  it on a busy background (use the white logo on a solid blue block instead).
- **Typography:** Poppins (EN) + Prompt (TH) only. Headlines in blue or ink. Never use
  cyan/light-blue for running text (contrast too low).
- **Premium minimalism:** flat color, soft shadows (`--shadow-*`), rounded corners
  (`--radius-*`), generous spacing. No clutter, no gradients on the logo or text.
- **Accessible contrast (WCAG AA, 4.5:1).** The tokens pair safe foreground/background
  combos — keep ink on light, white on blue/dark.

## ⚠️ One thing to finalize before company-wide rollout

The color values, typography, motif, and rules in this skill are taken directly from the
official 2023 guideline and are accurate. The only placeholders are the **logo SVG files**
in `assets/`, which are clean *recreations* in the correct style. Replace them with the
**official vector logo files** from the brand team (keep the same filenames). They're
marked with `TODO(brand-owner)` in `references/logos.md`.
