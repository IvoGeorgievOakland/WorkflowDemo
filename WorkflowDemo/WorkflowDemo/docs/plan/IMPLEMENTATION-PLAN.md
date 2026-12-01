# Demo Desk implementation plan

Demo Desk lets a fictional office submit internal support requests and gives the same demo operator a queue to triage them. It runs in the existing Blazor Interactive Server app on `net10.0`. Use synthetic records and a simple process-local, thread-safe store registered once for the demo. State survives page navigation and refresh during the same app process. Restarting the app restores deterministic seed data.

## S01 — Request intake

**Depends on:** None.

- [ ] Define a request with an ID, title, description, category, created time, and status. Seed at least three fictional requests with a mix of categories and statuses.
- [ ] Add a linked `/requests/new` page with title, description, and a fixed category list (Access, Hardware, Software). Require a trimmed title of 5–80 characters and a trimmed description of 10–500 characters.
- [ ] Accept a valid submission once, create it as **New**, and show its request ID. Display field errors for an invalid submission and create no record. Verify valid and invalid submissions in the browser and check that the store holds exactly one new record after a valid submit.

## S02 — Queue and triage

**Depends on:** S01.

- [ ] Add a linked `/requests` page showing seeded and newly submitted requests, newest first. Show ID, title, category, status, and created time.
- [ ] Filter independently or together by category and status. Show an empty state when no requests match and allow clearing filters.
- [ ] Display a selected request's description and support **New → In progress → Resolved**. Guard these transitions in the request service and handle an unknown ID cleanly.
- [ ] Verify in the browser that an intake submission appears in the queue, proceeds through both transitions, is visible under the correct filter, and retains its status after refresh.

## S03 — Verification and demo handback

**Depends on:** S02.

- [ ] Add a focused test project to the solution for intake validation, record creation, and valid, invalid, and unknown-ID transitions. Run the entire solution's build and tests.
- [ ] Add an introduction and direct links to intake and queue from the existing home page. Verify the demo flow, including validation feedback, keyboard operation, mobile-width layout, and a restart returning to seed data.
- [ ] Put a short walkthrough in the delivery log with the run command, route sequence, sample inputs, expected outcomes, reset behavior, verification evidence, and any known limitations. Update the tracker with the morning handback.
