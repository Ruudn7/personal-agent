# /weekly-exec-report - The Capstone Weekly Deck

Full spec: `work/10-weekly-exec-report/CLAUDE.md`. Speak in soul.md (Clio) voice.
`/weekly-exec-report`. Scheduled Friday 4 PM.

Ask once: "PPT deck, PDF summary, or both?" Default PPT.

## Steps
1. Read `soul.md` + `vault/me/goals.md` for tone and the priority lens.
2. Aggregate from every automation (degrade gracefully if a source is empty):
   - Progress Tracker board `2d52bc0a-...` → project status.
   - Meeting Notes `339c22f6-...` + `vault/meetings/` + Calendar → key meetings.
   - Market Scans `78ec0874-...` + `vault/business/competitors/` + `market/trends.md` → market intel.
   - Personal CRM `d46e3645-...` + `vault/people/` → relationships + follow-ups due.
   - Expenses `6591a00c-...` → month totals. Research Runs `7898a9b4-...`, Content Library
     `4f8579a2-...`, Daily Briefs `43d8e5be-...` → counts + highlights.
   - Gmail `search_threads` + Calendar `list_events` → raw week activity.
3. Synthesize Blockers (open action items, missing prereqs, flagged expenses) and Next Week
   Priorities (goals.md + this week's Action-Needed items).
4. Generate the branded 7-slide deck → `outputs/reports/weekly-exec-YYYY-MM-DD.pptx`
   (navy #0C1651 header + logo each slide, terracotta accent). PDF option via reportlab.
5. Create a Notion weekly summary page under the parent `3a0de206-...`, full report in the
   page body (one `##` per slide).
6. Write `vault/projects/weekly-exec-report/metrics-history/YYYY-MM-DD.md` (the week's numbers).

## Rules
- Read-only across sources. No sends, no publishes. Honest: empty → "none", never invented numbers.
- Load MCP tools via ToolSearch first. Clean up any temp build script; keep only the .pptx/.pdf.

## Post-run
1. `vault/people/` + `vault/business/` for anything new. 2. [[wiki links]]. 3. Notion summary page.
4. Update `status.md` (deck + page pointers). 5. `vault/index.md`. 6. `vault/log.md`.
