---
db_id: null
data_source_id: null
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-21
last_run: 2026-07-21
latest_deck: outputs/reports/weekly-exec-2026-07-21.pptx
command: /weekly-exec-report
built: 2026-07-21
scheduled: "Friday 16:00"
---

# Weekly Exec Report — Status

Automation #10 (capstone), built 2026-07-21 via `/new`. Command `/weekly-exec-report` is
live. Row on the sprint board is Done — **10 of 10**. Spec:
`work/10-weekly-exec-report/CLAUDE.md`.

## No database of its own
This automation reads every other automation's DB and creates a **weekly summary page**
under the Personal OS parent per run. It owns no database.

## Reads (all automation data sources)
- Progress Tracker `2d52bc0a-...`, Personal CRM `d46e3645-...`, Expenses `6591a00c-...`,
  Meeting Notes `339c22f6-...`, Market Scans `78ec0874-...`, Content Library `4f8579a2-...`,
  Research Runs `7898a9b4-...`, Daily Briefs `43d8e5be-...`, Email Triage `b8441fbc-...`.
- Plus `vault/` project pages, Gmail, Calendar.

## Latest
[[projects/weekly-exec-report/metrics-history/2026-07-21]] — first report, built from the
real build-week. Deck: `outputs/reports/weekly-exec-2026-07-21.pptx`. Notion summary page
created under the parent. Headline: entire Personal OS shipped, 10/10 automations.

## Schedule
Friday at 4:00 PM. See `scheduler/schedule.md`.

## Connections
Reads all nine other automations. Top of the reporting stack; feeds nothing downstream.

## Next
All 10 automations built. Run `/cron-setup` to activate the schedules.
