# Typography

Official brand typefaces from the Double A Brand Visual Identity Guidelines 2023:

- **English → Poppins** (weights shown in the guide: Regular, SemiBold, Bold, Extra Bold; Light is also available)
- **Thai → Prompt** (weights: Light, Regular, SemiBold, Bold)

Both are free on Google Fonts and cover their scripts cleanly, so use them directly on
the web. Keep these two as the only families — don't introduce others.

> Note: the *logotype* "Double A" is a custom italic mark (Creato Display) and is part
> of the **logo**, not a text typeface. Never set body or headline text in an italic
> logo style — use Poppins/Prompt for all real copy.

## Font stack

```css
--font-sans: "Prompt", "Poppins", -apple-system, "Segoe UI", Roboto, sans-serif;
--font-display: "Poppins", "Prompt", sans-serif;
```

Prompt is listed first so Thai glyphs use the Thai brand face; Poppins handles Latin.
For predominantly-English pages you can lead with Poppins instead.

Load from Google Fonts:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800&family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

## Type scale

| Token | Size | Use |
|-------|------|-----|
| `--text-4xl` | 52px | Hero headline (desktop) |
| `--text-3xl` | 40px | Page H1 |
| `--text-2xl` | 32px | Section H2 / "HEADLINE" |
| `--text-xl` | 24px | Card title / H3 |
| `--text-lg` | 20px | Lead paragraph / "SUB-HEADLINE" |
| `--text-base` | 16px | Body (minimum for paragraphs) |
| `--text-sm` | 14px | Captions, labels |
| `--text-xs` | 12px | Fine print, overlines |

The guideline's content layouts use a **HEADLINE** (bold, brand blue) with a smaller
**SUB-HEADLINE** beneath it, then body text — mirror that hierarchy.

## Weights & line-height

- Headlines: `--weight-bold` (700) / `--weight-extrabold` (800). Brand blue or ink.
- Sub-headlines / labels: `--weight-semibold` (600).
- Body: `--weight-regular` (400).
- Body line-height `--leading-normal` (1.6); headlines `--leading-tight` (1.2).
- Thai needs breathing room — don't drop paragraph line-height below ~1.5, and never
  letter-space Thai (it breaks the script). Light tracking is fine only on short Latin
  overlines/labels.

## Rules

- Headlines in brand blue (`#004DF4`) or ink — the guide favors blue headlines on white.
- Never use cyan/light-blue for running text (contrast too low).
- Keep ~2–3 sizes per content area; hierarchy comes from size + weight + color.
- Comfortable line length: ~60–75 characters Latin, a little shorter for Thai.
