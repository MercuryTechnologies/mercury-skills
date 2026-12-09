# Recreating open QBO invoices in Books

Open QBO invoices can be recreated in Books so that A/R keeps its invoice detail, and payments received after the cutover can be matched to the invoices they pay. This file covers SKILL.md Step 2 (pull), Step 6 (the A/R approach), Step 8 (create) and Step 9 (verify).

`createBooksInvoice` creates the invoice in Books and, when the organization uses Mercury Invoicing, in Mercury Invoicing too. The customer is **not** emailed. Tell the user the invoices will appear in Mercury Invoicing.

## 1. Pull the open invoices

- **Hosted connector:** `transactions_search` with type Invoice and status open. Follow its cursor to the end and check the count against its total.
- **Local server:** `search_invoices` with `{ "criteria": { "filters": [{ "field": "Balance", "value": 0, "operator": ">" }], "fetchAll": true, "asc": "Id" } }`. Check the number of invoices parsed against the `Found N invoices` line. Customer emails come from `search_customers`.

Keep for each invoice: QBO `Id`, invoice number (`DocNumber`; may be empty), customer (QBO ID, display name, email), invoice date, due date, each line (description and amount, including discount lines), sales tax total, total amount, and **open balance** (`Balance`). Save it all to a file.

Check in code that the open balances add up to QBO's Accounts Receivable row in the trial balance. A difference usually comes from credit memos or unapplied payments (they lower A/R but aren't invoices), or from payments QBO recorded on or after the cutover. Show the difference in the plan; §3 puts it on the A/R ledger.

## 2. Customers

Every invoice needs a Mercury Invoicing customer ID. Match each QBO customer to `listCustomers` (all pages): first by name, case- and whitespace-insensitively, then by email. Show the user every match that isn't exact.

**The Mercury MCP can't create customers.** In the plan, list every QBO customer with no Mercury match, with the name and email to use, and ask the user to add them before the run, either in the Mercury app (Invoicing → Customers) or with the `mercury` CLI (`mercury customers create --name "<name>" --email <email>`). Mercury requires an email: a QBO customer without one needs an email from the user. Read `listCustomers` again just before Step 8. An invoice whose customer is still missing isn't created; its balance stays in the A/R remainder (§3) and is listed in the report.

## 3. The A/R approach: never count A/R twice

The plan names one approach.

**A/R balance only.** Set QBO's A/R balance on the A/R ledger. Recreate nothing. Skip the rest of this file.

**Recreate open invoices.** Each recreated invoice posts A/R in Books by itself, so the A/R ledger must not also get QBO's full A/R balance as an opening balance. And the invoices' revenue and sales tax are already in QBO's balances (income, retained earnings, sales tax payable), so the recreated lines must not post to revenue or sales tax ledgers again. Use a **clearing ledger** instead:

- **Clearing ledger:** create `QuickBooks open invoices (clearing)` as equity / equity, `credit`, numbered from the equity range. Every line of every recreated invoice goes to it.
- **Let `R`** be the total remaining balance of the invoices actually created.
- **Opening balances** (SKILL.md Step 8, after the invoices exist): the clearing ledger gets `−R` (a debit, since the ledger is `credit`), and the A/R ledger gets **QBO A/R − R**, normally `0`.
- **Result:** A/R equals QBO's A/R, the clearing ledger nets to `0` (the invoices credit it by `R`), and the opening balances ledger ends where it would have with a plain A/R opening balance. Revenue and sales tax aren't touched.

With the journal-entry path (`journal-entry-path.md`), put the same two amounts in that entry instead of opening balances.

If Books has no A/R ledger, don't create one: invoices post A/R to the ledger Books uses for them. After the first invoice is created, find that ledger in its journal entry (`listBooksJournalEntries` for the cutover date with `expand: "lineEntries"`), and use it for the A/R remainder.

## 4. Build each invoice

Build every request with a script from the saved file:

| Field | Value |
|---|---|
| `referenceNumber` | The QBO invoice number. If it's empty, `QBO-<Id>`. |
| `customer` | The Mercury customer ID from §2. |
| `effectiveDate` | The cutover date. Books has no entries before its start date. Put the original QBO invoice date in `notes`. |
| `dueDate` | QBO's due date, even if it's already past (the invoice then shows as overdue, as it does in QBO). |
| `lines` | One line per QBO line, with its description and amount, and a `Sales tax` line for the tax total, all on the clearing ledger. |
| `notes` | `Recreated from QuickBooks invoice <number>, dated <date>, total <total>.` |

**Partly paid invoices keep only what's still owed.** When QBO's open balance is less than the total, add one negative line, `Paid in QuickBooks before <cutover>`, for total − open balance, on the clearing ledger. The lines must add up to the open balance exactly; check it in code. Don't recreate the full amount and then apply the old payments: payments received before the cutover aren't in Books.

`createBooksPaymentApplications` is only for payments that **are** in Books: deposits dated on or after the cutover that arrived through a bank feed. If QBO also recorded such a payment against the invoice, its open balance is already lower. Recreate the invoice at its balance **before** that payment, then match the Books deposit's `lineEntryId` to the invoice. Matching replaces the deposit's other lines, so show each match in the plan first.

## 5. Create

- Send an `Idempotency-Key` built from the QBO company and invoice ID and the cutover (for example `qbo-<realmId>-invoice-<Id>-<cutover>`), and save it in the run log. A rerun sends the same key and body.
- Before creating, look the invoice number up in `getBooksInvoices`. If it's already there, use that invoice and don't create it again.
- HTTP 202 with `syncStatus: "pending"`: the invoice exists. Don't send it again; find it by invoice number once it syncs.
- HTTP 400 for a duplicate invoice number (Mercury invoice numbers are unique across all of the organization's invoices): ask the user for a different number, for example with a `QBO-` prefix.
- HTTP 409 (no checking account to receive payments): stop creating invoices. The rest go into the A/R remainder, or the user switches to "A/R balance only".
- HTTP 5xx: the invoice may exist. Look it up before retrying.

## 6. Verify

- Every planned invoice is in `getBooksInvoices` with `amountRemaining` equal to the planned balance (less any payment applied in §4).
- The clearing ledger's balance at the cutover is `0`.
- The A/R ledger's balance at the cutover equals QBO's A/R from the trial balance.
