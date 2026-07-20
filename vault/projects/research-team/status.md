---
db_id: 1a136332-e308-4479-854c-47a4e81cba29
data_source_id: 7898a9b4-5177-4af9-98ac-37fe51bafe58
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-20
last_run: 2026-07-20
latest_findings: research/humanoid-robotics-top-3.md
command: /research-team
built: 2026-07-20
scheduled: false
---

# Research Team — Status

Automation #04, built 2026-07-20 via `/new`. Command `/research-team` is live. On-demand
only. Row on the sprint board is Done. Spec: `work/04-research-team/CLAUDE.md`. Patterns:
`work/04-research-team/patterns/`.

## Database

**Research Runs**
https://app.notion.com/p/1a136332e3084479854c47a4e81cba29

- `db_id`: `1a136332-e308-4479-854c-47a4e81cba29`
- `data_source_id`: `7898a9b4-5177-4af9-98ac-37fe51bafe58`

Schema: Research (title), Date (date), Question (text), Sub-agents (number), Deliverable
(select PPT/PDF), Pattern (text), Summary (text). View: **By Date**, sorted Date descending.

## What it is
Adaptive multi-agent research. Designs a fresh agent team per question, checks `patterns/`
for a reusable architecture, gates on Ryan's approval before spending tokens, executes via
the `Agent` tool, reconciles, and ships a branded PPT/PDF. Saves the pattern for reuse.

## Patterns
- `_pattern-template.md` — the format.
- `market-opportunity-scan.md` — seeded from the 2026-07-20 Maven cohort scan
  ([[research/claude-code-cohort-positioning]]).
- `competitor-landscape-assessment.md` — seeded from the 2026-07-20 humanoid robotics run
  ([[research/humanoid-robotics-top-3]]).

## Decisions (2026-07-20 build)
- No verification/skeptic step yet (deferred). Reconciliation leans on cross-agent contradiction.
- Chrome (`claude-in-chrome`), not Playwright.
- `patterns/` lives under `work/04-research-team/`, not vault.
- Brand palette still empty: decks inherit `template.pptx`; PDFs fall back to logo palette.

## Latest
[[research/football-club-stocks-top-3]] — 3 agenty, top 3 notowane kluby wg atrakcyjności
inwestycyjnej + łatwości śledzenia (Man Utd / Borussia Dortmund / Juventus). Polski deck
5-slajdowy: `outputs/research-team/2026-07-20/kluby-pilkarskie-gielda-top-3.pptx`. Wzorzec
`competitor-landscape-assessment` (ponowne użycie).

Prior: [[research/humanoid-robotics-top-3]] — top 3 humanoid robotics firms (Figure / Tesla
Optimus / Boston Dynamics). Deck `outputs/research-team/2026-07-20/humanoid-robotics-top-3.pptx`.
Seeded the `competitor-landscape-assessment` pattern.

## Reads
`soul.md`, `vault/business/` (market data from [[projects/market-pulse/status]]),
`vault/research/`, brand templates, Chrome, WebSearch, Notion, Python.

## Connections
Reads [[projects/market-pulse/status]] vault data. Feeds future Weekly Exec Report (#10).

## Next
Build #05 (Personal CRM) is next by build order. See [[me/goals]].
