# skills

My agent skills, distributable via [`npx skills`](https://github.com/vercel-labs/skills).

Each subfolder is one skill — a `SKILL.md` with YAML frontmatter and a markdown body. Once installed, the skill lives in `~/.agents/skills/<name>/`, the canonical pool that Claude Code, Codex, Cursor, and 50+ other agents read from.

## Skills

| Skill | What it does |
|---|---|
| [`create-browser-workflow-skill`](./skills/create-browser-workflow-skill) | Builds a skill that operates one web application through the agent-browser CLI: persistent, verified login; application knowledge captured as intent and expected state; optional Recorder or Puppeteer replay behind a reference. |
| [`favorite-harness-and-models`](./skills/favorite-harness-and-models) | Pins the preferred harness, model, effort, and permission posture per job. |
| [`maintain-llm-wiki`](./skills/maintain-llm-wiki) | Builds and maintains a compounding markdown wiki from immutable sources, following [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) for setup, ingest, cited queries, and health checks. |
| [`native-tools-first`](./skills/native-tools-first) | Right-sizes technical plans and implementations around existing tool capabilities, isolating only the necessary custom glue and stopping scope drift before it becomes a framework. |
| [`theory-vs-reality`](./skills/theory-vs-reality) | Audits planned behaviour (tickets, ADRs, GitLab wiki, past discussions) against built code using parallel low-cost checks and renders a blind-verdict checklist via `write-html-artifacts`. |
| [`tmp-snapshot`](./skills/tmp-snapshot) | Saves slices of the current conversation to `/tmp/<name>.md` and returns the path plus an outline of every header. |
| [`walkthrough`](./skills/walkthrough) | Steps through a list of findings, tasks, options, or file entries one item per turn for interactive review (`next / back / discuss / edit / skip / goto / find / list / done`). |
| [`write-chat-replies`](./skills/write-chat-replies) | Formats skimmable, grounded chat replies: plain short answers (with bold/status emoji allowed), alignment check on open-ended asks, summary + `👉 Needs you`, mixed forms, top-level numbered lists for plans, topic/status emoji, and literal wording. |
| [`write-html-artifacts`](./skills/write-html-artifacts) | Readable, distinctive HTML artifacts across 3 routes: inline T3 Code visuals (`patterns/inline/guide.md`), standalone offline pages (`page.py` + IBM Plex fonts + contrast-checked palettes & expressive blocks), and interactive checklists (`patterns/checklist/`). `uat-guide` (in a separate private skills repo) builds on the checklist pattern by installed path. |
| [`write-wiki-pages`](./skills/write-wiki-pages) | Writes short, grounded Obsidian / LLM-wiki pages: opening summary without a heading, one home per fact via `[[wikilinks]]`, mixed forms, compact Obsidian syntax, and `## Sources` at the end. Pairs with `maintain-llm-wiki`. |

`write-html-artifacts` is a dependency of other skills: they reach its files at `~/.agents/skills/write-html-artifacts/`, so install it globally (`-g`).

## Install from GitHub

Install everything in this repo into `~/.agents/skills/` for every detected agent:

```bash
npx -y skills add otrebu/skills -g -a '*' -y
```

Install just one skill:

```bash
npx -y skills add otrebu/skills --skill theory-vs-reality -g -a '*' -y
```

Preview what's available without installing:

```bash
npx -y skills add otrebu/skills --list
```

Flags:
- `-g` — install globally (user-level, not project)
- `-a '*'` — install to every detected agent
- `--skill <name>` — pick a single skill out of the repo
- `-y` — skip confirmation prompts

## Install locally (when iterating on a skill)

Run from a clone of this repo.

Install **all** skills (pass the repo root — `skills add` takes one source, so `./skills/*` only installs the first folder):

```bash
npx -y skills add . -g -a '*' -y
```

Install **one** skill:

```bash
npx -y skills add ./skills/<skill-name> -g -a '*' -y
```

Example:

```bash
npx -y skills add ./skills/theory-vs-reality -g -a '*' -y
```

PromptScript does not support global (`-g`) installs; you may see a failure line for it even when the other agents succeed.

## Add a new skill

1. Create `./skills/<skill-name>/SKILL.md`:
   ```markdown
   ---
   name: <skill-name>
   description: One-line hook agents use to decide when to invoke this skill.
   ---

   # Instructions for the agent
   ```
2. Run the install command above.

## Remove a skill

```bash
npx -y skills remove <skill-name> -g -y
```

## License

[MIT](./LICENSE)
