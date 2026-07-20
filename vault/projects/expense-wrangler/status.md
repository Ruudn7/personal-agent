---
db_id: 1d4d7b0c-e0ac-4ff4-8d67-18e4420538ea
data_source_id: 6591a00c-6ba1-4f15-bec5-7c267ddb5d07
parent_page_id: 3a0de206-a727-8183-9733-e4fcf61e5a36
created: 2026-07-21
last_run: null
current_excel: outputs/reports/expenses-2026-07.xlsx
command: /expense-wrangler
built: 2026-07-21
scheduled: "monthly, last day"
---

# Expense Wrangler — Status

Automation #08, built 2026-07-21 via `/new`. Command `/expense-wrangler` is live. Two modes
(Immediate / Batch). Row on the sprint board is Done. Spec:
`work/08-expense-wrangler/CLAUDE.md`.

## Database

**Expenses**
https://app.notion.com/p/1d4d7b0ce0ac4ff48d6718e4420538ea

- `db_id`: `1d4d7b0c-e0ac-4ff4-8d67-18e4420538ea`
- `data_source_id`: `6591a00c-6ba1-4f15-bec5-7c267ddb5d07`

Schema: Vendor (title), Date (date), Amount (number $), Category (Meals/Travel/Software/
Office/Subscriptions/Other), Tax Deductible (checkbox), Notes (text), Status (Verified/
Unmatched/Flagged). Views: **This Month**, **By Category** (board), **Flagged**.

## Excel
`outputs/reports/expenses-2026-07.xlsx` — 4 sheets, all real formulas (Expense Log,
Monthly Summary, Quarterly Summary, Category Breakdown). One file per month. Starter has
headers + live formulas; zero data until expenses are added.

## Config
- `work/08-expense-wrangler/categories.md` — category rules.
- `work/08-expense-wrangler/vendors.md` — learned vendor→category mappings (grows over time).

## Safety
Never enters bank credentials. CSV/PDF import is the default bank path; Chrome
cross-reference is read-only on an already-logged-in session. Not tax advice.

## Latest
_No expenses yet. Run `/expense-wrangler` with a receipt/text (Immediate) or drop files in
`inbox/` and run with no input (Batch)._

## Connections
Feeds Weekly Exec Report (#10) with month totals. Otherwise standalone.

## Next
Build #09 (Content Machine) is next by build order.
