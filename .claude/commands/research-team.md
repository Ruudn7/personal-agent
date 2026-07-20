# /research-team - Adaptive Multi-Agent Research

Full spec: `work/04-research-team/CLAUDE.md`. Patterns: `work/04-research-team/patterns/`.

On-demand. `/research-team {question}` or `research {question}`. Speak in soul.md (Clio)
voice throughout.

## Steps

1. **Read the question.** Figure out the answer's shape: how many sources, what
   disciplines, what artifact. If the question is narrow and single-source, say so and
   just answer it — do not fan out a team for a one-liner.

2. **Check patterns.** Read `work/04-research-team/patterns/`. If a pattern fits the
   question shape, reuse its team architecture. Otherwise design from scratch.

3. **Design the team.** Decide the sub-agents, what each chases, and the tools each needs
   (WebSearch, claude-in-chrome, Notion MCP, Python). Mark which run in parallel.

4. **Approval gate.** Show Ryan the proposed team (agents, slices, tools, parallel/
   sequential, expected sources) via AskUserQuestion or a plain plan. WAIT for a clear
   yes before spawning anything. Never skip this — it is where a bad decomposition gets
   caught before it costs tokens.

5. **Execute.** Issue the `Agent` calls in ONE message so independent agents run in
   parallel. Each sub-agent gets only the tools its slice needs. When they return,
   aggregate and reconcile — treat cross-agent contradictions as threads to dig, not
   coin flips.

6. **Bootstrap check.** Read `vault/projects/research-team/status.md`. If no `db_id`,
   create the **Research Runs** database under the Personal OS parent (ID in
   `vault/projects/notion-parent-id.md`), then store the IDs. If Notion is unavailable,
   write locally and skip the DB.

7. **Ask "PPT deck or PDF?"** Then generate the branded deliverable:
   - PPT: `/pptx` skill + `brand/templates/template.pptx` + `brand/config/brand-config.md`.
   - PDF: Python/reportlab + brand colors + logo (`brand/images/`).
   - Brand palette is still empty: deck inherits the template; PDF falls back to
     navy #0C1651 / terracotta #D56E48 / ink #1A1A2E. Flag this on a PDF.
   - Save to `outputs/research-team/YYYY-MM-DD/`. Delete temp build scripts after.

8. **Write findings.** `vault/research/{topic}.md` — key insights first, then per-agent
   findings, then sources. Clio voice. Add [[wiki links]].

9. **Save the pattern.** Write/update `work/04-research-team/patterns/{slug}.md` with the
   team that worked, so the next similar question reuses it.

10. **Notion row.** Insert into Research Runs (IDs in status.md): Research, Date, Question,
    Sub-agents, Deliverable, Pattern, Summary. ALWAYS include a full `content` body.

## Notion databases
- **Write:** Research Runs — `vault/projects/research-team/status.md` for `db_id` /
  `data_source_id`.
- **Read:** internal docs via `notion-search`.
- Load Notion tools via ToolSearch before calling. Date format `date:Date:start`.

## Post-run (mandatory)
1. `vault/people/{name}.md` for any named person surfaced.
2. `vault/business/` updates if research touched a company/competitor/market.
3. `vault/research/{topic}.md` findings page.
4. Pattern saved/updated.
5. [[wiki links]] across touched pages.
6. Update `vault/projects/research-team/status.md` (last_run, latest findings).
7. Update `vault/index.md` for new pages.
8. Append to `vault/log.md`: `## [YYYY-MM-DD HH:MM] /research-team | {question} | {note}`.

## Degrade gracefully
If Chrome, web search, or Notion is unavailable: skip that source, note the gap, do not
error. No verification/skeptic step yet (deferred) — lean on cross-agent contradiction.
