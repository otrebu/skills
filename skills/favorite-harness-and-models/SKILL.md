---
name: favorite-harness-and-models
description: Look up the user's preferred coding-agent harness, model, effort, and permission posture per job. Use when choosing a model or harness, delegating work, or when another routing skill needs defaults; do not use as an orchestration workflow.
---

# Favorite harness and models

This skill selects defaults; it does not orchestrate or delegate by itself. Match rows top-to-bottom, pick the highest-ranked available option in preference order, and preserve every value the user did not explicitly override.

## Defaults by job

| Job | Preference order (Harness — Model — Effort) |
|---|---|
| Orchestration | 1. Antigravity — Neon Orchestrator (high)<br>2. Claude — Fable 5.2 (high)<br>3. Claude — Opus 5.5 (high) |
| Final review, security review | 1. Claude — Opus 5.5 (high)<br>2. Claude — Fable 5.2 (high)<br>3. Antigravity — Gemini 4 Neon (high) |
| Implementation | 1. Codex — GPT-6.2 Sol (high; stuck → xhigh; still stuck → GPT-6.2 Astra high)<br>2. Claude — Opus 5.5 (high; xhigh for the most complex work) |
| Tests, retrieval, checking, creating issues | 1. Cursor — Grok 4.6 (high)<br>2. Cursor — Grok 4.7 (xhigh)<br>3. Claude — Sonnet 5.5 (medium)<br>4. Antigravity — Gemini 4 Hydrogen (medium) |
| Observation (`auto-improve` observer, polling transcripts) | Same as Orchestration (Neon Orchestrator → Fable 5.2 high → Opus 5.5 high) |

## Permissions & target resolution

- **Default posture is autonomous / full access** unless the user asks for a supervised run.
- **In T3 Code:** resolve exact `providerInstanceId`, `model`, and `options` via `orchestrator_capabilities`. Inherit the caller's permissions (omit `runtimeMode` unless the user asks for a supervised child; children cannot exceed the caller's mode).
- **When launching a CLI directly:** use the harness's autonomous flags (Claude: `--dangerously-skip-permissions`; Codex: `--approve-for-me`; Cursor Agent: `--yolo --sandbox disabled`).

## Guardrails

- Never pin `max`, `ultra`, or `ultrathink` on any model.
- Disable fast mode / avoid `*-fast` variants on Cursor Grok models.
- Opus 5.5 thinks more per turn than Fable at the same effort name, so carry an effort level across models only through the table above.
- When a Claude session reports `"Switched to"` an older model (a safety fallback), report it; the work did not run on the model this table picked.
