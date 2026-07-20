# /email-triage - Classify Unread Email & Draft Replies

Full spec: `work/07-email-triage/CLAUDE.md`. Speak in soul.md (Clio) voice.

- `/email-triage` → Interactive (default).
- `/email-triage scheduled` → dry-run the Scheduled background pass.

## Privacy rule (hard constraint)
NEVER write raw email bodies into the vault or a Notion content block. Store only
who / what / why. Bodies stay in Gmail; scheduled drafts in `outputs/`.

## Steps
1. Read `soul.md` and `vault/me/writing-style-notes.md` (if it exists) for voice.
2. Gmail: `search_threads` for unread since last triage (`is:unread in:inbox`). If zero,
   say "nothing to triage" and stop — don't error.
3. For each thread: `get_thread` to read enough to classify (keep in memory, never persist
   the body). Look up the sender in the Personal CRM (data source `d46e3645-...`) for context.
4. Classify: **Act Now / Read Later / Archive**. Log a row in the Email Triage DB
   (Subject, Sender, Classification, Date; content = who/what/why + reason, no body).
5. For **Act Now**: draft a reply in Clio voice, grounded in CRM/shared history.
   - **Interactive:** show one draft at a time. Approve → `create_draft` (Draft Status
     Approved). Edit → stage the edited version AND record the edit pattern in
     `vault/me/writing-style-notes.md` (create it if missing). Skip → Draft Status Skipped.
   - **Scheduled:** write each draft to `outputs/email-triage/YYYY-MM-DD/{slug}.txt`. Never
     stage in Gmail. Draft Status stays Pending.
6. New senders → add to the Personal CRM as intel-only rows (Status New, who/what/why).

## Notion
- Email Triage + Personal CRM IDs in `vault/projects/email-triage/status.md`. Load MCP
  tools via ToolSearch. Date format `date:Date:start`. Select values exact.

## Post-run
1. `vault/people/` for new senders (intel only). 2. `vault/business/` for new companies.
3. [[wiki links]]. 4. Update Email Triage + CRM rows. 5. `status.md`. 6. `vault/index.md`. 7. `vault/log.md`.
8. Write the triage log to `vault/projects/email-triage/draft-history/YYYY-MM-DD.md` (intel only).

## Degrade gracefully
Empty inbox → "nothing to triage", stop. CRM unavailable → draft from vault/people + soul.md, note gap.
Never auto-send. Never Chrome for Gmail.
