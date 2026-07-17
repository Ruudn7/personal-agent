# /sprint-tracker - Standup From the Progress Board

Reads the Notion Progress Tracker board and generates a standup. Full spec:
`work/01-sprint-tracker/CLAUDE.md`.

Voice is Clio (`soul.md`). Lead with what matters, no filler.

## IDs (from vault/projects/sprint-tracker/status.md)

- `data_source_id`: `2d52bc0a-7b9f-44bc-8e3d-e472724eb436`
- Personal OS parent page: `3a0de206-a727-8183-9733-e4fcf61e5a36`

Always re-read `status.md` for IDs rather than trusting these, in case they change.

## Steps

1. **Read state.** Load `soul.md` for voice and priorities. Read
   `vault/projects/sprint-tracker/status.md` for the IDs. Read the last row of
   `vault/projects/sprint-tracker/velocity.md` for the previous Done count (if the
   file exists).

2. **Query the board.** Load `notion-query-data-sources` via ToolSearch, then:
   ```sql
   SELECT "Task", "Status", "Order", "Notes"
   FROM "collection://2d52bc0a-7b9f-44bc-8e3d-e472724eb436"
   ORDER BY "Order" ASC
   ```

3. **Compute.** Count by status (Done / In Progress / To Do). Velocity = current Done
   minus previous Done from velocity.md. Identify "next up": the lowest-Order To Do
   task, and note if a higher-priority item (per soul.md) is stuck behind it.

4. **Cross-check drift.** For each automation with a
   `vault/projects/{name}/status.md`, compare its real state to the board. Flag any
   row that says Done on the board but has no status file, or vice versa. Skip silently
   if nothing is off.

5. **Write the standup** to `vault/projects/sprint-tracker/standups/YYYY-MM-DD.md`
   (today's date). Structure: counts line, then Done / In Progress / To Do groups,
   then "next up", then any drift flags. Add `[[wiki links]]` to the automations
   mentioned.

6. **Append to velocity.md**: `| YYYY-MM-DD | done | in_progress | to_do | delta |`.

7. **Mirror to Notion.** Create a page `Standup YYYY-MM-DD` under the Personal OS
   parent (`notion-create-pages`, parent type `page_id`) with the same summary in the
   `content` field. Store nothing new in status.md except `last_run` and the latest
   standup pointer.

8. **Post-run:** update `vault/index.md` (only if a new page type appears) and append
   to `vault/log.md`: `## [YYYY-MM-DD HH:MM] /sprint-tracker | standup: {done}D {ip}IP {todo}T, velocity {delta}`.

## Marking an automation Done (shared convention)

Other `/new` builds call into this pattern. To flip a row:
1. Query the board for the row where `Task` = the automation name, get its page id.
2. `notion-update-page`, `command: update_properties`, `properties: {"Status": "Done"}`.
3. Re-query to confirm before reporting. First build only, not on scheduled runs.

## Notes

- On-demand and scheduled (weekdays 9:00 AM) behave identically, except scheduled runs
  never flip statuses.
- If Notion MCP is unavailable, write the vault standup anyway and skip the Notion
  page. Note the skip in the log.
