# design-system — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that scans any codebase and generates a standalone `design-system.html` — a single-page visual reference for your design tokens and UI components. No build step, no server, just open the file.

## What it generates

| Section | What you get |
|---------|-------------|
| **Color Palette** | Swatches for every color scale with hex values. Primary shade marked with ★ |
| **Semantic Colors** | Success / warning / info / error chips |
| **Typography Scale** | Each text style rendered at actual size with size, weight, tracking metadata |
| **Border Radius** | Squares rendered with each radius value |
| **Shadows** | Cards rendered with each shadow |
| **Components** | Real HTML/CSS previews of buttons, inputs, badges, cards, and more |
| **Token count** | Total tokens found displayed in the header and footer |

The output file is fully self-contained — one HTML file with inline CSS, openable by double-clicking.

## Installation

Copy `skill.md` into your Claude Code skills directory:

**macOS / Linux**
```bash
mkdir -p ~/.claude/skills/design-system
cp skill.md ~/.claude/skills/design-system/skill.md
```

**Windows**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\design-system"
Copy-Item skill.md "$env:USERPROFILE\.claude\skills\design-system\skill.md"
```

Then restart Claude Code (or start a new session) to pick up the skill.

## Usage

In any project, run:

```
/design-system
```

Claude will:
1. Discover tokens from `tailwind.config`, CSS custom properties, or theme/token files
2. Discover typography and component variants from your source files
3. Generate `design-system.html` (saved to `public/`, `static/`, or the project root)

## Token discovery priority

The skill searches in this order, using the first source that yields results:

1. `tailwind.config.js` / `tailwind.config.ts` — `theme.extend.*`
2. CSS `*.css` files — `:root { --variable: value }` declarations
3. Token/theme files — `tokens.*`, `theme.*`, `variables.*`, `colors.*`
4. Component files — scans for repeated color, font, and spacing patterns

## Requirements

- [Claude Code](https://claude.ai/code) (any plan)
- No project dependencies needed — the skill reads your existing source files

## Output example

```
MyApp / Design System          [42 tokens]
─────────────────────────────────────────
COLORS
  ■ #17347c  ■ #1e4799  ★■ #2557d6  ...

TYPOGRAPHY
  Heading 1   32px · 700 · -0.02em
  Body        16px · 400 · 0em

BORDER RADIUS
  sm  □ 4px    md  □ 8px    lg  □ 16px

COMPONENTS
  [Primary]  [Secondary]  [Ghost]  [Danger]
```

## License

MIT
