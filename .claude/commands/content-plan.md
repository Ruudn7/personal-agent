# /content-plan - Plan the Content Calendar

Full spec: `work/09-content-machine/CLAUDE.md`. Speak in soul.md (Clio) voice. `/content-plan`.

## Context first
Read `vault/me/goals.md`, `vault/business/` (products, launches, positioning),
`vault/research/` (topics that could become content), `vault/business/competitors/`
(counter-position / fill gaps), `vault/projects/content-machine/`, and the existing Notion
Content Library calendar (data source `4f8579a2-...`).

## Ask only what's needed
1. "How many weeks?" (can't infer).
2. If goals.md shows an upcoming launch/milestone: SUGGEST, don't ask — "I see {launch}
   coming up. Want content planned around it?"
3. "How often per platform?" only if cadence isn't already established.

## Plan
1. Identify gaps: empty days, underserved platforms, pillars with no recent posts.
2. Suggest topics. For each: Title, Platform, Type, Pillar, Idea/angle, Source material,
   suggested Publish Date.
3. Present as a table. User approves / edits / rejects each.
4. Approved topics → Content Library rows, Status = **Idea**, with the suggested Publish Date.
5. For each approved topic, tell the user: "Run /content-machine with '{topic}' to create the content."

## Notion
- Content Library IDs in `vault/projects/content-machine/status.md`. Load MCP tools via
  ToolSearch. Date format `date:Publish Date:start`. Select values exact.
- Views to lean on: Calendar (monthly), Pipeline (by Status), By Platform, This Week.

## Post-run
Update `vault/projects/content-machine/status.md` (planned topics). Append `vault/log.md`.
Nothing auto-publishes; planning only sets Ideas with dates.
