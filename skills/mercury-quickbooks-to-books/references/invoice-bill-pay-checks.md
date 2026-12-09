# Invoice and Bill Pay mapping checks

Mercury Invoicing and Bill Pay post into Books through ledgers they're mapped to. When the chart is replaced, every one of those mappings has to end up on a ledger in the new chart: a QBO ledger or a kept ledger (`replace-books-chart.md` §1). The Mercury MCP can't read most of these settings, and `deleteBooksLedgers` doesn't protect all of them, so the user reads and changes them in the Mercury app and tells you what they are.

Run the checks in SKILL.md Step 5, once the QBO-to-Books map and the old-ledger map exist. Show the results as their own section in the plan, each marked **pass**, **action needed** or **user to confirm**, and name the exact QBO ledger each setting should point to. Every check that needs the user is done **before the deletes** in SKILL.md Step 8. Run the checks again in Step 9.

## What the MCP shows

- `getBooksLedgers` marks a ledger `deleteBlockedReason: "integrationMapped"` when an integration maps it, including Mercury Invoicing's revenue and sales tax accounts. It gives only one reason per ledger, so treat it as a hint that Invoicing is connected, never as the list of what Invoicing uses.
- `getBooksInvoices` and `getBooksBills` list invoices and bills, with the ledger of every line.

## Checks

| # | Check | How | If it fails |
|---|---|---|---|
| 1 | Invoicing's revenue account is a QBO revenue ledger | Ask the user to open Books → Invoices → the settings (gear) button → "Edit GL account mapping" and read the **Default revenue account** (called **Fallback revenue account** when the catalog is on). | **Action needed:** the user sets it to the QBO revenue ledger you name, and tells you when done. |
| 2 | Invoicing's sales tax account is a QBO liability ledger | Same dialog: **Default sales tax account**, if one is set. | **Action needed:** the user sets it to the QBO sales tax ledger. If QBO has no sales tax account but Invoicing has one, ask where sales tax should go. |
| 3 | Invoicing's other accounts | Same dialog: **Unapplied payments account**, when shown. And Books → Catalog: each catalog item's revenue account. | **Action needed:** each one points to a QBO ledger. Any old ledger the user can't move off stays. |
| 4 | A/R and A/P are kept | The required ledgers with `requiredLedgerPurpose: "accountsReceivable"` and `"accountsPayable"` (`replace-books-chart.md` §1). | Can't fail: they're required. If either is missing, stop and ask. |
| 5 | Every invoice and bill line is on a new-chart ledger | Before Step 8: every line on an old ledger has a target in the map. After Step 8: every line ledger from `getBooksInvoices` and `getBooksBills` (all pages) is a QBO ledger or a kept ledger. | Lines that can't be edited (cancelled, or paid with accrual schedules) keep their old ledger, which stays: list them. |
| 6 | Bill Pay's default account is in the new chart | **`deleteBooksLedgers` doesn't protect it.** It starts as Uncategorized Cash Outflow, which is required, but it can be changed. Ask the user which ledger Bill Pay uses by default. | **Action needed** if it's an old ledger: the user changes it in Mercury. Never delete a ledger the user names as the default. |
| 7 | Bill Pay vendors and scheduled payments | Not readable through the MCP. Bill Pay keeps a default GL account on each vendor, and one on each scheduled or recurring payment. Ask the user to check the ones that use old ledgers. | **Action needed:** the user moves them to QBO ledgers. Any old ledger they still use, or that the user can't check, stays. |

Categorization rules are moved by `replace-books-chart.md` §4. They aren't part of these checks.
