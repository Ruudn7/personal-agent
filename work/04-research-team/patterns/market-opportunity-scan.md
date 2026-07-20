# Pattern: Market Opportunity Scan

## When to use
Questions about whether to enter or expand into a market/vertical: "is there demand for
X, who already does it, what gap remains for me." Seeded from the 2026-07-20 Claude Code +
Cowork Maven competitor scan (see [[research/claude-code-cohort-positioning]]).

## Team
| Agent | Chases | Tools | Parallel? |
|---|---|---|---|
| A | Direct competitors: who already teaches/sells this, price, format | claude-in-chrome + WebSearch | yes |
| B | Demand signals: job posts, search/skill trends, funding, reports | WebSearch + WebFetch | yes |
| C | Internal edge: what Ryan already has (curriculum, audience, past runs) | Notion MCP + read vault/ | yes |
| D | Pricing & positioning of the top rivals, like-for-like | claude-in-chrome + WebSearch | yes |

## Sequencing
All four run in parallel. No sequential dependency. Reconcile at the orchestrator.

## Reconciliation
- Cross-check A vs C: does a competitor gap line up with a Ryan advantage? That pairing is
  the wedge.
- Watch A vs D price spread; cluster = pricing is not the lever, outcome/authority is.
- Contradictions (A "nobody does X" vs B "3 job posts want X") are the highest-value
  threads to resolve.

## Deliverable
PDF or PPT one-pager: top 3 rivals (price, format, angle), market read, the wedge as
3-5 value props, counter-moves. Student-facing version drops competitor names.

## Notes from last use
- 2026-07-20 — Ran for Claude Code + Cowork Maven cohort. 3 rivals (Farooq $1,500, Ratna
  $1,999, Gray $1,500). Live Chrome scrape gave price + format cleanly. Worked well.
  Next time: add a demand-signal agent (B was folded into search this run) for a fuller
  picture.
