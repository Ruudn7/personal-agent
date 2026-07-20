# 05 - Personal CRM

## Type
Automation.

## Purpose
Ryan's contact memory and follow-up engine. Maintains a Notion "Personal CRM" database
synced from `vault/people/`, Gmail contacts, and Calendar attendees. Tracks last contact,
follow-up date, relationship score, and status. Every Monday at 8:30 AM it generates a
follow-up list and stages drafted emails (in Clio voice) as Gmail drafts using
`gmail_create_draft` — Ryan reviews and sends. The CRM compounds over time: every email
exchange and every meeting that runs through Morning Brief / Meeting Intel updates Last
Contact. Cold contacts surface for re-engagement before they go truly cold.

## Entry Points
- **Scheduled:** Monday at 8:30 AM via Cowork local schedule (Monday follow-up sweep).
- **On-demand:** `/personal-crm` — refresh contacts + generate the follow-up list immediately.
- **Event-driven (passive sync):** Morning Brief (and Meeting Intel, once built) update
  `Last Contact` on touched rows. Personal CRM doesn't run, just gets pinged.

## Tools Used
Tool names below are the ACTUAL MCP tools in this workspace (the shorthand in early drafts
like `gmail_search_messages` / `gcal_list_events` maps to these):
- **Gmail MCP** — `mcp__claude_ai_Gmail__search_threads` to identify recent senders/
  recipients (last 30 days). `mcp__claude_ai_Gmail__create_draft` to stage follow-up
  drafts. **Never Chrome for Gmail.**
- **Google Calendar MCP** — `mcp__claude_ai_Google_Calendar__list_events` for the past 30
  days to capture attendees. Calendar tells us who is actually in Ryan's orbit, not just
  who emailed. Use `timeMin`/`timeMax` in ISO 8601.
- **Notion MCP** — `notion-create-pages` / `notion-update-page` to maintain the Personal
  CRM DB; `notion-search` (or `notion-query-data-sources`) to dedupe.
- **File system** — vault writes for follow-up history.
- Load all MCP tools via ToolSearch before calling.

## Notion Integration
**Database: Personal CRM** (created under the real Personal OS parent, ID in
`vault/projects/notion-parent-id.md` = `3a0de206-...`). IDs stored in
`vault/projects/personal-crm/status.md`.

> Note: earlier drafts of this spec carried placeholder Notion IDs from a template
> (parent `34f8312f-...`). Those were WRONG for this workspace. The real DB was created
> fresh under `3a0de206-...` during this build. Always read IDs from status.md.

| Property | Type |
|---|---|
| Name | title |
| Company | select: McMaster University, DeepLearning.AI, Figure AI, Other |
| Role | text |
| Email | email |
| Last Contact | date |
| Follow-Up Date | date |
| Relationship Score | number (1-10) |
| Status | select: Active, Warm, Cold, New |
| Tags | multi-select: collaborator, research, co-author, ai-education, robotics, watchlist |
| Notes | text |

Views: **All Contacts** (table, sorted by Relationship Score desc), **Follow-Up This
Week** (table, sorted by Follow-Up Date asc; the /personal-crm run applies the week cut
when querying), **By Company** (board grouped by Company).

Every row MUST carry a `content` body with the readable contact summary.

## Relationship contacts vs research/watchlist figures
`vault/people/` holds two kinds of people: real relationship contacts (collaborators Ryan
actually emails) and figures surfaced by research (competitors, subjects). The CRM stores
both but keeps them separate:
- Relationship contacts → Active/Warm, real Follow-Up Date, get drafts.
- Research/competitor figures (e.g. Andrew Ng, Brett Adcock) → Status Cold, Tag
  `watchlist`, NO follow-up date. The Monday sweep never drafts emails to watchlist rows.

## Vault Structure
**Tier 1**
- `vault/projects/personal-crm/status.md` — summary, Notion IDs, last run, latest follow-up list.

**Tier 2**
- `vault/projects/personal-crm/follow-ups/YYYY-MM-DD.md` — dated follow-up lists + which
  drafts were staged.

## Vault Reads
- `soul.md` — voice for the drafted emails.
- `vault/people/` — the primary sync source.
- `vault/meetings/` — meeting history (fed by Meeting Intel, not built yet; degrade gracefully).
- `vault/business/` — company context for the Company field.

## Vault Writes
- `vault/people/{name}.md` — create/update for any new contact found in Gmail/Calendar.
- `vault/projects/personal-crm/follow-ups/YYYY-MM-DD.md` — the follow-up list.
- `vault/projects/personal-crm/status.md` — last_run, latest follow-up pointer, counts.

## Connections
- **Feeds:** contacts flow to any automation that reads `vault/people/` (Morning Brief).
- **Fed by (passive):** Morning Brief updates Last Contact on touched contacts.
  **Meeting Intel is not built yet** — the meeting half of the passive feed is inactive
  until #06 exists. Handle gracefully: sync from Morning Brief + Gmail + Calendar only.

## Run Sequence (what /personal-crm executes)
1. Read `soul.md`, `vault/people/`, `status.md` (for DB IDs; bootstrap if missing).
2. Gmail: `search_threads` last 30 days → recent senders/recipients. Calendar:
   `list_events` last 30 days → attendees. Build a candidate contact set.
3. Dedupe against the Personal CRM DB (`notion-query-data-sources` / `notion-search`).
4. Upsert rows: new people as Status New; update Last Contact from email/meeting dates.
5. Compute the follow-up list: relationship contacts (not watchlist/Cold) whose
   Follow-Up Date is within this week or who have gone stale.
6. For each, draft a follow-up email in Clio voice and stage it via `create_draft`.
   NEVER auto-send. NEVER draft to watchlist rows.
7. Write the dated follow-up list to tier 2; update status.md and Notion rows.

## Post-Run (mandatory)
1. `vault/people/` for every new contact found in Gmail/Calendar.
2. `vault/business/` for any new company.
3. Add [[wiki links]].
4. Update Personal CRM Notion rows.
5. Update `vault/index.md`.
6. Update `vault/log.md`.
7. First build only: flip **Personal CRM** to Done on the sprint board.

## Safety
- Gmail: **drafts only** (`create_draft`), never auto-send. Ryan reviews and sends.
- Never draft to `watchlist` contacts.
- Reads Ryan's own Gmail/Calendar to build the list; nothing leaves without Ryan's hand.

## Implementation Notes
- Built 2026-07-20 via `/new`, build #05 of 10. Fresh Personal CRM DB under the real
  parent. Seeded with 5 `vault/people/` contacts (3 real collaborators + 2 watchlist).
  Gmail/Calendar enrichment runs on the first `/personal-crm` execution (needs live reads).
  Meeting Intel passive feed deferred until #06 is built.
