# Logos

This skill uses **one logo: the Brand Logotype** — the italic "Double A" wordmark — in
two colors (blue and white).

The Double A Brand Visual Identity Guidelines 2023 also define a **Square Mark** (the
blue paper-ream "a / A" box). **It is not used in this skill**: no Square Mark asset is
shipped, and you must not draw, recreate, or approximate one. Wherever a logo is needed,
use the logotype.

## Files in this skill

| File | What it is | When to use |
|------|-----------|-------------|
| `assets/logo-primary.webp` | Brand Logotype, blue — **the primary logo** | Default. On **light** backgrounds (white/cloud). Header top area. |
| `assets/logo-white.webp` | Brand Logotype, white | On **blue or dark** backgrounds, photos, the motif. |

Pick the variant by **background**: light → `logo-primary`; blue/dark/photo →
`logo-white`.

Both files are the real Brand Logotype as a small transparent raster (193×28 px, aspect
ratio ≈ 6.9 : 1); `logo-white.webp` is the same artwork recolored to white. Always set
`width`/`height` in that ratio (e.g. 138×20, 124×18) and don't display them wider than
~193px — they go soft beyond native size. The files are cropped tight to the
letterforms, so the clear space below must come from your layout (padding/margin), not
from the image.

> TODO(brand-owner): both logos are low-resolution rasters. Replace them with the
> **official vector logo files** from the brand team before company-wide rollout, and
> update the filenames referenced in this skill if the extension changes.

## Clear space & minimum size

- Keep clear space around the logo equal to at least the cap-height of the wordmark on
  all sides. Nothing intrudes into that zone.
- Minimum on-screen width: **120px**. Don't go smaller — if the space can't fit the
  logotype at that size, leave the logo out rather than shrinking or cropping it.

## Placement

- Header: the guideline's layouts place the **Brand Logotype top-right** of the header
  bar (often paired with the Core Signature triangle motif at top-left). Top-left is
  also acceptable for web headers — be consistent within a project. The logo links home.
- Footer on dark/blue: use `logo-white.webp`.
- Favicon / app icon: this skill ships none. Use the project's own icon; never squash or
  crop the wordmark into a square.

## Improper use — the 9 rules from the guideline (never do these)

Rules 1–2 concern the Square Mark, which this skill doesn't use; they're kept so the
list matches the guideline.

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
<a href="/" class="brand"><img src="assets/logo-primary.webp" alt="Double A" width="138" height="20"></a>

<!-- footer / dark or blue background -->
<img src="assets/logo-white.webp" alt="Double A" width="124" height="18">
```

Always include `alt="Double A"`.
