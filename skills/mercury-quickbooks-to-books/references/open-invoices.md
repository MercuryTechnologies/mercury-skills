# Recreating QBO invoices open at the cutover

Invoices that were open in QBO at the snapshot date (the day before the cutover) can be recreated in Books, so A/R keeps its invoice detail and payments received after the cutover can be matched to them in Books. This file covers SKILL.md Step 2 (pull), Step 6 (the A/R approach), Step 8 (create) and Step 9 (verify).

**What the user must know before approving** (SKILL.md Step 7): `createBooksInvoice` also creates the invoice in Mercury Invoicing, live, with a payment link. The customer isn't emailed. **There's no tool to delete or void an invoice**: a wrong one has to be voided by hand in Mercury. That's why one canary invoice goes first (§5).

As everywhere in this skill, QBO is a snapshot: only invoices dated on or before the snapshot date **S** count, at their balance at S. Invoices dated on or after the cutover, and payments or credits dated on or after it, are ignored: from the cutover on, invoicing and collections happen in Books.

## 1. Pull the invoices open at S

**Local server** (`quickbooks-mcp.md` §5):

1. **Candidates:** `search_invoices` for `TxnDate <= S`, in two calls merged by `Id`: one with `Balance > 0`, and one with `Balance = 0` and `MetaData.LastUpdatedTime >= <cutover>` (invoices fully paid after S were still open at S). Check each count against its `Found N invoices` line.
2. **Balance at S** = `TotalAmt` − every amount applied to the invoice by a payment, credit memo or journal entry **dated on or before S**. Follow each invoice's `LinkedTxn` (`get_payment`, `get_credit_memo`, `get_journal_entry`) and take the amount of the line that links to this invoice. Applications dated on or after the cutover are left out.
3. **Keep** invoices whose balance at S is greater than 0.
4. **Customers:** `search_customers` by `Id` for each customer's display name and `PrimaryEmailAddr.Address` (may be missing).

**Hosted connector:** if it has an A/R aging detail or open-invoices report that takes an as-of date, run it as of S and use its open balances. Otherwise apply the same recipe with `transactions_search` (find the payment and credit reads by description). **Uploaded files:** the A/R Aging Detail report as of S (`quickbooks-file-upload.md` §2 and §4). Without it, the A/R approach is A/R balance only (§3).

Keep for each invoice: QBO `Id`, invoice number (`DocNumber`, may be empty), the A/R account it posts to (`ARAccountRef`, the main A/R when missing), customer (QBO ID, name, email), invoice date, due date, each line (description and amount, discounts negative), sales tax total, total, and **balance at S**. Save it to a file.

**Checks, in code:**
- Per customer, the balances at S equal `get_aged_receivables` with `report_date` = S and `aging_method: "Report_Date"`, apart from credit memos and unapplied payments (negative open items in the aging).
- Grouped by A/R account, the balances at S plus those negative items equal that account's trial balance row. Compare every A/R-typed account that invoices post to, **whatever its name**: an account called "Allowance for doubtful accounts" can hold all the receivables while the main A/R is `0` (`account-type-mapping.md` §1). A/R-typed accounts that no invoice posts to aren't compared.
- Credit memos and unapplied payments open at S go in the plan and land in the A/R remainder (§3). **Any other difference stops the run**: show it per customer. Don't put an unexplained difference in the remainder, because it usually means an invoice was missed or its balance at S is wrong.

## 2. Customers

Every invoice needs a Mercury Invoicing customer ID from `listCustomers` (all pages). Match each QBO customer, in code:

1. **Name:** normalized names equal (`account-type-mapping.md` §6: case, punctuation, whitespace, `&`/`and`, unicode quotes). `Acme, Inc.` = `ACME Inc`.
2. **Email:** case-insensitive, when both sides have one.
3. **Near match** (same normalized name apart from a legal suffix such as Inc, LLC, Ltd, Co, Corp, or the near-match rule): offer it, don't apply it.

**The Mercury MCP can't create customers.** If any QBO customer with an invoice to recreate has no Mercury match, stop and tell the user. List each one with the name and email to use, and ask them to either add the customers in Mercury (Invoicing → Customers, or the `mercury` CLI: `mercury customers create --name "<name>" --email <email>`) and say when done, or leave those invoices out (their balance stays in the A/R remainder). A QBO customer **without an email** needs one from the user, because Mercury requires it; an existing Mercury customer can still be matched by name. Record each answer in the run log, and read `listCustomers` again before Step 8.

## 3. The A/R approach: never count A/R twice

The plan names one approach.

**A/R balance only.** Set QBO's A/R balance on the A/R ledger. Recreate nothing. Skip the rest of this file.

**Recreate open invoices.** Each recreated invoice posts A/R in Books by itself, so the A/R ledger must not also get QBO's full A/R as an opening balance. And their revenue and sales tax are already in QBO's balances, so the lines must not post to revenue or sales tax ledgers again. They post to a **clearing ledger**, whose opening balance cancels them:

- **Let `R`** be the total balance at S of the invoices actually created.
- **Clearing ledger:** `QuickBooks open invoices (clearing)`. Every line of every recreated invoice goes to it. The invoices credit it by `R`, and its opening balance is a debit of `R`, so it nets to `0`.
- **A/R remainder, per ledger.** Books posts every recreated invoice to its own A/R ledger. So the Books A/R ledger gets **QBO main A/R balance − R** as its opening balance (with every invoice coming from the main A/R): normally `0`, or the credit memos, unapplied payments and left-out invoices from §1–2. If some invoices came from a secondary QBO A/R account (`ARAccountRef`), they now sit on the Books A/R ledger: add them back to that ledger's remainder (`R` includes them) and subtract them from the secondary account's opening balance instead. Compute this per ledger in code.
- **Result:** A/R equals QBO's A/R at S, the clearing ledger is `0`, revenue and sales tax aren't touched.

**Clearing ledger type, in fallback order.** Books may refuse invoice lines on some ledger types, or a negative opening balance. Try these in order, and use the first where both the opening balance and the canary invoice (§5) are accepted:

| Order | Type / subType | `debitCredit` | Opening balance |
|---|---|---|---|
| 1 | equity / equity | credit | `−R` |
| 2 | asset / currentAssets | debit | `R` |
| 3 | liability / currentLiabilities | credit | `−R` |
| 4 | none: switch to **A/R balance only** | | |

Moving to the next one: set the failed ledger's opening balance to `0` and delete it (it's empty, since the canary failed), then try the next. The plan shows this order, so one approval covers it.

If Books has no A/R ledger, don't create one: invoices post A/R to the ledger Books uses for them. Find it in the canary's journal entry and use it for the A/R remainder.

## 4. Build each invoice

Build every request with a script from the saved file:

| Field | Value |
|---|---|
| `referenceNumber` | The QBO invoice number. If it's empty, `QBO-<Id>`. |
| `customer` | The Mercury customer ID from §2. |
| `effectiveDate` | The cutover date. |
| `dueDate` | The later of QBO's due date and the cutover (the cutover when QBO has none). **The invoice posts on the earlier of `effectiveDate` and `dueDate`**, so both must be on or after the cutover, or it would post before Books' start date. |
| `lines` | One line per QBO line with its description and amount, a `Sales tax` line for the tax total, and, if anything was paid or credited by S, one negative line `Paid or credited in QuickBooks before <cutover>` for total − balance at S. All on the clearing ledger. |
| `notes` | `Recreated from QuickBooks invoice <number>, dated <date>, due <original due date>, total <total>.` |

The lines must add up to the balance at S exactly; check it in code. From uploaded files there are no line details: use one line, `QuickBooks invoice <number> balance at <S>`, for the balance at S.

## 5. Create: canary first

**Before each create, look for the invoice in Books** with `getBooksInvoices`. It counts as this invoice, already created, only when all of these match: the `referenceNumber`, the customer ID, a `grossAmount` equal to the planned lines' total, every line on the clearing ledger, and `notes` starting `Recreated from QuickBooks invoice`. Then record its ID and don't create it again. A Books invoice that matches on number but not on the rest is a real sale, not a migration invoice: don't count it in `R`, don't create; ask the user (for example to use a `QBO-` prefix).

1. **Closes.** Read `getBooksCloses` again. A close on or after the cutover that the plan didn't show stops the run before anything is written here.
2. **Clearing ledger check.** Set the clearing ledger's planned opening balance (from the table in §3) in its own call. If it's refused, go to the next ledger type.
3. **Canary.** Create one invoice: the smallest balance at S whose customer is matched. Read it back (`getBooksInvoices` with `ids`) and check its dates, lines, ledger and `amountRemaining`, and that its journal entry (`listBooksJournalEntries` on the clearing ledger with `expand: "lineEntries"`) is dated on or after the cutover. If it's refused for its ledger, go to the next ledger type. If it was created but anything is wrong, stop: tell the user to void it in Mercury Invoicing, and fix the plan.
4. **The rest**, one call each.

For every create:
- Send an `Idempotency-Key` built from the QBO company and invoice ID and the cutover (for example `qbo-<realmId>-invoice-<Id>-<cutover>`), and save it in the run log. A rerun sends the same key and body.
- HTTP 202 with `syncStatus: "pending"`: the invoice exists. Don't send it again; find it by number, customer and amount once it syncs.
- HTTP 400 for a duplicate invoice number: ask the user for a different number, for example with a `QBO-` prefix.
- HTTP 409 (no checking account to receive payments): stop creating invoices. If none were created yet, switch to "A/R balance only". Otherwise keep the ones created: `R` is their total, and the rest go into the A/R remainder. Never switch to "A/R balance only" once an invoice exists, or A/R counts twice.
- HTTP 5xx or a timeout: the invoice may exist. Look it up before retrying.

Then set the clearing ledger's final opening balance from the `R` of the invoices actually created, with the A/R remainder, in SKILL.md Step 8's opening-balance calls.

## 6. Verify

- Every planned invoice is in `getBooksInvoices` with `amountRemaining` equal to its balance at S, and no invoice posts before the cutover.
- The clearing ledger's balance at the cutover is `0`.
- The A/R ledger's balance at the cutover equals QBO's A/R at S.
