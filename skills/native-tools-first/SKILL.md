---
name: native-tools-first
description: Right-size non-trivial technical plans and implementations around existing libraries, CLIs, platform features, and repo utilities before adding custom code. Skip trivial or tightly specified edits.
---

# native-tools-first

Deliver the requested outcome with the smallest justified integration of proven capabilities. This is an evidence check, not a rule to under-build: substantial custom code is right when acceptance criteria and verified tool gaps require it.

## 1. Establish the boundary

Before coding:
1. **Outcome:** restate the requested result in one observable sentence tied to current acceptance criteria.
2. **Inventory:** map libraries, CLIs, platform features, standards, and repo utilities (checking lockfiles and config) to the responsibilities they already own. Verify uncertain or version-sensitive behavior in docs rather than designing around remembered limits.
3. **Minimal glue:** name the exact gap existing tools or configuration cannot cover, and separate useful future ideas into explicit non-goals.
4. **Forecast:** estimate likely files, new dependencies, and rough size as a drift tripwire (not a quota).

For non-trivial judgment calls, present a compact scope gate before implementing:

```text
Outcome:      <one observable result>
Native owners: <tool -> responsibility>
Custom glue:  <missing behavior and why>
Non-goals:    <deferred / out-of-scope concerns>
Forecast:     <files, dependencies, rough size>
Decision:     <material tradeoff or "none">
```

Pause for user input only when a choice materially changes behavior, scope, cost, risk, or authorization; otherwise treat the gate as a checkpoint and proceed. This skill adjusts technical design only—it never grants permission for deployments, external writes, or destructive actions.

Done when every responsibility has an owner, non-goals are separated, and any material tradeoff is resolved.

## 2. Build the vertical slice

- Build one end-to-end slice using native storage, identity, validation, and recovery mechanisms wherever they fit.
- Keep custom code at integration boundaries, mapped 1:1 to current acceptance criteria; test at the observable boundary including failure paths.

**Tripwires — stop and re-evaluate before adding:**
- a new framework, generic abstraction, or operating mode;
- a major dependency;
- a custom ledger, state machine, identity layer, or storage system;
- validation already owned by an existing tool;
- material growth past the forecast.

At a tripwire, revisit docs/inventory, update the scope gate with the new evidence, and ask the user only if it creates a material choice.

## 3. Report

Summarize what existing tools own, what custom glue was added (tied to acceptance criteria), what was deferred, any forecast variance with reasons, and which boundary behaviors and failure modes were verified.
