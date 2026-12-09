---
name: mercury-quickbooks-to-books
description: "Switch a company's bookkeeping from QuickBooks Online (QBO) to Mercury Books through the Mercury MCP: replace the Books chart of accounts with the QBO one (moving categorized transactions, bill lines and rules off the old ledgers, proposing new accounts for manual entries, then deleting the old ledgers), recreate open QBO invoices, check that Invoicing and Bill Pay map into the new chart, and set opening balances as of a cutover date. Use when someone says switch from QuickBooks, move off QBO, migrate to Mercury Books, import or replace my chart of accounts, or bring my QuickBooks balances over."
metadata:
  version: "1.0.0"
  category: agentic
  scopes: [read, ledgers:create, ledgers:update, ledgers:delete, journal_entries:create, journal_entries:update, books_transactions:categorize, books_categorization_rules:create, books_categorization_rules:delete, accrual_sources:create, accrual_sources:update, payment_applications:create]
  requires: []
---

# Switch from QuickBooks Online to Mercury Books

You **replace** the Books **chart of accounts (CoA)** with the QBO one, set **opening balances** from QBO, and can recreate QBO's **open invoices** in Books. Transaction history before the cutover stays in QBO; Books starts at the cutover date with balances that match QBO's books as of the day before.

When you're done, the Books chart holds only the QBO accounts plus the ledgers Books keeps whatever the chart is: required (system) ledgers, the ledgers of Mercury accounts and cards, connected and manual accounts, and the ledgers that invoices already in Books post to (`references/replace-books-chart.md` §1). Everything else already categorized to the old ledgers moves to the new ones, and the old ledgers are deleted.

Every write goes to the company's live general ledger, and deleting ledgers can't be undone. Read everything first, show one plan, and write only after the user says yes to that plan.

## What you need

| Side | Source | Check |
|---|---|---|
| Mercury Books | The Mercury MCP server (`https://mcp.mercury.com/mcp`), connected with the Books write permissions in this skill's `metadata.scopes`. Its tools are named `getBooksInstances`, `getBooksLedgers`, … | `getBooksInstances` lists one instance. Empty list → Books isn't set up; stop and tell the user to turn on Books in Mercury. If a write tool this skill needs is missing, the connection lacks its permission: ask the user to reconnect the Mercury MCP and grant it. |
| QuickBooks | Intuit's QuickBooks Online MCP server (`search_accounts`, `get_trial_balance`, …), or Intuit's hosted QuickBooks connector (`accounts_search`, `reports_trial_balance`, …) | Search your tools for either set of names. How to call them and parse what they return: `references/quickbooks-mcp.md` (the hosted connector has its own section there). |
| QuickBooks fallback | CSV exports the user uploads | Use when no QuickBooks connector is available or it can't produce a trial balance. |

If no QuickBooks tools are available, say so and offer both paths: set up the QuickBooks MCP server (setup in `references/quickbooks-mcp.md`), or export two files from QBO:
- **Chart of accounts:** Settings ⚙ → Chart of accounts → Run report → Export → CSV. Include inactive accounts.
- **Trial balance:** Reports → Trial Balance → Report period = custom, both dates = the day before cutover; Accounting method = **Accrual**; Export → CSV.

Never invent account data. If a source fails or returns partial data, stop and say what's missing.

## Tool pitfalls

- **Build every write payload with a script** from the files you saved, never by copying IDs or amounts by hand. Hand-copied items are the most common cause of wrong ledgers and amounts.
- `getBooksLedgers`: read the whole chart in **one call with `limit: 1000`**. If the response still has a `nextPageToken`, pass it back with the **same** `limit`: a page token sent with a different `limit` fails with HTTP 422.
- `getBooksBalanceSheet` has no `date` parameter. A `date` is ignored and you get today's balance sheet. Always pass `startDate` and `endDate`.
- `categorizeBooksTransactions`: at most **90 items** per call, and the splits are **signed** (`references/replace-books-chart.md` §3 has the rule and a worked example).

## Step 1 — Ask for the cutover date (always ask; never assume)

Ask, in one message:

If QuickBooks tools are available, call `get_preferences` and `get_company_info` first (`references/quickbooks-mcp.md` §1; with the hosted connector, `company_directory` then `company_get_context`) to prefill the fiscal year and confirm the company.

1. **Cutover date** — the first day Books is the book of record (e.g. `2027-01-01`). Opening balances are QBO's balances at the **end of the day before** it.
2. **Fiscal year start** (default January 1) — needed to decide how income and expense balances move (Step 6).

Recommend a cutover on the first day of a fiscal year, or failing that the first of a month whose prior month is closed in QBO. Warn that QBO must not change on or before the cutover after you pull the trial balance; if it does, rerun the balance step (it is safe to rerun — see Step 8).

Then check the cutover against Books' **entries start date**, because `setBooksLedgerOpeningBalances` dates every opening balance on that start date, not on a date you choose:

- Call `getBooksBalanceSheet` with `period: "monthly"`, `startDate` = cutover minus 4 years, `endDate` = cutover. Columns before the entries start date come back with `isPartial: true` and **no `startDate`**. The entries start date is the `startDate` of the first column that has one. If even the first column of the window has a `startDate`, the start date may be earlier: query an earlier window, or ask the user to read it in the Mercury app, before suggesting any change to it.
- **Start date = cutover** → use `setBooksLedgerOpeningBalances` (the default path).
- **Start date ≠ cutover** → stop and tell the user. Options, in this order:
  1. Change the Books start date in the Mercury app to the cutover date, then continue. (This tool set can't change it.) Warn that moving it can hide or change activity and opening balances already in Books; the user should read what the app says before confirming.
  2. Use the Books start date as the cutover instead. Opening balances are then QBO's balances at the end of the day before the start date. This needs no change in Books, and it's the right choice when Books already has activity after its start date.
  3. Keep both dates and post one balanced journal entry dated the cutover with `bulkCreateBooksJournalEntries` (see `references/journal-entry-path.md`). Only offer this if the start date is **before** the cutover and the books have no activity between them that would double-count.

  Also show what Books already holds: ledgers with opening balances (Step 3), and whether there's activity after the start date (nonzero balance-sheet totals in later columns). Both change which option fits.

## Step 2 — Pull QuickBooks data

With the QuickBooks MCP server, follow `references/quickbooks-mcp.md` §2–4: two `search_accounts` calls (active and inactive), `get_trial_balance` on accrual basis, and `get_balance_sheet` for the same date as the Step 9 target. From the server or the CSVs, collect for **every** account, active and inactive:

- `qboId`, `name`, `fullyQualifiedName`, `acctNum` (may be empty), `accountType`, `accountSubType`, `classification`, `parentQboId`, `active`, `currentBalance`

And the **trial balance** as of cutover − 1 day, **accrual basis**: one row per account with `debit` and `credit`.

Checks before going on (use code, not mental math — every total in this skill is computed with a script):
- Trial balance total debits = total credits (to the cent). If not, stop: QBO's report is wrong or truncated.
- Every trial balance row matches a CoA account. Unmatched rows → ask the user.
- Account counts match each `search_accounts` call's `Found N` line, and the trial balance's own grand total matches your sums. A result that came back truncated is never used: fetch it again.

**Open invoices.** Pull every open QBO invoice and its customer (`references/open-invoices.md` §1): with the hosted connector, `transactions_search` with type Invoice and status open; with the local server, `search_invoices` for `Balance > 0`. Save them to a file. Add up their open balances in code and compare the total with the QBO Accounts Receivable row of the trial balance; Step 6 uses both.

## Step 3 — Read the Books chart of accounts

Call `getBooksLedgers` once with `limit: 1000` (see "Tool pitfalls") and save the result to a file. 200 ledgers run to about 50,000 characters, which is more than most clients return inline. If a result is saved to a file instead, parse that file with a script; don't retype ledger data by hand. Keep for each ledger: `id`, `name`, `sortCode`, `type`, `subType`, `debitCredit`, `parentId`, `financialAccountType`, `isRequired`, `requiredLedgerPurpose`, `openingBalance`, `editable`, `deletable`, `deleteBlockedReason`. Fields that are empty are left out of the response, so treat a missing field as unset.

Also read what points at the ledgers, and save each to a file: categorization rules (`getBooksCategorizationRules`), invoices (`getBooksInvoices`) and bills (`getBooksBills`), all pages. **Invoices already in Books keep their lines on the ledgers they use now** (often Sales Revenue and Sales Taxes Payable), so every ledger on an existing invoice line is a kept ledger and is never deleted. Read Mercury Invoicing's customers too (`listCustomers`, all pages), for the open invoices.

Find the **opening balances ledger**: the one with `requiredLedgerPurpose: "openingBalances"` (named "Opening Balance Retained Earnings" by default, equity / retainedEarnings). Every opening balance is offset against it.

Also call `getBooksSourceAccounts`: it lists the bank and card ledgers Books made for each Mercury account (`origin: "mercury"`) and each connected or manual account (`plaid`, `manual`, `rutterCommerce`). Step 4 maps QBO's bank accounts onto these. Mercury-linked ledgers get their balance from Mercury's transaction history, so their opening balance **can't be set** (the API returns 403).

**Sort every ledger into kept or old** with the table in `references/replace-books-chart.md` §1. Kept ledgers stay; every other ledger is an old ledger that Step 4 either reuses for a QBO account or Step 5 empties and deletes. Show the user the counts (kept, old with activity, old and empty) before going on.

**Existing opening balances.** List every ledger that already has an `openingBalance`, **except the opening balances ledger itself**: it reports the net offset of all the others as its `openingBalance`, and it can't be set directly. If there are any, Books was set up before (by hand, by an earlier import, or by an earlier run).
- On **old ledgers** they're always cleared (set `0`): the ledger is going away.
- On **kept ledgers** not in the new plan, ask one question: **clear all** (recommended, so Books matches QBO to the cent), **keep all** (the opening balances ledger keeps a residual), or **decide per ledger**.

Kept balances stay in the totals and change the expected residual in Step 9. Ledgers in the new plan get their new balance either way; say which old balance each one replaces.

## Step 4 — Map QBO accounts to Books ledgers

All the rules live in `references/account-type-mapping.md` (taken from Mercury's COA conversion workbook): the leave-out list, type and detail-type mapping, normal balance, 5-digit numbering, names, and the review list. Translate every QBO account's type with it first. Then match each QBO account to a Books ledger, first match wins:

1. **Bank and card accounts → the ledger Books made.** Books creates a ledger for every Mercury account and card and every connected bank or card, so **never create a ledger for a QBO `Bank` or `Credit Card` account**. Match each one to a Books ledger from `getBooksSourceAccounts` (any `origin`: `mercury`, `plaid`, `manual`) on the last 4 digits of the account or card number. Source accounts have no number field; the digits are in the `name` (for example `••5963` or `(...9263)`). When a name has none, propose a pair by name. Ask the user to confirm each pair.
   - A QBO bank or card with a balance and no Books ledger: blocking. Ask the user to connect the account in Mercury (or add it as a manual account in Books) and rerun Step 3, or say where its balance goes.
   - A QBO bank or card that is closed or inactive with a zero balance: skip it.
   - **Cash on hand** (`Bank` with detail type `CashOnHand`) is the exception: there is no bank feed, so Books never makes a ledger for it. Offer to reuse an old cash ledger that has no `financialAccountType` (for example Petty Cash or Cash Drawers), matched by name and renamed to the QBO account, or create one as asset / currentAssets. The user confirms which.
2. **Leave-out list → Books' own ledger.** QBO system accounts (Retained Earnings, Opening Balance Equity, A/R, A/P, Undeposited Funds, Reconciliation Discrepancies, Uncategorized Income and Expense, Unapplied Cash …) are never created. Map any balance to the Books ledger the mapping reference names, found by `requiredLedgerPurpose` or by name. Payroll liabilities go to the `payrollTaxPayable`, `wagesPayable` or `payrollClearing` ledgers when the names agree. Never create a duplicate of a required ledger.
   - **Many Books charts have no A/R, A/P, Undeposited Funds or Cash - Adjustments ledger**, and none of them is a required ledger. When one is missing, offer to create it as an ordinary ledger (type and number in `references/account-type-mapping.md` §1), and say plainly that it isn't a required ledger, so Books won't stop anyone renaming or deleting it. Don't create an A/R ledger when open invoices are recreated (`references/open-invoices.md` §3).
3. **Same name as a kept ledger → the kept ledger.** Before planning any create, compare every QBO name and its `Parent: Child` form with every kept ledger's name, **case-insensitively** (QBO `Payroll expenses` and the kept `Payroll Expenses` are the same name, and Books refuses the create). Same type: map the QBO account to the kept ledger, create nothing, and create the QBO account's sub-accounts under it (`parentId` = the kept ledger's ID). Different type: review list.
4. **Reuse an old ledger: account number** — the QBO number after the numbering rule (4 digits ×10) equals an old ledger's `sortCode`, with the same type.
5. **Reuse an old ledger: name** — case-, punctuation- and whitespace-insensitive, same type. Compare both the QBO name and its `Parent: Child` form.
6. **Reuse an old ledger: near match** → offer it, don't apply it. An old ledger with the same type whose name is close but not equal (`Sales tax payable` ↔ `Sales Tax Payable - WA`, `Owner investments` ↔ `Owner, Partner, or Member Contributions`, `Equipment` ↔ `Fixed Assets: Computers and Equipment`). When a QBO parent is near-matched, its children (such as accumulated depreciation) near-match the old parent's children of the same kind. List every near match with the QBO account, the old ledger and both numbers, then ask once: **reuse all** (recommended: the ledger's history stays in place instead of being moved), **create new ledgers** for all of them, or **decide per account**.
7. **No match** → create a new ledger. Check its name once more, case-insensitively, against every ledger that will remain (kept, reused and other new ledgers) before it goes in the plan.

A **reused** old ledger becomes the QBO account: rename and renumber it to the QBO name and number with `updateBooksLedgers`, and re-parent it to match QBO. Its activity stays where it is. Each old ledger can be reused by one QBO account at most. Kept ledgers keep their Books names.

A match is only valid when the Books `type` equals the mapped type. Same name but a different type goes in the review list; never merge it on your own. A child ledger can't be retyped in place, so a reuse that needs a new `subType` on a child becomes a create.

Every active QBO account goes through these rules, including accounts with a zero balance: income and expense accounts usually have no opening balance but are still part of the chart the user categorizes into after the cutover. Say how many zero-balance accounts are being created or reused.

For new ledgers, follow the mapping reference for `type`, `subType`, `debitCredit`, `sortCode`, name and parent. Create parents in an earlier batch than their children.
- **Skip** inactive accounts with a zero trial balance. Include inactive accounts that carry a balance and tell the user.
- **The user can leave out any account.** Ask once whether there are accounts they don't want brought over; for each with a balance, ask where that balance goes.

Build the review list (mapping reference §7). The plan isn't ready while a blocking item is open.

## Step 5 — Plan the old ledgers, and check Invoicing and Bill Pay

Everything in `references/replace-books-chart.md` §2–4:

1. **Old-ledger map.** Give every old ledger that has something on it (activity, an opening balance, a rule, a bill line) a target ledger in the new chart, of the same type. Ledgers on existing invoice lines are kept, not mapped. Old ledgers that Step 4 reused are their own target.
2. **Inventory.** For every old ledger you plan to delete, whatever its `deleteBlockedReason`, read its journal entries and sort them by what made them: opening balances, categorized bank transactions, bill lines, manual journal entries, and entries that can't move. Entries dated in a closed period are listed separately and stay unless the user approves moving them.
3. **Manual entries.** Propose a new account for each manual journal entry on an old ledger. These are proposals: the user approves, changes or skips each one in Step 7. A skipped entry keeps its old ledger, so that ledger stays.
4. **Rules.** List every categorization rule that points at an old ledger, with its new target. Moving a rule deletes it and creates it again, so the new rule **may rank differently** among the other rules, and it **can't be made inactive**. Inactive and invalid rules need the user's call. Rules the API can't represent don't show up at all, so tell the user to review the full rule list in Mercury afterwards (`references/replace-books-chart.md` §4).
5. **What stays.** List every old ledger that will still hold entries after the moves, and why. Those ledgers aren't deleted.

Then run the checks in `references/invoice-bill-pay-checks.md`:
- **Invoicing's default revenue and sales tax accounts** (checks 1–2): the Mercury MCP can't read or set them. Name the QBO ledgers they should point to, in the plan and again in the final report, as a change the user makes in Mercury after the run. Don't ask the user to set them during the run, and don't hold any other step for them: the ledgers Invoicing uses now are kept, so nothing breaks in the meantime.
- **Bill Pay** (checks 6–7): the MCP can't see these either, and `deleteBooksLedgers` doesn't protect them. Ask in the plan which ledgers Bill Pay uses; those ledgers are kept unless the user moves Bill Pay off them before the deletes.

## Step 6 — Compute opening balances

For each Books ledger that receives a balance, compute **one final balance**. Several QBO accounts can map to the same ledger (system accounts, reused ledgers): add their trial balance rows together before converting. A ledger being cleared gets `0`, and a ledger never appears twice in the list. For each ledger:

```
natural balance = (debit − credit)   if the Books ledger's debitCredit is "debit"
natural balance = (credit − debit)   if it's "credit"
```

Use the **Books ledger's** `debitCredit`, not QBO's, because the API reads `balance` in the ledger's natural direction. A negative result is allowed (e.g. an overdrawn bank account).

Special accounts:
- **QBO Opening Balance Equity** — do **not** set it, and don't try: the opening balances ledger can't carry an opening balance (`invalidLedger`). Books offsets every opening balance against that ledger, so its balance becomes the net of all the others: once every other account is set, that net is QBO's OBE amount. After writing, that ledger should equal QBO's OBE balance (Step 9). If QBO's OBE isn't zero, tell the user their accountant may want to clear it.
- **Income and expense accounts:**
  - Cutover = fiscal year start → their balances are already zero in the TB and prior earnings sit in Retained Earnings. Nothing extra.
  - Mid-year cutover, but every income and expense row in the trial balance is zero → nothing to carry; don't ask.
  - Mid-year cutover with income or expense balances → ask: **carry year-to-date balances** onto each income and expense ledger (recommended: full-year reports and tax prep stay right), or **roll YTD net income into one equity line**. Carrying YTD only works if Books accepts opening balances on those ledgers. If some are refused, the others are already written: don't switch to the roll-up on your own. Show which were written, the reversals (set `0`) and the equity amount the roll-up would need, and get the user's approval first.
- **Retained Earnings** — Books calculates retained and current-year earnings. Set the QBO Retained Earnings balance on the Books Retained Earnings ledger (`requiredLedgerPurpose: "retainedEarnings"`). If it's refused, ask before creating an equity ledger "Retained earnings from QuickBooks" (equity / equity, credit) and setting it there.
- **Bank and card ledgers:**
  - **Mercury-linked** (`origin: "mercury"`) — never set. Compare the QBO balance with the balance Books carries into the cutover (`getBooksLedgerBalances` with `startDate` = `endDate` = cutover; read `openingBalance`) and list any difference as a reconciling item, usually uncleared items in QBO.
  - **Connected or manual** (`plaid`, `manual`) — set the QBO balance on the ledger Books made. If its feed already brought in transactions before the cutover, ask first: they would count twice.
- **Accounts receivable and open invoices** — pick **one** approach and name it in the plan (`references/open-invoices.md` §3), so A/R isn't counted twice:
  - **Recreate open invoices** (recommended when the customers exist in Mercury or the user will add them): each open QBO invoice is created in Books at its **remaining** balance. The A/R ledger gets **no** QBO A/R opening balance, only any remainder that the recreated invoices don't cover (normally `0`).
  - **A/R balance only**: set QBO's A/R balance on the Books A/R ledger and recreate no invoices. The balance has no invoice detail, and payments can't be matched to invoices.
- **Accounts payable** — set the balance on the Books A/P ledger, and tell the user open bills are **not** moved; the balance has no bill detail until they recreate open bills.
- **Undeposited Funds, Reconciliation Discrepancies, Uncategorized Income / Expense** — set the balance on the Books ledger the mapping reference names, and suggest the user's accountant clears it soon after the cutover.
- **Unapplied Cash Payment Income / Bill Payment Expense** — should be zero on accrual. If not, the trial balance is probably on cash basis: stop and pull it again on accrual.
- **Contra accounts** — use the `debitCredit` from the mapping reference's normal-balance rule, so an accumulated depreciation balance comes out positive on a `credit` ledger.

## Step 7 — Show the plan and get a yes

Show one plan, grouped:
- **Create** (name, number, type/subType, debit/credit, parent), including any A/R, A/P, Undeposited Funds or Cash - Adjustments ledger created as an ordinary, non-required ledger, and the open-invoice clearing ledger.
- **Reuse** (old ledger → QBO name and number it's renamed to).
- **Map to kept ledgers** (QBO → Books, bank and card pairs first).
- **Left out** (QBO account → where its balance goes).
- **Opening balances** (ledger, natural balance, and the old balance it replaces).
- **Clear to 0** (old ledgers' balances, and kept ledgers' balances the user chose to clear, with their total).
- **Open invoices** (the A/R approach; for recreating: each invoice with its number, customer, due date and remaining balance, the partly paid ones marked, customers missing in Mercury, and the A/R remainder).
- **Move** (old ledger → target, with the number of bank transactions and bill lines, and the amount).
- **Manual entries** (each proposal: date, description, amount, old ledger → proposed ledger), for the user to approve, change or skip.
- **Rules** (each rule moving to a new ledger), with the warning that recreated rules may rank differently, can't be inactive, and that rules the API can't show need a review in Mercury.
- **Delete** (every old ledger being deleted, with a count).
- **Stays** (old ledgers that keep entries, ledgers on existing invoices, and why).
- **Invoicing and Bill Pay** (each check from `references/invoice-bill-pay-checks.md`). Say that the MCP can't set Invoicing's default revenue or sales tax account, and name the QBO ledgers the user should pick in Mercury after the run.
- **Skipped** (with reason).
- **Review list** (mapping reference §7: contra accounts, changed numbers, flattened sub-accounts).
- **Reconciling items** (Mercury-linked differences).

No blocking item may be open. End with the totals: sum of debits and credits being set, the expected residual on the opening balances ledger, and the number of ledgers created, reused, kept and deleted.

Save the plan to `qbo-to-books-<cutover>.json` in the working folder (QBO id → Books ledger id, action, balance; old ledger → target; every entry and rule to move; every ledger to delete). It is the run log and makes reruns safe.

Ask: "Apply this plan to your live Books chart of accounts? It deletes <n> ledgers, which can't be undone." Write nothing until the user says yes, and has answered every manual-entry proposal (approve all is fine). A yes covers this plan only; if anything changes, show it again.

## Step 8 — Apply

In the order of `references/replace-books-chart.md` §6, at most 100 items per call. Check `failedCount` and every item's `error` on the ledger and opening-balance calls, and confirm each move the way `references/replace-books-chart.md` §3 says (some calls return no counts, and some can apply even when they fail):

1. `updateBooksLedgers` to move old ledgers out of the way of QBO names and numbers, then to rename, renumber and re-parent reused ledgers. Then `createBooksLedgers` — parents, then children (fill in new parent IDs from the previous response; a QBO sub-account of a kept ledger gets the kept ledger's ID).
2. **Open invoices**, if the plan recreates them: `createBooksInvoice` for each, then `createBooksPaymentApplications` for payments already in Books (`references/open-invoices.md` §4–5). Customers must exist in Mercury first; an invoice whose customer is still missing isn't created, and its balance goes into the A/R remainder.
3. `setBooksLedgerOpeningBalances` — the one final balance per ledger from Step 6, including `0` on every ledger being cleared, and the A/R remainder and clearing offset from the invoices actually created (`references/open-invoices.md` §3). If the plan uses the journal-entry path instead (Step 1, option 3), post that entry here (`references/journal-entry-path.md`) and set no opening balances apart from the clears.
4. **Bill Pay.** If the user said they'd move Bill Pay off old ledgers (`references/invoice-bill-pay-checks.md` checks 6–7), ask whether that's done. Any old ledger Bill Pay still uses, or that the user hasn't checked, moves to Stays. Don't ask about Invoicing's default accounts here.
5. Save the profit and loss totals for Step 9, then move categorization rules (`references/replace-books-chart.md` §4).
6. Move entries: `categorizeBooksTransactions` for bank transactions (at most 90 per call, built by script), `updateBooksBill` for bill lines, and `bulkUpdateBooksJournalEntries` for the approved manual entries only. Invoice lines don't move.
7. **Re-inventory, then delete.** Read the whole chart again (`getBooksLedgers`, one call, `limit: 1000`) and rerun the inventory on every deletion candidate (`references/replace-books-chart.md` §5). Then `deleteBooksLedgers` for the plan's Delete list only, deepest children first. Never a kept ledger, a ledger on an existing invoice, or a ledger the user named in the Bill Pay checks. Anything else the fresh read shows, such as leftover test accounts or ledgers with large balances like Payroll Clearing, is left alone and listed in the report.

Write every created ID and every completed move into the run log as you go. On per-item errors (`duplicateName`, `duplicateSortCode`, `invalidLedgerType`, …), fix the item and retry only that item. On an HTTP 4xx from the ledger and opening-balance calls nothing in that call was written: fix and resend it. After a 5xx, read the live state before resending anything.

Reruns are safe: look ledgers up from the run log or `getBooksLedgers` before creating; look invoices up by invoice number (`getBooksInvoices`) before creating, and reuse each one's `Idempotency-Key`; setting an opening balance replaces any previous one; recategorizing sets the whole categorization, so repeating it changes nothing. To clear a wrong balance, set it to `0`. Deleting is the one step that can't be redone, which is why it comes last.

## Step 9 — Verify and report

- `getBooksLedgers` (one call, `limit: 1000`): every ledger is a QBO ledger, a kept ledger, the open-invoice clearing ledger, or on the plan's Stays list. List anything else.
- From that full listing: every surviving ledger in the plan has the planned `openingBalance`, every cleared ledger's `openingBalance` is missing or `0`, and every deleted ledger is gone. (A `getBooksLedgers` call with `ids` takes at most 100 IDs, all of which must still exist, so don't use it to check deleted ledgers.) With the journal-entry path, check that entry and the ledger balances instead.
- `getBooksBalanceSheet` with `period: "daily"` and `startDate` = `endDate` = the cutover date (opening balances are dated the start date, so they first show there): total assets, liabilities and equity match QBO's balance sheet for the day before cutover (`get_balance_sheet` from Step 2, or the user's export), to the cent, apart from the reconciling items. The daily report includes activity dated the cutover day itself, so subtract that activity first, except the recreated invoices, which are part of the opening position. Compute differences in code.
- The opening balances ledger equals the net of the opening balances actually written, including kept balances (the plan's expected residual). With every balance set and nothing kept, that's QBO's Opening Balance Equity, normally 0; Mercury-linked balances that weren't set change it by their amount. Any other difference means a balance is missing or has the wrong sign: find it before reporting done.
- `getBooksProfitAndLoss` for the cutover to today: total revenue, total expenses and net income equal the totals saved before the moves (`references/replace-books-chart.md` §6). A difference means an entry moved to a ledger of another type, or a move failed.
- Open invoices, if recreated (`references/open-invoices.md` §6): every planned invoice exists with the planned `amountRemaining`, the clearing ledger nets to `0`, and the A/R ledger equals QBO's A/R.
- Run the checks in `references/invoice-bill-pay-checks.md` again; checks 4 and 5 must pass.

Report: ledgers created, reused, kept and deleted; balances set and cleared; open invoices recreated (count and total) and any left out, with why; entries and rules moved; manual entries changed or skipped; ledgers that stayed and why; ledgers outside the plan found in the last read (leftover test accounts, large balances such as Payroll Clearing), untouched; reconciling items; and next steps:
- **Invoicing's default revenue and sales tax accounts:** the Mercury MCP can't set them. Name the QBO ledgers to pick in Books → Invoices → settings (gear) → "Edit GL account mapping".
- **Rules:** recreated rules may rank differently and are all active; rules the API can't represent weren't visible to this run. Review the full rule list and its order in Mercury.
- Check bank and card feeds in Books start at the cutover; review Bill Pay vendor default accounts and scheduled payments (check 7); if they recreate open bills from QBO in Books, reduce the A/P opening balance by the same amount (creating a bill posts A/P again); keep QBO read-only for history.
