# Changelog

All notable changes to the Double A Brand Guidelines skill. Newest first.

## 2.0 — 2026-12-15

Logos and the Core Signature motif now follow the official guideline artwork. This is a
breaking release: logo filenames and the motif CSS changed, so pages built with 1.x need
the updates listed under **Upgrading**.

### Changed

- **Primary logo is the real Brand Logotype.** `assets/logo-primary.webp` replaces the
  recreated `logo-primary.svg`. It is a small transparent raster (193×28 px), tightly
  cropped, so the recommended `width`/`height` values changed (138×20, 152×22, 124×18).
- **White logo matches the primary.** `assets/logo-white.webp` is the same artwork
  recolored to white, replacing the recreated `logo-white.svg`.
- **Core Signature motif redrawn to the guideline geometry:** a 70° line and a 30° line
  crossing at 60% of the height, with cyan above, light blue below, brand blue on one
  side and white on the other. Blue-right and blue-left variants.
- **New `.da-signature` utility class** (`references/graphics.md`) draws the motif on any
  box; `--da-sig-x` positions the crossing. Recipes for a header bar and a banner, plus
  point formulas for drawing it as SVG.
- **`assets/example-landing.html`:** header is now a Core Signature header bar with the
  motif in its own cell, and the CTA band is a Core Signature banner.
- **Layout guidance** (`references/layouts.md`): landing page uses the header bar and
  banner; the auth screen uses a fixed-height header strip instead of a corner.

### Removed

- **Square Mark.** `assets/logo-mark.svg` is gone and the skill no longer uses the mark:
  the logotype is the only logo. The examples no longer set a favicon.
- **`.da-corner` and `.da-corner-br`** corner flourishes, and the old hand-placed SVG
  band. They did not match the guideline's angles.

### Fixed

- The motif no longer covers the logo in the landing page header.
- The landing page band no longer uses a hex color that isn't a token.

### Upgrading from 1.x

- Point logo `<img>` tags at `logo-primary.webp` / `logo-white.webp` and set
  `width`/`height` in the 193 : 28 ratio.
- Remove any use of `logo-mark.svg`, including favicon links; supply the project's own
  icon instead.
- Replace `.da-corner` / `.da-corner-br` and any hand-drawn motif with `.da-signature`.

### Still open

- Both logos are low-resolution rasters. Replace them with the official vector files
  before company-wide rollout (`TODO(brand-owner)` in `references/logos.md`).

## 1.1 — 2026-06-17

### Changed

- README: added `npx skills` install instructions and the real repository URLs.

## 1.0 — 2026-06-17

- First release: tokens, logo recreations, typography, the Core Signature motif,
  component and layout references, and the landing and dashboard examples.
