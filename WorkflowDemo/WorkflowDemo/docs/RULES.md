# Delivery rules

## Scope

- Run from the directory containing `WorkflowDemo.slnx`. The app project is in its child `WorkflowDemo` directory and these docs are in `WorkflowDemo/docs` relative to the solution.
- Keep changes within the first eligible stage. Use fictional data and the app's existing Interactive Server support. Preserve the starter routes unless the implementation plan changes.
- Use the shared workspace selected during setup. Preserve existing user changes. If Git is available and an isolated delivery branch was authorized, use it for checkpoints. Keep deployment, external messages, and publication of a local-only project outside this demo's scope.
- Treat the linked files as the delivery record. The plan defines expected behavior, the tracker defines present state, and the logs preserve history.

## Ownership and recovery

- Use a single writer for the app and delivery documents. On one shared local checkout, acquire the same exclusive claim for every run using a create-if-absent operation, such as atomically creating `.workflowdemo-delivery.lock` beside `WORKFLOW.md`. Read the tracker first, then re-read it under the claim. In isolated cloud checkouts, coordinate ownership through the authorized shared branch as described in [Scheduled tasks](automation/SCHEDULED-TASKS.md).
- Record the owner, run reference, claimed time, and lease end in the tracker. A lease end is a recovery threshold. For an abandoned claim, confirm the earlier run is terminal and that any edit or build process it started has stopped before taking ownership. If there is an ownerless claim due to an interruption before the tracker write, reconcile the scheduler's run history before recovering it. If ownership is uncertain, report the blocker in the current chat and preserve the shared files.
- On recovery, inspect existing code and tracker evidence before repeating work. Reconcile any pending plan-change entry. Verify completed-looking work before marking it done. Preserve partial source changes and record the first unresolved action.
- Stop new implementation at the checkpoint deadline in [Scheduled tasks](automation/SCHEDULED-TASKS.md). Bound commands and finish or cancel work you started before releasing the claim. Persist the final checkpoint and log, clear the tracker owner, and then release the claim.

## Definition of done

- Every acceptance check for the selected stage has evidence in the [delivery log](delivery/DELIVERY-LOG.md).
- `dotnet build WorkflowDemo.slnx --nologo` succeeds from the solution directory. Run `dotnet test WorkflowDemo.slnx --nologo` once a test project exists, and record the count and outcome. Run the stage's browser checks against the running app.
- The tracker records the outcome, relevant changed files or commit, last verified checkpoint, and the exact next action. A partial stage remains eligible in the next fresh chat.
- Any change to planned scope, stage order, acceptance, or a material implementation decision has a matching entry in the [plan-change log](delivery/PLAN-CHANGES.md).
