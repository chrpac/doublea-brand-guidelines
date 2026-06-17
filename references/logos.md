# Logos

Per the Double A Brand Visual Identity Guidelines 2023, the identity has **two
separate elements** that must never be combined into one lockup:

1. **Brand Logotype** — the italic "Double A" wordmark.
2. **Square Mark** — the blue paper-ream square icon (the "a / A" box).

> ⚠️ Rule #1 from the guideline: **Do not use the Square Mark together with the Brand
> Logotype** as a single combined logo. Use one or the other in a given spot.

## Files in this skill

| File | What it is | When to use |
|------|-----------|-------------|
| `assets/logo-primary.svg` | Brand Logotype, blue | Default. On **light** backgrounds (white/cloud). Header top area. |
| `assets/logo-white.svg` | Brand Logotype, white | On **blue or dark** backgrounds, photos, the motif. |
| `assets/logo-mark.svg` | Square Mark | Favicons, app icons, avatars, tight spaces. Used **alone**, not next to the wordmark. |

> TODO(brand-owner): these SVGs are clean **recreations** matching the official style
> (blue italic wordmark; blue square mark). Replace them with the **official vector
> logo files** from the brand team before company-wide rollout. Keep the same filenames.

Pick the variant by **background**: light → `logo-primary`; blue/dark/photo →
`logo-white`; tiny space → `logo-mark`.

## Clear space & minimum size

- Keep clear space around the logo equal to at least the cap-height of the wordmark on
  all sides. Nothing intrudes into that zone.
- Minimum on-screen width: wordmark **120px**; Square Mark **24px**. Below that, switch
  to the mark.

## Placement

- Header: the guideline's layouts place the **Brand Logotype top-right** of the header
  bar (often paired with the Core Signature triangle motif at top-left). Top-left is
  also acceptable for web headers — be consistent within a project. The logo links home.
- Footer on dark/blue: use `logo-white.svg`.

## Improper use — the 9 rules from the guideline (never do these)

1. ❌ Don't use the Square Mark together with the Brand Logotype.
2. ❌ Don't change the Square Mark proportion.
3. ❌ Don't change the logotype proportion (no stretching/squashing).
4. ❌ Don't change the logotype design.
5. ❌ Don't change the logotype color (no off-brand colors — only the approved blue / white).
6. ❌ Don't add any effects to the logotype (no gradients).
7. ❌ Don't apply any effects/transforms (no warping, rotating, skewing).
8. ❌ Don't create a stroke/outline around the logotype.
9. ❌ Don't place the logotype on a complicated/busy background (use a clean area, or the white logo on a solid blue block).

## In code

```html
<!-- header on light background -->
<a href="/" class="brand"><img src="assets/logo-primary.svg" alt="Double A" width="140" height="40"></a>

<!-- footer / dark or blue background -->
<img src="assets/logo-white.svg" alt="Double A" width="120" height="34">

<!-- favicon -->
<link rel="icon" type="image/svg+xml" href="assets/logo-mark.svg">
```

Always include `alt="Double A"`.
