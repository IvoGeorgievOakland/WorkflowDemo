# Workflow prompts

## Start the workflow

Use this in a fresh chat that has the app workspace open. From the supplied desktop workspace root, the path is `WorkflowDemo/WorkflowDemo/docs/WORKFLOW.md`.

> Read the WorkflowDemo app's docs/WORKFLOW.md and activate it in setup mode. Create standalone runs for the next available 9 PM, 1 AM, and 5 AM London-time slots, with the morning handback by 9 AM. Use the plan, tracker, delivery rules, and schedule linked there. Register and verify the tasks on the scheduler you can actually access. Record their IDs, times, workspace, and any blockers in the docs. Leave implementation to the scheduled delivery chats.

## Scheduled delivery prompt

The setup chat saves a rendered copy for each slot. Populate every field using the exact timestamps and workspace read from the schedule register.

> This is a standalone WorkflowDemo delivery run for {night-anchor-date} / {slot-ID}. Work in {canonical workspace or authorized repository and delivery branch}. Read {WORKFLOW.md path relative to that workspace} and follow delivery mode. This slot opens at {start timestamp}, stops new work at {checkpoint timestamp}, and closes at {end timestamp}. Times include the London offset. Exit without implementation edits if outside the window, delivery is done, or there is an active or unverified owner. Read the shared tracker and logs from disk, claim ownership, and advance the first eligible stage only. If an earlier chat paused or reached its limit, recover from the last verified checkpoint and continue that stage. Persist slices as you work. Use the plan-change skill for changes to the agreed plan. Save verification and the next action, release ownership, and end this chat. If this is the final slot, write the morning handback even when a stage remains unfinished.

## Manual delivery in a fresh chat

> Read WorkflowDemo's docs/WORKFLOW.md and run one eligible stage in delivery mode now. Use the same shared workspace and ownership checks. Confirm no scheduled run can overlap this manual window. Record the manual window, checkpoint, and next action in the tracker and delivery log, then end this chat. Launch the next stage in a fresh chat.
