# Invoice and Bill Pay mapping checks

Mercury Invoicing and Bill Pay post into Books through ledgers they're mapped to. When the chart is replaced, those mappings have to end up on a ledger that survives: a QBO ledger or a kept ledger (`replace-books-chart.md` §1). The Mercury MCP can't read or change most of these settings, and `deleteBooksLedgers` doesn't protect all of them.

**Invoicing's account mapping is manual.** It can't be set through the Mercury MCP today. The plan must say so, under its own heading, and list what the user sets by hand after the run (checks 1–3). Never say or imply that the run maps Invoicing.

Run the checks in SKILL.md Step 5, once the QBO-to-Books map and the old-ledger map exist. Show the results as their own section in the plan, each marked **pass**, **manual, after the run**, **user to confirm** or **kept**, and name the exact ledger each setting should point to. Run them again in Step 9.

## What the MCP shows

- `getBooksLedgers` marks a ledger `deleteBlockedReason: "integrationMapped"` when an integration maps it, including Mercury Invoicing's revenue and sales tax accounts. It gives only one reason per ledger, so treat it as a hint that Invoicing is connected, never as the list of what Invoicing uses.
- `getBooksInvoices` and `getBooksBills` list invoices and bills, with the ledger of every line.

## Checks

| # | Check | How | Result |
|---|---|---|---|
| 1 | Invoicing's default revenue account | **The Mercury MCP can't read or set it.** It's in Books → Invoices → the settings (gear) button → "Edit GL account mapping": **Default revenue account** (called **Fallback revenue account** when the catalog is on). | **Manual, after the run**, never a blocker. Name the QBO revenue ledger to pick, in the plan and in the final report. Don't ask the user to change it during the run: the ledger Invoicing uses now is kept (`replace-books-chart.md` §1), so invoices keep posting correctly in the meantime. |
| 2 | Invoicing's default sales tax account | Same dialog: **Default sales tax account**, if one is set. Same limit: the MCP can't set it. | **Manual, after the run**, as for check 1. Name the QBO sales tax ledger. If QBO has no sales tax account but Invoicing has one, say so in the report. |
| 3 | Invoicing's other accounts | Same dialog: **Unapplied payments account**, when shown. And Books → Catalog: each catalog item's revenue account. Ask in the plan which ledgers these use. | **Kept:** any old ledger the user names stays. **Manual, after the run:** the user can point these settings at the new ledgers. |
| 4 | A/R and A/P exist | The ledgers with `requiredLedgerPurpose: "accountsReceivable"` and `"accountsPayable"`, or ordinary ledgers named for them. Many Books charts have neither as a required ledger. | If one is missing, offer to create it as an ordinary ledger and say it isn't required (SKILL.md Step 4, rule 2). When open invoices are recreated, Books' invoices decide the A/R ledger (`open-invoices.md` §3). |
| 5 | Every invoice and bill line is on a surviving ledger | Invoice lines: their ledgers are kept, so this passes by design. Bill lines: before Step 8, every line on an old ledger has a target in the map; after Step 8, every bill line ledger from `getBooksBills` (all pages) is a QBO ledger or a kept ledger. | Bill lines that can't be edited (cancelled, or paid with accrual schedules) keep their old ledger, which stays: list them. |
| 6 | Bill Pay's default account is in the new chart | **`deleteBooksLedgers` doesn't protect it.** It starts as Uncategorized Cash Outflow, which is required, but it can be changed. Ask in the plan which ledger Bill Pay uses by default. | **User to confirm.** If it's an old ledger, it's kept unless the user moves Bill Pay off it before the deletes. Never delete a ledger the user names as the default. |
| 7 | Bill Pay vendors and scheduled payments | Not readable through the MCP. Bill Pay keeps a default GL account on each vendor, and one on each scheduled or recurring payment. Ask in the plan which old ledgers they use. | **User to confirm.** Any old ledger they still use, or that the user can't check, stays. |

Categorization rules are moved by `replace-books-chart.md` §4. They aren't part of these checks.
