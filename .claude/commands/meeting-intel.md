# /meeting-intel - Pre-Meeting Prep & Post-Meeting Processing

Full spec: `work/06-meeting-intel/CLAUDE.md`. Speak in soul.md (Clio) voice. On-demand.

- `/meeting-intel prep {event|time}` → dossier.
- `/meeting-intel process [file]` → process inbox/ or a specific file / pasted text.
- `/meeting-intel` → ask which mode.

## Pre-meeting (prep)
1. `list_events` to find the event + attendees (timeMin/timeMax ISO 8601).
2. Look up each attendee in the Personal CRM (data source `d46e3645-...`) and `vault/people/`.
3. `notion-search` for relevant docs by topic.
4. Web research each attendee via `claude-in-chrome` (LinkedIn, recent talks/papers). Never Chrome for Gmail.
5. Write a one-page dossier: context, talking points, recent shared work, asks/offers →
   `vault/meetings/YYYY-MM-DD-{slug}.md` + a Meeting Notes row (Status = Prep, full content body).

## Post-meeting (process)
1. Read the file from `work/06-meeting-intel/inbox/` (or the given file / pasted text).
   - Text/markdown/vtt/srt → read directly. PDF/images → Read tool (multimodal).
   - **Audio (.mp3/.m4a/.wav):** if `openai-whisper` not importable, `pip install
     openai-whisper`, load base model, then tell Ryan verbatim: "Installed Whisper for
     voice transcription. Using the base model. If you need better accuracy for longer
     meetings, you can upgrade to small later." If `ffmpeg` is missing, DON'T crash: tell
     Ryan to `brew install ffmpeg` and retry. Transcribe, then process the transcript.
2. Extract decisions / action items / follow-ups.
3. Write structured notes → `vault/meetings/YYYY-MM-DD-{slug}.md`.
4. Notion: create/complete the Meeting Notes row (Status = Complete, Action Items count,
   full content body).
5. CRM: update `Last Contact` on attendee rows (data source `d46e3645-...`).
6. Sprint board (data source `2d52bc0a-...`): add each action item as a row, Task prefixed
   `[meeting]`, Order ≥ 100, so it doesn't corrupt build-velocity counts.
7. Follow-up: draft in Clio voice, stage via `mcp__claude_ai_Gmail__create_draft`. NEVER
   auto-send. Only draft to attendees with a real email on file (don't invent addresses).

## Notion
- Meeting Notes IDs in `vault/projects/meeting-intel/status.md`. Load MCP tools via ToolSearch first.
- Date format `date:Date:start`. Status values exact: Prep / Complete / Follow-up Sent.

## Post-run
1. `vault/people/` for every attendee. 2. `vault/business/` for new companies. 3. [[wiki links]].
4. Update Meeting Notes + CRM + sprint rows. 5. Update `status.md`. 6. `vault/index.md`. 7. `vault/log.md`.

## Degrade gracefully
Missing ffmpeg → tell Ryan, don't crash. Empty Calendar/Gmail → thin dossier, note it.
CRM/Chrome unavailable → skip that source, don't error.
