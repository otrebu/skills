---
name: write-html-artifacts
description: Build readable, distinctive HTML artifacts—inline chat visuals (T3 Code html_preview/html_render), standalone offline pages (reports, dashboards, explainers), and interactive checklists. Use whenever writing or restyling HTML.
---

# write-html-artifacts

High readability meets visual personality: crisp typography, ≥4.5:1 Light/Dark contrast, scannable layout rhythm, copy boxes for literal commands, and room to pick a fitting palette or expressive blocks when a page should feel lively rather than austere.

## 1. Pick the route

Choose the route that matches where the HTML lives, and load only that branch's reference:

- **Inline chat visual (T3 Code `html_preview` → `html_render`):** charts, comparisons, diagrams, mockups, or interactive widgets shown inside a thread. Read [`patterns/inline/guide.md`](patterns/inline/guide.md). Do not wrap with `page.py`.
- **Standalone checklist:** interactive item-by-item walkthroughs (UAT, runbooks, migrations, audits, acceptance lists). Read [`patterns/checklist/schema.md`](patterns/checklist/schema.md) and start from `patterns/checklist/example-content.json`. Keep the calm default sage theme unless asked otherwise.
- **Standalone offline page:** reports, dashboards, explainers, demos, or pages to open in a browser / publish. Read [`foundation/components.md`](foundation/components.md) for markup and [`foundation/palettes.md`](foundation/palettes.md) for contrast-checked palettes and expressive blocks (KPI strips, bento cards, hero bands).

Done when the route is chosen and its reference is loaded.

## 2. Write & style

- **Plain, literal prose:** direct wording with no metaphor or flourish, active voice, ≤25-word sentences, imperative steps with the condition first, and warnings before the step they affect. Give each step a bold lead-in and split multi-action steps into lettered substeps.
- **Expressive within guardrails:** vary palette, card layout, stat tiles, charts, and tasteful interactive controls (filters, tabs, disclosures) to fit the topic—while preserving clear hierarchy, tabular numerals, ≥4.5:1 contrast, and zero horizontal overflow on phone widths (`360–390px`).
- **Literal commands:** place commands in copy boxes (`command` in checklist JSON, `<pre data-copy>` in standalone body fragments) with undo commands beside mutating steps.

Done when content is drafted, every command has a copy box (and undo where mutating), and the visual direction fits the topic.

## 3. Build / render

- **Inline chat visual:** write a single self-contained HTML snippet/file following `patterns/inline/guide.md`.
- **Standalone page:** wrap the body fragment with `page.py` (adds CSP, embedded IBM Plex fonts + OFL licenses, `flavour.css`, `flavour.js`, and sticky theme/fold bar):
  ```sh
  python3 <skill-dir>/page.py body.html page.html --title "Build health report" [--css extra.css]
  ```
- **Standalone checklist:** render content JSON (and optionally extract from an earlier page):
  ```sh
  python3 <skill-dir>/patterns/checklist/render.py render content.json page.html [--origin https://host] [--storage prefix] [--forbid-host text]
  python3 <skill-dir>/patterns/checklist/render.py extract earlier.html content.json
  ```
  `--storage` isolates saved state (default `html-flavour`). Both scripts use only the Python standard library; `page.py` checks contrast on all token overrides and exits non-zero below `4.5:1`.

Done when the artifact builds cleanly with zero contrast failures.

## 4. Verify

- **Inline chat visual:** run `html_preview` (check PNG, `contentHeight`, console errors; preview both `dark` and `light` if custom SVG/surface styles exist, and `width: 390` for multi-column layouts), then display via `html_render` with the returned `contentHeight`.
- **Standalone checklist:** run the jsdom verifier (`--repo` with a checkout containing `jsdom`, `--jsdom <dir>`, or a global install):
  ```sh
  node <skill-dir>/patterns/checklist/verify.mjs page.html --repo <checkout> [--origin https://host] [--expected-count n] [--forbid-host text] [--example other.html] [--language-report report.json]
  ```
- **Every standalone page / checklist:** inspect the local `file://` page in a dedicated `agent-browser` session across **6 views** (`1280px` and `390px` × System, Light, Dark) after fonts load:
  - zero horizontal overflow (`document.documentElement.scrollWidth <= innerWidth`),
  - readable contrast across body/muted text, chips, links, and diagrams in both themes,
  - working disclosures, copy boxes (height fits content), and lightboxes if present,
  - zero network requests; close the browser session when done.

Done when verification passes with zero FAILs (a WARN on title word count is acceptable when a name cannot be shortened), required views are visually checked, and any browser session is closed.

## Downstream layers

Other skills (such as `uat-guide`) build on this skill's installed path (`~/.agents/skills/write-html-artifacts/…`). Keep existing foundation tokens, script flags, and `patterns/checklist/` contracts backwards-compatible.
