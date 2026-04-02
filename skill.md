---
name: design-system
description: Generate a standalone design-system.html file that visually documents a project's design tokens and UI components. This skill should be used when users want to create a single-page visual reference for colors, typography, spacing, radii, shadows, and component variants discovered from the codebase.
---

# Design System HTML Generator

Generate a standalone `design-system.html` file that visually documents the project's design tokens and UI components. All HTML must be self-contained — no build step required, openable by double-clicking.

## Execution strategy

Delegate the entire task to a `general-purpose` agent. Pass it all steps below as the prompt. This keeps all file reading and HTML generation out of the main context window. Only the final file path is returned.

## Step 1 — Discover design tokens

Search the project for design tokens in this priority order:

1. **`tailwind.config.js` / `tailwind.config.ts`** — extract `theme.extend.colors`, `theme.extend.fontFamily`, `theme.extend.borderRadius`, `theme.extend.boxShadow`
2. **CSS custom properties** — scan `*.css` files for `:root { --variable: value }` declarations
3. **Theme/token files** — look for `tokens.*`, `theme.*`, `variables.*`, `colors.*` in `src/` or `styles/`
4. **Component files** — if no dedicated token file exists, scan the most-used components for repeated color values, font sizes, and spacing patterns

Count the total number of tokens found across all categories. This count will be displayed in the page header.

## Step 2 — Discover typography

Look for:
- Font family declarations in CSS or config
- Font size scale (named or numeric)
- Font weight usage patterns
- Letter spacing and line height values in headings vs body text

## Step 3 — Discover components

If the CSS file already defines component utility classes (e.g. `.btn-primary`, `.panel-surface`, `.notice-*`), derive all component variants from those class definitions only — do not read `.tsx` / `.jsx` files.

Only scan component files (`.tsx`, `.jsx`, `.vue`, `.svelte`) if no component utility classes exist in the CSS, looking for:
- Button variants (primary, secondary, ghost, danger, etc.)
- Input/form field styles
- Badge and chip patterns
- Card patterns
- Navigation or header components

## Step 4 — Determine output path and write strategy

- If a `public/` folder exists → `public/design-system.html`
- If a `static/` folder exists → `static/design-system.html`
- Otherwise → `design-system.html` in the project root

Write the file using the Bash tool with a heredoc (`cat > path <<'HTMLEOF' ... HTMLEOF`) to avoid reading any existing file into context first.

## Step 5 — Generate the HTML file

Create a single self-contained HTML file with:

- **No external dependencies** except a Google Fonts import for the project font (or Inter as fallback)
- **Inline CSS only** — no separate stylesheet, no framework
- **CSS custom properties** at the top of the `<style>` block mirroring the project's token names

### Required sections (include all that have data):

1. **Page header** — project name + "Design System" subtitle, source file tokens were read from, and a token count badge (e.g. "42 tokens")
2. **Color Palette** — every color scale as swatches (width ~70px, height ~48px, border-radius 8px). Show shade number and hex value below each swatch. Light swatches (lightness > 93%) get a 1px border. Mark the primary/main shade with ★
3. **Semantic Colors** — success, warning, info, error as labelled chips with a colour dot
4. **Typography Scale** — each style rendered at its actual size with correct weight, tracking, and line-height. Show metadata (size · weight · tracking · usage) to the right
5. **Border Radius** — small squares rendered with each radius value, labelled with name, px value, and usage context
6. **Shadows** — white cards rendered with each shadow, labelled with name and usage
7. **Components** — real HTML/CSS versions of each discovered component variant, grouped by type (Buttons, Inputs, Badges, Cards, etc.) with a short label under each variant
8. **Footer** — source file path, date generated, token count, primary brand colour

### Style guidelines for the generated page:

- Background: `#fafafa` or the project's lightest neutral
- Max width: `1100px`, centred, padding `64px 48px`
- Section labels: `10px`, `600` weight, uppercase, `0.09em` tracking, muted colour, with a full-width hairline rule to the right
- Clean grid layouts — swatches in a flex row, components in a flex row with labels below
- The page should feel consistent with the project's own visual style (use the brand's primary colour for accents)

## Quality checks before saving

- Every colour value must be real — no placeholders or `#000000` fillers
- All font sizes must be rendered with the correct CSS (not just labelled)
- Component examples must use actual hex values from the tokens, not Tailwind class names
- The file must be openable by double-clicking (no server required)
- Token count in the header must match the actual number of distinct tokens found
