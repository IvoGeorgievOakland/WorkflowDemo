# Plan changes

No changes recorded. The initial [implementation plan](../plan/IMPLEMENTATION-PLAN.md) is the baseline.

Append entries using the [plan-change logging skill](../skills/log-plan-change/SKILL.md). Keep previous decisions and revisions visible.

## Entry template

- **ID, time, and run** — Next available `PC-NNN`, timestamp with offset, stage, and chat or slot reference.
- **State** — Proposed, applied, or withdrawn.
- **Before → after** — The precise difference in the plan.
- **Reason and evidence** — What changed and what was observed.
- **Impact** — Affected acceptance checks, dependencies, remaining work, or scheduled handoff.
- **Decision** — Authority to proceed or the decision needed from the user.
- **Applied reference** — Updated plan section and tracker or delivery entry once applied.
