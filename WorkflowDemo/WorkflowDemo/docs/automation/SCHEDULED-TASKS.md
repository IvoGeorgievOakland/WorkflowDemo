# Scheduled delivery tasks

The default is one overnight run cycle in **Europe/London**. Use the next full night whose 9 PM start is in the future. For example, activation at 5 PM schedules that evening at 9 PM and the next day at 1 AM and 5 AM. The night anchor is the date of that 9 PM slot. The other two start the following calendar day. Use timezone-aware dates and offsets, especially if the clocks change overnight.

| Slot | Start | Stop new work | Close | Work |
| --- | --- | --- | --- | --- |
| 1 | 9 PM, anchor date | 12:45 AM, next day | 1 AM | Resume the first eligible stage from the tracker |
| 2 | 1 AM, next day | 4:45 AM | 5 AM | Resume unfinished work or take the next stage |
| 3 | 5 AM, next day | 8:45 AM | 9 AM | Resume or advance one stage, then write the morning handback |

The four-hour spacing gives each fresh chat a scheduled chance to run. A chat may hit its usage allowance much earlier. When capacity returns, the next scheduled launch that can start reads the shared tracker and resumes work. If the allowance still blocks a launch, the later jobs remain scheduled. Record the verified retry behavior in the register. If it is unknown, record that and rely on the next scheduled launch. A provider retry must still fit the original slot window.

For each run, the effective close is the earlier of its scheduled close, four elapsed hours after it starts, and any shorter known provider deadline. Reserve the final 15 minutes before the effective close for verification and handoff. A launch at or after its checkpoint deadline skips implementation. During the autumn clock change, use the first 1 AM occurrence. Record each concrete timestamp with its UTC offset.

Write the next action before each slice. Save checkpoints after each verified slice, before long commands, and at least every 30 minutes while work is active. After an abrupt cutoff, the next slot checks the prior run and any stranded claim, then inspects durable changes before continuing. If the final slot never starts, the last saved tracker checkpoint and handback are the morning record. Subsequent setup can schedule another night from that checkpoint.

If the 9 PM chat stops at 10:30 PM while implementing request intake, the 1 AM chat checks that run and picks up the unfinished intake slice. If capacity still prevents a 1 AM launch, the 5 AM chat can pick up the same slice from the same tracker once capacity is available.

## Scheduler setup by platform

- **Codex desktop** — Use the available scheduled-task action to create three independent standalone runs. Resolve the local project by absolute path and target that same checkout for every run. Read each saved job back and verify the target checkout, exact next fire, rendered implementation prompt, and single occurrence or expiry. Keep the desktop host available at the scheduled times. [OpenAI scheduled tasks documentation](https://learn.chatgpt.com/docs/automations?surface=app)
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
| Checkpoint and Git restrictions | Pending activation |
| Provider retry behavior | Pending activation |

| Slot | Exact start / checkpoint / close | Scheduler ID or URL | Registration state |
| --- | --- | --- | --- |
| 1 | Pending setup | — | Pending |
| 2 | Pending setup | — | Pending |
| 3 | Pending setup | — | Pending |
