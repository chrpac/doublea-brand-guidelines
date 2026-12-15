# Visual Graphics

Decorative and data-visual elements that carry the Double A look beyond plain
components. Built on the three brand blues. See `references/design-language.md` for the
"Core Signature 1" concept; this file is the practical toolbox. All use the tokens.

## Contents
- [Core Signature 1 — toolbox](#core-signature-1--toolbox)
- [Core Signature 2 — pinwheel](#core-signature-2--pinwheel)
- [Section dividers](#section-dividers)
- [Decorative watermark / backdrop](#decorative-watermark--backdrop)
- [Data visualization palette](#data-visualization-palette)
- [Iconography](#iconography)
- [Imagery & photo treatment](#imagery--photo-treatment)
- [Do / Don't](#do--dont)

## Core Signature 1 — toolbox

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

## Core Signature 2 — pinwheel

A full-bleed brand-blue surface with translucent shards arranged like a pinwheel around a
calm, empty centre. Each shard is brightest (cyan) at one corner and fades into the blue
at the other. The guideline uses it for PowerPoint covers and divider pages; on the web,
use it where a whole surface is blue and carries little text — a sign-in brand panel, a
cover or divider section, a full-height hero. Concept and rules:
`references/design-language.md` → Core Signature 2.

There are two artworks, redrawn from the guideline's examples. Pick the one closer to the
surface's shape; `slice` crops instead of stretching, so the shard angles survive.

**Portrait** (taller than wide, or about square — e.g. a sign-in panel). Calm centre at
about **58% across, 60% down**:
```html
<svg class="da-signature-2" viewBox="0 0 1117 1615" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <defs>
    <linearGradient id="cs2p" gradientUnits="userSpaceOnUse"><stop offset="0" style="stop-color:var(--da-cyan);stop-opacity:.78"/><stop offset="1" style="stop-color:var(--da-blue-light);stop-opacity:0"/></linearGradient>
    <linearGradient id="cs2p-1" href="#cs2p" x1="240" y1="470" x2="560" y2="-40"/>
    <linearGradient id="cs2p-2" href="#cs2p" x1="10" y1="640" x2="700" y2="330"/>
    <linearGradient id="cs2p-3" href="#cs2p" x1="460" y1="270" x2="980" y2="200"/>
    <linearGradient id="cs2p-4" href="#cs2p" x1="780" y1="160" x2="1117" y2="260"/>
    <linearGradient id="cs2p-5" href="#cs2p" x1="10" y1="960" x2="320" y2="800"/>
    <linearGradient id="cs2p-6" href="#cs2p" x1="90" y1="1210" x2="300" y2="1020"/>
    <linearGradient id="cs2p-7" href="#cs2p" x1="240" y1="1420" x2="330" y2="1270"/>
    <linearGradient id="cs2p-8" href="#cs2p" x1="470" y1="1510" x2="560" y2="1380"/>
    <linearGradient id="cs2p-9" href="#cs2p" x1="740" y1="1460" x2="750" y2="1330"/>
    <linearGradient id="cs2p-10" href="#cs2p" x1="1095" y1="1460" x2="930" y2="1400"/>
    <linearGradient id="cs2p-11" href="#cs2p" x1="1100" y1="1100" x2="1040" y2="1180"/>
  </defs>
  <polygon fill="url(#cs2p-1)" opacity="0.75" points="210,0 222,508 838,592 920,280 760,0"/>
  <polygon fill="url(#cs2p-2)" opacity="0.8" points="0,338 640,230 780,652 28,773 0,705"/>
  <polygon fill="url(#cs2p-3)" points="432,260 540,0 900,0 1030,480 957,588"/>
  <polygon fill="url(#cs2p-4)" opacity="0.95" points="766,140 920,0 1117,0 1117,660 1105,660"/>
  <polygon fill="url(#cs2p-5)" opacity="0.8" points="0,770 300,790 345,838 13,972 0,960"/>
  <polygon fill="url(#cs2p-6)" opacity="0.9" points="0,1000 150,980 340,1040 107,1218 0,1162"/>
  <polygon fill="url(#cs2p-7)" opacity="0.7" points="143,1404 300,1427 395,1265 250,1265"/>
  <polygon fill="url(#cs2p-8)" opacity="0.6" points="418,1518 540,1497 572,1360 450,1420"/>
  <polygon fill="url(#cs2p-9)" opacity="0.5" points="697,1475 785,1427 775,1320 700,1340"/>
  <polygon fill="url(#cs2p-10)" opacity="0.95" points="925,1563 1098,1460 1005,1245 930,1265"/>
  <polygon fill="url(#cs2p-11)" opacity="0.5" points="1040,1170 1095,1082 1117,1095 1117,1220"/>
</svg>
```

**Landscape** (wider than tall — covers, heroes, banners). Calm centre at about **60%
across, 72% down** at 16:9. For banners wider than about 2:1, switch to
`preserveAspectRatio="xMidYMax slice"`; the calm centre then sits about 60% across,
60% down:
```html
<svg class="da-signature-2" viewBox="0 0 1244 960" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <defs>
    <linearGradient id="cs2l" gradientUnits="userSpaceOnUse"><stop offset="0" style="stop-color:var(--da-cyan);stop-opacity:.78"/><stop offset="1" style="stop-color:var(--da-blue-light);stop-opacity:0"/></linearGradient>
    <linearGradient id="cs2l-1" href="#cs2l" x1="430" y1="420" x2="680" y2="20"/>
    <linearGradient id="cs2l-2" href="#cs2l" x1="250" y1="600" x2="760" y2="300"/>
    <linearGradient id="cs2l-3" href="#cs2l" x1="590" y1="260" x2="990" y2="150"/>
    <linearGradient id="cs2l-4" href="#cs2l" x1="820" y1="180" x2="1200" y2="150"/>
    <linearGradient id="cs2l-5" href="#cs2l" x1="1120" y1="200" x2="1244" y2="600"/>
    <linearGradient id="cs2l-6" href="#cs2l" x1="240" y1="760" x2="470" y2="560"/>
    <linearGradient id="cs2l-7" href="#cs2l" x1="310" y1="940" x2="470" y2="770"/>
    <linearGradient id="cs2l-8" href="#cs2l" x1="1230" y1="560" x2="1150" y2="760"/>
    <linearGradient id="cs2l-9" href="#cs2l" x1="1240" y1="740" x2="1080" y2="920"/>
    <linearGradient id="cs2l-10" href="#cs2l" x1="1230" y1="955" x2="1030" y2="880"/>
  </defs>
  <polygon fill="url(#cs2l-1)" opacity="0.75" points="400,40 410,433 856,493 905,300 800,0 400,0"/>
  <polygon fill="url(#cs2l-2)" opacity="0.8" points="152,326 700,236 812,537 268,626"/>
  <polygon fill="url(#cs2l-3)" points="562,253 668,0 1010,0 990,440 942,491"/>
  <polygon fill="url(#cs2l-4)" opacity="0.95" points="805,165 985,0 1244,0 1244,420 1050,543"/>
  <polygon fill="url(#cs2l-5)" opacity="0.9" points="1106,183 1244,153 1244,640 1132,633"/>
  <polygon fill="url(#cs2l-6)" opacity="0.85" points="90,608 330,520 505,672 258,770"/>
  <polygon fill="url(#cs2l-7)" opacity="0.8" points="162,862 330,750 500,810 326,948"/>
  <polygon fill="url(#cs2l-8)" opacity="0.7" points="1113,725 1244,533 1244,840"/>
  <polygon fill="url(#cs2l-9)" opacity="0.7" points="1058,752 1244,712 1244,960 1070,960"/>
  <polygon fill="url(#cs2l-10)" opacity="0.9" points="1005,895 1043,850 1244,960 1020,960"/>
</svg>
```

```css
.cs2-surface { position:relative; overflow:hidden; background:var(--da-blue); color:var(--color-text-on-dark); }
.da-signature-2 { position:absolute; inset:0; width:100%; height:100%; pointer-events:none; }
.cs2-surface > :not(.da-signature-2) { position:relative; }            /* content above the shards */
.cs2-text { position:absolute; left:58%; top:60%; translate:-50% -50%;  /* the calm centre */
  width:min(24rem,80%); text-align:center; }
```
- **Text goes in the calm centre only**, never over a shard. Check every line against the
  lightest pixel behind it: 4.5:1 for normal text, 3:1 for large headlines.
- **Logo:** the white logotype in a corner with little shard behind it (top-left on the
  portrait artwork).
- Shards may fade in on load (staggered opacity); don't rotate or spin them.
- Gradient ids (`cs2p…`, `cs2l…`) must be unique on the page — rename them if you use
  the same artwork twice.
- Don't combine it with a Core Signature 1 on the same surface, and keep the shards to
  cyan and light blue on brand blue.
- The shard geometry is redrawn from the guideline images. If the brand team can supply
  the original vector artwork, use that instead.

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

**Do** keep the Core Signature flat and at its fixed angles; lead visuals with blue; use cyan as the spark;
keep decoration subtle and behind content.

**Don't** add gradients/shadows/3D to Core Signature 1 or the logo (Core
Signature 2 is the only graphic with gradients); don't stretch, rotate, or flip
the motif, or run text or the logo across its cyan / light-blue fields; don't use the advertising accent
colors on corporate dashboards; don't build busy rainbow charts; don't let watermarks
reduce text contrast below WCAG AA.
