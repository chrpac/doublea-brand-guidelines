# Visual Graphics

Decorative and data-visual elements that carry the Double A look beyond plain
components. Built on the three brand blues. See `references/design-language.md` for the
"Core Signature 1" concept; this file is the practical toolbox. All use the tokens.

## Contents
- [Core Signature motif — toolbox](#core-signature-motif--toolbox)
- [Section dividers](#section-dividers)
- [Decorative watermark / backdrop](#decorative-watermark--backdrop)
- [Data visualization palette](#data-visualization-palette)
- [Iconography](#iconography)
- [Imagery & photo treatment](#imagery--photo-treatment)
- [Do / Don't](#do--dont)

## Core Signature motif — toolbox

Two lines (70° and 30°) crossing at 60% of the height; cyan on top, light blue below,
brand blue on one side, open on the other. The concept and rules are in
`references/design-language.md`. Keep it **flat color, fixed angles, no gradients.**

**The utility class** — works on any box, at any size:
```css
.da-signature {
  --da-sig-left: transparent;         /* open side */
  --da-sig-right: var(--da-blue);     /* the blue block */
  background-image: conic-gradient(from 340deg at var(--da-sig-x, 50%) 60%,
    var(--da-cyan) 0 79.94deg, var(--da-sig-right) 80deg 179.94deg,
    var(--da-blue-light) 180deg 259.94deg, var(--da-sig-left) 260deg 359.94deg,
    var(--da-cyan) 360deg);
}
.da-signature--reverse { --da-sig-left: var(--da-blue); --da-sig-right: transparent; }  /* blue on the left */
```
- `--da-sig-x` is where the lines cross, measured from the left edge (a length or %).
  It's the only thing you tune.
- `340deg`, `80deg`, `180deg`, `260deg` and `60%` **are** the guideline geometry — don't
  edit them. The `.06deg` gaps only smooth the edges.
- To give the open side a color (e.g. on a blue panel), set `--da-sig-left` /
  `--da-sig-right` to a token such as `var(--da-white)`.

**Reserving space.** The motif scales with the box height *H*. Measured from the
crossing, the cyan field runs 0.22 *H* left and 1.04 *H* right along the top edge; the
light-blue field runs 0.69 *H* left and 0.15 *H* right along the bottom edge. Keep text
and logos outside those spans. On a tall surface (a full-height panel) the motif gets
huge — put it in a strip of fixed height instead of stretching it over the whole thing.

**Header bar** (blue block at the left, then logo / links / CTA on white). The motif
gets its own flex cell, so it can never run under the logo:
```html
<header class="site-header">
  <span class="da-signature da-signature--reverse" aria-hidden="true"></span>
  <div class="navbar">
    <a href="/" class="brand"><img src="assets/logo-primary.webp" alt="Double A" width="152" height="22"></a>
    <nav class="nav-links">…</nav>
    <a href="#" class="btn btn-primary">Contact</a>
  </div>
</header>
```
```css
.site-header { --header-h: 4.5rem;
  --edge: max(var(--container-pad), calc(50% - var(--container-max) / 2 + var(--container-pad)));
  display:flex; height:var(--header-h); background:var(--color-bg); border-bottom:1px solid var(--color-border); }
.site-header .da-signature { flex:0 0 max(clamp(7rem, 14vw, 11rem), calc(var(--edge) - var(--space-6)));
  --da-sig-x: calc(100% - 1.04 * var(--header-h)); }   /* cyan tip ends at the cell's right edge */
.navbar { flex:1; min-width:0; display:flex; align-items:center; justify-content:space-between;
  gap:var(--space-8); padding:0 var(--edge) 0 var(--space-6); }
```
`--edge` lines the logo and CTA up with the page `.container` on wide screens. For a blue
bar with the white logo, use the default (blue-right) variant and put the white logo on
the blue end.

**Banner / feature band** (copy on the blue block):
```html
<section class="band da-signature da-signature--reverse">
  <div class="container"><div class="inner">…headline, text, white button…</div></div>
</section>
```
```css
.band { --da-sig-x: calc(100% + 4rem); background-color:var(--color-bg);
  color:var(--color-text-on-dark); padding:var(--space-24) 0; }
@media (min-width:60rem) { .band { --da-sig-x: 68%; } }
.band .inner { max-width:30rem; }
```
Narrow screens push the crossing past the right edge so the copy stays on solid blue.

**As SVG** (email, exports, anywhere CSS backgrounds aren't available). For a *W* × *H*
box with the crossing at *x*, the fields are:

| Field | Points |
|-------|--------|
| Cyan | (*x* − 0.218*H*, 0) · (*x* + 1.039*H*, 0) · (*x*, 0.6*H*) |
| Light blue | (*x* − 0.693*H*, *H*) · (*x* + 0.146*H*, *H*) · (*x*, 0.6*H*) |
| Blue, right variant | (*x* + 1.039*H*, 0) · (*W*, 0) · (*W*, *H*) · (*x* + 0.146*H*, *H*) · (*x*, 0.6*H*) |
| Blue, left variant | (0, 0) · (*x* − 0.218*H*, 0) · (*x*, 0.6*H*) · (*x* − 0.693*H*, *H*) · (0, *H*) |

```html
<!-- W 1200, H 300, crossing at x 420, blue on the right -->
<svg viewBox="0 0 1200 300" aria-hidden="true">
  <polygon points="732,0 1200,0 1200,300 464,300 420,180" style="fill:var(--da-blue)"/>
  <polygon points="355,0 732,0 420,180"                   style="fill:var(--da-cyan)"/>
  <polygon points="212,300 464,300 420,180"               style="fill:var(--da-blue-light)"/>
</svg>
```
Keep the SVG's aspect ratio (no `preserveAspectRatio="none"`) — stretching changes the
angles.

Use one Core Signature per surface.

## Section dividers

Slanted edge between a blue band and white, echoing the diagonal language (don't combine
with a Core Signature on the same band):
```css
.slant-top { clip-path: polygon(0 6%, 100% 0, 100% 100%, 0 100%); }    /* angled top edge */
.slant-bottom { clip-path: polygon(0 0, 100% 0, 100% 94%, 0 100%); }   /* angled bottom edge */
```
Apply to a blue `.section` so its edge cuts diagonally against the next white section.

## Decorative watermark / backdrop

A faint oversized triangle behind a hero/quote — subtle, never competing
with text:
```css
.watermark { position:relative; overflow:hidden; }
.watermark > .mark { position:absolute; right:-40px; bottom:-40px; width:280px; opacity:.06; pointer-events:none; }
```
Keep opacity ≤ 0.08 and behind content. On blue backgrounds use white at low opacity.

## Data visualization palette

For charts/graphs (dashboards, reports). Order matters — start with brand blue, then the
supporting blues, then bring in accent hues only when you need more than three series.

```js
// Sequential / single-metric (light → dark): use the brand-blue tint ladder
const sequentialBlues = ['#E5EDFE','#B2C9FC','#80A6FA','#467DFA','#1A5FF5','#004DF4'];

// Categorical (multi-series): blues first, accents to extend
const categorical = ['#004DF4','#00E5F9','#467DFA','#4B53F2','#FF8533','#88F2CB','#FF6BFF','#F2F250'];

// Semantic: up/good vs down/bad
const semantic = { positive:'#1E9E5A', negative:'#E23B3B', neutral:'#5B6472' };
```
Chart rules: gridlines in `--da-line`; axis labels in `--da-slate`; one highlighted
series in brand blue with the rest muted; tooltips on `--da-ink` with white text. Avoid
rainbow palettes — lead with blue, stay restrained. On corporate dashboards (Brand C.I.)
stay on the blues: `--da-blue`, `--da-blue-light`, `--da-cyan`, then tints such as
`--da-blue-30` — don't reach for the accent hues.

**Chart building blocks.** `assets/example-dashboard.html` has token-driven, dependency-free
versions to copy or to restyle a chart library after: a line/area chart with a dashed
target line, a donut with a center total, a bar chart with one highlighted bar, KPI
sparklines, and progress meters. Label values directly or in a legend, put gridlines on
round numbers, and give each chart an `aria-label` that states what it shows.

## Iconography

- Style: **line / outline icons**, ~1.75px stroke, rounded caps/joins — clean and modern
  to match Poppins. (Lucide, Phosphor, or Material Symbols Outlined all fit.)
- Default icon color `--color-text-muted`; active/brand icons `--color-primary`.
- Don't mix filled and outline icon sets in the same UI.
- Keep a consistent box (e.g. 20px or 24px) and optical alignment with text.
- Ship icons as an inline SVG sprite and reference them with `<use>`; the `.icon` class and
  the icon-button pattern are in `references/components.md` → Icons & icon buttons.
- Don't use Unicode symbols or emoji (▦ ⚙ ▲) as icons.

## Imagery & photo treatment

- Prefer bright, optimistic, people-and-work imagery (the brand's "work & play" Active
  Attitude). Lots of light, clean backgrounds.
- For text over photos, add a brand-blue overlay (`rgba(0,77,244,.55)`) or place text on
  a solid blue block beside the image — never put the logo on a busy photo (use the white
  logo on a solid area).
- Rounded corners (`--radius-lg`) on photos to match cards.

## Do / Don't

**Do** keep the motif flat and at its fixed angles; lead visuals with blue; use cyan as the spark;
keep decoration subtle and behind content.

**Don't** add gradients/shadows/3D to the motif or logo; don't stretch, rotate, or flip
the motif, or run text or the logo across its cyan / light-blue fields; don't use the advertising accent
colors on corporate dashboards; don't build busy rainbow charts; don't let watermarks
reduce text contrast below WCAG AA.
