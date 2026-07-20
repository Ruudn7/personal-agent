---
db_id: 822e7bfb-b0ce-4046-b40f-b618be55071e
data_source_id: 339c22f6-adf1-401c-9c0c-312243cd06cd
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-20
last_run: null
latest_note: null
command: /meeting-intel
built: 2026-07-20
scheduled: false
---

# Meeting Intel — Status

Automation #06, built 2026-07-20 via `/new`. Command `/meeting-intel` is live. On-demand,
two modes (prep / process). Row on the sprint board is Done. Spec:
`work/06-meeting-intel/CLAUDE.md`.

## Database

**Meeting Notes**
https://app.notion.com/p/822e7bfbb0ce4046b40fb618be55071e

- `db_id`: `822e7bfb-b0ce-4046-b40f-b618be55071e`
- `data_source_id`: `339c22f6-adf1-401c-9c0c-312243cd06cd`

Schema: Title (title), Date (date), Attendees (text), Action Items (number), Status
(select: Prep / Complete / Follow-up Sent). Views: **Recent** (Date desc), **Pending
Follow-ups** (Status = Complete).

## Modes
- `prep {event|time}` → one-page dossier from Calendar + CRM + Notion + web research.
- `process [file]` → ingest inbox file / pasted text → decisions/action items/follow-ups →
  Notion notes + CRM update + sprint rows + follow-up draft.

## Cross-automation IDs it writes to
- Personal CRM data source: `d46e3645-a5c2-4bc3-9675-e914be7a2b42` (updates Last Contact).
- Sprint board (Progress Tracker) data source: `2d52bc0a-7b9f-44bc-8e3d-e472724eb436`
  (action items, marked `[meeting]`).

## Known caveats
- **ffmpeg not installed** — required by Whisper for audio. Manual: `brew install ffmpeg`.
  Text/PDF/image/vtt/srt work without it.
- Action-item rows on the build board are a temporary seam (see spec); mark `[meeting]`.
- Gmail/Calendar are near-empty on this test account, so dossiers will be thin until a
  real account with correspondence + events is connected.

## Latest
_No run yet. Use `/meeting-intel prep {event}` or drop a file in `inbox/` and run
`/meeting-intel process`._

## Connections
Reads + feeds [[projects/personal-crm/status]] (completes its passive Last-Contact feed).
Feeds sprint board (action items) and `vault/meetings/`.

## Next
Build #07 (Email Triage) is next by build order.
