# Morning Brief

**Type:** automation

## Purpose

The daily "what matters before I start" digest. Pulls unread email from the last 12
hours, today's calendar, and relevant Notion project context, then filters all of it
through the priorities in `soul.md` and the goals in `vault/me/goals.md`. Output is a
four-section brief, Urgent / Today's Calendar / Key Context / FYI, scannable in under
three minutes. Written to the vault and mirrored to a Notion "Daily Briefs" database.

Where Sprint Tracker reports on the build of the system itself, Morning Brief is the
first automation that works on the user's actual day.

## Entry Points

- **Scheduled:** daily at 8:00 AM (see `scheduler/schedule.md`).
- **On-demand:** `/morning-brief`.

## Tools Used

- Gmail MCP: `search_threads` (unread, last 12h), `get_thread`/`get_message` to read
  bodies when triage needs the content.
- Google Calendar MCP: `list_events` for today (Europe/Warsaw).
- Notion MCP: `notion-search` for project context, `notion-create-database` (first run
  only), `notion-create-pages` (one row per brief).
- Read/Write for vault files. No decks or spreadsheets, so no /pptx or /xlsx here.

## Notion Integration

Creates the **Daily Briefs** database under the Personal OS parent
(`vault/projects/notion-parent-id.md`). One row per day.

| Property | Type |
|---|---|
| Brief | title (e.g. "Morning Brief 2026-07-18") |
| Date | date |
| Summary | rich text (one-line gist) |
| Urgent Count | number |
| FYI Count | number |

View: table sorted by Date descending, so the newest brief is on top.

IDs stored in `vault/projects/morning-brief/status.md`.

## Vault Structure

**Tier 1:** `vault/projects/morning-brief/status.md` — Notion IDs, last run, pointer to
the latest brief.

**Tier 2:** `vault/projects/morning-brief/history/YYYY-MM-DD.md` — one file per run,
the full brief.

## Vault Reads

- `soul.md` — voice (Clio) and priority order, THE filter for what counts as urgent.
- `vault/me/goals.md` — current goals, used to rank context relevance.
- `vault/people/*.md` — context on anyone appearing in email or on the calendar.
- `vault/business/*.md` — context on companies mentioned.

## Vault Writes

- New dated brief in `history/`.
- New `vault/people/{name}.md` for every real person found who has no page yet.
- New `vault/business/{company}.md` for every new company.
- Updates `status.md` last_run and latest-brief pointer.

## Connections

- **Feeds into:** Weekly Exec Report (capstone pulls the briefs). Loosely, Email Triage
  and Personal CRM will share the same people pages once built.
- **Fed by:** nothing upstream. It reads raw Gmail and Calendar directly. Once Email
  Triage exists, this can lean on its classification instead of re-triaging.

## Priority filter (how sorting actually works)

An item is **Urgent** if it touches a top-3 priority in `soul.md` AND needs action
today (a reply, a decision, a deadline). Everything real but not time-critical is
**FYI**. Calendar is its own section, verbatim. Key Context is the 1-3 Notion pages or
vault notes that make today's meetings or threads make sense.

If a sender or attendee is unknown, the brief still runs. It creates a stub person page
and flags "no context yet" rather than blocking.

## Post-Run (mandatory)

1. New real people → `vault/people/`. System senders (no-reply, notify@, automated)
   are NOT people, skip them.
2. New companies → `vault/business/`.
3. Add `[[wiki links]]` between the brief, people, and business pages.
4. Notion: create the day's row in Daily Briefs. First build only: mark Morning Brief
   Done on the Progress Tracker.
5. Update `vault/index.md`.
6. Update `vault/log.md`.

## Implementation notes (built 2026-07-18)

- First run pulled 1 unread thread (a Notion team invite, system sender, not filed as a
  person) and 0 calendar events. Brief reflected the quiet day honestly rather than
  padding it.
- No new people or companies created on first run, nothing real to file.
- Daily Briefs DB created, first row written. Morning Brief flipped To Do → Done on the
  board, confirmed by re-query.
- Brand config is still on defaults and this automation produces Markdown, not a deck,
  so brand colors don't apply yet. When a PDF version is added, it reads
  `brand/config/brand-config.md`.
