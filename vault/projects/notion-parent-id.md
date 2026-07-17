---
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
parent_page_url: https://app.notion.com/p/3a0de206a72781839733e4fcf61e5a36
created: 2026-07-17
---

# Notion Parent Page

Every database the Personal OS creates goes under this page. Read from anywhere in the
workspace, write only under here.

**Page ID:** `3a0de206-a727-8183-9733-e4fcf61e5a36`
**URL:** https://app.notion.com/p/3a0de206a72781839733e4fcf61e5a36

## Databases under it

- Progress Tracker — see [[projects/sprint-tracker/status]]

## Notes for future bootstraps

Two workarounds documented in `CLAUDE.md` turned out to be unnecessary on 2026-07-17:

1. `notion-create-database` with `parent: {type: page_id}` placed the database under
   the parent correctly on the first try. The follow-up `notion-move-pages` call was
   not needed.
2. `SELECT` options passed in the `CREATE TABLE` schema survived creation with their
   colors intact. The `ALTER COLUMN` repair step was not needed.

Both may still be needed on other workspaces or older MCP versions. Try without them
first, verify the result, and only reach for the workaround if the state is actually
wrong. See [[projects/error-log]].
