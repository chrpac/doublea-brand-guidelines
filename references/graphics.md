# Visual Graphics

Decorative and data-visual elements that carry the Double A look beyond plain
components. Built on the three brand blues. See `references/design-language.md` for the
"Core Signature 1" concept; this file is the practical toolbox. All use the tokens.

## Contents
- [Core Signature motif — variants](#core-signature-motif--variants)
- [Section dividers](#section-dividers)
- [Decorative watermark / backdrop](#decorative-watermark--backdrop)
- [Data visualization palette](#data-visualization-palette)
- [Iconography](#iconography)
- [Imagery & photo treatment](#imagery--photo-treatment)
- [Do / Don't](#do--dont)

## Core Signature motif — variants

The angular triangle in brand-blue + cyan + light-blue. Keep it **flat color, clean
diagonal edges, no gradients, no noise.**

**Corner flourish (top-left):**
```css
.da-corner { position:relative; overflow:hidden; }
.da-corner::before { content:""; position:absolute; top:0; left:0; width:170px; height:130px; pointer-events:none;
  background:
    linear-gradient(135deg, var(--da-cyan) 0 38%, transparent 38%),
    linear-gradient(122deg, var(--da-blue) 0 60%, transparent 60%); }
```

**Header / hero band (inline SVG, scales to any width):**
```html
<svg viewBox="0 0 1200 320" preserveAspectRatio="none" aria-hidden="true" style="width:100%;height:100%">
  <polygon points="0,0 620,0 420,320 0,320"   fill="#004DF4"/>
  <polygon points="430,0 660,0 520,320 330,320" fill="#00E5F9"/>
  <polygon points="300,320 520,320 410,320"   fill="#467DFA"/>
</svg>
```

**Bottom-right accent (mirror of the corner):**
```css
.da-corner-br { position:relative; overflow:hidden; }
.da-corner-br::after { content:""; position:absolute; right:0; bottom:0; width:170px; height:130px; pointer-events:none;
  background:
    linear-gradient(-45deg, var(--da-cyan) 0 38%, transparent 38%),
    linear-gradient(-58deg, var(--da-blue) 0 60%, transparent 60%); }
```
Use one motif per surface — corner OR band, not both competing.

## Section dividers

Slanted edge between a blue band and white, echoing the diagonal language:
```css
.slant-top { clip-path: polygon(0 6%, 100% 0, 100% 100%, 0 100%); }    /* angled top edge */
.slant-bottom { clip-path: polygon(0 0, 100% 0, 100% 94%, 0 100%); }   /* angled bottom edge */
```
Apply to a blue `.section` so its edge cuts diagonally against the next white section.

## Decorative watermark / backdrop

A faint oversized Square Mark or triangle behind a hero/quote — subtle, never competing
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
rainbow palettes — lead with blue, stay restrained.

## Iconography

- Style: **line / outline icons**, ~1.75px stroke, rounded caps/joins — clean and modern
  to match Poppins. (Lucide, Phosphor, or Material Symbols Outlined all fit.)
- Default icon color `--color-text-muted`; active/brand icons `--color-primary`.
- Don't mix filled and outline icon sets in the same UI.
- Keep a consistent box (e.g. 20px or 24px) and optical alignment with text.

## Imagery & photo treatment

- Prefer bright, optimistic, people-and-work imagery (the brand's "work & play" Active
  Attitude). Lots of light, clean backgrounds.
- For text over photos, add a brand-blue overlay (`rgba(0,77,244,.55)`) or place text on
  a solid blue block beside the image — never put the logo on a busy photo (use the white
  logo on a solid area).
- Rounded corners (`--radius-lg`) on photos to match cards.

## Do / Don't

**Do** keep the motif flat and diagonal; lead visuals with blue; use cyan as the spark;
keep decoration subtle and behind content.

**Don't** add gradients/shadows/3D to the motif or logo; don't use the advertising accent
colors on corporate dashboards; don't build busy rainbow charts; don't let watermarks
reduce text contrast below WCAG AA.
