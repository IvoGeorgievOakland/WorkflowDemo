# Delivery rules

## Scope

- Run from the directory containing `WorkflowDemo.slnx`. The app project is in its child `WorkflowDemo` directory and these docs are in `WorkflowDemo/docs` relative to the solution.
- Keep changes within the first eligible stage. Use fictional data and the app's existing Interactive Server support. Preserve the starter routes unless the implementation plan changes.
- Use the shared workspace selected during setup and preserve existing user changes. For local delivery, persist checkpoints in files in the same checkout. When setup prohibits commits or pushes, apply that restriction to every scheduled and manual run for that cycle. An isolated checkout needs an explicitly authorized shared checkpoint path. Keep deployment, external messages, and publication of a local-only project outside this demo's scope.
- Treat the linked files as the delivery record. The plan defines expected behavior, the tracker defines present state, and the logs preserve history.

## Ownership and recovery

- Use a single writer for the app and delivery documents. On one shared local checkout, acquire the same exclusive claim for every run using a create-if-absent operation, such as atomically creating `.workflowdemo-delivery.lock` beside `WORKFLOW.md`. Record the chat or scheduler run ID in the claim as soon as it is acquired and re-read the tracker under the claim. In isolated cloud checkouts, coordinate ownership through the authorized shared branch as described in [Scheduled tasks](automation/SCHEDULED-TASKS.md).
- Record the owner, chat or scheduler run ID, claimed time, and lease end in the tracker. Record any workspace-writing process that can outlive the chat with enough detail to check it later, such as its process ID and start time. After an interruption, look up the earlier run using its ID or the job ID and slot in the register. For a stale claim, confirm that the earlier run is terminal and its workspace-writing processes have stopped. If both checks pass, recover the claim and acquire it exclusively before any implementation edits. A confirmed terminal run can be recovered within the successor's window even if its recorded lease has time left. If the earlier run can still write or the checks are inconclusive, report the blocker in the current chat and preserve the shared files.
- On recovery, inspect existing code and compare it with the last verified checkpoint and the recorded next action. Preserve saved partial changes and run the outstanding checks before marking them done. Reconcile any pending plan-change entry and record the first unresolved action. A previous slot that never obtained a claim leaves the last recorded checkpoint available to the next slot.
- Stop new implementation at the checkpoint deadline in [Scheduled tasks](automation/SCHEDULED-TASKS.md). Bound commands and finish or cancel work you started before releasing the claim. Persist the final checkpoint and log, clear the tracker owner, and then release the claim.

## Definition of done

- Every acceptance check for the selected stage has evidence in the [delivery log](delivery/DELIVERY-LOG.md).
- `dotnet build WorkflowDemo.slnx --nologo` succeeds from the solution directory. Run `dotnet test WorkflowDemo.slnx --nologo` once a test project exists, and record the count and outcome. Run the stage's browser checks against the running app.
- The tracker records the outcome, relevant changed files or commit, last verified checkpoint, and the exact next action. A partial stage remains eligible in the next fresh chat.
- Any change to planned scope, stage order, acceptance, or a material implementation decision has a matching entry in the [plan-change log](delivery/PLAN-CHANGES.md).
