# Expense Categories & Rules

Classification rules for `/expense-wrangler`. Six categories match the Notion `Category`
select and the Excel summary columns. Keep them in sync with both.

| Category | What goes here | Tax deductible default | Example vendors |
|---|---|---|---|
| **Meals** | Restaurants, coffee, client/business meals, food delivery | Partial (business meals) | Kinka, Starbucks, Uber Eats |
| **Travel** | Flights, hotels, rideshare, trains, parking, mileage | Yes (business travel) | Air Canada, Uber, VIA Rail |
| **Software** | SaaS tools, dev tools, one-off software licenses | Yes | Anthropic, GitHub, Adobe |
| **Office** | Hardware, supplies, furniture, printing | Yes | Apple, Staples, Amazon |
| **Subscriptions** | Recurring memberships, media, cloud, domains | Depends | Maven, Netflix, AWS |
| **Other** | Anything that doesn't fit above | Review | — |

## Rules
- Default `Tax Deductible` per the table, but the user's confirmation wins. When unsure, set
  `Status = Flagged` and leave `Tax Deductible` unchecked for review.
- A vendor's learned category lives in `vendors.md` and overrides a guess.
- If an amount looks off (duplicate, > $1000, or no clear category), set `Status = Flagged`.
- Immediate-mode entries with a clear vendor+amount+date → `Status = Verified`.
- Bank-import rows with no matching receipt → `Status = Unmatched`.

## Notes
Not tax advice. Deductibility flags are a first pass for the user's accountant to confirm.
