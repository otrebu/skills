---
name: write-wiki-pages
description: Write or rewrite Obsidian vault and markdown wiki pages (how-tos, references, decision notes, logs). Use write-chat-replies for chat replies and maintain-llm-wiki for wiki ingest/lint workflows.
---

# write-wiki-pages

A wiki page is read days or weeks later—by the user and by agents—often straight from search. State what it is in the first lines, keep it short and grounded, and link related pages instead of duplicating them.

Follow the vault's own schema or `AGENTS.md` where it differs, with one exception: sources always go at the end in `## Sources`, even when the schema or `maintain-llm-wiki` asks for inline citations per claim.

## 1. Shape & length

```
---              frontmatter copied from a sibling page (omit unknown fields; never guess)
# Title          plain name of the subject
Opening          2–3 sentences, no heading: what it is + the key rule or fact
## Sections      one topic each, covering every item named on the page
## Don't         optional: rules the reader must not break (how-to / rule / decision pages)
## Sources       [[wikilinks]] to source notes, one per line (external files in backticks)
```

- **Opening:** start directly with the subject and key rule—skip meta-openings (*"Overview"*, *"This note explains..."*), chat phrasing, process narration, and closing summaries.
- **Coverage:** explain every item the page names (one line each in a list/table or a short section). If a source omits detail for a named item, keep its row and write `not specified in the source`.
- **Decision pages:** state the active decision and how it works first, then list superseded rules with their dates under `## What it replaced` (and nowhere else).
- **Length & single home:** aim for **150–350 words** below frontmatter; split into linked pages if a note passes ~400 words or covers two subjects. Give each fact one home: link the first mention of any existing page, agent, or concept with `[[wikilink]]`, and replace restated rules from another page with a one-line summary and link (`The server backs up nightly; see [[nightly_backup]].`).
- **Provenance:** cite once in `## Sources` (`[[framework]] §3`), not on every line; cite inline only for an exact quote. Keep dates or attributions in the body only when needed to act (e.g., which rule is newer).

## 2. Forms, visuals & skimming

- **Mix forms:** short paragraphs (2–4 sentences) for connected ideas or rule + reason; bullets for parallel points; numbered lists for steps or rankings; tables for comparisons or shared-field lists.
- **Mermaid diagrams:** add one small `mermaid` flowchart or sequence diagram (≤10 nodes) when a flow, sequence, or state transition is the point; still state every rule in text.
- **Bold & emoji:** bold the **1–3 key words** per section (term, number, deadline, owner), never whole sentences. Use status emoji (`✅` done, `⏳` open, `❌` blocked, `⚠️` risk) only in status lists and open items, at most one per line.

## 3. Literal wording, grounding & filenames

- **Literal prose (~80% ASD-STE100):** use direct, literal words—no metaphor, idiom, or flourish. Keep sentences ≤25 words, one topic each, active voice with actor named. In steps: one instruction per sentence, imperative verb first, condition first, warning before its step. Use consistent display names in prose and `snake_case` only in filenames, paths, and IDs. Write in English unless the folder or user asks otherwise.
- **Grounded facts:** state only what sources you read show; mark anything else `unverified` and note how to verify it. Copy paths, IDs, numbers, product names, and quoted errors verbatim (paths/IDs/commands in backticks; user's exact words in quotes; agent paraphrases marked `relayed`). Use absolute dates and times with timezone (`3 Nov 2026, 22:30 Jersey`).
- **Filenames:** lowercase with underscores (`weekly_board_check.md`), placed in the folder its siblings use without creating a new folder for one page.

## 4. Obsidian syntax

Use Obsidian Flavored Markdown: `[[wikilinks]]` for vault notes (tracks renames), `[text](url)` only for external URLs.

```markdown
[[note_name]]                 link to a note
[[note_name|shown text]]      link with alias
[[note_name#Heading]]         link to heading ([[#Heading]] in same note)
[[note_name#^block-id]]       link to block (end paragraph with ^block-id)
![[note_name]]                embed note (![[note_name#Heading]] for one section)
![[image.png|300]]            embed image at 300 px wide
![[file.pdf#page=3]]          embed one PDF page
#tag  #nested/tag             inline tags (prefer YAML tags/aliases for page-level tags)
```

Callouts (at most 1–2 per page for a rule or warning that must stand out):

```markdown
> [!warning] Title
> Body text. Types: note, tip, info, warning, danger, success, question, todo.
> [!faq]- starts folded; [!faq]+ starts open.
```

Also supported: `==highlight==`, `%%hidden comment%%`, footnotes `[^1]`, `$...$` / `$$...$$` math, and fenced `mermaid` blocks.

*Adapted from `obsidian-markdown` in [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) (MIT, © 2026 Steph Ango).*

## Example opening

Weak:
> This note explains the backup setup for bots. The user asked for it on 3 Nov 2026, 13:52 Rome, in a chat with another bot.

Strong:
> The **nightly backup** copies the vault and bot configs to a second disk at **02:00** every night. Agents check `backup.log` before modifying either and never delete snapshots by hand.

## Completion bar

Read the saved file back after writing: the opening states what the page is and its key rule, every named item is explained, body length stays near 150–350 words with mixed forms, every fact is sourced in `## Sources` (or marked `unverified`), nothing duplicates another page, and all frontmatter, `[[wikilinks]]`, embeds, and callouts are intact.
