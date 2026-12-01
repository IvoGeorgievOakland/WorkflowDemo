# Scheduled delivery tasks

The default is one overnight run cycle in **Europe/London**. Use the next full night whose 9 PM start is in the future. The night anchor is the date of that 9 PM slot. The other two start the following calendar day. Use timezone-aware dates and offsets, especially if the clocks change overnight.

| Slot | Start | Stop new work | Close | Work |
| --- | --- | --- | --- | --- |
| 1 | 9 PM, anchor date | 12:45 AM, next day | 1 AM | First eligible stage |
| 2 | 1 AM, next day | 4:45 AM | 5 AM | Resume unfinished work or take the next stage |
| 3 | 5 AM, next day | 8:45 AM | 9 AM | Resume or advance one stage, then write the morning handback |

For each run, the effective close is the earlier of its scheduled close and four elapsed hours after the chat starts. Apply any shorter provider limit as well. Reserve the final 15 minutes before the effective close for verification and handoff. A launch at or after its checkpoint deadline skips implementation. During the autumn clock change, use the first 1 AM occurrence. Record each concrete timestamp with its UTC offset.

Save checkpoints after each verified slice and at least every 30 minutes while work is active. If a chat is cut off mid-slice, its successor reconciles ownership and inspects any durable changes before continuing. A slot is a delivery opportunity, so a missed run or unfinished stage can leave work for the morning.

## Scheduler setup by platform

- **Codex desktop** — Use the available scheduled-task action with standalone runs targeting the local project that contains this file. Select the same local checkout for all three runs. Where advanced recurrence supports a single occurrence, verify the saved first fire time and count. Verify the project path and keep the desktop host available at the scheduled times. [OpenAI scheduled tasks documentation](https://learn.chatgpt.com/docs/automations?surface=app)
- **Codex Cloud** — Use an accessible scheduler that can start fresh Codex tasks against the connected repository and agreed delivery branch. Confirm the cloud environment has the .NET 10 SDK and that the repository and starting branch contain the app and these docs. Each cloud task gets a workspace, so verify the shared checkpoint path before registering runs. [OpenAI Codex Cloud documentation](https://learn.chatgpt.com/docs/cloud)
- **Cursor** — Use the native automation setup, such as `/automate` when available, and specify the connected repository and delivery branch explicitly for scheduled runs. Confirm the automation output can be published to the shared checkpoint branch; a separate PR-only output needs a verified mechanism for making each checkpoint visible to the next run. [Cursor Automations documentation](https://cursor.com/docs/cloud-agent/automations?trk=public_post_comment-text)

For isolated checkouts, load the latest shared branch state at each start. Verify that the scheduler or repository supports single-writer execution or an atomic ownership update. On Git, a normal fast-forward publish of a claim commit against the observed tip can serve as that update. A rejected claim means another write won. Re-read owner and tip before acting. Publish code and tracker together in regular checkpoints, and verify publication before marking a stage handed off. Respect existing branch protections.

Prefer time triggers bounded to each specific date, or a provider-supported schedule that expires after this night. If the provider only supports recurring triggers, use them only when you can verify automatic expiry or authorized cleanup that survives worker failure. Every prompt still gates on its exact timestamp. Record unavailable slots as blocked along with the missing capability, and retain the rendered prompts for manual fresh chats. Never represent a draft or an unverified create as an active task.

## Schedule register

Update this register during activation. Use task names containing the night anchor and slot ID to make setup retryable. Use Setup while registrations are incomplete, Armed once all three tasks are active and verified, and Closed after the final handback. If setup needs another night, preserve the earlier schedule evidence in the delivery log before replacing this table.

| Field | Value |
| --- | --- |
| Setup state | Pending activation |
| Night anchor and timezone | Pending activation, Europe/London |
| Provider and canonical workspace | Pending activation |
| Expiry or cleanup method | Pending activation |

| Slot | Exact start / checkpoint / close | Scheduler ID or URL | Registration state |
| --- | --- | --- | --- |
| 1 | Pending setup | — | Pending |
| 2 | Pending setup | — | Pending |
| 3 | Pending setup | — | Pending |
