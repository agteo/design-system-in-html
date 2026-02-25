# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single Claude Code skill that generates a `design-system.html` page from any project's design tokens and components. The skill lives in `skill.md`.

## Editing the skill

`skill.md` is the only source file. It contains YAML frontmatter (`name`, `description`) followed by the instructions Claude follows when the skill is triggered.

- The `description` field controls when Claude auto-triggers the skill — keep it specific
- Instructions use imperative form ("Search for...", "Generate..."), not second person
- Each numbered step maps to a distinct phase of the HTML generation process

## Testing locally

To test changes, copy the updated `skill.md` to your local skills directory and start a new Claude Code session in any frontend project:

```bash
# macOS/Linux
cp skill.md ~/.claude/skills/design-system/skill.md

# Windows
Copy-Item skill.md "$env:USERPROFILE\.claude\skills\design-system\skill.md"
```

Then run `/design-system` in the target project.

## What a good output looks like

The generated HTML should:
- Open by double-clicking (no server)
- Show actual rendered colors, not placeholders
- Display component variants using real hex values (not Tailwind class names)
- Include a token count badge in the header matching the number of tokens found
