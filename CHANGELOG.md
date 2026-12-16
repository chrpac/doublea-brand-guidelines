# Changelog

All notable changes to the Double A Brand Guidelines skill. Newest first.

## 2.3 — 2026-12-16

Install instructions for more agents. The skill's design guidance is unchanged from 2.2.

### Changed

- **README:** install instructions now cover Codex, Antigravity, Gemini CLI and ChatGPT
  as well as Claude Code, with a machine-wide install that serves every agent on the
  computer, on macOS, Linux and Windows.
- **README is English only**; the Thai text was removed.
- `SKILL.md` no longer names a specific AI assistant.

## 2.2 — 2026-12-15

A sign-in example and Core Signature 2. Nothing from 2.1 breaks.

### Added

- **Core Signature 2** (`references/graphics.md`, `references/design-language.md`): the
  guideline's second signature graphic — translucent shards in a pinwheel around a calm
  centre, each glowing cyan at one corner — as portrait and landscape inline SVGs for
  full-bleed blue surfaces, with where to put text.
- **`assets/example-login.html`:** a minimal sign-in page. The brand panel uses Core
  Signature 2 with the white logo, and the app name, one line and a tagline in its calm
  centre; the form is a white card with username, password and one button, with inline
  validation, a show/hide password button, a loading state and an error alert. On
  mobile only the card remains, with the blue logo.
- **Form patterns** in `references/components.md`: fields with a leading icon, a
  trailing icon button, inline errors, checkboxes, and rules for validation, loading
  and autocomplete.

### Changed

- **Inline form errors** keep the message in ink with a red icon; `--color-error` text
  is below 4.5:1 at small sizes.
- **Auth layout** (`references/layouts.md`) follows the new example: Core Signature 2
  brand panel, form in a card, as little text as possible.
- **Core Signature 1** is now named that way throughout, and the no-gradients rule names
  it and the logo; Core Signature 2 is the one graphic that uses gradients.

## 2.1 — 2026-12-15

A richer dashboard reference. Nothing from 2.0 breaks.

### Added

- **`assets/example-dashboard.html` rebuilt** with more element types: KPI cards with
  icons, trend pills and sparklines; a line/area chart with a target line and metric
  tabs; a donut; a bar chart; progress meters; an activity timeline; a table with filter
  chips, sortable headers, status badges, row actions and a pager; a notice banner; and
  a page header with a segmented control and filter chip.
- **Icons instead of text symbols.** A 30-icon inline SVG sprite, the `.icon` class and
  the `.icon-btn` pattern replace the Unicode glyphs in the sidebar and topbar.
- **Collapsible sidebar** that narrows to a 72px icon rail.
- **Motion.** New tokens `--duration-fast`, `--duration-base`, `--duration-slow` and
  `--ease-out`; hover transitions, staggered entrance, and charts that draw in. All of
  it switches off under `prefers-reduced-motion`.
- **Status fill tokens** `--color-success-soft`, `--color-warning-soft`,
  `--color-error-soft` and `--color-info-soft`, documented in `references/colors.md`.
- **New component docs** (`references/components.md`): icons & icon buttons, segmented
  control & filter chips, progress meters, timeline, motion.

### Changed

- **Status badges and trend pills** keep their label in ink; the fill and icon carry the
  color. The feedback colors don't reach 4.5:1 as small text.
- **Component snippets** use the motion and status-fill tokens instead of literal
  timings and hex values.
- **Dashboard layout guidance** (`references/layouts.md`) follows the new example, and
  says to keep the Core Signature motif out of the app shell.
- `SKILL.md` says when to read a component section and when to open the dashboard example.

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
