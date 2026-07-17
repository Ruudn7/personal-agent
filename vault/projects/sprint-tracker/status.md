---
db_id: d5f2355b-b3a3-46a4-8d70-c9da7fcb4249
data_source_id: 2d52bc0a-7b9f-44bc-8e3d-e472724eb436
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-17
last_run: 2026-07-17
latest_standup: standups/2026-07-17.md
command: /sprint-tracker
built: 2026-07-17
---

# Sprint Tracker — Status

Bootstrapped during `/setup` on 2026-07-17. The automation itself is not built yet,
only its database. See [[projects/notion-parent-id]].

## Database

**Progress Tracker**
https://app.notion.com/p/d5f2355bb3a346a48d70c9da7fcb4249

- `db_id`: `d5f2355b-b3a3-46a4-8d70-c9da7fcb4249`
- `data_source_id`: `2d52bc0a-7b9f-44bc-8e3d-e472724eb436`

## Schema

| Property | Type |
|---|---|
| Task | title |
| Status | select: To Do (gray), In Progress (yellow), Done (green) |
| Order | number |
| Notes | text |

## Views

- **Board** — grouped by Status, sorted by Order ascending
- **Build Order** — table, sorted by Order ascending

## Seeded rows

Ten automations, all To Do, Order 1 through 10: Sprint Tracker, Morning Brief, Market
Pulse, Research Team, Personal CRM, Meeting Intel, Email Triage, Expense Wrangler,
Content Machine, Weekly Exec Report.

Each row's page body carries a one-line description and its "feeds into" dependency, so
the board is readable without this file.

## Built

Sprint Tracker itself, on 2026-07-17. Command `/sprint-tracker` is live. Row on the
board is Done. Spec: `work/01-sprint-tracker/CLAUDE.md`.

- Latest standup: [[projects/sprint-tracker/standups/2026-07-17]]
- Velocity log: [[projects/sprint-tracker/velocity]]

## Next

Morning Brief is next by build order. See [[me/goals]] for what the automations serve.
