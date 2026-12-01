---
name: theory-vs-reality
description: Audit planned behaviour (tickets, ADRs, GitLab wiki, past discussions) against built code using parallel read-only checks and a blind-verdict HTML checklist.
disable-model-invocation: true
---

# theory-vs-reality

Compare what was planned ("theory") against what the code actually does ("reality"). Produce a cold-run verification checklist—concrete enough that a person can run each item without reading the plan or code—with pre-filled agent verdicts hidden by default so the user forms their own opinion first.

Read-only audit: inspect code and docs only; do not edit application code or run mutating commands.

## 1. Gather the theory

Accept any source the user gives or points to:
- **Tickets:** Jira tickets (or GitLab/GitHub issues) and their comments.
- **Repo docs:** ADRs, plan files, READMEs.
- **GitLab wiki** pages.
- **Past discussions:** PR/MR descriptions and review threads, earlier chat threads, pasted notes, or `/tmp` snapshots.

If the source is ambiguous, ask once. When sources disagree (e.g., a later ADR or ticket comment overrides an earlier plan), treat the newest decided source as active theory and record the conflict as a finding.

Done when every named source is read and any source conflicts are noted.

## 2. Distill human-observable criteria

Extract only criteria that surface to a human end user—what they see, click, run, read, or get blocked by. Omit internal-only details (schema, refactors, private helpers) unless they affect UX.

Group items under short feature headings and assign permanent sequential numbers (`1`, `2`, `3`…) across the whole audit so feedback stays unambiguous (`"fix 3 and 7"`). For each item keep:
- `id` — sequential integer (`1`, `2`, …)
- `section` — short feature/story heading
- `title` — ≤8-word headline
- `intent` — one line of what the user should be able to do

If no human-observable criteria exist, say so plainly and stop.

Done when every user-facing claim from the theory is mapped to a numbered item.

## 3. Discover recipes & verify in parallel

Fan out read-only subagents in parallel (up to ~10 per batch) using the **checking / retrieval** tier in `favorite-harness-and-models` (fast, low-cost models). Give each worker one item (or a small coherent slice), the workspace path, and likely doc/script locations (`README.md`, `docs/`, `scripts/`, `e2e/`, `fixtures/`, `package.json`, `Makefile`).

Each worker returns JSON per item:

```json
{
  "id": 1,
  "recipe": {
    "setup": ["command + concrete URL (e.g. http://localhost:3000/path)", "seed user + defining file"],
    "steps": ["1. single physical user action (click, run copy-pasteable command, upload fixture path)"],
    "look_for_pass": "specific visible signal (text, badge, exit code, file)",
    "look_for_fail": "specific failure signal"
  },
  "recipe_gaps": "optional — what could not be confirmed from the repo and why",
  "verdict": {
    "status": "pass|fail|partial|unknown",
    "observable": "plain-English description of what the user would actually see",
    "code_pointer": "path/file.ext:line"
  }
}
```

Rules for workers:
- **Concrete recipes:** copy-pasteable commands, explicit hosts/ports, repo-relative fixture paths, concrete wait durations (`~15s`). Never restate the criterion in place of steps.
- **Honest gaps:** if an item is too unbuilt or undocumented to derive a recipe, leave the gap explicit in `recipe_gaps` rather than inventing URLs or commands.
- **Code-grounded verdicts:** `pass` (wired up end-to-end), `fail` (missing or broken), `partial` (works only on some paths—name which), `unknown` (requires live env or external service). Retry a failed worker once.

Done when every item has a JSON result (or an explicit failure note after one retry).

## 4. Render & hand off

Render the audit using `write-html-artifacts` (`~/.agents/skills/write-html-artifacts/SKILL.md`):
- **Default (quick audit in T3 Code):** render inline (`patterns/inline/guide.md` → `html_preview` → `html_render`).
- **Hands-on / shareable walkthrough** (when asked for a file, or for large audits): build a single standalone offline HTML file at `<cwd>/<project>-theory-vs-reality-<YYYYMMDD-HHmm>.html` (`page.py` or `patterns/checklist/`), and open it (`open <path>` on macOS, `xdg-open <path>` on Linux).

Required UI elements regardless of route:
- **Filter & tally bar:** counts by status (`✅ pass`, `❌ fail`, `⚠️ partial`, `❓ unknown`), source-conflict callout if any, and filter chips.
- **Per-item card/row:** sequential ID, title, user verdict selector + notes field, the cold-run **How to test** block (Setup, Steps, Look for ✅ / ❌, plus `recipe_gaps` if present), and a collapsed-by-default **`Reveal pre-filled verdict`** disclosure showing the agent's status, observable note, and `file:line` pointer.
- **Copy markdown button:** exports annotated items with ID, user status, pre-filled verdict, code pointer, and notes.

End the reply with a one-line tally and starting point:
`📊 <N> items · ✅ X · ❌ Y · ⚠️ Z · ❓ W — start with the ❌s, then the ⚠️s.`
