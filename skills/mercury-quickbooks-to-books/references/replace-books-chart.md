# Replacing the Books chart of accounts

The QBO chart **replaces** the Books chart. When the run is done, the Books chart holds only:

- **QBO ledgers**: one per QBO account brought over, either created or an existing Books ledger reused in place and renamed to the QBO account (SKILL.md Step 4), and
- **kept ledgers**: the ledgers Books needs whatever the chart is (§1), and
- the **open-invoice clearing ledger**, when open invoices are recreated (`open-invoices.md` §3).

Every other ledger is an **old ledger**. Its activity moves to a ledger in the new chart, and then it's deleted. Books' own standard ledgers that aren't required (for example "Software and Subscriptions") are old ledgers too.

## 1. Kept ledgers

| Kept ledger | How to find it |
|---|---|
| Books' system and transfer ledgers | Any ledger with `subType: "transfersBetweenAccounts"` (for example Bill Pay Clearing and other clearing ledgers Books uses to move money between accounts), `editable: false`, or a `sortCode` on Books' reserved list (`account-type-mapping.md` §5). Never deleted, renamed or renumbered, even when `deletable` is `true`. |
| Required ledgers | `isRequired: true` in `getBooksLedgers`: uncategorized inflow and outflow, transfers, payroll, retained earnings and the opening balances ledger, and A/R and A/P when the chart has them as required (`requiredLedgerPurpose: "accountsReceivable"` / `"accountsPayable"`). Many charts don't. Required ledgers can be renamed, so find them by `requiredLedgerPurpose`, never by name. |
| Source-account ledgers | Every `ledgerId` in `getBooksSourceAccounts`, whatever its `origin`: `mercury` (Mercury accounts and cards), `plaid` (connected banks and cards), `manual` (manual accounts), `rutterCommerce` (commerce feeds). Also any ledger with a `financialAccountType` or `deleteBlockedReason: "linkedSource"`. Sandbox and test accounts count. **Never put one on the Delete list, move its activity off, or ask the user to unlink it so it can be deleted.** Don't rely on `deleteBlockedReason` alone: a connected or manual account's ledger that has transactions shows `hasActivity` instead. |
| Targets of the leave-out list | The Books ledgers that QBO system-account balances land on (`account-type-mapping.md` §1): A/R, A/P, Undeposited Funds, Cash - Adjustments, and any other that receives a balance, including the ones this run creates as ordinary ledgers because the chart had none. |
| Ledgers on existing invoices | Every line `ledgerId` in `getBooksInvoices` (all pages), for example Sales Revenue and Sales Taxes Payable. Invoice lines aren't moved, so these ledgers are never deleted. Also Mercury Invoicing's default revenue and sales tax accounts (`integrationMapped`, or as the user reads them in Mercury): the MCP can't change those mappings (`invoice-bill-pay-checks.md`). |
| Bill Pay's default ledger | The ledger the user names (`invoice-bill-pay-checks.md`, check 6). Never deleted. |
| Ledgers that can't be emptied | Old ledgers holding entries no tool here can move (§3, "Stays"), or that the user chose to leave (§3, closed periods; skipped manual entries; §4, rules). Report each one with its reason. |
| Parents of kept ledgers | Any ledger with a kept ledger below it. |

Kept ledgers keep their Books names. QBO accounts that map onto them (bank and card accounts, system accounts) are not created.

## 2. The old-ledger map

Every old ledger with something on it needs a **target**: a ledger in the new chart that takes over its activity, rules and bill lines. Find what's on each old ledger from §3's inventory, the rules, and the bill lines, **not** from `deleteBlockedReason`: that field gives only one reason at a time, so a ledger that shows `integrationMapped` can also hold entries. Old ledgers with nothing on them need no target; they're simply deleted.

Propose targets in code, then show them:

- An old ledger that a QBO account reuses (SKILL.md Step 4) is its own target: nothing moves, it's renamed.
- **A target is proposed only when it makes sense for the activity:** a new-chart ledger with the same `type` and `subType` whose name is a name match or near match (`account-type-mapping.md` §6) for the old ledger. "Closest name" isn't enough: an old "Meals" ledger never goes to "Meetings" because the words look alike.
- Every other old ledger **with activity** has no proposed target: list it with its entry count, amount and a few sample descriptions, and the user picks or confirms the target. It blocks the plan until they do. Old ledgers with nothing on them need no target; they're simply deleted.
- Never a target of a different `type`.
- Targets for bank-transaction categorizations can't be A/R or A/P ledgers, the opening balances ledger, an uncategorized ledger, or a source-account ledger (`categorizeBooksTransactions` refuses them with `ineligibleLedger`, `uncategorizedLedger` or `sourceAccountLedger`). Pick another target or ask.

Show the map grouped by target, with the number of entries and the amount moving from each old ledger. The user approves it as part of the plan, and can change any target.

## 3. Emptying an old ledger

**Inventory every old ledger that is a deletion candidate**, whatever its `deleteBlockedReason`: `listBooksJournalEntries` with `ledgerId`, `expand: "lineEntries"`, `limit: 1000`, and no date filters (so future-dated entries count), following `nextPageToken`. Save them to a file and classify each one in code:

| What's on the old ledger | How it moves | Approval |
|---|---|---|
| Opening balance (`isOpeningBalance: true`) | `setBooksLedgerOpeningBalances` with `balance: 0`. Not a manual entry: don't propose it. | Part of the plan |
| `creationSource: "transaction"`: a categorized bank or card transaction | `categorizeBooksTransactions`, using the recipe below. | Automatic, by the approved map |
| `creationSource: "accrual"`: a bill line | `updateBooksBill` with `lineChanges.update`, changing only each line's `ledgerId`. Paid bills and bills from Bill Pay accept this. Find them with `getBooksBills`, whose `lines` carry each line's ledger. | Automatic, by the approved map |
| `creationSource: "accrual"`: an invoice line | **Stays.** Invoices already in Books keep their lines on their current ledgers, which are kept ledgers (§1), so they're never on an old ledger. | None |
| `creationSource: "manual"`: a journal entry someone wrote by hand | **Propose, don't apply.** List each one with its date, description, amount, current ledger and proposed ledger (from the map, or a better fit if its description says so). The user approves all, changes some, or skips some. Apply approved changes with `bulkUpdateBooksJournalEntries`, updating only the `ledgerId` of the lines on old ledgers. | Per entry, in the plan |
| `paymentApplication`, `scheduledAccrual`, `legacy`, payroll entries, a cancelled invoice or bill, a paid or matched invoice or bill with accrual schedules | **Stays.** No tool here moves these without undoing payments or payroll. The old ledger is kept; list it in the plan and the report with the entries holding it. | Shown in the plan |

**Closed periods.** Call `getBooksCloses`. Books records closes but doesn't enforce them, so moving an entry dated on or before a close date silently changes a period someone signed off. List those entries separately in the plan, by close period, and leave them (their old ledger stays) unless the user explicitly approves moving them.

**Recategorizing a bank transaction.** `getBooksTransactions` lists a source account's transactions and needs `sourceAccountId`, `startDate`, `endDate` and `reviewStatus`: call it for every source account, over the whole range of the inventory, once for `reviewed` and once for `unreviewed`, and keep the transactions whose `categorizationLines` include an old ledger. For each one:

- `categorizationLines` amounts are **unsigned**, with a `debitCredit`; the write needs **signed** splits that add up to the transaction's signed `amount`. The transaction's own line posts on the source account's `debitCredit` side when `amount` is positive, and on the other side when it's negative. A categorization line on the opposite side from the transaction's own line gets the sign of `amount`; a line on the same side (a refund netted inside a split) gets the opposite sign. Check in code that the splits add up to `amount` exactly.
- Replace the ledger of every line on an old ledger with its target; keep every other line's ledger and amount. Leave `description` and `tagIds` out, so each split keeps those of the line it replaces.
- Send each `journalEntryId` once, at most **90 transactions per call** and 100 different ledgers across them.
- **Generate the items with a script** from the saved transactions and the approved map. Never type split amounts or IDs by hand.

Worked example, on a Mercury checking account (its ledger is `debit`):

| Transaction | `amount` | Transaction's own line | `categorizationLines` read | Splits to write |
|---|---|---|---|---|
| $120.00 software payment | `-120.00` | Negative, so on the `credit` side | Old "Software" `debit` 120.00 | `[{ "ledgerId": <target>, "amount": -120.00 }]` |
| $100.00 supplies payment net of a $20.00 refund | `-100.00` | `credit` side | Old "Supplies" `debit` 120.00; "Supplies" `credit` 20.00 | `[{ <target>, -120.00 }, { <target>, 20.00 }]` |
| $500.00 customer deposit | `500.00` | Positive, so on the `debit` side | Old "Sales" `credit` 500.00 | `[{ <target>, 500.00 }]` |

The `debit` 120.00 line is on the opposite side from the payment's own `credit` line, so it takes the sign of `amount` (−). The `credit` 20.00 refund is on the same side as the payment's own line, so it takes the opposite sign (+). Each row's splits add up to `amount`: −120.00, −120.00 + 20.00 = −100.00, and 500.00.

**Confirming a move.** Mark a move done only after reading the result back, and check that nothing changed since you read it, because the last write wins:

- `categorizeBooksTransactions` is all or nothing per call. `invalidCategorizationItems` lists the items to fix; fix them and resend. A 500 may have applied the call: read the transactions again before retrying. A `transferMatched` item is matched to a transfer: leave it, and its ledger stays. Just before writing, compare each transaction's `categorizationLines` with what you read; if someone changed it, stop and show the user.
- `updateBooksBill`: read the bill back with `getBooksBills` (`ids`) and check each moved line's `ledgerId`.
- `bulkUpdateBooksJournalEntries` returns no content: read each entry back with `retrieveBooksJournalEntry`.

## 4. Categorization rules

Read every rule with `getBooksCategorizationRules` (pages of up to 100). There's no tool to edit a rule, so moving one means deleting it and creating it again, and the new rule doesn't keep the old one's place: `createBooksCategorizationRule` places it by how specific its conditions are, so it **may rank differently** against the other rules, and it has no status field, so it **can't create a rule inactive**. Show every affected rule in the plan with that warning, and repeat it in the final report.

- **Active rules on an old ledger.** `createBooksCategorizationRule` refuses conditions the organization already has a rule for, so the new rule can't be created while the old one exists. Make the move crash-safe through the run log instead, one rule at a time:
  1. Write the old rule's full `conditions` and `outputs`, its target ledger and the state `pending` to the run log.
  2. `deleteBooksCategorizationRule` on the old rule; log `deleted`.
  3. `createBooksCategorizationRule` with the same `conditions` and the target ledger; read it back with `getBooksCategorizationRules`; log `done` with the new rule's ID.
  4. If the create fails or times out, first read the live rules: if a rule with these `conditions` and the target ledger exists, the create landed: log `done`. Otherwise create the original rule again on the old ledger from the log, and **stop before the deletes**: that old ledger stays.

  On a rerun, any rule logged `pending` or `deleted` without a matching live rule is created from the log before anything else happens.
- **Inactive or invalid rules on an old ledger:** they categorize nothing, and create can't make an inactive rule. Ask once: delete them, or keep them (their old ledger stays).

The list leaves out rules the API can't represent, such as accounting-integration rules that set a Mercury custom category. Those rules are invisible to this run, and one can still take precedence over a listed rule. Tell the user, in the plan and the report, to look over the full rule list and its order in Mercury after the run.

## 5. Moving residual activity, then deleting old ledgers

Transactions keep arriving while the run is going, so an old ledger that was emptied can have new entries by the time you delete it. That's normal. Move them; don't leave the ledger behind because of them.

**Sweep, just before deleting:**

1. Read the whole chart (`getBooksLedgers`, one call, `limit: 1000`) and the source accounts again, and run §3's inventory again on every deletion candidate.
2. **Move the residual.** A new bank transaction or bill line on an old ledger that has an approved target moves to that target with §3's recipe, read back as usual. The plan's yes covers it. Log each one.
3. **Ask first** about anything else that's new: an entry on an old ledger that has no target, a manual entry, a rule, or an entry in a closed period. A new invoice line, or an entry no tool can move, means the ledger stays (§1, §3).
4. Run the inventory again, and repeat from 2 until nothing new shows up, at most 3 passes. A ledger that still gets new entries after that stays: tell the user what keeps posting to it (a rule, a Bill Pay setting, someone categorizing to it) and that a rerun finishes the job.

A ledger that's waiting on an answer doesn't hold up the others. A parent that's left only because of its child goes too: empty and delete the child, then delete the parent. When the deletes are done, SKILL.md Step 9 confirms that everything ties to QuickBooks. Residual activity dated after the cutover day doesn't affect that comparison, and activity dated on the cutover day is taken out of it.

**Before each delete call, check in code** that none of its IDs is a kept ledger, and in particular that none is a linked ledger (§1). Every candidate should show `deletable: true` in the fresh read.

Delete only what's on the approved Delete list. Ledgers the fresh read shows that aren't on it, such as leftover test accounts, or ledgers with large balances such as Payroll Clearing, are **not** touched: list each one in the report with its balance, for the user and their accountant to decide.

Call `deleteBooksLedgers` with at most 100 IDs per call, **deepest children first**, so a parent comes after all of its children. Handle each item's `error.code`:

| Code | Meaning | What to do |
|---|---|---|
| `deletingLedgerWithActivity` | Something is still on it, often residual activity | Back to the sweep above. If it can't move, the ledger stays. |
| `deletingParentLedger` | A child is still there | Delete the child first, or keep the parent if the child stays. |
| `integrationMapped` | An integration still maps to it | Mercury Invoicing or another integration uses it, and the MCP can't change that mapping. The ledger stays: move it to Stays and name the integration setting in the report. |
| `deletingLinkedLedger` | It's linked to a source account, so it's a kept ledger | Don't retry and don't unlink it. Move it to the linked accounts kept. Leaving it is the right result, so don't report it as a failure. |
| `deletingRequiredLedger` | It's a kept ledger | It should never be on the list. Move it to the kept ledgers. |

**`deleteBooksLedgers` doesn't stop you from deleting Bill Pay's default ledger, or a ledger Bill Pay vendors or catalog items use.** Never delete a ledger the user names in `invoice-bill-pay-checks.md` checks 3, 6 or 7.

## 6. Order of writes and batch sizes

SKILL.md Step 8 follows this order. Each step reads the live state first, so a rerun picks up where the last one stopped. Batch sizes hold for any chart size; a 640-account chart takes about 7 create calls, 30 rename calls and 7 opening-balance calls.

1. **Park.** Find every existing ledger (old or reused, never kept) whose current name, after normalizing, or current number is planned for a **different** ledger in the final chart. Rename each with `updateBooksLedgers`, 20 per call, to:
   - name: `zz parked <first 8 characters of its ledger ID> <its current name>`, cut to fit Books' name limit if refused;
   - number: the highest free number in its own subtype's range (`account-type-mapping.md` §5), counting down, that no ledger in the final plan uses.

   Parking every collision first means no rename or create later hits `duplicateName` or `duplicateSortCode`, even when two ledgers swap names. Parked ledgers that are being deleted stay parked until they're deleted.
2. **Build the chart layer by layer.** Depth 0 is top-level ledgers, depth 1 their children, and so on, in the final chart. For each depth in turn:
   - rename, renumber and re-parent the reused ledgers at that depth (`updateBooksLedgers`, 20 per call);
   - create the new ledgers at that depth (`createBooksLedgers`, 100 per call), with `parentId` from the run log (a QBO sub-account of a kept ledger gets the kept ledger's ID).

   So every parent exists, with its final name, before anything is reused into it or created under it. Include the open-invoice clearing ledger at depth 0 when the plan recreates invoices.
3. **Closes, then open invoices.** Read `getBooksCloses` again (a close on or after the cutover that the plan didn't show stops the run), then recreate open invoices (`open-invoices.md` §4–5) if the plan does.
4. **Opening balances** (`setBooksLedgerOpeningBalances`, 100 per call, never a Mercury-linked ledger): first the carried income and expense balances in their own call, read back with `getBooksLedgers`, with SKILL.md Step 6's fallback if any is refused; then Retained Earnings, with its fallback; then the rest, including `0` on every old ledger that has a balance, the A/R remainder and the clearing offset (`open-invoices.md` §3).
5. Confirm any Bill Pay changes the user said they'd make (`invoice-bill-pay-checks.md` checks 6–7). Don't wait on Invoicing's default accounts.
6. Move categorization rules (§4).
7. Recategorize bank transactions (at most 90 per call), update bill lines, and apply the approved manual-entry changes (§3).
8. Move residual activity, then delete the old ledgers on the Delete list (§5), **at most 100 IDs per call** (a longer list is refused outright), deepest children first.

## 7. Comparing the balance sheet with QBO

Books' `getBooksBalanceSheet` summary rows (`rowKind: "summary"`) for asset, liability and equity carry `totalAmounts` that are **positive on the type's normal side**: assets debit-positive, liabilities and equity credit-positive, with contra ledgers already subtracted. Equity includes the system-calculated retained earnings and current year earnings (the response's `retainedEarnings`), which are added to those ledger rows. QBO's balance sheet reports **TOTAL ASSETS**, **Total Liabilities** and **Total Equity** (including net income) positive on the same sides. So compare them directly, as decimals, after taking out cutover-day activity (SKILL.md Step 9).

Every reconciling item `d` (`account-type-mapping.md` §1: QBO − Books, natural direction) on an asset ledger lowers Books' assets by `d`; on a liability ledger it lowers Books' liabilities by `d`. The opening balances ledger absorbs the other side, so:

```
Books assets      = QBO assets      − Σ d(asset ledgers)
Books liabilities = QBO liabilities − Σ d(liability ledgers)
Books equity      = QBO equity      − Σ d(asset ledgers) + Σ d(liability ledgers)
```

A Books-only Mercury account is an item with a QBO balance of `0`, so `d` is minus its Books balance. Kept opening balances the user chose to keep add to their section and to equity the same way. Any difference these don't explain, to the cent, is an error to find before reporting done.

## 8. Tying out account by account

§7's totals can match while two accounts are wrong in opposite directions, so check every ledger too. In code, from the QBO trial balance and the approved map, with any fallback the run used:

1. **QuickBooks side.** For each Books ledger that takes a QBO balance, add up the trial balance rows mapped to it and convert the sum to the ledger's natural direction (SKILL.md Step 6). When income and expenses are rolled up, those rows belong to the Retained Earnings ledger. Use every row exactly once. A nonzero row with no ledger is an error, except Opening Balance Equity, which the opening balances ledger absorbs.
2. **Books side.** `getBooksLedgerBalances` with `startDate` = `endDate` = the cutover, for every ledger in the chart, at most 100 IDs per call. Take `closingBalance`, less the other activity dated that day (SKILL.md Step 9). Don't use `openingBalance`: it's the balance at the end of the day before, and opening balances are dated the cutover. Balances don't include child ledgers, so compare each ledger on its own.
3. **Compare.** `difference = QBO − Books`, which must be `0`. When invoices were recreated from more than one A/R account, compare the A/R ledgers as one group (`open-invoices.md` §3).
4. **Books ledgers with a balance and no QBO row.** Only these are expected: the opening balances ledger (its expected residual, SKILL.md Step 6), Books-only accounts, and opening balances the user chose to keep. Leave out Current Year Earnings, which Books calculates; §7 covers it. Anything else is an error.

The only differences allowed are the reconciling items on Mercury-linked ledgers, each equal to the amount in the plan. A changed amount is explained or it's an error.

Save one row per QBO account to `qbo-to-books-<cutover>-tie-out.csv`: QBO account, QBO balance, Books ledger, then the ledger's QBO total, Books balance, difference and cause. Add the ledgers from point 4 at the end.
