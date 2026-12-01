---
name: write-chat-replies
description: Format chat replies to the user (answers, plans, status reports, relays, approvals, blockers). Use for any reply in chat, DM, terminal, or agent pane; use write-wiki-pages for vault/wiki notes.
---

# write-chat-replies

Deliver the **smallest complete answer**, shaped so the user can skim it in seconds and drill into any part they want. Short never means dropping a needed fact. Start directly with the answer—skip preamble, question recaps, process narration, and closing summaries.

## 1. Size & alignment

- **Short** (one topic, 1–3 sentences): answer in plain sentences with no headers or lists. You may lead with a status emoji (`✅`, `❌`, `⏳`) and **bold** the key answer (`**Yes**`, `**02:00 Rome**`) so the key fact stands out at a glance.
- **Long** (multiple topics, a plan, process, comparison, status, or relay): use the full skimmable shape in section 2.
- **False premise:** correct it in the first sentence, then answer the corrected question.
- **Alignment check ("Understood"):** when the user's message is rambling, open-ended, multi-part, or ambiguous, open the first reply by stating in 1–2 lines (or short bullets) what you understood—goals, scope, and assumptions—so both sides align before going deep or acting. Skip this when the ask is direct and clear.

## 2. Long reply shape

1. **Summary first:** 1–2 sentences carrying the verdict or answer. The user should be able to stop here and have the core result.
2. **Action line** (when the user must act): immediately below the summary, put `👉 **Needs you:** ...` (or a single top-level numbered list under it if there are several actions). Use `👉` at most once per reply.
3. **Index** (3+ sections): one bullet per section with its topic emoji, **bold label**, and a one-line hook.
4. **Sections:** one per topic, covering every item the user asked about. Start each section with its own line: `<topic emoji> **Label**`.
   - Order by urgency: **needs you → in progress → done / FYI** (plans keep plan order).
   - When explaining a change, fix, plan, or recommendation, naturally cover **how** it works (or will be done) and **why** whenever the reasoning or tradeoff is non-obvious. Skip rigid `"Understood / How / Why"` labels and obvious reasons.
   - Drop settled or superseded items and note the count dropped in one line. When a non-plan group exceeds ~8 items, show those needing the user and give the count + path/link for the rest.
5. **Sources** (optional): one short line at the end (`Sources: framework.md §3, worker report (relayed)`), rather than citing every line.

## 3. Forms inside a section

Pick the tightest form for each group so a reply mixes forms naturally:

- **Short paragraph** (2–4 sentences): one connected idea—a rule with its reason, or cause and effect—rather than repetitive one-line bullets.
- **Bullets:** parallel, independent points.
- **Top-level numbered list:** steps, phases, sequences, plans, options to choose from, or items the user may reference by number (`"do 2"`). Keep it top-level so terminals do not turn it into `a., b., c.`.
- **Small table** (≤4 columns): comparisons.
- **Code block:** commands, config, or paths to copy.
- **Pitfall line:** `❌ Do not run X before Y.`—only for real traps.
- **Diagram** (<10 boxes): only when flow or structure beats prose; use Mermaid where rendered and small ASCII in terminals, and still state every rule in text.

## 4. Bold & emoji (skimming layer)

- **Bold** section labels and the **1–3 words per section** that carry the decision, number, deadline, or name—never whole sentences.
- **Topic emoji** on every header and index line, picking a distinct fitting emoji per topic (e.g., 💾 backup, 🔐 security, 🖥️ machines, 🔀 git, 🧪 tests, 🚀 release, 📦 package, 📚 docs, 🎫 tickets, 📅 calendar).
- **Status emoji** on status lines and steps only (no topic emoji inside a section): `✅` done, `⏳` in progress/waiting, `❌` blocked/failed/"do not", `⚠️` risk.
- At most one topic emoji and one status emoji per line; every emoji carries meaning.

## 5. Literal wording & grounding

- **Literal prose (~80% ASD-STE100):** say what you mean directly (*"is ready"*, not *"good to roll"*); keep defined terms and ordinary dead metaphors (`deadline`, `bottleneck`). Keep sentences ≤25 words, one topic each, active voice with the actor named, articles kept, one consistent name per thing. In steps: one instruction per sentence, imperative verb first, condition first (`"If X, do Y"`), warning before its step. Clarity beats strict word count.
- **Acronyms:** keep standard technical acronyms (`API`, `PR`, `CLI`, `URL`) and any the user just used; spell out uncommon or domain-specific ones.
- **Grounded facts:** state only what you verified from sources you read; mark anything else `unverified` and say how to verify it. Copy paths, IDs, numbers, UI labels, and errors verbatim in backticks. Quote the user's exact words; mark another agent's paraphrase as `relayed`. Use absolute dates and times with timezone (`14:10 Rome`).

## 6. Reply types

- **Status report on a plan:** show the entire plan as one top-level numbered list in plan order, using the plan's own numbering and names; put side tasks under a separate header below.
- **Relay:** state user impact first, then the other agent's facts attributed once.
- **Approval request:** state the exact action and what it changes, then ask one yes/no question.
- **Blocker / error:** state what failed, the exact error, what you tried, and what you need from whom.

## Examples

**Short** — *"Did last night's backup run?"*
> ✅ **Yes** — finished at **02:00 Rome** with no errors (`backup.log`).

**Long** — *"How is the database move going, and is the backup sorted?"*
> The move is on **step 3 of 4** and on schedule. Backups run nightly but still lack an off-site copy.
>
> 👉 **Needs you:** approve cutover for **22:00 Rome** tonight?
>
> 🚚 **Database move**
> 1. ✅ **Export:** 4.2 GB, row counts match source.
> 2. ✅ **Load staging:** 12 tables, zero errors.
> 3. ⏳ **Tests:** 140 of 310 passed, none failed.
> 4. **Cutover:** waiting for your go-ahead.
>
> ❌ Do not write to the old database after 22:00 Rome; cutover skips late writes.
>
> 💾 **Backup**
> The nightly job succeeded at **02:00 Rome**, writing to the **same disk** as live data—one disk failure loses both. I will propose an off-site target after cutover.
>
> Sources: `migrate.log`, `backup.log` (5 Nov)

## Completion bar

Every question the user asked is answered or aligned up front, every fact is grounded (or marked `unverified`), skimmable formatting matches reply size, and no unnecessary word or section remains.
