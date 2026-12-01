# WorkflowDemo user guide

WorkflowDemo uses an existing Blazor .NET 10 app to demonstrate staged delivery across fresh agent chats. The fictional product is **Demo Desk**, an internal help desk with request intake, a triage queue, and a verified demo walkthrough. The checkout starts at the Blazor baseline. The delivery chats build Demo Desk from the plan.

## Run the current app

Install the .NET 10 SDK. From the repository root, run:

```powershell
dotnet build WorkflowDemo/WorkflowDemo.slnx --nologo
dotnet run --project WorkflowDemo/WorkflowDemo/WorkflowDemo.csproj --launch-profile http
```

Open [the local app](http://localhost:5128). Press Ctrl+C in the terminal to stop it.

## Activate overnight delivery

1. Open this repository in Codex desktop, Codex Cloud, or Cursor. With a cloud runner, select the connected repository and a delivery branch that every scheduled run can read and update.
2. In a fresh chat, point the agent to [WORKFLOW.md](WORKFLOW.md). From the repository root, send:

   > Run WorkflowDemo/WorkflowDemo/docs/WORKFLOW.md.

3. Check the [schedule register](automation/SCHEDULED-TASKS.md) for **Armed**, all three saved task IDs, and the exact launch times. Keep the Codex desktop host available if using local scheduling. If setup reports a missing scheduler capability or workspace permission, resolve the recorded blocker and repeat the same activation prompt. Setup reconciles existing task IDs before creating any replacements.

## Follow the delivery

The [implementation plan](plan/IMPLEMENTATION-PLAN.md) defines three stages. Request intake comes first, then the triage queue, then verification and the demo walkthrough. The 9 PM, 1 AM, and 5 AM London jobs are independent. Each job reads the current `delivery/PROGRESS.md` from disk in the shared workspace. It uses that file to select the first unfinished slice, records the next action before starting, and updates the file after each verified checkpoint. If an earlier chat stops at a usage limit, the next job that can start checks the prior run and continues from the saved checkpoint. If the allowance still blocks that launch, the remaining scheduled jobs can still start. Keep the last saved handback for the morning if the 5 AM job is blocked.

- Open [Progress](delivery/PROGRESS.md) to see the current stage, latest verified checkpoint, next action, and morning handback.
- Open the [delivery log](delivery/DELIVERY-LOG.md) for build, test and browser evidence. The final entry includes the demo walkthrough.
- Open [Plan changes](delivery/PLAN-CHANGES.md) to see what changed in the plan and why. The workflow explicitly loads the [plan-change logging skill](skills/log-plan-change/SKILL.md) when a plan revision is needed.

For daytime delivery or an unavailable scheduler, use the [manual delivery prompt](automation/PROMPTS.md) in a fresh chat for each stage. Check the register for overlapping scheduled runs first. The [delivery rules](RULES.md) cover ownership and recovery from an interrupted run.
