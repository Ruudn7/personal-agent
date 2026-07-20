# 08 - Expense Wrangler

## Type
Automation. Two modes on the same command `/expense-wrangler`.

## Purpose
Expense tracking with receipt processing and a company-grade monthly Excel report where
ALL totals are real Excel formulas, never hardcoded values. Every expense lands in one
Notion "Expenses" database (for browsing) and one monthly Excel file (for reporting). Two
modes share the same database and the same Excel file.

**Immediate mode:** the user runs `/expense-wrangler` and pastes a receipt photo, types
"$45 lunch at Kinka today", or forwards a receipt. Process it now: classify, add to Notion,
append a row to the current month's Excel (create the file if it doesn't exist), save the
receipt to the vault, confirm.

**Batch mode:** the user runs `/expense-wrangler` with no input. Scan Gmail for forwarded
receipts since the last run, process every file in `inbox/` (photos, bank CSVs, bank PDFs),
cross-reference against the bank, and regenerate the full monthly Excel report. The monthly
cron runs this mode.

## Entry Points
- **On-demand:** `/expense-wrangler {receipt|text}` → Immediate. `/expense-wrangler` (no
  input) → Batch.
- **Scheduled:** monthly, last day of each month → Batch mode (full regenerate).

## Bank access — safety (hard constraint)
The prompt mentions "Chrome (bank login)". **This automation NEVER enters bank credentials,
account numbers, card numbers, or passwords into any field.** That is prohibited.
- **Primary bank path: CSV / PDF import.** The user exports statements from their bank and
  drops them in `inbox/`. Python parses them. No login needed. This is the default.
- **Optional Chrome cross-reference** works ONLY if the user is already logged into their
  bank in the browser; the automation reads the already-open transactions page for
  matching. It does not log in. If not logged in, it asks the user to log in themselves or
  to use CSV/PDF export instead.
- Cross-reference is for matching receipts to transactions (flag Unmatched), never for
  moving money.

## Tools Used
- **Gmail MCP** (`mcp__claude_ai_Gmail__search_threads`, `get_thread`) — forwarded receipts
  and order confirmations since last run.
- **Python** — OCR for receipt images (pytesseract/PIL; auto-install + needs the `tesseract`
  binary, see caveat), CSV parsing (built-in `csv`), bank-PDF parsing (pdfplumber/pypdf).
- **claude-in-chrome** — optional bank cross-reference on an already-logged-in session only
  (see safety above). Never for entering credentials.
- **Read tool** — receipt images (multimodal) as an OCR fallback, and PDFs.
- **openpyxl / xlsx skills** — the branded monthly Excel with real formulas.
- **Notion MCP** — create/update rows in the Expenses DB.
- `brand/config/brand-config.md` — Excel branding.

## OCR caveat
Image OCR via pytesseract needs the `tesseract` system binary (`brew install tesseract`),
which pip can't install. As of this build it's not present. Fallback: the **Read tool reads
receipt images directly (multimodal)** and can extract vendor/amount/date without tesseract,
so image receipts still work. If precise OCR of dense receipts is needed, install tesseract.

## Notion Integration
**Database: Expenses** (under the real Personal OS parent `3a0de206-...`). IDs in
`vault/projects/expense-wrangler/status.md`.

| Property | Type |
|---|---|
| Vendor | title |
| Date | date |
| Amount | number (dollar) |
| Category | select: Meals, Travel, Software, Office, Subscriptions, Other |
| Tax Deductible | checkbox |
| Notes | text |
| Status | select: Verified, Unmatched, Flagged |

Views: **This Month** (table, Date desc), **By Category** (board), **Flagged** (table,
Status = Flagged). Row `content` = readable line item (vendor, amount, date, category,
deductibility, source).

## The Excel (signature deliverable)
`outputs/reports/expenses-YYYY-MM.xlsx` — one file per month, four sheets, **all real
formulas**:
1. **Expense Log** — raw rows: Date, Vendor, Amount, Category, Tax Deductible, Status, Notes.
2. **Monthly Summary** — `=SUMIFS` of Amount by month × category, with row totals.
3. **Quarterly Summary** — `=SUMIFS` by quarter × category, plus a QoQ change % column.
4. **Category Breakdown** — per-category total (`=SUMIF`), % of total, avg per month.
- Branded: navy header (#0C1651), white bold headers, currency + % number formats.
- Never hardcode a total. Every summary cell references the Expense Log. Appending a row to
  Expense Log must flow into all summaries automatically.
- The build created a starter for the current month with headers + live formulas (zero data
  until expenses are added).

## Vault Structure
**Tier 1**
- `vault/projects/expense-wrangler/status.md` — Notion IDs, Excel path, last run, month totals.

**Tier 2**
- `vault/projects/expense-wrangler/receipts/YYYY-MM/` — saved receipt images/PDFs.
- `work/08-expense-wrangler/categories.md`, `vendors.md` — classification config (code, not vault knowledge).

## Vault Reads
- `brand/config/brand-config.md` — Excel branding.
- `work/08-expense-wrangler/categories.md` + `vendors.md` — classification.

## Vault Writes
- `vault/projects/expense-wrangler/receipts/` — receipt files.
- `vault/projects/expense-wrangler/status.md` — last run, totals, Excel pointer.
- `work/08-expense-wrangler/vendors.md` — new learned vendor mappings.

## Connections
- **Feeds:** Weekly Exec Report (#10) can read month totals from status.md / the Excel.
- Standalone otherwise. Degrade gracefully: no bank login, no tesseract, empty inbox — all
  handled without erroring.

## Post-Run (mandatory)
1. `vault/business/` for any notable new vendor company (optional, intel only).
2. Add [[wiki links]].
3. Update Expenses Notion rows.
4. Regenerate/append the monthly Excel.
5. Update `vault/index.md`.
6. Update `vault/log.md`.
7. First build only: flip **Expense Wrangler** to Done on the sprint board.

## Safety
- NEVER enter bank/card/account credentials anywhere. CSV/PDF import is the default.
- Excel totals are always formulas, never hardcoded.
- Deductibility flags are a first pass, not tax advice.

## Implementation Notes
- Built 2026-07-21 via `/new`, build #08 of 10. Expenses DB created under the real parent.
  categories.md + vendors.md scaffolded. Starter branded Excel with 4 sheets of real
  formulas created for 2026-07 (zero data). Bank cross-reference is read-only on an
  already-logged-in session; credentials are never entered. OCR falls back to the Read
  tool's multimodal image reading when tesseract is absent.
