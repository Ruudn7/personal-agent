# /expense-wrangler - Expense Tracking & Monthly Excel

Full spec: `work/08-expense-wrangler/CLAUDE.md`. Speak in soul.md (Clio) voice.

- `/expense-wrangler {receipt photo | "$45 lunch at Kinka today" | forwarded receipt}` → Immediate.
- `/expense-wrangler` (no input) → Batch (Gmail receipts + inbox files + bank cross-ref + full Excel regen).

## Bank safety (hard rule)
NEVER enter bank/card/account credentials or passwords anywhere. Default bank path = CSV/PDF
export dropped in `inbox/`. Chrome cross-reference only reads an already-logged-in session;
if not logged in, ask the user to log in themselves or export CSV/PDF.

## Immediate mode
1. Parse the input: receipt image (Read tool multimodal, or pytesseract if `tesseract`
   present), or freeform text ("$45 lunch at Kinka today").
2. Classify via `work/08-expense-wrangler/vendors.md` (override) then `categories.md`.
3. Add a row to the Expenses Notion DB (data source `6591a00c-...`), with content body.
   Confident vendor+amount+date → Status Verified; unclear → Flagged.
4. Append the row to `outputs/reports/expenses-YYYY-MM.xlsx` Expense Log (create the month
   file from the template if missing). Never touch the summary cells — they're formulas.
5. Save the receipt to `vault/projects/expense-wrangler/receipts/YYYY-MM/`. Confirm to user.

## Batch mode
1. Gmail: `search_threads` for forwarded receipts / order confirmations since last run.
2. Process every file in `inbox/`: images (Read tool), bank CSVs (Python csv), bank PDFs
   (pdfplumber). Extract vendor/amount/date/category.
3. Optional: cross-reference against the bank via Chrome (already-logged-in only). Rows with
   no matching receipt → Status Unmatched.
4. Upsert all into Notion; append/refresh the monthly Excel Expense Log.
5. Regenerate the full monthly Excel (all four sheets, real formulas). Save to outputs/reports/.
6. Update `vendors.md` with newly learned mappings.

## Notion
- Expenses IDs in `vault/projects/expense-wrangler/status.md`. Load MCP tools via ToolSearch.
- Amount = raw number (no $). Checkbox = `__YES__`/`__NO__`. Date = `date:Date:start`.
  Select values exact.

## Excel rule
ALL totals are formulas (=SUMIFS, =SUMIF, =SUM, QoQ %). Never write a hardcoded total.
Branding from `brand/config/brand-config.md` (navy header #0C1651). Clean up any temp build
script after; keep only the .xlsx.

## Post-run
1. `vault/business/` for notable new vendors (optional). 2. [[wiki links]]. 3. Update Notion rows.
4. Regenerate/append Excel. 5. Update `status.md` (last_run, totals). 6. `vault/index.md`. 7. `vault/log.md`.

## Degrade gracefully
No tesseract → Read tool multimodal for images. No bank login → CSV/PDF or ask. Empty
inbox + no Gmail receipts → "nothing to process", don't error.
