# Scheduled Tasks

This file is maintained by the agent. When the user asks to schedule something, add it here.

To activate these schedules: Open Cowork → Schedule sidebar → Create a local task for each entry below.

---

## Active Schedules

<!-- Agent adds entries here when user requests a schedule -->
<!-- Format: -->
<!-- ### Task Name -->
<!-- - Command: /command-name -->
<!-- - Frequency: daily at 8:00 AM (or whatever) -->
<!-- - Description: what it does -->
<!-- - Added: YYYY-MM-DD -->

### Sprint Tracker
- Command: /sprint-tracker
- Frequency: weekdays at 9:00 AM
- Description: reads the Progress Tracker board, writes a standup to the vault and Notion, logs velocity
- Added: 2026-07-17

### Morning Brief
- Command: /morning-brief
- Frequency: daily at 8:00 AM
- Description: pulls unread email, today's calendar, and Notion context, filters through soul.md priorities, writes a 4-section brief to vault and the Daily Briefs Notion database
- Added: 2026-07-18

### Market Pulse
- Command: /market-pulse
- Frequency: daily at 7:00 AM
- Description: scans the competitor watchlist (Chrome scrape pricing/product/careers), web-searches news/funding/leadership, searches Notion internal docs, tags Action Needed/FYI, writes a branded market brief to vault and the Market Scans Notion database. Runs before Morning Brief so its findings are fresh context.
- Added: 2026-07-18

### Personal CRM
- Command: /personal-crm
- Frequency: Monday at 8:30 AM
- Description: Monday follow-up sweep. Syncs vault/people + Gmail + Calendar into the Personal CRM Notion DB, updates last-contact/score/status, builds the week's follow-up list, and stages follow-up emails (Clio voice) as Gmail drafts for review. Never auto-sends.
- Added: 2026-07-20

### Email Triage
- Command: /email-triage scheduled
- Frequency: 3x daily at 9:00 AM, 1:00 PM, 5:00 PM (create three local jobs)
- Description: background pass over unread Gmail. Classifies Act Now/Read Later/Archive, drafts Act-Now replies using CRM sender context, saves drafts to outputs/email-triage/ for review. Never stages in Gmail and never auto-sends in scheduled mode. Interactive review is the separate on-demand /email-triage.
- Added: 2026-07-20

### Expense Wrangler
- Command: /expense-wrangler
- Frequency: monthly, last day of each month
- Description: batch pass. Scans Gmail for forwarded receipts, processes inbox files (photos, bank CSVs/PDFs), optional read-only bank cross-reference, and regenerates the branded monthly Excel (4 sheets, all real formulas) plus the Expenses Notion DB. Never enters bank credentials.
- Added: 2026-07-21

### Weekly Exec Report
- Command: /weekly-exec-report
- Frequency: Friday at 4:00 PM
- Description: the capstone. Aggregates all nine other automations plus Gmail/Calendar into a branded 7-slide deck and a Notion weekly summary page. Read-only; nothing is sent or published.
- Added: 2026-07-21

---

## How to Set Up in Cowork

For each entry above:
1. Open Claude Code Desktop (Cowork)
2. Click Schedule in the sidebar
3. Click New task → New local task
4. Name: use the task name above
5. Prompt: use the command above (e.g., "Run /morning-brief")
6. Frequency: match the frequency above
7. Enable "Keep computer awake" in Cowork Settings if you want it to run while you're away
