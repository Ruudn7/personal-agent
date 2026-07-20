# 07 - Email Triage

## Type
Automation. Two modes: Interactive (Ryan-in-the-loop), Scheduled (background pass).

## Purpose
Pull unread Gmail since the last triage, classify each as **Act Now / Read Later /
Archive**, and for the Act Now bucket draft a reply in Clio voice. The CRM provides sender
context — every draft has a real reason rooted in shared history. New senders get added to
the CRM (intel only, never raw email content).

**Interactive** is for sit-down sessions: Ryan sees one draft at a time, approves / edits
/ skips. Approved drafts are staged in Gmail via `create_draft` (never Chrome). Edits are
captured as a learning signal — patterns flow to `vault/me/writing-style-notes.md` so the
next batch of drafts is closer to Ryan's voice.

**Scheduled** runs 3× daily (9 AM / 1 PM / 5 PM) in the background. No Ryan interaction.
Drafts go to `outputs/email-triage/YYYY-MM-DD/{slug}.txt` for review. Nothing gets staged
in Gmail without Ryan's eyes on it.

## Privacy Rule (non-negotiable)
**Never write raw email content into the vault.** The vault (and the intel we store) holds
only:
- *Who* the sender is.
- *What* they want (one-line summary).
- *Why* it matters (intersection with goals / projects / CRM context).

Raw bodies live in Gmail. Drafts live in Gmail (or `outputs/`). Even the Email Triage
Notion row stores Subject + Sender + classification + a who/what/why reason — NOT the
pasted email body. The vault is the long-term wiki; keeping it clean of one-off email text
is the difference between a useful brain and a privacy nightmare. Enforce this in code, not
just in spirit: never paste an email body into a vault file or a Notion content block.

## Entry Points
- **Scheduled:** 9:00 AM / 1:00 PM / 5:00 PM via Cowork local schedule. Mode = Scheduled.
- **On-demand:** `/email-triage` (defaults to Interactive). `/email-triage scheduled` to
  dry-run the scheduled mode.

## Tools Used
Actual MCP tool names:
- **Gmail MCP** — `mcp__claude_ai_Gmail__search_threads` (unread since last triage, e.g.
  `is:unread in:inbox`), `mcp__claude_ai_Gmail__get_thread` (read a body when needed to
  classify/draft — kept in memory, never written to vault), `mcp__claude_ai_Gmail__create_draft`
  (stage approved replies). **Never Chrome for Gmail.**
- **Notion MCP** — `notion-query-data-sources` on the Personal CRM (data source
  `d46e3645-...`) for sender context; `notion-create-pages` to add new senders to the CRM
  (intel only) and to log rows in the Email Triage DB; `notion-update-page` for statuses.
- **soul.md** + `vault/me/writing-style-notes.md` — voice for drafts.
- Load MCP tools via ToolSearch before calling.

## Notion Integration
**Database: Email Triage** (under the real Personal OS parent `3a0de206-...`). IDs in
`vault/projects/email-triage/status.md`.

| Property | Type |
|---|---|
| Subject | title |
| Sender | text |
| Classification | select: Act Now, Read Later, Archive |
| Draft Status | select: Pending, Approved, Sent, Skipped |
| Date | date |

Views: **Today** (table, Date desc; runtime applies the day cut), **Pending Drafts**
(table, Draft Status = Pending). Row `content` = who/what/why intel + classification
reason. NEVER the raw email body.

Also **reads + writes the Personal CRM** (data source `d46e3645-...`): reads sender
context, adds new senders as intel-only rows (Status New).

## Learning loop
When Ryan edits a draft in Interactive mode, diff the edit against the generated draft and
record the pattern (tone, length, phrasing, sign-off) in `vault/me/writing-style-notes.md`.
This file does not exist yet; create it on the first edit. Read it into every future draft
so the voice compounds toward Ryan's.

## Vault Structure
**Tier 1**
- `vault/projects/email-triage/status.md` — summary, Notion IDs, last run, counts.

**Tier 2**
- `vault/projects/email-triage/draft-history/YYYY-MM-DD.md` — per-run triage log
  (who/what/why + classification + draft status). Intel only, no bodies.

## Vault Reads
- `soul.md`, `vault/me/writing-style-notes.md` — voice.
- `vault/people/` + Personal CRM — sender context.

## Vault Writes
- `vault/people/{name}.md` — new senders, intel only (who/what/why), NEVER email content.
- `vault/me/writing-style-notes.md` — learning signal from edits.
- `vault/projects/email-triage/draft-history/YYYY-MM-DD.md` — triage log.
- `vault/projects/email-triage/status.md` — last_run, counts.

## Outputs (Scheduled mode)
- `outputs/email-triage/YYYY-MM-DD/{slug}.txt` — draft replies for later review. These
  hold draft text (not vault intel), and are the only place scheduled-mode drafts live
  until Ryan reviews. Not staged in Gmail.

## Connections
- **Reads:** [[projects/personal-crm/status]] (sender context).
- **Feeds:** [[projects/personal-crm/status]] (new senders as contacts), `vault/people/`.
- Degrade gracefully: if the inbox has zero unread, say "nothing to triage" and stop —
  don't error. If CRM is unavailable, draft from `vault/people/` + soul.md and note the gap.

## Post-Run (mandatory)
1. `vault/people/` for new senders (intel only).
2. `vault/business/` for any new company (intel only).
3. Add [[wiki links]].
4. Update Email Triage rows + CRM rows.
5. Update `vault/index.md`.
6. Update `vault/log.md`.
7. First build only: flip **Email Triage** to Done on the sprint board.

## Safety
- Gmail: **drafts only** (`create_draft`), never auto-send. Interactive stages only after
  Ryan approves; Scheduled never stages (writes to `outputs/`).
- Never Chrome for Gmail.
- Privacy rule above is a hard constraint.

## Implementation Notes
- Built 2026-07-20 via `/new`, build #07 of 10. Email Triage DB created under the real
  parent; reads/writes the Personal CRM. Scheduled 3× daily. `writing-style-notes.md`
  created on first edit. Empty-inbox handled gracefully (test account is near-empty).
