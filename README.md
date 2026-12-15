# Double A — Brand Guidelines Skill

**Version 2.2** · [Changelog](CHANGELOG.md)

Claude Code/Cowork **skill** ที่รวม design system ทางการของ Double A (สี โลโก้ ตัวอักษร
motif และ component) เพื่อให้ทุกคนในบริษัทออกแบบเว็บ/แอป/แดชบอร์ดให้ออกมาเป็นแนวเดียวกัน
อ้างอิงจาก *Brand Visual Identity Design Guidelines 2023*.

A shared design-system skill so every team builds on-brand UI consistently.

## What's inside

```
doublea-brand-guidelines/
├── SKILL.md                  # entry point: when to use + workflow
├── CHANGELOG.md              # version history
├── references/               # loaded on demand
│   ├── colors.md             # palette (HEX + Pantone/CMYK), ratios, contrast
│   ├── typography.md         # Poppins (EN) + Prompt (TH)
│   ├── logos.md              # logo variants + 9 misuse rules
│   ├── design-language.md    # Core Signature motif, personality, surface modes
│   ├── components.md         # buttons, sidebar, cards, tables, modals… (13 groups)
│   ├── layouts.md            # landing page, dashboard app shell, auth, article
│   └── graphics.md           # motif variants, data-viz palette, icons
└── assets/
    ├── tokens.css            # canonical CSS variables (single source of truth)
    ├── logo-primary.webp / logo-white.webp
    ├── example-landing.html  # reference marketing page
    ├── example-dashboard.html# reference dashboard (sidebar shell, charts, table)
    └── example-login.html    # reference sign-in page
```

## Install (Claude Code)

### Quickest — `npx skills`

The repo has a `SKILL.md` at its root, so the [`skills`](https://github.com/vercel-labs/skills)
CLI can install it from GitHub directly (repo must be public):

```bash
# Into the current project (recommended)
npx skills add chrpac/doublea-brand-guidelines

# Preview without installing
npx skills add chrpac/doublea-brand-guidelines --list
```

### Manual — git clone

Clone into your skills directory:

```bash
# Personal (available in all your sessions)
git clone https://github.com/chrpac/doublea-brand-guidelines.git \
  ~/.claude/skills/doublea-brand-guidelines

# OR per-project & shared with the team via the project repo
git clone https://github.com/chrpac/doublea-brand-guidelines.git \
  .claude/skills/doublea-brand-guidelines
```

Then just ask Claude to "build a landing page / dashboard for Double A" — the skill
triggers automatically.

## Update

```bash
cd ~/.claude/skills/doublea-brand-guidelines && git pull
```

## TODO before wide rollout

`assets/logo-primary.webp` and `assets/logo-white.webp` are the real Double A logotype but
small rasters (193×28 px). Replace them with the **official vector logo files**. Search
the repo for `TODO(brand-owner)`.

## Changelog

ดูประวัติการเปลี่ยนแปลงของแต่ละเวอร์ชันได้ที่ [CHANGELOG.md](CHANGELOG.md)

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version, including the steps
for upgrading from 1.x to 2.0.

## Maintainers

Brand owner / design system team. Open a PR for changes; keep `assets/tokens.css` as the
single source of truth and update `references/colors.md` to match.
