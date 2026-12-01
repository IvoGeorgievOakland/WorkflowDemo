---
name: log-plan-change
description: Record and reconcile changes to the WorkflowDemo implementation plan during delivery, including changes to scope, sequence, acceptance checks, or material design decisions.
---

# Log an implementation plan change

Resolve project links from this file's directory. The workflow explicitly loads this skill from the docs tree.

1. Read the affected section of [the plan](../../plan/IMPLEMENTATION-PLAN.md) and the latest [plan changes](../../delivery/PLAN-CHANGES.md). Compare the requested change with the current agreed plan. Record ordinary progress, fixes within scope, and implementation details that preserve the plan in the [delivery log](../../delivery/DELIVERY-LOG.md).
2. Append a proposed `PC-NNN` entry before changing the plan. State the before and after, why the change is needed, supporting evidence, the affected stage and acceptance checks, and any impact on subsequent slots.
3. For an in-scope correction, update the relevant plan section and [tracker](../../delivery/PROGRESS.md) in the same checkpoint. If the change expands the agreed scope or drops an acceptance outcome, leave it proposed and record the user decision needed. Continue any independent work within the active stage.
4. Mark the entry applied after verifying the plan and tracker reflect it, and reference the ID in the delivery log. On restart, reconcile a proposed entry against the actual plan before making further changes. Record a withdrawal with its reason when the proposal is abandoned.
