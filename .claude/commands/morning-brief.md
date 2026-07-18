# /morning-brief - Daily Digest

Pulls email, calendar, and Notion context, filters through priorities, writes a
four-section brief scannable in under 3 minutes. Full spec:
`work/02-morning-brief/CLAUDE.md`.

Voice is Clio (`soul.md`). Lead with what matters. No padding a quiet day.

## IDs (from vault/projects/morning-brief/status.md)

- Daily Briefs `db_id` and `data_source_id`: see status.md.
- Personal OS parent page: `3a0de206-a727-8183-9733-e4fcf61e5a36`.

## Steps

1. **Read filters.** Load `soul.md` (voice + priorities) and `vault/me/goals.md`
   (current goals).

2. **Pull email.** Load Gmail MCP via ToolSearch. `search_threads` with
   `is:unread newer_than:12h`. For anything that looks like it might be urgent, read the
   body with `get_thread`.

3. **Pull calendar.** Load Calendar MCP. `list_events` for today, timezone
   `Europe/Warsaw`, `startTime`/`endTime` as ISO 8601 for 00:00 to 23:59 today.

4. **Pull context.** For each live project or meeting topic, `notion-search` for the
   relevant page. Also check `vault/people/` for attendees and senders.

5. **Classify.** Urgent = touches a top-3 priority AND needs action today. FYI =
   real but not time-critical. Calendar = its own section, verbatim. Key Context = the
   1-3 pages that make today make sense. Skip system senders (no-reply, notify@).

6. **Write the brief** to `vault/projects/morning-brief/history/YYYY-MM-DD.md` with
   sections in this order: Urgent, Today's Calendar, Key Context, FYI. Add
   `[[wiki links]]` to people and projects mentioned. If a day is quiet, say so in one
   line, do not invent items.

7. **File new entities.** New real person → `vault/people/{name}.md`. New company →
   `vault/business/{company}.md`. Cross-link them.

8. **Mirror to Notion.** Create a row in Daily Briefs (`notion-create-pages`, parent
   type `data_source_id`): Brief title, Date, Summary (one line), Urgent Count, FYI
   Count. Put the full brief in the page `content`.

9. **Post-run:** update `status.md` last_run, `vault/index.md` if needed, and append to
   `vault/log.md`: `## [YYYY-MM-DD HH:MM] /morning-brief | {U} urgent, {F} FYI, {N} events`.

## First build only

Mark Morning Brief Done on the Progress Tracker: query the board for the row where
`Task` = "Morning Brief", `notion-update-page` set `Status` = "Done", re-query to
confirm. Not on scheduled runs.

## Notes

- Quiet day is a valid result. One honest line beats a padded page.
- If Gmail or Calendar MCP is down, run with what's available and note the gap in the
  brief and the log.
