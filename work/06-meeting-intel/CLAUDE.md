# 06 - Meeting Intel

## Type
Automation. On-demand. Two modes: pre-meeting prep, post-meeting processing.

## Purpose
**Pre-meeting** ("prep me for my 2pm"): pull the calendar event, look up attendees in the
Personal CRM, search Notion for relevant docs, do quick web research on each attendee
(via Chrome), and produce a one-page dossier — context, talking points, recent shared
work, asks/offers.

**Post-meeting** ("process my meeting notes"): Ryan drops a file into
`work/06-meeting-intel/inbox/` (any format: `.txt .md .pdf .vtt .srt .mp3 .m4a .wav .jpg
.png`) or pastes text. The runner ingests it (auto-installing Whisper for audio on first
use), extracts decisions / action items / follow-ups, writes structured meeting notes,
mirrors to Notion, updates the CRM, adds action-item rows to the sprint board, and stages
a follow-up email draft in Clio voice.

The two modes share the same Notion database (Meeting Notes), vault structure, and post-run
wiring. They differ in input shape and output bias (prep dossier vs. retro notes).

## Entry Points
- **On-demand only.** Not scheduled.
- `/meeting-intel prep {event-name|time}` → pre-meeting mode.
- `/meeting-intel process` → post-meeting mode (reads `inbox/`, processes whatever's there).
- `/meeting-intel process {file}` → process a specific file.
- `/meeting-intel` (no args) → ask Ryan which mode + which event/file.

## Tools Used
Actual MCP tool names (early-draft shorthand maps to these):
- **Google Calendar MCP** (`mcp__claude_ai_Google_Calendar__list_events`) — pre: find the
  event + attendees.
- **Gmail MCP** (`mcp__claude_ai_Gmail__search_threads`) — last 90 days of correspondence
  with each attendee. (`mcp__claude_ai_Gmail__create_draft`) — stage the post-meeting
  follow-up. **NEVER Chrome for Gmail.**
- **Notion MCP** — search for relevant docs by topic; create the Meeting Notes row; update
  CRM rows (data source `d46e3645-...`); create sprint board rows for action items
  (data source `2d52bc0a-...`).
- **claude-in-chrome** — light web research on attendees only (LinkedIn, recent talks,
  recent papers). Replaces the Playwright MCP named in early drafts; Playwright is not
  connected here. Invoke the `claude-in-chrome` skill before browser tools.
- **Python** — transcript parsing, decision extraction. **Whisper** auto-installed on first
  audio file (`pip install openai-whisper`, base model). See the audio caveat below.
- **Read tool** — PDFs, images (multimodal), markdown, `.vtt` / `.srt` subtitle files.

## Audio / Whisper caveat (important)
- On the first audio file, check if `openai-whisper` imports. If not, `pip install
  openai-whisper` and load the base model.
- Then tell Ryan verbatim: *"Installed Whisper for voice transcription. Using the base
  model. If you need better accuracy for longer meetings, you can upgrade to small later."*
- **Whisper needs `ffmpeg`, which is a system binary, not a pip package.** As of this
  build ffmpeg is NOT installed. If it's missing when audio arrives, do NOT crash: tell
  Ryan to run `brew install ffmpeg` (macOS), then retry. Text/PDF/image/vtt/srt inputs
  work without ffmpeg.
- Whisper runs locally; audio never leaves the machine.

## Notion Integration
**Database: Meeting Notes** (under the real Personal OS parent `3a0de206-...`). IDs in
`vault/projects/meeting-intel/status.md`.

| Property | Type |
|---|---|
| Title | title |
| Date | date |
| Attendees | text |
| Action Items | number |
| Status | select: Prep, Complete, Follow-up Sent |

Views: **Recent** (table, Date desc), **Pending Follow-ups** (table, Status = Complete).
Every row MUST carry a `content` body: the dossier (prep) or the structured notes
(decisions / action items / follow-ups) for the post-meeting mode.

## Action items → sprint board (known seam)
The prompt routes action items to the sprint board (Progress Tracker, data source
`2d52bc0a-...`). That board is currently the 10-automation BUILD tracker, and `/sprint-tracker`
counts its rows for build velocity. To avoid corrupting those counts:
- Mark every meeting-sourced row: Notes/Task prefixed `[meeting]`, and use an Order value
  ≥ 100 so it sorts below the build rows.
- `/sprint-tracker` should exclude rows whose Task starts with `[meeting]` from its
  Done/In-Progress/To-Do velocity counts. (Documented follow-up; not yet wired into
  sprint-tracker.)
- Better long-term: a dedicated Tasks/Action Items database. Left as the prompt specified
  for now; revisit if the board gets noisy.

## Vault Structure
**Tier 1**
- `vault/projects/meeting-intel/status.md` — summary, Notion IDs, last run.

**Tier 2**
- `vault/meetings/YYYY-MM-DD-{slug}.md` — structured meeting notes (post) or dossier (prep).
- `work/06-meeting-intel/inbox/` — drop zone for input files (processed then cleared).

## Vault Reads
- `soul.md` — voice for the follow-up draft.
- `vault/people/` + Personal CRM — attendee context for the dossier.
- `vault/projects/` — project context for topics discussed.
- `brand/` — only if a branded dossier output is requested.

## Vault Writes
- `vault/meetings/` — the notes/dossier.
- `vault/people/{name}.md` — create/update for every attendee found.
- `vault/business/` — for any new company.
- `vault/projects/meeting-intel/status.md` — last_run, latest note pointer.

## Connections
- **Reads:** [[projects/personal-crm/status]] (attendee lookup).
- **Feeds:** [[projects/personal-crm/status]] — updates `Last Contact` on attendee rows
  (this is the meeting half of the CRM passive feed, previously deferred). Also feeds the
  sprint board (action items) and `vault/meetings/` (consumed by future Weekly Exec Report).
- Degrade gracefully if CRM/Calendar/Gmail/Chrome is unavailable: skip that source, note it.

## Post-Run (mandatory)
1. `vault/people/` for every attendee.
2. `vault/business/` for any new company.
3. Add [[wiki links]].
4. Update Meeting Notes Notion row + CRM rows (Last Contact) + sprint rows (action items).
5. Update `vault/index.md`.
6. Update `vault/log.md`.
7. First build only: flip **Meeting Intel** to Done on the sprint board.

## Safety
- Gmail: **drafts only** (`create_draft`), never auto-send.
- Chrome for attendee research only, never for Gmail.
- Audio transcribed locally.

## Implementation Notes
- Built 2026-07-20 via `/new`, build #06 of 10. Meeting Notes DB created under the real
  parent. inbox/ folder ready. Chrome (not Playwright). Whisper auto-install documented;
  ffmpeg is a manual prerequisite for audio. Action items marked `[meeting]` on the sprint
  board pending a dedicated tasks DB. This automation completes the Personal CRM (#05)
  passive Last-Contact feed.
