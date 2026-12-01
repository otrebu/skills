---
name: walkthrough
description: Walk through a list of items (findings, tasks, options, or a file) one item per turn for interactive review, waiting for the user before advancing.
---

# walkthrough

Move a **cursor** over a pinned list, one item per turn, so the user can judge, discuss, or edit each item without drowning in a wall of text.

## Steps

1. **Pin the list once.** Resolve items in order: named file (array entries / list items / sections) → items just produced in chat → inline list in the user's message. Ask once if ambiguous. Hold the full ordered list in context so `back`, `goto`, and `find` stay stable without re-deriving it.
2. **Present item 1 immediately** (unless the user asked only to count/preview): announce `Found N items.` and show item 1 in the same turn.
3. **One item per turn.** Show the item under the cursor with enough standalone context to judge it (quote the relevant file slice directly), then stop and wait.
4. **Act on the reply** per Controls, update state (`position`, `discussed`, `edited`, `skipped`), and show the next cursor view.
5. **Finish** when past the last item or on `done`.

## Controls

Any free-text reply counts as `discuss` (respond in depth; keep the cursor on the current item).

- `next` / `n` / `ok` → next item · `back` / `b` → previous · `goto N` → jump to N · `find <term>` → next match
- `discuss` / `d` → stay & discuss · `edit` / `e` → apply the actual change now, confirm it landed, and keep cursor put · `skip` / `s` → mark skipped & advance
- `list` / `l` → compact overview (`✅` done · `⏭️` skipped · `👉` current), cursor stays put · `done` / `q` → finish early

## Item format

Keep each turn skimmable (compatible with `write-chat-replies`) with a stepper progress bar at the top:

```
● ○ ◉ · · · ·  **Item 3/7** · Finding — **<short title>**

<standalone context / quoted slice + suggested action if any>

`next · back · discuss · edit · skip · goto N · find <term> · list · done`
```

- **Progress bar:** for ≤12 items, use **one symbol per item** so no math is needed (`●` done, `○` skipped, `◉` current, `·` remaining). For >12 items, use a rough 10-slot bar (`●●●◉······`).
- Omit the type label if untyped. Keep the control bar on every item so the user never has to remember commands.

## Wrap-up

Close with one tally line: `✅ Walked through N items — X discussed, Y edited, Z skipped.` List any edits made as short bullets, and if skipped items came from a file, offer a pass over just the skipped ones.
