# WorkflowDemo delivery workflow

Give an agent in Codex, Codex Cloud, or Cursor this file from the project workspace. The demo is **Demo Desk**, a fictional help-desk app built on the existing Blazor Web App using .NET 10.

> Read WORKFLOW.md and activate the overnight Demo Desk delivery workflow. Use Europe/London and the next available 9 PM, 1 AM, and 5 AM slots. Follow the plan, keep the tracker current, and hand back at 9 AM.

`Run WORKFLOW.md` or a request to activate it runs **setup**. A prompt with a concrete delivery slot or an explicit request to run one stage now runs **delivery**. Opening or reviewing the file is read-only.

| File | What it controls |
| --- | --- |
| [User guide](README.md) | Start the app, activate the workflow, and read the handback |
| [Implementation plan](plan/IMPLEMENTATION-PLAN.md) | Stage order, requirements, and acceptance checks |
| [Progress tracker](delivery/PROGRESS.md) | Current owner, stage, checkpoint, and next action |
| [Delivery rules](RULES.md) | Scope, verification, and single-writer rules |
| [Scheduled tasks](automation/SCHEDULED-TASKS.md) | Windows, provider setup, and schedule register |
| [Delivery prompts](automation/PROMPTS.md) | Launch prompt and fresh-chat delivery prompt |
| [Delivery log](delivery/DELIVERY-LOG.md) | Run outcomes, verification, and handoff history |
| [Plan changes](delivery/PLAN-CHANGES.md) | Decisions that change the agreed plan |
| [Plan-change logging skill](skills/log-plan-change/SKILL.md) | Procedure for recording and reconciling plan changes |

## Setup mode

1. Resolve this file in the target workspace and read the plan, tracker, rules, and schedule. If delivery is already complete, report the handback. Derive the next full London night from [Scheduled tasks](automation/SCHEDULED-TASKS.md). Reconcile the register with live scheduler records before creating jobs, including any recorded jobs that have been removed. If a different night is already active, confirm it is terminal or closed before opening another. Preserve all existing implementation checkpoints.
2. Select a scheduler that can start three independent implementation jobs in fresh chats at the prescribed times. Confirm that each can read and write the same canonical workspace and inspect prior run status for interrupted-claim recovery. Carry any workspace and Git restrictions from the setup request into the register and every job prompt. Use the provider instructions in [Scheduled tasks](automation/SCHEDULED-TASKS.md). If a required capability or access is missing, record exactly what is missing, report any verified registrations, and return the ready-to-use slot prompts.
3. Create the three scheduled delivery tasks using [Delivery prompts](automation/PROMPTS.md). Derive the dates and render a unique name, workspace reference, and exact timestamps per task. Reconcile names and any existing IDs before each creation. Verify each saved task's target, next fire, expiry, and prompt. Each prompt must say to read the tracker from disk at launch and continue implementation. Each task must be able to fire if an earlier task ends early, fails, or never starts. Record each verified task immediately in the schedule register with its returned ID or URL. If a tool result is ambiguous, re-read the scheduler before retrying. Keep the register in Setup while any slot is missing or unverified.
4. Record the selected workspace, schedule outcome, next run, and any blocker in [Progress](delivery/PROGRESS.md) and the [delivery log](delivery/DELIVERY-LOG.md). Once all three tasks are active and verified, set the schedule register to Armed and persist all setup records to the canonical workspace. Return the launch times and path to the tracker. Implementation starts in the first scheduled chat that can run.

## Delivery mode

1. Read the current [tracker](delivery/PROGRESS.md) directly from the canonical workspace, then read the plan, rules, and delivery log. For a scheduled run, confirm the Armed register matches your night and slot, and check the current time against your window. If outside the delivery window, return the reason without workspace edits.
2. Reconcile ownership under the [delivery rules](RULES.md). If a previous chat hit a usage limit or stopped unexpectedly, check its run status and whether its workspace commands ended. Recover a stranded claim when those checks establish that it is safe. If the previous writer is still active or its state cannot be verified, report the blocker without workspace edits. Check again for the latest tracker state after acquiring the claim.
3. Use the tracker to select the first unfinished stage whose dependencies are complete. Inspect any saved partial edits and resume the first unverified slice. Start the next eligible stage only if its predecessor is verified and marked Done. A chat owns at most one stage, and every slot can select any eligible stage. If all stages are Done, proceed to handback when one is still due. Try in-scope recovery for an implementation blocker and record any remaining obstacle.
4. Implement in short slices. Before each slice, write the exact next action and any required verification to the tracker. Persist code, tracker, and delivery evidence after the slice and before long commands. These checkpoints let the next chat recover saved work after an abrupt cutoff. Use the [plan-change skill](skills/log-plan-change/SKILL.md) for changes to the agreed plan.
5. When done or at the checkpoint deadline, verify and persist the latest safe checkpoint. Record the stage outcome, the exact next action, and the next scheduled opportunity. If the stage is partly done or a blocker remains, leave it eligible for recovery. Update the tracker summary as you go so there is a handback on disk even if a later launch is blocked. In the final slot, or when all stages are Done, write the morning handback and close the register. Include what can be demoed, verification evidence, any missed slots or unfinished work, and the next action. Release ownership as your final workspace write and end by the effective close.
