# WorkflowDemo delivery workflow

Give an agent in Codex, Codex Cloud, or Cursor this file from the project workspace. The demo is **Demo Desk**, a fictional help-desk app built on the existing Blazor Web App using .NET 10.

> Read WORKFLOW.md and activate the overnight Demo Desk delivery workflow. Use Europe/London and the next available 9 PM, 1 AM, and 5 AM slots. Follow the plan, keep the tracker current, and hand back at 9 AM.

The file controls two modes. A request to activate it runs **setup**. A prompt with a concrete delivery slot or an explicit request to run one stage now runs **delivery**. Opening or reviewing the file is read-only.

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

1. Resolve this file in the target workspace and read the plan, tracker, rules, and schedule. If delivery is already complete, report the handback. Resolve any existing schedule register for the same night before creating tasks. If a different night is already active, confirm it is terminal or closed before opening another.
2. Select a scheduler that can run standalone jobs in fresh chats and confirm that all runs can read and persist changes to the same canonical workspace. Use the provider instructions in [Scheduled tasks](automation/SCHEDULED-TASKS.md). If a required capability or access is missing, record exactly what is missing, report any verified registrations, and return the ready-to-use slot prompts.
3. Create the three scheduled delivery tasks using [Delivery prompts](automation/PROMPTS.md). Derive the dates and render a unique name, workspace reference, and exact timestamps per task. Reconcile names and any existing IDs before each creation. Verify each saved task's target, next fire, prompt, and finish or expiry mechanism. Record each verified task immediately in the schedule register with its returned ID or URL. If a tool result is ambiguous, re-read the scheduler before retrying. Keep the register in Setup while any slot is missing or unverified.
4. Record the selected workspace, schedule outcome, next run, and any blocker in [Progress](delivery/PROGRESS.md) and the [delivery log](delivery/DELIVERY-LOG.md). Once all three tasks are active and verified, set the schedule register to Armed and persist all setup records to the canonical workspace. Return the launch times and path to the tracker. Implementation starts in the first delivery chat.

## Delivery mode

1. Read the tracker from the shared workspace, then the plan, rules, and logs. A scheduled run must match an Armed register for its night and slot. Check your exact window and reconcile any earlier ownership or interrupted write. A finished project, closed window, or active owner ends the run without implementation edits.
2. Claim ownership before making changes. Select the first unfinished stage whose dependencies are complete. Resume its first unverified checkpoint or begin its first slice. Record your run reference, the lease end, and the next action. One chat owns at most one stage. If the first stage needs a second slot, the next chat resumes it and later stages roll forward. If the selected stage is blocked, try in-scope recovery and record the remaining blocker when it cannot be cleared.
3. Implement in verifiable slices. Save code, tracker, and delivery evidence to the shared workspace after each slice and before time-consuming work. If the plan needs to change, explicitly read and follow the [plan-change skill](skills/log-plan-change/SKILL.md).
4. Stop taking new work at the checkpoint deadline. Verify and persist the last safe checkpoint, then record the stage outcome and next exact action. In the final slot, also leave the morning handback in the tracker and close the schedule register. Summarize what the user can demo, the checks that ran, blockers, and the next action, even if some stages remain.
5. Release ownership as your final workspace write. End the chat by its effective close or earlier when the stage is done. The next stage starts in a fresh chat. The morning handback is due by 9 AM London time.
