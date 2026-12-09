---
name: mercury-quickbooks-to-books
description: "Switch a company's bookkeeping from QuickBooks Online (QBO) to Mercury Books through the Mercury MCP: replace the Books chart of accounts with the QBO one (moving categorized transactions, invoice and bill lines and rules off the old ledgers, proposing new accounts for manual entries, then deleting the old ledgers), check that Invoicing and Bill Pay map into the new chart, and set opening balances as of a cutover date. Use when someone says switch from QuickBooks, move off QBO, migrate to Mercury Books, import or replace my chart of accounts, or bring my QuickBooks balances over."
metadata:
  version: "1.0.0"
  category: agentic
  scopes: [read, ledgers:create, ledgers:update, ledgers:delete, journal_entries:create, journal_entries:update, books_transactions:categorize, books_categorization_rules:create, books_categorization_rules:delete, accrual_sources:update]
  requires: []
---

# Switch from QuickBooks Online to Mercury Books

You **replace** the Books **chart of accounts (CoA)** with the QBO one and set **opening balances** from QBO. Transaction history before the cutover stays in QBO; Books starts at the cutover date with balances that match QBO's books as of the day before.

When you're done, the Books chart holds only the QBO accounts plus the ledgers Books keeps whatever the chart is: required (system) ledgers, the ledgers of Mercury accounts and cards, connected and manual accounts, and the A/R and A/P ledgers (`references/replace-books-chart.md` §1). Everything already categorized to the old ledgers moves to the new ones, and the old ledgers are deleted.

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

## Step 3 — Read the Books chart of accounts

Call `getBooksLedgers` with `limit: 100`, following `nextPageToken` to the end, and save each page to a file as you go. A page of 200 ledgers runs to about 50,000 characters, which is more than most clients return inline. If a result is saved to a file instead, parse that file with a script; don't retype ledger data by hand. Keep for each ledger: `id`, `name`, `sortCode`, `type`, `subType`, `debitCredit`, `parentId`, `financialAccountType`, `isRequired`, `requiredLedgerPurpose`, `openingBalance`, `editable`, `deletable`, `deleteBlockedReason`. Fields that are empty are left out of the response, so treat a missing field as unset.

Also read what points at the ledgers, and save each to a file: categorization rules (`getBooksCategorizationRules`), invoices (`getBooksInvoices`) and bills (`getBooksBills`), all pages.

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
3. **Reuse an old ledger: account number** — the QBO number after the numbering rule (4 digits ×10) equals an old ledger's `sortCode`, with the same type.
4. **Reuse an old ledger: name** — case-, punctuation- and whitespace-insensitive, same type. Compare both the QBO name and its `Parent: Child` form.
5. **Reuse an old ledger: near match** → offer it, don't apply it. An old ledger with the same type whose name is close but not equal (`Sales tax payable` ↔ `Sales Tax Payable - WA`, `Owner investments` ↔ `Owner, Partner, or Member Contributions`, `Equipment` ↔ `Fixed Assets: Computers and Equipment`). When a QBO parent is near-matched, its children (such as accumulated depreciation) near-match the old parent's children of the same kind. List every near match with the QBO account, the old ledger and both numbers, then ask once: **reuse all** (recommended: the ledger's history stays in place instead of being moved), **create new ledgers** for all of them, or **decide per account**.
6. **No match** → create a new ledger.

A **reused** old ledger becomes the QBO account: rename and renumber it to the QBO name and number with `updateBooksLedgers`, and re-parent it to match QBO. Its activity stays where it is. Each old ledger can be reused by one QBO account at most. Kept ledgers keep their Books names.

A match is only valid when the Books `type` equals the mapped type. Same name but a different type goes in the review list; never merge it on your own. A child ledger can't be retyped in place, so a reuse that needs a new `subType` on a child becomes a create.

Every active QBO account goes through these rules, including accounts with a zero balance: income and expense accounts usually have no opening balance but are still part of the chart the user categorizes into after the cutover. Say how many zero-balance accounts are being created or reused.

For new ledgers, follow the mapping reference for `type`, `subType`, `debitCredit`, `sortCode`, name and parent. Create parents in an earlier batch than their children.
- **Skip** inactive accounts with a zero trial balance. Include inactive accounts that carry a balance and tell the user.
- **The user can leave out any account.** Ask once whether there are accounts they don't want brought over; for each with a balance, ask where that balance goes.

Build the review list (mapping reference §7). The plan isn't ready while a blocking item is open.

## Step 5 — Plan the old ledgers, and check Invoicing and Bill Pay

Everything in `references/replace-books-chart.md` §2–4:

1. **Old-ledger map.** Give every old ledger that has something on it (activity, an opening balance, a rule, an invoice or bill line) a target ledger in the new chart, of the same type. Old ledgers that Step 4 reused are their own target.
2. **Inventory.** For every old ledger you plan to delete, whatever its `deleteBlockedReason`, read its journal entries and sort them by what made them: opening balances, categorized bank transactions, invoice and bill lines, manual journal entries, and entries that can't move. Entries dated in a closed period are listed separately and stay unless the user approves moving them.
3. **Manual entries.** Propose a new account for each manual journal entry on an old ledger. These are proposals: the user approves, changes or skips each one in Step 7. A skipped entry keeps its old ledger, so that ledger stays.
4. **Rules.** List every categorization rule that points at an old ledger, with its new target. Moving a rule recreates it, which can change its priority; inactive and invalid rules need the user's call.
5. **What stays.** List every old ledger that will still hold entries after the moves, and why. Those ledgers aren't deleted.

Then run the checks in `references/invoice-bill-pay-checks.md`. Checks 1–3, 6 and 7 need the user to read and change settings in the Mercury app; the MCP can't see them. Name the exact QBO ledger each setting should point to, and say they must be done before the deletes in Step 8.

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
- **Accounts receivable / payable** — set the balance on Books' A/R and A/P ledgers, and tell the user open invoices and bills are **not** moved; the balance has no line-item detail until they recreate open items.
- **Undeposited Funds, Reconciliation Discrepancies, Uncategorized Income / Expense** — set the balance on the Books ledger the mapping reference names, and suggest the user's accountant clears it soon after the cutover.
- **Unapplied Cash Payment Income / Bill Payment Expense** — should be zero on accrual. If not, the trial balance is probably on cash basis: stop and pull it again on accrual.
- **Contra accounts** — use the `debitCredit` from the mapping reference's normal-balance rule, so an accumulated depreciation balance comes out positive on a `credit` ledger.

## Step 7 — Show the plan and get a yes

Show one plan, grouped:
- **Create** (name, number, type/subType, debit/credit, parent).
- **Reuse** (old ledger → QBO name and number it's renamed to).
- **Map to kept ledgers** (QBO → Books, bank and card pairs first).
- **Left out** (QBO account → where its balance goes).
- **Opening balances** (ledger, natural balance, and the old balance it replaces).
- **Clear to 0** (old ledgers' balances, and kept ledgers' balances the user chose to clear, with their total).
- **Move** (old ledger → target, with the number of bank transactions, invoice lines and bill lines, and the amount).
- **Manual entries** (each proposal: date, description, amount, old ledger → proposed ledger), for the user to approve, change or skip.
- **Rules** (each rule moving to a new ledger).
- **Delete** (every old ledger being deleted, with a count).
- **Stays** (old ledgers that keep entries, and why).
- **Invoicing and Bill Pay** (each check from `references/invoice-bill-pay-checks.md`, with what the user has to change or confirm in Mercury).
- **Skipped** (with reason).
- **Review list** (mapping reference §7: contra accounts, changed numbers, flattened sub-accounts).
- **Reconciling items** (Mercury-linked differences).

No blocking item may be open. End with the totals: sum of debits and credits being set, the expected residual on the opening balances ledger, and the number of ledgers created, reused, kept and deleted.

Save the plan to `qbo-to-books-<cutover>.json` in the working folder (QBO id → Books ledger id, action, balance; old ledger → target; every entry and rule to move; every ledger to delete). It is the run log and makes reruns safe.

Ask: "Apply this plan to your live Books chart of accounts? It deletes <n> ledgers, which can't be undone." Write nothing until the user says yes, and has answered every manual-entry proposal (approve all is fine). A yes covers this plan only; if anything changes, show it again.

## Step 8 — Apply

In the order of `references/replace-books-chart.md` §6, at most 100 items per call. Check `failedCount` and every item's `error` on the ledger and opening-balance calls, and confirm each move the way `references/replace-books-chart.md` §3 says (some calls return no counts, and some can apply even when they fail):

1. `updateBooksLedgers` to move old ledgers out of the way of QBO names and numbers, then to rename, renumber and re-parent reused ledgers. Then `createBooksLedgers` — parents, then children (fill in new parent IDs from the previous response).
2. `setBooksLedgerOpeningBalances` — the one final balance per ledger from Step 6, including `0` on every ledger being cleared. If the plan uses the journal-entry path instead (Step 1, option 3), post that entry here (`references/journal-entry-path.md`) and set no opening balances apart from the clears.
3. **Stop for the user's Mercury changes.** Ask them to make the Invoicing and Bill Pay changes from the plan (`references/invoice-bill-pay-checks.md` checks 1–3, 6 and 7), and wait until they say done and tell you what each setting now points to. Old ledgers they couldn't move off stay.
4. Save the profit and loss totals for Step 9, then move categorization rules (`references/replace-books-chart.md` §4).
5. Move entries: `categorizeBooksTransactions` for bank transactions, `updateBooksInvoice` and `updateBooksBill` for lines, and `bulkUpdateBooksJournalEntries` for the approved manual entries only.
6. `deleteBooksLedgers` — every old ledger in the plan's Delete list, after a fresh inventory, deepest children first (`references/replace-books-chart.md` §5). Never a kept ledger, and never a ledger the user named in the Invoicing or Bill Pay checks.

Write every created ID and every completed move into the run log as you go. On per-item errors (`duplicateName`, `duplicateSortCode`, `invalidLedgerType`, …), fix the item and retry only that item. On an HTTP 4xx from the ledger and opening-balance calls nothing in that call was written: fix and resend it. After a 5xx, read the live state before resending anything.

Reruns are safe: look ledgers up from the run log or `getBooksLedgers` before creating; setting an opening balance replaces any previous one; recategorizing sets the whole categorization, so repeating it changes nothing. To clear a wrong balance, set it to `0`. Deleting is the one step that can't be redone, which is why it comes last.

## Step 9 — Verify and report

- `getBooksLedgers`, all pages: every ledger is a QBO ledger, a kept ledger, or on the plan's Stays list. List anything else.
- From that full listing: every surviving ledger in the plan has the planned `openingBalance`, every cleared ledger's `openingBalance` is missing or `0`, and every deleted ledger is gone. (A `getBooksLedgers` call with `ids` takes at most 100 IDs, all of which must still exist, so don't use it to check deleted ledgers.) With the journal-entry path, check that entry and the ledger balances instead.
- `getBooksBalanceSheet` with `period: "daily"` and `startDate` = `endDate` = the cutover date (opening balances are dated the start date, so they first show there): total assets, liabilities and equity match QBO's balance sheet for the day before cutover (`get_balance_sheet` from Step 2, or the user's export), to the cent, apart from the reconciling items. The daily report includes activity dated the cutover day itself, so subtract that activity first. Compute differences in code.
- The opening balances ledger equals the net of the opening balances actually written, including kept balances (the plan's expected residual). With every balance set and nothing kept, that's QBO's Opening Balance Equity, normally 0; Mercury-linked balances that weren't set change it by their amount. Any other difference means a balance is missing or has the wrong sign: find it before reporting done.
- `getBooksProfitAndLoss` for the cutover to today: total revenue, total expenses and net income equal the totals saved before the moves (`references/replace-books-chart.md` §6). A difference means an entry moved to a ledger of another type, or a move failed.
- Run the checks in `references/invoice-bill-pay-checks.md` again; checks 1, 2, 4 and 5 must pass.

Report: ledgers created, reused, kept and deleted; balances set and cleared; entries and rules moved; manual entries changed or skipped; ledgers that stayed and why; reconciling items; and next steps — check bank and card feeds in Books start at the cutover, review Bill Pay vendor default accounts and scheduled payments (check 7), look over the full rule list in Mercury, if they recreate open invoices and bills from QBO in Books, reduce the A/R and A/P opening balances by the same amounts (creating them posts A/R and A/P again), and keep QBO read-only for history.
