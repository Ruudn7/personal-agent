---
db_id: 1c35ced9-5ec3-49e6-827c-55887642aef7
data_source_id: b8441fbc-fe12-4623-9366-9c9d9d961527
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-20
last_run: null
latest_log: null
command: /email-triage
built: 2026-07-20
scheduled: "9:00, 13:00, 17:00 daily"
---

# Email Triage — Status

Automation #07, built 2026-07-20 via `/new`. Command `/email-triage` is live. Two modes
(Interactive default / Scheduled). Row on the sprint board is Done. Spec:
`work/07-email-triage/CLAUDE.md`.

## Database

**Email Triage**
https://app.notion.com/p/1c35ced95ec349e6827c55887642aef7

- `db_id`: `1c35ced9-5ec3-49e6-827c-55887642aef7`
- `data_source_id`: `b8441fbc-fe12-4623-9366-9c9d9d961527`

Schema: Subject (title), Sender (text), Classification (Act Now/Read Later/Archive), Draft
Status (Pending/Approved/Sent/Skipped), Date. Views: **Today**, **Pending Drafts**.

Also reads/writes the Personal CRM (`d46e3645-...`) for sender context + new senders.

## Modes
- Interactive (default): one draft at a time, approve/edit/skip; approved → Gmail draft.
  Edits → `vault/me/writing-style-notes.md` learning loop.
- Scheduled (9/13/17): background classify + draft to `outputs/email-triage/YYYY-MM-DD/`.
  Never staged in Gmail.

## Privacy (hard rule)
Vault + intel store only who/what/why. Raw email bodies and drafts stay in Gmail / outputs.
Never paste an email body into a vault file or Notion content block.

## Schedule
3× daily: 9:00 AM, 1:00 PM, 5:00 PM. See `scheduler/schedule.md` (three local jobs).

## Latest
_No run yet. Gmail on this test account is near-empty, so the first run will likely report
"nothing to triage." Connect a real inbox to see classification + drafts._

## Connections
Reads + feeds [[projects/personal-crm/status]]. Feeds `vault/people/` (new senders, intel only).

## Next
Build #08 (Expense Wrangler) is next by build order.
