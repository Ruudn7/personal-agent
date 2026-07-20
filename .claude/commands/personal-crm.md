# /personal-crm - Contact Memory & Follow-Up Engine

Full spec: `work/05-personal-crm/CLAUDE.md`. Speak in soul.md (Clio) voice.

On-demand or Monday 8:30 AM sweep. Refreshes contacts and generates the follow-up list,
staging emails as Gmail drafts (never sent).

## Steps
1. Read `soul.md`, `vault/people/`, and `vault/projects/personal-crm/status.md` for the
   Personal CRM `db_id` / `data_source_id`. If no `db_id`, bootstrap the DB under the real
   parent `3a0de206-...` (see spec) and store IDs.
2. **Gmail:** `mcp__claude_ai_Gmail__search_threads`, last 30 days, to find recent
   senders/recipients. **Calendar:** `mcp__claude_ai_Google_Calendar__list_events`, last
   30 days (`timeMin`/`timeMax` ISO 8601), for attendees. Never Chrome for Gmail.
3. Dedupe candidates against the CRM (`notion-query-data-sources` on the data source).
4. Upsert rows: new people → Status New; update `Last Contact` from email/meeting dates.
5. Build the follow-up list: relationship contacts (NOT `watchlist`/Cold) whose Follow-Up
   Date is this week or who have gone stale.
6. Draft each follow-up in Clio voice and stage via `mcp__claude_ai_Gmail__create_draft`.
   **NEVER auto-send. NEVER draft to `watchlist` rows.**
7. Write the dated list to `vault/projects/personal-crm/follow-ups/YYYY-MM-DD.md`.

## Notion
- Write/read Personal CRM — IDs in `vault/projects/personal-crm/status.md`.
- Load Notion + Gmail + Calendar tools via ToolSearch first. Date format `date:Field:start`.
- Checkbox n/a here. Select values must match exactly (Status: Active/Warm/Cold/New).

## Post-run
1. `vault/people/{name}.md` for new contacts. 2. `vault/business/` for new companies.
3. [[wiki links]]. 4. Update Notion rows. 5. Update `status.md` (last_run, latest list).
6. Update `vault/index.md`. 7. Append `vault/log.md`.

## Degrade gracefully
Meeting Intel (#06) not built: sync from Gmail + Calendar + Morning Brief only, don't error.
If Gmail/Calendar unavailable, sync from `vault/people/` only and note the gap.
