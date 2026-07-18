# Market Pulse — Automation #03

## Type
automation

## Purpose
Daily competitive intelligence. Scans a watchlist of education competitors and frontier
AI labs, pulls signals from their websites (pricing, product, careers), the open web
(news, funding, leadership changes), and internal Notion docs. Filters every finding
through soul.md priorities, tags each as **Action Needed** or **FYI**, and writes a
branded market brief. Feeds the morning brief's Key Context and future research. This is
the radar: it tells Ryan what moved in his market before 7 AM, so he never learns about
a competitor's launch from a student.

## Entry Points
- **Scheduled:** daily at 7:00 AM (before Morning Brief at 8:00, so its findings are
  fresh context for the brief). See `scheduler/schedule.md`.
- **On-demand:** `/market-pulse`
- **Event-driven:** none

## Tools Used
- **Chrome (claude-in-chrome skill + mcp__claude-in-chrome__*)** — scrape competitor
  pricing / product / careers pages. Invoke the `claude-in-chrome` skill BEFORE any
  browser tool call. Chrome is for sites without an MCP.
- **Web search (WebSearch)** — news, funding rounds, leadership changes, product launches.
- **Web fetch (WebFetch)** — read full articles surfaced by search into tier-2 archive.
- **Notion MCP** — `notion-search` for internal docs; create/append rows in the
  **Market Scans** database. Load via ToolSearch before calling.
- **soul.md** — priority filter (see below).
- **brand/config/brand-config.md** — report branding.
- **Python/Pillow or reportlab** — only if a branded PDF/image deliverable is requested.

## Watchlist
Defined in `work/03-market-pulse/watchlist.md`. Two tiers:
- **Tier 1 — Competitors (education):** DeepLearning.AI, Coursera, Udemy. Scrape pricing,
  product, careers. Tagged as competitive moves.
- **Tier 2 — Curriculum signals (frontier labs):** Anthropic, OpenAI, Google DeepMind.
  Scan releases / pricing / product. Tagged as **curriculum signal**, not competition.
  Feeds `vault/business/market/trends.md`, not competitor pages.

If `watchlist.md` is missing or empty, ASK the user who to track before scanning. Never
invent a watchlist.

## Priority Filter (soul.md)
Rank findings against Ryan's priorities, most to least important:
1. Scale online education to 1M+ students
2. Learners into builders, hands-on over theory
3. Grow Maven premium cohorts
4. Research and tenure at McMaster
5. Authority in applied and agentic AI

**Action Needed** = a finding that touches priorities 1-3 and demands a decision or
response this week (competitor price cut, a launch that overlaps his course, a hire that
signals a strategic shift, a funding round that changes the field). Everything else is
**FYI**. When in doubt, FYI. Do not inflate urgency, Clio does not cry wolf.

## Notion Integration
**Database: Market Scans** (created under the Personal OS parent page, ID in
`vault/projects/notion-parent-id.md`).

| Property | Type |
|---|---|
| Scan | title (e.g. "Market Scan — 2026-07-18") |
| Date | date |
| Companies Scanned | number |
| Action Items | number |
| FYI Count | number |
| Summary | text |

- View: **By Date**, table, sorted Date descending.
- Every row MUST carry a `content` body with the full readable brief: Action Needed
  section first, then FYI, then per-company notes. The user reads the page, not just
  the properties.
- IDs stored in `vault/projects/market-pulse/status.md` after creation.

## Vault Structure
**Tier 1**
- `vault/projects/market-pulse/status.md` — summary, Notion IDs, last run, latest brief.

**Tier 2** (dense data)
- `vault/projects/market-pulse/news-archive/YYYY-MM-DD.md` — the full dated market brief.
- `vault/projects/market-pulse/screenshots/` — Chrome captures of pricing/product pages.
- `vault/projects/market-pulse/pricing-history/` — pricing snapshots per company over time.

## Vault Reads
- `soul.md` — voice + priority filter.
- `vault/business/competitors/*.md` — existing competitor intel, to diff against today.
- `vault/business/market/trends.md` — running sector trends.
- `vault/projects/morning-brief/status.md` — so findings can be surfaced in the brief.
- `brand/config/brand-config.md` — branding for any generated report.

## Vault Writes (after each run)
- `vault/projects/market-pulse/news-archive/YYYY-MM-DD.md` — full brief.
- `vault/business/competitors/{company}.md` — latest-intel summary only (dense detail
  stays in tier 2). Add [[wiki links]].
- `vault/business/market/trends.md` — sector trends, including Tier 2 lab signals.
- `vault/people/{name}.md` — for every named executive found (new hire, departure, quote).
- `vault/projects/market-pulse/status.md` — last_run, latest brief pointer, counts.

## Connections
- **Feeds into:** [[projects/morning-brief]] (Key Context), future Research Team,
  Weekly Exec Report.
- **Reads from:** none required. Degrades gracefully if Chrome, web search, or Notion
  is unavailable: skip that source, note the gap in the brief, do not error.

## Bootstrap
On first run, if `status.md` has no `db_id`, create the Market Scans DB (see Notion
Integration). If Notion MCP is unavailable, write the brief locally and skip the DB.

## Post-Run (mandatory)
1. Create `vault/people/` pages for every named executive found.
2. Create/update `vault/business/competitors/` for every company scanned (summary only).
3. Update `vault/business/market/trends.md`.
4. Add [[wiki links]] between all touched pages.
5. Insert the Market Scans Notion row (with full `content` body).
6. Update `vault/index.md` for any new pages.
7. Append to `vault/log.md`.
8. First build only: flip **Market Pulse** to Done on the Progress Tracker board.

## Run Sequence (what /market-pulse executes)
1. Read `watchlist.md`. If empty, ask who to track and stop.
2. Read `soul.md`, existing competitor pages, `trends.md` for diff baseline.
3. For each Tier 1 company: invoke `claude-in-chrome` skill, scrape pricing/product/
   careers, screenshot to tier 2, diff pricing against `pricing-history/`.
4. WebSearch each company for news/funding/leadership over the last ~24-48h. WebFetch
   notable articles into `news-archive/`.
5. For each Tier 2 lab: scan releases/pricing/product pages, tag as curriculum signal.
6. `notion-search` for related internal docs, link them in the brief.
7. Filter + tag every finding (Action Needed / FYI) via the priority filter.
8. Write the dated brief in soul.md voice, tier 1 competitors first, signals second.
9. Insert the Market Scans Notion row with full content.
10. Run post-run ingestion.

## Implementation Notes
- Built 2026-07-18 via `/new`. Watchlist and full infrastructure scaffolded; Notion
  Market Scans DB created; command live. First live scan runs on `/market-pulse`
  (needs Chrome site permissions granted in the extension).
- brand-config.md colors are still stubs (Primary/Accent empty). Reports use text
  #1A1A2E and soul.md voice until the palette is filled in. Flag this if a branded
  PDF is requested.
