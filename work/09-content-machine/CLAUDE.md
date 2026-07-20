# 09 - Content Machine

## Type
Automation. On-demand only, no schedule. TWO commands: `/content-machine` (create) and
`/content-plan` (plan the calendar).

## Purpose
A content engine that turns a source (research report, URL, topic, transcript) into deeply
researched, platform-native content in Ryan's voice, fully tagged for planning and tracking.
Everything the vault already knows (goals, brand, products, research, audience) is pulled
first so the agent doesn't ask what it can look up. Output lands in one Notion "Content
Library" (browse + calendar) and in dated vault kits + per-platform output files.

## Entry Points
- **On-demand only.** Not scheduled.
- `/content-machine {source|topic}` → create a full content kit.
- `/content-plan` → plan a content calendar (gap analysis + suggestions → Notion Ideas).

## Tools Used
- **Sub-agents (Agent tool)** — the 3-agent create pipeline (Researcher / Writer / Editor).
- **WebSearch / WebFetch** — supporting stats and fresh angles (Researcher).
- **claude-in-chrome** — only if a source URL needs JS rendering.
- **Notion MCP** — `notion-query-data-sources` (past content, avoid repeating angles),
  `notion-create-pages` (Content Library rows with full body), `notion-update-page` (status).
- **soul.md** + `vault/me/writing-style-notes.md` — voice (Editor).
- Load MCP tools via ToolSearch before calling.

## Context-first rule (both commands)
Before asking anything, read: `vault/me/goals.md`, `vault/business/brand.md`,
`vault/business/`, `vault/research/`, `vault/people/`, `vault/business/competitors/`,
`vault/projects/content-machine/`, and search the Notion Content Library. Only ask for what
the vault can't answer. Keep it to 1-2 questions max:
- `/content-machine`: "Any specific hot take / angle to push?" and "Which platforms?"
  (skip if the user already said, or the vault has rich context).
- `/content-plan`: "How many weeks?"; suggest (don't ask) planning around any launch in
  goals.md; "How often per platform?" only if cadence isn't established.

## /content-machine — 3-agent pipeline
1. **RESEARCHER** — read the source deeply. Extract key claims, data points, quotable
   lines, frameworks, counterintuitive insights. WebSearch for supporting stats. Don't
   summarize; find the insight that makes it worth sharing. Output: a research brief.
2. **WRITER** — research brief + soul.md voice → platform-native content. Each format
   follows the real structure of that platform (formats/hooks/rhythms differ, not just
   word count).
3. **EDITOR** — load soul.md. Hard checks: no em-dashes, no filler, no parallel triplets,
   no uniform sentence length, no "it's worth noting". Score against soul.md examples.
   Rewrite anything that reads as AI. It must pass as human-written.

### Formats generated
- **X thread** — 5-8 tweets, hook tweet carries it, one insight per tweet, no hashtag walls.
- **LinkedIn post** — 150-300 words, personal angle, hook above the fold, story structure,
  hashtags at end.
- **Instagram caption** — hook line, story body, CTA, hashtag block after dot spacers.
- **TikTok/Reels script** — hook in 2 sec, 30-60 sec, text-overlay notes for muted viewers,
  camera/edit notes.
- **Newsletter draft** — 300-500 words, personal opening, one deep take, P.S. kicker.
- **Blog/SEO** — only if the source isn't already a blog. H1/H2, 1500+ words, internal links.

### Metadata per piece
Platform, Type, Content Pillar (Brand/Product/Thought Leadership/Education/Community), Idea
(the one-line hook/angle), Source, Target Audience.

## /content-plan — calendar planning
Pull the context above + the existing Content Library calendar. Identify gaps (empty days,
underserved platforms, pillars with no recent posts). Suggest topics as a table: title,
platform, type, pillar, idea/angle, source, suggested publish date. User approves / edits /
rejects each. Approved → Content Library rows, Status = Idea, with the suggested Publish
Date. For each, tell the user: "Run /content-machine with '{topic}' to create the content."

## Notion Integration
**Database: Content Library** (under the real Personal OS parent `3a0de206-...`). IDs in
`vault/projects/content-machine/status.md`.

| Property | Type |
|---|---|
| Title | title |
| Platform | select: X, LinkedIn, Instagram, TikTok, Newsletter, Blog |
| Type | select: thread, post, caption, script, newsletter-section, long-form |
| Pillar | select: Brand, Product, Thought Leadership, Education, Community |
| Idea | text (the hook/angle) |
| Source | text |
| Target Audience | text |
| Status | select: Idea, Draft, Review, Scheduled, Published |
| Publish Date | date |

Views: **Calendar** (by Publish Date), **Pipeline** (board by Status), **By Platform**
(board), **This Week** (table by Publish Date). The FULL content goes in the Notion page
body, organized with `##` headers per platform.

## Vault Structure
**Tier 1**
- `vault/projects/content-machine/status.md` — Notion IDs, last kit, angles used (to avoid repeats).

**Tier 2**
- `vault/projects/content-machine/kits/YYYY-MM-DD-{topic}.md` — all content + metadata,
  cross-linked to `vault/research/` (if from a report) or `vault/business/` (if about a product).

## Outputs
- `outputs/content-machine/YYYY-MM-DD-{topic}/` — one `.md` file per platform format.

## Vault Reads
`vault/me/goals.md`, `vault/business/` (+ brand.md, competitors/), `vault/research/`,
`vault/people/`, `soul.md`, `vault/me/writing-style-notes.md`.

## Vault Writes (learning loop)
After creating content:
- New data/insight from research → `vault/research/`.
- New competitor/person mentioned → `vault/business/` or `vault/people/`.
- User edits/rejects a piece → note what they didn't like in `vault/me/writing-style-notes.md`
  (shared with Email Triage; the machine gets better over time).
- `vault/projects/content-machine/status.md` — last kit, angles used.

## Connections
- **Reads:** [[projects/research-team/status]] outputs (vault/research/), vault/business/
  (incl. Market Pulse competitors). Degrade gracefully if a source is missing.
- **Feeds:** the writing-style learning loop (shared with #07).

## Post-Run (mandatory)
1. `vault/people/` for new people. 2. `vault/business/` for new companies. 3. [[wiki links]].
4. Content Library rows (full body). 5. `vault/index.md`. 6. `vault/log.md`.
7. First build only: flip **Content Machine** to Done on the sprint board.

## Safety / voice
- Nothing is published automatically. Content is drafted to Notion (Status Idea/Draft/
  Review) and files; Ryan schedules/publishes. Publishing to any platform is the user's action.
- The Editor enforces the soul.md voice rules as hard constraints.

## Implementation Notes
- Built 2026-07-21 via `/new`, build #09 of 10. Content Library DB + 4 views created under
  the real parent. Two commands live. Content kits are generated per-topic on a
  `/content-machine` run (no starter kit — needs a source).
