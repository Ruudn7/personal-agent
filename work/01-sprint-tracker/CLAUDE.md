# Sprint Tracker

**Type:** automation

## Purpose

Reads the Notion "Progress Tracker" board, the one seeded during `/setup` with the 10
core automations, and turns it into a standup: what's Done, what's In Progress, what's
To Do, with counts and a velocity trend. It is the automation that reports on all the
others, so it is built first. It writes a dated standup to the vault, mirrors it to a
Notion page under the Personal OS parent, and keeps a running velocity log.

It also owns the board-completion convention: every automation, when it finishes its
first build via `/new`, flips its own row on this board to Done. Sprint Tracker did
this to itself on 2026-07-17, and its spec is the reference for how the others do it.

## Entry Points

- **Scheduled:** weekdays at 9:00 AM (see `scheduler/schedule.md`).
- **On-demand:** `/sprint-tracker`.

## Tools Used

- Notion MCP: `notion-query-data-sources` (read board), `notion-update-page` (flip
  status, create/update standup page), `notion-create-pages` (standup page).
- Read/Write for the vault standup files and velocity log.
- No Chrome, no Python, no skills. This one is pure text and Notion.

## Notion Integration

Does NOT create a database. It reads the existing **Progress Tracker**, created during
`/setup`. IDs live in `vault/projects/sprint-tracker/status.md`:

- `db_id`: `d5f2355b-b3a3-46a4-8d70-c9da7fcb4249`
- `data_source_id`: `2d52bc0a-7b9f-44bc-8e3d-e472724eb436`
- Parent page: `3a0de206-a727-8183-9733-e4fcf61e5a36` (from
  `vault/projects/notion-parent-id.md`)

Board schema: Task (title), Status (select: To Do / In Progress / Done), Order
(number), Notes (text).

Each standup run creates a standalone Notion page under the Personal OS parent, titled
`Standup YYYY-MM-DD`, holding the same summary as the vault file.

## Vault Structure

**Tier 1:** `vault/projects/sprint-tracker/status.md` — Notion IDs, last run, pointer
to the latest standup.

**Tier 2:**
- `vault/projects/sprint-tracker/standups/YYYY-MM-DD.md` — one file per run.
- `vault/projects/sprint-tracker/velocity.md` — append-only, one row per run: date,
  Done count, In Progress count, To Do count, builds completed since last run.

## Vault Reads

- `soul.md` — voice (Clio) and the priority order, used to decide what to flag.
- `vault/projects/*/status.md` — cross-checks board status against what each
  automation's own status file claims, to catch drift.

## Vault Writes

- New dated standup file.
- Appends a row to `velocity.md`.
- Updates `status.md` last_run and latest-standup pointer.

## Connections

- **Feeds into:** Weekly Exec Report (capstone pulls the standup and velocity).
- **Fed by:** every other automation, indirectly. Each one flipping its row to Done is
  what moves Sprint Tracker's numbers.

## Board-completion convention (the shared rule this automation defines)

When any automation completes its first build through `/new`, it sets its own row on
the Progress Tracker to Done. Mechanically:

1. Query the board for the row where `Task` equals the automation name, get its page id.
2. `notion-update-page` with `command: update_properties`, `properties: {"Status": "Done"}`.
3. Re-query to confirm the flip landed before reporting progress.

This is done once, on first build, not on every scheduled run.

## Post-Run (mandatory)

1. New contacts found → `vault/people/`. (None expected here, this reads a board.)
2. New companies found → `vault/business/`. (None expected.)
3. Add `[[wiki links]]` between the standup, status, and velocity pages.
4. Update Notion: the standup page, and on first build the Sprint Tracker row to Done.
5. Update `vault/index.md`.
6. Update `vault/log.md`.
7. First build only: mark Sprint Tracker Done. (Done 2026-07-17.)

## Velocity definition

Builds completed per run interval. Day-one baseline is 1 (Sprint Tracker itself).
Each later run diffs the current Done count against the previous row in `velocity.md`.
Over weekdays this becomes "automations shipped per day", the real signal for whether
the 10-automation build is on pace.

## Implementation notes (what was actually built, 2026-07-17)

- Board queried live via SQL over the data source, ordered by `Order`.
- Standup written to `standups/2026-07-17.md`, first row of `velocity.md` created.
- Sprint Tracker row flipped To Do → Done, confirmed by re-query.
- Notion standup page created under Personal OS parent.
- Standup groups tasks by status, counts each, and lists the next To Do by Order as
  "next up", filtered through the priority lens in `soul.md`.
