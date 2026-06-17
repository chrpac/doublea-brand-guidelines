# Colors

All values are from the **Double A Brand Visual Identity Design Guidelines 2023**.
The guideline gives two sets: **FOR OFFLINE** (print — Pantone/CMYK) and **FOR ONLINE**
(digital — RGB/HEX). For websites, always use the **ONLINE / HEX** values below.
The canonical machine-readable values live in `assets/tokens.css`.

## Primary brand palette (the blues)

| Color | Token | HEX (online) | RGB | Pantone / CMYK (print) | Use for |
|-------|-------|--------------|-----|------------------------|---------|
| Brand Blue | `--da-blue` | `#004DF4` | R0 G77 B244 | PANTONE 2388C · C100 M75 Y0 K0 | Primary buttons, key links, headlines, active states, brand fills |
| Cyan | `--da-cyan` | `#00E5F9` | R0 G229 B249 | PANTONE 2199C · C80 M0 Y10 K0 | The "spark" accent, the cyan triangle in the Core Signature motif, small highlights |
| Light Blue | `--da-blue-light` | `#467DFA` | R70 G125 B250 | PANTONE 2727C · C77 M0 Y50 K0 | Supporting tone inside graphics/gradients/the motif |

Brand blue has a **tint ladder** (90%→10%, mixing toward white) defined as
`--da-blue-90` … `--da-blue-10` for charts, backgrounds, and subtle states. The 10%
tint (`#E5EDFE`, also `--da-blue-soft`) is the go-to soft background / badge fill.

## Accent palette — Advertising / lifestyle ONLY

The guideline labels these **"Accent Color (Recommendation)"** and reserves them for
**Advertising C.I.** — campaign, promotional, and lifestyle content meant to feel
"colorful and eye-catching." **Do not** use them on corporate/brand pages, which stay
on the blues. Use at most one accent per campaign piece.

| Token | HEX | Pantone |
|-------|-----|---------|
| `--da-accent-indigo` | `#4B53F2` | 2726C |
| `--da-accent-pink` | `#FF6BFF` | 224C |
| `--da-accent-orange` | `#FF8533` | 1495C |
| `--da-accent-yellow` | `#F2F250` | 3945C |
| `--da-accent-mint` | `#88F2CB` | 3242C |

## Brand C.I. vs Advertising C.I. (the ratio rule)

The guideline splits usage into two contexts:

- **Brand C.I. (corporate / product / about / contact):** blues only — `#004DF4`,
  `#00E5F9`, `#467DFA` on clean white. Premium, minimal, trustworthy.
- **Advertising C.I. (campaigns / promos / lifestyle):** core blues **plus** the
  accent colors above for variety and energy.

Default any website to **Brand C.I.** unless the page is explicitly a campaign.

## Neutrals

| Token | HEX | Use |
|-------|-----|-----|
| `--da-ink` | `#1A1A1A` | Headings, body text, dark sections |
| `--da-charcoal` | `#333333` | Secondary headings |
| `--da-slate` | `#5B6472` | Muted text, captions, labels |
| `--da-line` | `#E3E7EF` | Borders, dividers |
| `--da-cloud` | `#F4F7FC` | Alternating section backgrounds (cool, blue-tinted) |
| `--da-white` | `#FFFFFF` | Default background, text on blue/dark |

## Usage ratio (keep it clean)

Double A is premium and minimal. Aim for roughly **60% white / 30% neutral & soft
blue / 10% saturated brand blue**. Large areas stay white or cloud; blue is the
confident accent, plus the cyan triangle motif for brand signature. A page drowning
in saturated blue looks heavy — let the white space breathe (it echoes a fresh sheet
of paper).

## Accessibility / contrast

Body text must meet **WCAG AA (4.5:1)**.

- ✅ Ink (`#1A1A1A`) on white / cloud.
- ✅ White on Brand Blue (`#004DF4`), on ink.
- ✅ Brand Blue text on white (passes — good for links/headlines).
- ✅ Slate (`#5B6472`) for secondary text on white.
- ❌ Cyan (`#00E5F9`) or Light Blue text on white — too low contrast; cyan is a fill/accent, never body text.
- ❌ White text on cyan or on soft tints — use ink instead.
- ❌ Brand Blue text on ink/charcoal.

## Do / Don't

**Do** use brand blue as a confident accent on white; use cyan for the signature
triangle and small sparks; use soft tints for gentle background blocks.

**Don't** recolor the brand blue to a different hue; don't use accent (pink/orange/
yellow/mint) on corporate pages; don't make cyan or light blue do the job of readable
text; don't fill whole pages with saturated blue.
