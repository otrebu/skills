# Standalone page palettes & expressive blocks

`flavour.css` defaults to **Sage Editorial** (calm green-grey), which fits checklists, runbooks, and audits. For reports, explainers, dashboards, and demos, vary the mood with a contrast-checked palette and expressive layout blocks passed via `page.py --css extra.css`.

Every palette below is verified ≥4.5:1 in both Light and Dark across all required token pairs (including primary buttons). Always override all three selectors (`:root`, `:root[data-theme="dark"]`, and `@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){...}}`) so System, Light, and Dark stay consistent.

## Drop-in palettes

### Cobalt Studio *(technical reports, benchmarks, architecture)*
```css
:root{--bg:#f6f8fb;--surface:#ffffff;--text:#1b2638;--muted:#4c5b70;--line:#d4dce7;--accent:#1e50a2;--soft:#e6eef9;--focus:#1652b8;--radius:8px}
:root[data-theme="dark"]{--bg:#121824;--surface:#1b2333;--text:#e6edf7;--muted:#9fb0c7;--line:#324057;--accent:#7eb2ff;--soft:#20314d;--focus:#7eb2ff}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121824;--surface:#1b2333;--text:#e6edf7;--muted:#9fb0c7;--line:#324057;--accent:#7eb2ff;--soft:#20314d;--focus:#7eb2ff}}
```

### Terracotta Sun *(narratives, retrospectives, roadmaps, explainers)*
```css
:root{--bg:#fbf7f2;--surface:#ffffff;--text:#2e221b;--muted:#67564b;--line:#e2d7cb;--accent:#a63e1b;--soft:#f6e7dc;--focus:#b5431c;--radius:8px}
:root[data-theme="dark"]{--bg:#1c1714;--surface:#261f1b;--text:#f3eae2;--muted:#bfb0a3;--line:#473c35;--accent:#f29972;--soft:#3d281f;--focus:#f29972}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1c1714;--surface:#261f1b;--text:#f3eae2;--muted:#bfb0a3;--line:#473c35;--accent:#f29972;--soft:#3d281f;--focus:#f29972}}
```

### Berry Ink *(product demos, comparisons, creative dashboards)*
```css
:root{--bg:#faf7fb;--surface:#ffffff;--text:#281d33;--muted:#5e4f6e;--line:#ddd4e6;--accent:#7b2cbf;--soft:#efe5f8;--focus:#7b2cbf;--radius:10px}
:root[data-theme="dark"]{--bg:#17131e;--surface:#221c2c;--text:#eee7f6;--muted:#b3a5c4;--line:#3f354f;--accent:#cf9eff;--soft:#332347;--focus:#cf9eff}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17131e;--surface:#221c2c;--text:#eee7f6;--muted:#b3a5c4;--line:#3f354f;--accent:#cf9eff;--soft:#332347;--focus:#cf9eff}}
```

### Citrus Pop *(playful explainers, interactive tools, metric snapshots)*
```css
:root{--bg:#f8faf7;--surface:#ffffff;--text:#1c2620;--muted:#4f5f55;--line:#d4dfd6;--accent:#0d6973;--soft:#e2f2f3;--focus:#0d6973;--radius:10px}
:root[data-theme="dark"]{--bg:#121a1a;--surface:#1b2626;--text:#e6f2f0;--muted:#9cb8b5;--line:#314545;--accent:#6cd8df;--soft:#1c393c;--focus:#6cd8df}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121a1a;--surface:#1b2626;--text:#e6f2f0;--muted:#9cb8b5;--line:#314545;--accent:#6cd8df;--soft:#1c393c;--focus:#6cd8df}}
```

## Expressive blocks (built on role tokens)

Add these via `--css` when a page benefits from stronger visual rhythm than plain prose:

```css
/* KPI / metric strip */
.kpi-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin:20px 0}
.kpi{background:var(--surface);border:1px solid var(--line);border-top:3px solid var(--accent);border-radius:var(--radius);padding:14px 16px}
.kpi-value{font:600 1.65rem/1.15 var(--mono);font-variant-numeric:tabular-nums;color:var(--text)}
.kpi-label{font-size:.74rem;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);margin-top:4px}

/* Bento / feature card grid */
.bento{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px;margin:20px 0}
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:18px;display:grid;gap:8px;align-content:start}
.card-accent{background:var(--soft);border-color:var(--accent)}

/* Hero accent banner */
.hero-band{background:var(--soft);border:1px solid var(--line);border-left:4px solid var(--accent);border-radius:var(--radius);padding:20px 22px;margin:16px 0}
```

## Guardrails

- Define every new color as a token in all three theme blocks; `page.py` checks contrast automatically and exits non-zero if any required pair drops below `4.5:1`.
- Keep one visual accent dominant; reserve `--risk-high`, `--risk-med`, and `--risk-low` for actual status or severity.
- Avoid fixed widths that force horizontal scroll at `390px`.
