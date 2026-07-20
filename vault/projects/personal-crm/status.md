---
db_id: 80f30a49-2255-4086-b26b-a2ec4c6acd6e
data_source_id: d46e3645-a5c2-4bc3-9675-e914be7a2b42
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-20
last_run: 2026-07-20
latest_followup: follow-ups/2026-07-20.md
command: /personal-crm
built: 2026-07-20
scheduled: "Monday 08:30"
---

# Personal CRM — Status

Automation #05, built 2026-07-20 via `/new`. Command `/personal-crm` is live. Row on the
sprint board is Done. Spec: `work/05-personal-crm/CLAUDE.md`.

## Database

**Personal CRM**
https://app.notion.com/p/80f30a4922554086b26ba2ec4c6acd6e

- `db_id`: `80f30a49-2255-4086-b26b-a2ec4c6acd6e`
- `data_source_id`: `d46e3645-a5c2-4bc3-9675-e914be7a2b42`

Schema: Name (title), Company (select), Role (text), Email (email), Last Contact (date),
Follow-Up Date (date), Relationship Score (number), Status (select), Tags (multi-select),
Notes (text). Views: **All Contacts**, **Follow-Up This Week**, **By Company** (board).

> The Notion IDs in earlier CLAUDE.md drafts (parent `34f8312f-...`, db `d201c14b-...`)
> were template placeholders and are WRONG. The real DB above was created under the
> correct parent `3a0de206-...`.

## Seeded contacts (5)
Relationship contacts (get follow-ups):
- Daniel Mercer — McMaster, Active, score 9, follow-up 2026-07-24
- Laura Bianchi — McMaster, Active, score 8, follow-up 2026-07-27
- Thomas Reeves — McMaster, Warm, score 7, follow-up 2026-07-27

Watchlist (Cold, no follow-up, never drafted):
- Andrew Ng — DeepLearning.AI (competitor benchmark)
- Brett Adcock — Figure AI (research subject)

## Schedule
Monday at 8:30 AM. See `scheduler/schedule.md`.

## Latest
[[projects/personal-crm/follow-ups/2026-07-20]] — first run. Gmail (test account) had 0
human contacts, Calendar 0 events, so no sync/enrichment. Follow-up due this week: Daniel
Mercer (2026-07-24). No Gmail draft staged (no email address on file; not invented). Draft
text prepared in the follow-up file. Ran gracefully.

## Reads
`soul.md`, `vault/people/`, `vault/meetings/` (Meeting Intel not built yet), Gmail, Calendar, Notion.

## Connections
Feeds `vault/people/` consumers (Morning Brief). Passive feed from Morning Brief; Meeting
Intel feed pending #06.

## Next
Build #06 (Meeting Intel) is next by build order. It will complete the passive Last-Contact feed.
