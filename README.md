# Double A — Brand Guidelines Skill

**Version 2.3** · [Changelog](CHANGELOG.md)

The official Double A design system — colors, logo, typography, motifs and components —
packaged as a skill, so every team builds websites, apps and dashboards that look
consistent. Based on the *Brand Visual Identity Design Guidelines 2023*. It follows the
open [Agent Skills](https://agentskills.io) format, so it works in Claude Code, Codex,
Antigravity, Gemini CLI, ChatGPT and other agents that support it.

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

## Install

Install it machine-wide (available in every project) or per project (shared with the
team through the repo). The quickest route is the
[`skills`](https://github.com/vercel-labs/skills) CLI, which installs for several agents
in one command. The repo must be public for it to work.

### Where each agent looks

| Agent | Machine-wide | Per project | Call it yourself |
|-------|--------------|-------------|------------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` | `/doublea-brand-guidelines` |
| Codex (CLI, IDE extension) | `~/.agents/skills/` | `.agents/skills/` | type `$` and pick it, or `/skills` |
| Antigravity (IDE, CLI) | `~/.gemini/config/skills/` or `~/.agents/skills/` | `.agents/skills/` | `/doublea-brand-guidelines` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` | automatic; `/skills list` to check |
| ChatGPT | upload — see [below](#chatgpt) | — | type `@` and pick it |

Every agent also picks the skill up on its own when you ask for Double A UI. On Windows,
`~` is your user folder (`%USERPROFILE%`, e.g. `C:\Users\you`).

- **Codex** also reads every `.agents/skills/` from the working directory up to the repo
  root. If the skill doesn't appear after installing, restart Codex.
- **Gemini CLI** asks for permission the first time it activates a skill. It has been
  replaced by Antigravity CLI; prefer Antigravity for new setups.

### Machine-wide — every agent on this computer

One install serves Claude Code, Codex, Antigravity, Gemini CLI and any other agent you
name. Needs [Node.js](https://nodejs.org) for `npx`.

**macOS / Linux**

```bash
# The CLI asks which agents to install for
npx skills add chrpac/doublea-brand-guidelines -g

# Or name the agents and skip the prompts
npx skills add chrpac/doublea-brand-guidelines -g -y \
  -a claude-code -a codex -a antigravity -a gemini-cli

# Or every agent the CLI supports
npx skills add chrpac/doublea-brand-guidelines -g --all
```

**Windows** (PowerShell)

```powershell
# The CLI asks which agents to install for
npx skills add chrpac/doublea-brand-guidelines -g --copy

# Or name the agents and skip the prompts
npx skills add chrpac/doublea-brand-guidelines -g -y --copy -a claude-code -a codex -a antigravity -a gemini-cli
```

The CLI keeps one copy in `~/.agents/skills/doublea-brand-guidelines` and links each
agent's own folder to it, so one update reaches all of them. `--copy` gives each agent
its own copy instead of a link; use it on Windows, where creating symlinks needs
Developer Mode or an administrator shell. Other agent names (`cursor`,
`github-copilot`, `opencode`, `windsurf`, …) are in the CLI's
[agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

**Without `npx`** — clone into the shared folder, which Codex, Antigravity and Gemini CLI
read directly, then link Claude Code to it.

macOS / Linux:

```bash
git clone https://github.com/chrpac/doublea-brand-guidelines.git \
  ~/.agents/skills/doublea-brand-guidelines

mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/doublea-brand-guidelines ~/.claude/skills/doublea-brand-guidelines
```

Windows (PowerShell; a junction needs no administrator rights):

```powershell
git clone https://github.com/chrpac/doublea-brand-guidelines.git "$HOME\.agents\skills\doublea-brand-guidelines"

New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.claude\skills\doublea-brand-guidelines" -Target "$HOME\.agents\skills\doublea-brand-guidelines"
```

### Per project — shared with the team

```bash
# Run in the project root; the CLI asks which agents to install for
npx skills add chrpac/doublea-brand-guidelines

# Preview without installing
npx skills add chrpac/doublea-brand-guidelines --list
```

This puts the skill in `.agents/skills/` (and links `.claude/skills/` for Claude Code).
Commit those folders.

### ChatGPT

Skills are available on ChatGPT Business, Enterprise, Healthcare and Edu, subject to
workspace settings. Build a zip of the skill, then upload it:

```bash
git clone https://github.com/chrpac/doublea-brand-guidelines.git && cd doublea-brand-guidelines
git archive --format=zip --prefix=doublea-brand-guidelines/ \
  -o doublea-brand-guidelines.zip HEAD SKILL.md references assets
```

1. In ChatGPT, open **Plugins** in the sidebar → **Plugin Directory** → **Skills** tab.
2. Choose **Add** → **Upload from your computer** and pick the zip.
3. To give it to colleagues, open the skill's **•••** menu → **Share** (people, groups
   or the whole workspace, if your admin allows it).

The same zip can be uploaded to claude.ai as a custom skill.

### Using it

Ask the agent to "build a landing page / dashboard / login page for Double A" — the
skill triggers on its own. To be sure it's used, call it yourself as shown in the table.

## Update

```bash
# Installed with npx skills (drop -g for a project install)
npx skills update doublea-brand-guidelines -g

# Cloned by hand (macOS / Linux)
cd ~/.agents/skills/doublea-brand-guidelines && git pull

# Cloned by hand (Windows PowerShell)
git -C "$HOME\.agents\skills\doublea-brand-guidelines" pull
```

ChatGPT and claude.ai uploads don't update themselves: build a new zip and upload it
again.

## TODO before wide rollout

`assets/logo-primary.webp` and `assets/logo-white.webp` are the real Double A logotype but
small rasters (193×28 px). Replace them with the **official vector logo files**. Search
the repo for `TODO(brand-owner)`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version, including the steps
for upgrading from 1.x to 2.0.

## Maintainers

Brand owner / design system team. Open a PR for changes; keep `assets/tokens.css` as the
single source of truth and update `references/colors.md` to match.
