# Workflow prompts

## Start the workflow

Use this in a fresh chat that has the app workspace open. From the supplied desktop workspace root, the path is `WorkflowDemo/WorkflowDemo/docs/WORKFLOW.md`.

> Read the WorkflowDemo app's docs/WORKFLOW.md and activate it in setup mode. Create standalone runs for the next available 9 PM, 1 AM, and 5 AM London-time slots, with the morning handback by 9 AM. Use the plan, tracker, delivery rules, and schedule linked there. Register and verify the tasks on the scheduler you can actually access. Record their IDs, times, workspace, and any blockers in the docs. Leave implementation to the scheduled delivery chats.

## Scheduled delivery prompt

Save a rendered copy for each slot. Fill in the exact timestamps, canonical workspace, relative paths, and checkpoint and Git restrictions from setup. With local-only delivery and no Git publication, use `Save all checkpoints as files in this checkout. Do not commit or push.` for the restrictions.

> This is a scheduled WorkflowDemo implementation job for {night-anchor-date} / {slot-ID}. Work in {canonical workspace or authorized repository and delivery branch}. {checkpoint and Git restrictions} Read {WORKFLOW.md path relative to that workspace} and the current {PROGRESS.md path relative to that workspace} from disk, then follow delivery mode. This slot opens at {start timestamp}, stops new work at {checkpoint timestamp}, and closes at {end timestamp}. This job can run whether an earlier job succeeded, failed, hit a usage limit, or missed its launch. Reconcile any prior claim using the delivery rules before deciding whether you can write. If the prior chat and its workspace-writing processes have stopped, recover its stranded claim and continue from the saved checkpoint, including any partial edits. If it can still write or you cannot establish safe ownership, report the blocker. Implement the next unfinished slice in the first eligible stage. Record each next action before work and save code, verification, and tracker updates in short slices. Leave a handoff on disk and release ownership. In the final slot, write the morning handback for the work that is actually verified.

## Manual delivery in a fresh chat

> Read WorkflowDemo's docs/WORKFLOW.md and run one eligible stage in delivery mode now. Use the same shared workspace and ownership checks. Confirm no scheduled run can overlap this manual window. Record the manual window, checkpoint, and next action in the tracker and delivery log, then end this chat. Launch the next stage in a fresh chat.
