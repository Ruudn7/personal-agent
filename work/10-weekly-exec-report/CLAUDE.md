# 10 - Weekly Exec Report

## Type
Automation. The capstone. Aggregates every other automation into one weekly deck.

## Purpose
Every Friday, read from ALL nine other automations and the raw Gmail/Calendar feed, then
produce one branded 7-slide executive deck plus a Notion weekly summary page. This is the
"what happened this week and what matters next" view, filtered through soul.md priorities.
It reads everything; it owns no new database. The whole Personal OS reports up through here.

## Entry Points
- **Scheduled:** Friday at 4:00 PM via Cowork local schedule.
- **On-demand:** `/weekly-exec-report`.
- Asks once: "PPT deck, PDF summary, or both?" Default PPT.

## Tools Used
- **Notion MCP** — read all databases (Progress Tracker, Personal CRM, Expenses, Meeting
  Notes, Market Scans, Content Library, Research Runs, Daily Briefs, Email Triage) via
  `notion-query-data-sources`; `notion-create-pages` for the weekly summary page.
- **Gmail MCP** (`search_threads`) + **Calendar MCP** (`list_events`) — raw week activity.
- **/pptx skill** or python-pptx — branded 7-slide deck. **Python/reportlab** for the PDF
  option.
- **soul.md** — reporting tone + the priority lens for "what matters".
- `brand/templates/template.pptx`, `brand/config/brand-config.md`, `brand/images/` — branding.

## Data sources (read every one; degrade gracefully if empty)
| Slide | Reads from |
|---|---|
| Week Summary | everything, synthesized |
| Project Status | Progress Tracker board (`2d52bc0a-...`), `vault/projects/*/status.md` |
| Key Meetings | Meeting Notes (`339c22f6-...`), `vault/meetings/`, Calendar |
| Market Intel | Market Scans (`78ec0874-...`), `vault/business/competitors/`, `vault/business/market/trends.md` |
| Relationships | Personal CRM (`d46e3645-...`), `vault/people/`, follow-ups due |
| Blockers | synthesized (open action items, missing prereqs, flagged expenses) |
| Next Week Priorities | `vault/me/goals.md` + this week's Action-Needed items |
Plus: Expenses (`6591a00c-...`) month totals, Research Runs (`7898a9b4-...`), Content
Library (`4f8579a2-...`), Daily Briefs (`43d8e5be-...`).

## Notion Integration
No new database. Creates a **weekly summary page** under the Personal OS parent
(`3a0de206-...`) each run, titled "Weekly Exec Report — YYYY-MM-DD", with the full report in
the page body (one `##` section per slide).

## Vault Structure
**Tier 1**
- `vault/projects/weekly-exec-report/status.md` — last run, latest deck + Notion page pointer.

**Tier 2**
- `vault/projects/weekly-exec-report/metrics-history/YYYY-MM-DD.md` — the week's numbers
  (automations done, action items, meetings, follow-ups, expenses, research/content counts)
  for trend tracking week over week.

## The Deck (7 slides)
`outputs/reports/weekly-exec-YYYY-MM-DD.pptx`, branded (navy #0C1651 header + logo on each
slide, terracotta #D56E48 accent):
1. **Week Summary** — the headline + 3-4 numbers.
2. **Project Status** — Progress Tracker Done/In Progress/To Do + notable moves.
3. **Key Meetings** — what happened, decisions, action items (or "none" honestly).
4. **Market Intel** — Action-Needed competitor moves + curriculum signals.
5. **Relationships** — active contacts, follow-ups due, new people.
6. **Blockers** — what's stuck or missing, stated plainly.
7. **Next Week Priorities** — from goals.md + this week's action items.

## Vault Reads
Everything listed in the data-sources table, plus `soul.md`, `vault/me/goals.md`.

## Vault Writes
- `vault/projects/weekly-exec-report/metrics-history/YYYY-MM-DD.md` — week metrics.
- `vault/projects/weekly-exec-report/status.md` — last run, deck + page pointers.

## Connections
- **Reads:** all nine other automations (the terminal aggregator).
- **Feeds:** nothing downstream — this is the top of the reporting stack.
- Degrade gracefully: any empty source becomes an honest "nothing this week", never an error.

## Post-Run (mandatory)
1. `vault/people/` for any new person surfaced. 2. `vault/business/` for new companies.
3. [[wiki links]]. 4. Create the Notion weekly summary page. 5. `vault/index.md`. 6. `vault/log.md`.
7. First build only: flip **Weekly Exec Report** to Done on the sprint board (→ 10/10).

## Safety
- Read-only across all sources; the only writes are the deck, the metrics file, and the
  Notion summary page. Nothing is sent or published.
- Honest reporting: empty sources say "none", numbers are real or omitted. No invented metrics.

## Implementation Notes
- Built 2026-07-21 via `/new`, build #10 of 10 (capstone). First deck generated from the
  real build-week state (all 10 automations shipped, 2 research reports, market radar with
  2 action items, quiet inbox/calendar). Brand palette in brand-config.md is still empty;
  deck uses the logo-derived navy/terracotta. Once real Gmail/Calendar are connected, the
  weekly numbers get richer.
