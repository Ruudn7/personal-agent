# 04 - Research Team

## Type
Automation. On-demand only.

## Purpose
An adaptive multi-agent research system. For every question Ryan asks, this thing:
1. Reads the question and figures out the shape of the answer (how many sources, what
   disciplines, what artifact).
2. Checks `patterns/` for an architecture that already worked on a similar question.
3. Designs the right team: which sub-agents, what each one chases, in parallel where
   the work is independent.
4. Shows Ryan the design for approval BEFORE spending time and tokens.
5. Runs the team via the `Agent` tool. Aggregates and reconciles findings, treating
   contradictions between agents as a signal to dig, not a coin flip.
6. Asks: **"PPT deck or PDF?"** and generates the branded deliverable.
7. Saves the pattern to `patterns/{slug}.md` so the next similar question reuses the
   architecture.

The output is always a branded deliverable plus a concise findings page. Markdown-only
is not a finish state.

## How "designing the team" actually works
This is LLM orchestration over real tools, not a hardcoded planner.
- **The brain** is the orchestrator (the session running `/research-team`). It reads the
  question and decides the team shape. Same reasoning as splitting a task by hand.
- **The hands** are real tools. The orchestrator issues multiple `Agent` calls in ONE
  message so independent agents run in parallel. Each sub-agent is its own LLM with a
  toolset assigned to its slice.
- **The memory** is `patterns/` — plain markdown recipes, no framework, no database.
- Parallel sub-agents do NOT see each other, so one agent's mistake does not poison the
  others. Errors only propagate across sequential dependencies; keep those minimal.

## Entry Points
- **On-demand only.** Not scheduled.
- Command: `/research-team {question}` or just `research {question}` in chat.

## Tools Used
- **Agent tool** — `Explore`, `general-purpose`, or named subagents. Parallel calls in a
  single message when their work is independent. Assign each agent only the tools its
  slice needs.
- **WebSearch** — primary for fresh public sources.
- **claude-in-chrome** — for deep scraping, JS-rendered sites, pages web search skims.
  Invoke the `claude-in-chrome` skill before any browser tool call. (Replaces the
  Playwright MCP named in early drafts; Playwright is not connected in this workspace.)
- **WebFetch** — pull full articles into the findings archive.
- **Notion MCP** — `notion-search` for internal docs; create rows in the **Research Runs**
  database. Load via ToolSearch before calling.
- **Python** — data analysis, chart generation (matplotlib + brand palette), PDF
  rendering (reportlab).
- **/pptx skill** — branded deck output.
- **/xlsx skill** — data tables when the deliverable benefits from a workbook.

## Per-agent tool assignment (example)
For "is there demand for a finance-vertical agentic AI cohort?":
- Agent A (competitors): `claude-in-chrome` + WebSearch
- Agent B (demand signals): WebSearch + WebFetch
- Agent C (internal): Notion MCP (`notion-search`) + read `vault/`
- Agent D (pricing/positioning): `claude-in-chrome` + WebSearch
Orchestrator reconciles all four, then builds the deliverable.

## Patterns (`work/04-research-team/patterns/`)
- One file per reusable research architecture: `patterns/{slug}.md`.
- Each records: when to use it, the agent team, per-agent tools, parallel vs sequential,
  and the deliverable shape.
- Step 2 reads this folder to reuse an architecture; step 7 writes/updates it.
- This is CODE/CONFIG for the automation, not vault knowledge. It lives under work/,
  never in vault/.
- Seed template: `patterns/_pattern-template.md`.

## Approval Gate (step 4, non-negotiable)
Before spawning any agent, show Ryan the proposed team: the sub-agents, what each chases,
tools assigned, parallel/sequential, and expected sources. Use AskUserQuestion or a plain
plan and wait for a clear yes. This is where a skewed decomposition gets caught before it
costs tokens.

## Notion Integration
**Database: Research Runs** (under the Personal OS parent; ID in
`vault/projects/notion-parent-id.md`). Consistent with the other automations' databases.

| Property | Type |
|---|---|
| Research | title (e.g. "Finance-vertical cohort demand — 2026-07-20") |
| Date | date |
| Question | text |
| Sub-agents | number |
| Deliverable | select: PPT, PDF |
| Pattern | text (slug of the pattern used/created) |
| Summary | text |

- View: **By Date**, table, sorted Date descending.
- Every row MUST carry a `content` body with the full readable findings: key insights
  first, then per-agent findings, then sources. The user reads the page.
- IDs stored in `vault/projects/research-team/status.md`.

## Vault Structure
**Tier 1**
- `vault/projects/research-team/status.md` — summary, Notion IDs, last run, latest findings.

**Tier 2** (dense data)
- `vault/research/{topic}.md` — concise findings + key insights per research run.
- Dense raw material (fetched articles, data) can be appended under the topic page or a
  dated subfolder if it grows.

## Vault Reads
- `soul.md` — voice + priority lens.
- `vault/business/` — market data from [[projects/market-pulse/status]] (competitors,
  trends) as an internal input. Soft feed, not a hard dependency.
- `vault/research/` — past work, to avoid re-researching what's known.
- `brand/config/brand-config.md`, `brand/templates/` — for the deliverable.

## Vault Writes
- `vault/research/{topic}.md` — findings + insights. Add [[wiki links]].
- `vault/people/{name}.md` — for any named person surfaced.
- `vault/business/` — update competitor/company/market pages if research touches them.
- `vault/projects/research-team/status.md` — last_run, latest findings, counts.

## Deliverable
- Ask "PPT deck or PDF?" after findings are reconciled.
- **PPT:** `/pptx` skill + `brand/templates/template.pptx` + `brand/config/brand-config.md`.
  Deck inherits the template's styling.
- **PDF:** Python/reportlab with brand colors + logo (`brand/images/`).
- **Brand palette note:** `brand-config.md` colors are still empty. Until set, the deck
  path uses the template's own styling; the PDF path falls back to the logo-derived
  palette (navy #0C1651, terracotta #D56E48, ink #1A1A2E). Flag this when producing a PDF.
- Save deliverables to `outputs/research-team/YYYY-MM-DD/`. Delete temp build scripts and
  unpacked dirs after; only the final file remains.

## Connections
- **Reads from:** [[projects/market-pulse/status]] (vault market data). Degrades
  gracefully if absent.
- **Feeds into:** Weekly Exec Report (#10, not built yet). Handle the missing consumer
  gracefully.

## Bootstrap
On first run, if `status.md` has no `db_id`, create the Research Runs DB (see Notion
Integration). If Notion MCP is unavailable, write findings locally and skip the DB.

## Post-Run (mandatory)
1. `vault/people/` for any named person surfaced.
2. `vault/business/` updates if research touched a company/competitor/market.
3. `vault/research/{topic}.md` written with findings + insights.
4. Pattern saved/updated in `patterns/{slug}.md`.
5. [[wiki links]] across touched pages.
6. Research Runs Notion row inserted (full `content` body).
7. `vault/index.md` updated for new pages.
8. `vault/log.md` appended.
9. First build only: flip **Research Team** to Done on the Progress Tracker board.

## Not included (deliberate, may add later)
- **Verification / skeptic step.** Discussed and deferred on 2026-07-20. If added later:
  after step 5, spawn a skeptic agent to try to refute key findings before the deliverable,
  and require a source citation per insight. Until then, reconciliation leans on
  cross-agent contradiction as the main check.

## Implementation Notes
- Built 2026-07-20 via `/new`, build #04 of 10. On-demand. Chrome (not Playwright).
  patterns/ under work/. Research Runs DB created. No verification step yet.
