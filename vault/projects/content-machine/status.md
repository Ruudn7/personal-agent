---
db_id: 20a80899-6f3f-4a37-a8bf-0f593d020bd7
data_source_id: 4f8579a2-f229-46df-ac66-393f8a12e625
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-21
last_run: null
latest_kit: null
commands: [/content-machine, /content-plan]
built: 2026-07-21
scheduled: false
---

# Content Machine — Status

Automation #09, built 2026-07-21 via `/new`. Commands `/content-machine` (create) and
`/content-plan` (plan) are live. On-demand only. Row on the sprint board is Done. Spec:
`work/09-content-machine/CLAUDE.md`.

## Database

**Content Library**
https://app.notion.com/p/20a808996f3f4a37a8bf0f593d020bd7

- `db_id`: `20a80899-6f3f-4a37-a8bf-0f593d020bd7`
- `data_source_id`: `4f8579a2-f229-46df-ac66-393f8a12e625`

Schema: Title, Platform (X/LinkedIn/Instagram/TikTok/Newsletter/Blog), Type (thread/post/
caption/script/newsletter-section/long-form), Pillar (Brand/Product/Thought Leadership/
Education/Community), Idea, Source, Target Audience, Status (Idea/Draft/Review/Scheduled/
Published), Publish Date. Views: **Calendar**, **Pipeline** (board), **By Platform**
(board), **This Week**. Full content lives in each page body.

## How it works
- `/content-machine {source}` → 3-agent pipeline (Researcher → Writer → Editor) → 6
  platform-native formats + metadata → Content Library rows (full body) + vault kit +
  output files.
- `/content-plan` → gap analysis vs goals/launches/competitors → suggested calendar →
  approved topics become Content Library Ideas with dates.

## Angles used
_None yet. Populated per kit to avoid repeating angles._

## Latest
_No kit yet. Run `/content-machine {topic or vault/research/ report}`._

## Learning loop
Shares `vault/me/writing-style-notes.md` with Email Triage (#07). Edits/rejections teach
the voice over time.

## Connections
Reads [[projects/research-team/status]] outputs and vault/business/ (incl. Market Pulse
competitors). Feeds the writing-style loop.

## Next
Build #10 (Weekly Exec Report, the capstone) is the last one.
