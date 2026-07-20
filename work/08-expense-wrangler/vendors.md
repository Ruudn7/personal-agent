# Learned Vendor Mappings

Vendor → category memory. `/expense-wrangler` reads this to skip re-guessing, and appends
new mappings as it learns them. One row per vendor. This compounds: the more receipts
processed, the fewer flags.

| Vendor | Category | Tax Deductible | Notes |
|---|---|---|---|
| _(none yet)_ | | | Populated as receipts are processed. |

## How it grows
- On a confident classification (or a user correction), add/update the vendor row here.
- A mapping here overrides the category guess in `categories.md`.
- Keep vendor names normalized (e.g., "UBER EATS" and "Uber Eats" → "Uber Eats").
