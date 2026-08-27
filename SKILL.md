---
name: ue-precision-skill
description: Use when implementing or debugging Unreal Engine UMG, Widget Blueprints, Blueprints, animation graphs, editor assets, or C++ UI integration and the work needs a safe, efficient, evidence-based verification path.
---

# UE Precision Workflow

Core rule: use fresh evidence, diagnose the owning layer before tuning values, and verify only what the change can affect.

## 1. Scope and route

State the observable outcome, target assets/modules, and non-goals. Read repository rules as a project overlay.

| Change | Minimum route |
| --- | --- |
| UMG or Blueprint | Proven editor interface when required; asset Compile, persistence, targeted read-back, focused preview |
| Other editor asset | Supported interface; applicable Compile/Save; focused preview |
| C++, reflected API, module, plugin | Targeted build and test; editor integration only when consumed there |

Do not require a specific plugin, port, path, genre, or C++ build unless the task or overlay requires it.

## 2. Evidence lifecycle

Reuse health, path, hierarchy, lock, and revision evidence only while thread, editor process/endpoint, project, asset revision, lock owner, and tool contract remain unchanged. Do not reread a full tree/graph for another property on the same unchanged target.

Invalidate affected evidence after crash/restart, reconnect or endpoint change, project/asset switch, revision/lock change, schema reload, or external modification. Restart invalidates old locks, revisions, dry-run hashes, and runtime instances.

## 3. Diagnose before tuning

For visual or interaction bugs, read outward until the cause is evidenced:

1. target property, binding, or event;
2. Slot or pin;
3. nearest parent controlling size, clipping, ownership, or input;
4. viewport/content geometry or runtime offset/state.

Do not keep tuning leaf values while parent constraints, duplicate controllers, or lifecycle ownership are unknown. A shared visual goal does not prove a shared cause. After a focused check disproves a hypothesis, inspect the next structural layer before another write.

## 4. One safe batch

1. Snapshot target, related slots/pins, bindings, revision, and lock once.
2. Batch only edits with one evidenced cause, compatible rollback, and one asset owner.
3. Use dry run/read-only preview when supported. Otherwise use one smallest reversible edit with explicit rollback and verification.
4. Commit only the plan; preserve out-of-scope names, bindings, and behavior.
5. Read back only changed properties/connections and required invariants.

## 5. Proportional verification

- Compile once after a compatible asset batch, not per property.
- If the tool contract proves `saved=true` means persisted and the asset is not dirty, do not Save again. Otherwise Save once and verify it.
- Compile/Save proves validity and persistence, not runtime behavior.
- Do not C++-build UMG/Blueprint-only work. Build once after complete C++/plugin/reflection changes, then run the narrowest test.
- Do not restart for normal asset edits. Restart only for crash, binary/plugin reload, editor requirement, or proven stale automation.
- If the user owns or forbids PIE, do not launch it. Finish non-runtime checks, give one exact manual scenario, and mark runtime verification pending.

## 6. Failure boundary

Classify failure first: stale evidence, lock/revision conflict, unsupported contract, transport/timeout, build, asset Compile, or runtime mismatch. Fix or hand off at that layer; never modify an asset to mask transport failure or use a weaker interface that omits required revision/dry-run evidence.

Stop writes for ambiguous identifiers, lock/revision conflict, missing required preview/read-back, or focused verification failure. Never guess, seize locks, or disable safety controls. After two failures with the same root cause, stop retrying and preserve the raw error, tested hypothesis, unchanged state, and recovery condition.

## Project overlay and report

Keep asset names, private tools, locks, branches, commands, game rules, resolution matrices, and reporting paths outside this core. Use [references/project-overlay-template.md](references/project-overlay-template.md).

Report outcome, changed assets/files, reused versus refreshed evidence, preview/read-back, Compile/persistence/build/runtime evidence, and unverified items. Separate evidence from assumptions.
