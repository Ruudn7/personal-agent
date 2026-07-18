# /market-pulse - Daily Competitive Intelligence

Full spec: `work/03-market-pulse/CLAUDE.md`. Watchlist: `work/03-market-pulse/watchlist.md`.

Runs the daily market scan. Speak in soul.md (Clio) voice throughout.

## Steps

1. **Load watchlist.** Read `work/03-market-pulse/watchlist.md`. If it is missing or has
   no targets, ask the user who to track and STOP. Never invent a watchlist.

2. **Load context.** Read `soul.md` (priority filter + voice), existing
   `vault/business/competitors/*.md` and `vault/business/market/trends.md` as the diff
   baseline, and `brand/config/brand-config.md` if a branded report is requested.

3. **Bootstrap check.** Read `vault/projects/market-pulse/status.md`. If no `db_id`,
   create the **Market Scans** database under the Personal OS parent (parent ID in
   `vault/projects/notion-parent-id.md`) per the Notion sequence, then store the IDs.
   If Notion MCP is unavailable, write locally and skip the DB.

4. **Scrape Tier 1 (Chrome).** Invoke the `claude-in-chrome` skill FIRST, then scrape
   pricing / product / careers for DeepLearning.AI, Coursera, Udemy. Screenshot to
   `vault/projects/market-pulse/screenshots/`. Diff pricing against
   `pricing-history/` and snapshot today's prices there.

5. **Web search.** For each Tier 1 company, WebSearch news / funding / leadership over
   the last ~24-48h. WebFetch notable articles into `news-archive/`.

6. **Scan Tier 2 signals.** Anthropic, OpenAI, Google DeepMind: releases / pricing /
   product. Tag as **curriculum signal**, route to `trends.md`, not competitor pages.

7. **Notion internal docs.** `notion-search` for related internal docs; link in the brief.

8. **Filter + tag.** Rank every finding against soul.md priorities. Tag **Action Needed**
   (touches priorities 1-3, needs a decision this week) or **FYI**. When in doubt, FYI.

9. **Write the brief.** `vault/projects/market-pulse/news-archive/YYYY-MM-DD.md`, Clio
   voice. Order: Action Needed first, then FYI, then per-company notes. Tier 1 before
   Tier 2 signals.

10. **Notion row.** Insert into Market Scans (IDs in
    `vault/projects/market-pulse/status.md`): Scan, Date, Companies Scanned, Action
    Items, FYI Count, Summary. ALWAYS include a full `content` body (the readable brief).

## Notion databases
- **Write:** Market Scans — `vault/projects/market-pulse/status.md` for `db_id` /
  `data_source_id`.
- **Read:** internal docs via `notion-search`.
- Load Notion tools via ToolSearch before calling. Date format `date:Date:start`.

## Post-run (mandatory)
1. `vault/people/{name}.md` for every named executive found.
2. `vault/business/competitors/{company}.md` — latest-intel summary only.
3. `vault/business/market/trends.md` — sector + signal trends.
4. Add [[wiki links]] across touched pages.
5. Update `vault/projects/market-pulse/status.md` (last_run, latest brief, counts).
6. Update `vault/index.md` for new pages.
7. Append to `vault/log.md`: `## [YYYY-MM-DD HH:MM] /market-pulse | {counts} | {note}`.

## Degrade gracefully
If Chrome, web search, or Notion is unavailable: skip that source, note the gap in the
brief, do not error.
