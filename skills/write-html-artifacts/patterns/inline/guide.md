# Inline chat visual guide (T3 Code `html_preview` / `html_render`)

Use this route when showing a chart, diagram, comparison, mockup, or interactive explainer directly inside a T3 Code thread. Do not use `page.py` or `render.py` here—T3 Code supplies the frame, theme, and base typography.

## Shell contract

- Leave `html`, `body`, and the outermost wrapper **transparent**: no background color, no outer card or border, no banner title, and no extra side padding (T3 adds an 8px gutter).
- Omit sticky top bars, theme switches, and external network fonts/scripts—keep `<style>` and `<script>` inline and self-contained.
- Use fluid widths (`728px` desktop, `~360px` phone) with no horizontal page overflow.
- Let content determine height: never set `vh` units or `height: 100%` on `html` or `body`. Give charts and canvases explicit pixel heights (e.g., `height: 260px`).
- Any inner box that needs its own surface gets `padding: 16px`, `border-radius: var(--radius)`, and `background: var(--card)` (with `1px solid var(--border)`).

## Theme tokens

Use T3's `:root` CSS variables instead of hardcoded hex colors so the visual adapts seamlessly to light and dark modes:

- **Surfaces & borders:** `--background`, `--card`, `--popover`, `--secondary`, `--muted`, `--code-background`, `--border`, `--ring`
- **Text & accents:** `--foreground`, `--muted-foreground`, `--primary`, `--accent`, `--accent-surface`
- **Status:** `--success`, `--warning`, `--warning-surface`, `--destructive`, `--destructive-surface`, `--info` (most have `-foreground`)
- **Series & scale:** `--chart-1` through `--chart-6`, `--radius`, `--font-sans`, `--font-mono`

## Making it expressive & readable

- **Lead with the visual:** open with a KPI stat row, chart, interactive tabs/filters, or a crisp comparison grid—skip prose walls.
- **Give it personality:** use `--chart-1..6` and `*-surface` tints for category differentiation, subtle left accent bars on callouts, hover highlights on interactive cards/bars, and clean inline SVG diagrams.
- **Keep readability strict:** clear visual hierarchy, `font-variant-numeric: tabular-nums` on numbers, ≥4.5:1 contrast, real `<button>` elements with focus rings (`var(--ring)`), and graceful stacking below `480px`.
- **Interactive controls:** pill filters, view toggles, collapsible `<details>`, tooltips on hover/focus, and copy buttons for literal commands work well inside inline frames.

## Preview & render

1. Call `html_preview` with the HTML file path (or inline HTML). Check the rendered PNG and console output; preview both `dark` and `light` if you used custom SVG colors or tinted surfaces, and check `width: 390` if the layout has multi-column grids.
2. Pass the returned `contentHeight` to `html_render` (with a concise `title`). Do not restate the visual in text below it.
