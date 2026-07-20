# Pattern: Competitor Landscape Assessment

## When to use
"Top N players in market X, their edge, progress, and who's likely to win" style questions.
A comparative assessment of a known set of players, ending in a ranked verdict. Seeded from
the 2026-07-20 humanoid robotics run ([[research/humanoid-robotics-top-3]]).

## Team
One deep-dive agent per player, all in parallel. N agents for N players.

| Agent | Chases | Tools | Parallel? |
|---|---|---|---|
| Per-player (x N) | Edge, current progress (funding, deployments, product state, milestones), likelihood factors (strengths + risks), 4-6 sources | WebSearch + WebFetch (+ claude-in-chrome if sites need it) | yes |

Each agent returns a fixed structure: one-line / Edge / Current progress / Likelihood /
Sources. Force it to separate confirmed facts from company claims, and to flag unverified
numbers rather than invent them.

## Sequencing
- If the "top N" is well-known, assign players directly and run all agents in parallel.
- If the top N is uncertain, add a scout agent first to rank by funding/traction (scout →
  deep-dives is the only sequential step). Or use the approval gate to let the user pick.

## Reconciliation
The "who wins" verdict is cross-player and CANNOT come from any single agent. The
orchestrator ranks by weighing the axes against each other (funding, tech maturity, real
commercial traction, cost/scale, go-to-market certainty). State the definition of "winning"
explicitly, because the ranking flips depending on it (volume vs traction vs hardware).

## Deliverable
5-slide PPT: title / one slide per player (Edge / Progress / Likelihood + a positioning tag)
/ verdict slide with ranked 1-2-3 + the single deciding factor. Brand: navy #0C1651 +
terracotta #D56E48, logo on every slide.

## Notes from last use
- 2026-07-20 — Humanoid robotics (Figure / Tesla Optimus / Boston Dynamics). 3 parallel
  agents, ~33-36K tokens each, ~2 min. Data was current and well-sourced. The per-agent
  "separate facts from claims" instruction paid off (Tesla's ~zero real output vs its
  public claims). Approval gate used to lock the third player. Worked cleanly.
- 2026-07-20 — Football club stocks (Man Utd / Borussia Dortmund / Juventus), investment
  angle. Same 3-agent shape, per-agent structure adapted to "investment case / financials
  & stock / trackability." The gate did real work here: the user rejected the first
  question, reframed the criteria to "best to invest + easiest to track," and that reframe
  changed the ranking (Dortmund from also-ran to #1 on trackability + clean fundamentals).
  Lesson: for investment questions, lock the *criteria* at the gate, not just the players.
  Deck delivered in Polish on request (deliverable language can differ from vault convention).
