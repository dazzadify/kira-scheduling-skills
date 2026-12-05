# ToolbeltBot Office Scheduler app guide — v1.0.0

App: https://toolbelt-bot-office-scheduler-demo-fe267102.base44.app

Mickey inspected the signed-in app on the Mac on 5 December 2026. Re-inspect the current screen before acting. This guide describes observed controls, not a verified live integration or an executable click script.

| Screen/control observed | Procedure and limitation |
|---|---|
| Home: DEMO Plumbing Co; demo date 25 November 2026 | Identify business and environment first. Treat counts and “Today” as demo information. Use the real date from a reliable clock and the explicitly requested booking date. |
| Day: A/B/C teams, Morning and Afternoon; clash cards | Inspect required teams and both slots where relevant. A visible clash blocks a proposal that assumes free capacity. Absence of a warning does not prove complete conflict detection. |
| New booking: customer lookup, job type, date, Morning/Afternoon/All day, notes, Confirmed/Waiting | For drafting, collect fields outside the form. For an authorised test/live save only, verify customer identity, date/window and required resources before choosing a save state. A Confirmed control is not permission to confirm. Team controls were not fully established; do not assume assignment succeeded. |
| Waiting for Darren: Not sent, waiting for Darren; Darren says yes; Change the words | Report drafts as not sent. Route wording and approval to the authorised owner. Do not impersonate owner approval. Editing, approval and delivery behaviour have not been tested. |
| Change requests list | Listing was observed. Linking, accepting, rescheduling and cancellation were not tested. Locate the correct booking and verify current controls before an authorised action. |
| Business setup: Owner only | Do not change settings during routine scheduling. Demo contacts and team settings are not the approved business configuration. |

Week/List navigation, leave enforcement, mobile behaviour, reminders, integrations and live traffic were not verified. Do not invent steps for them. Historical QA reported date/slot issues, unlinked changes, hidden mobile clashes and misleading message states; these require targeted current tests, not an assumption that they persist or are fixed.

For any authorised write: establish scope, record intended values, recheck availability, perform one operation, then reopen/read the saved record and compare customer, booking ID, team, date/window and status. Verify delivery separately if authorised. On uncertain outcome, inspect for an existing record before any retry. Report unexpected UI or missing controls and finish independent draft work.

No live readiness, current build identity, persistence, Adelaide correctness, delivery or Kira-specific access was established by the original inspection.
