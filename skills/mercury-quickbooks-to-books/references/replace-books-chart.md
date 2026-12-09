# Replacing the Books chart of accounts

The QBO chart **replaces** the Books chart. When the run is done, the Books chart holds only:

- **QBO ledgers**: one per QBO account brought over, either created or an existing Books ledger reused in place and renamed to the QBO account (SKILL.md Step 4), and
- **kept ledgers**: the ledgers Books needs whatever the chart is (§1).

Every other ledger is an **old ledger**. Its activity moves to a ledger in the new chart, and then it's deleted. Books' own standard ledgers that aren't required (for example "Software and Subscriptions") are old ledgers too.

## 1. Kept ledgers

| Kept ledger | How to find it |
|---|---|
| Required ledgers | `isRequired: true` in `getBooksLedgers`. Includes A/R and A/P (`requiredLedgerPurpose: "accountsReceivable"` / `"accountsPayable"`), uncategorized inflow and outflow, transfers, payroll, retained earnings and the opening balances ledger. Required ledgers can be renamed, so find them by `requiredLedgerPurpose`, never by name. |
| Source-account ledgers | Every `ledgerId` in `getBooksSourceAccounts`, whatever its `origin`: `mercury` (Mercury accounts and cards), `plaid` (connected banks and cards), `manual` (manual accounts), `rutterCommerce` (commerce feeds). |
| Targets of the leave-out list | The Books ledgers that QBO system-account balances land on (`account-type-mapping.md` §1): Undeposited Funds, Cash - Adjustments, and any other that receives a balance. |
| Invoicing ledgers, until remapped | Mercury Invoicing's revenue, sales tax and unapplied payments accounts, as the user reads them from Mercury (`invoice-bill-pay-checks.md`). Kept only until the user points Invoicing at QBO ledgers; after that they're old ledgers. |
| Bill Pay's default ledger | The ledger the user names (`invoice-bill-pay-checks.md`, check 6). Never deleted. |
| Ledgers that can't be emptied | Old ledgers holding entries no tool here can move (§3, "Stays"), or that the user chose to leave (§3, closed periods; skipped manual entries; §4, rules). Report each one with its reason. |
| Parents of kept ledgers | Any ledger with a kept ledger below it. |

Kept ledgers keep their Books names. QBO accounts that map onto them (bank and card accounts, system accounts) are not created.

## 2. The old-ledger map

Every old ledger with something on it needs a **target**: a ledger in the new chart that takes over its activity, rules, and invoice and bill lines. Find what's on each old ledger from §3's inventory, the rules, and the invoice and bill lines, **not** from `deleteBlockedReason`: that field gives only one reason at a time, so a ledger that shows `integrationMapped` can also hold entries. Old ledgers with nothing on them need no target; they're simply deleted.

Propose targets in code, then show them:

- An old ledger that a QBO account reuses (SKILL.md Step 4) is its own target: nothing moves, it's renamed.
- Otherwise, pick a new-chart ledger with the same `type`, preferring the same `subType` and then the closest name. Never propose a target of a different `type`; if there's none, ask.
- Targets for bank-transaction categorizations can't be A/R or A/P ledgers, the opening balances ledger, an uncategorized ledger, or a source-account ledger (`categorizeBooksTransactions` refuses them with `ineligibleLedger`, `uncategorizedLedger` or `sourceAccountLedger`). Pick another target or ask.

Show the map grouped by target, with the number of entries and the amount moving from each old ledger. The user approves it as part of the plan, and can change any target.

## 3. Emptying an old ledger

**Inventory every old ledger that is a deletion candidate**, whatever its `deleteBlockedReason`: `listBooksJournalEntries` with `ledgerId`, `expand: "lineEntries"`, `limit: 1000`, and no date filters (so future-dated entries count), following `nextPageToken`. Save them to a file and classify each one in code:

| What's on the old ledger | How it moves | Approval |
|---|---|---|
| Opening balance (`isOpeningBalance: true`) | `setBooksLedgerOpeningBalances` with `balance: 0`. Not a manual entry: don't propose it. | Part of the plan |
| `creationSource: "transaction"`: a categorized bank or card transaction | `categorizeBooksTransactions`, using the recipe below. | Automatic, by the approved map |
| `creationSource: "accrual"`: an invoice or bill line | `updateBooksInvoice` or `updateBooksBill` with `lineChanges.update`, changing only each line's `ledgerId`. Paid invoices and bills, and bills from Bill Pay, accept this. Find them with `getBooksInvoices` and `getBooksBills`, whose `lines` carry each line's ledger. | Automatic, by the approved map |
| `creationSource: "manual"`: a journal entry someone wrote by hand | **Propose, don't apply.** List each one with its date, description, amount, current ledger and proposed ledger (from the map, or a better fit if its description says so). The user approves all, changes some, or skips some. Apply approved changes with `bulkUpdateBooksJournalEntries`, updating only the `ledgerId` of the lines on old ledgers. | Per entry, in the plan |
| `paymentApplication`, `scheduledAccrual`, `legacy`, payroll entries, a cancelled invoice or bill, a paid or matched invoice or bill with accrual schedules | **Stays.** No tool here moves these without undoing payments or payroll. The old ledger is kept; list it in the plan and the report with the entries holding it. | Shown in the plan |

**Closed periods.** Call `getBooksCloses`. Books records closes but doesn't enforce them, so moving an entry dated on or before a close date silently changes a period someone signed off. List those entries separately in the plan, by close period, and leave them (their old ledger stays) unless the user explicitly approves moving them.

**Recategorizing a bank transaction.** `getBooksTransactions` lists a source account's transactions and needs `sourceAccountId`, `startDate`, `endDate` and `reviewStatus`: call it for every source account, over the whole range of the inventory, once for `reviewed` and once for `unreviewed`, and keep the transactions whose `categorizationLines` include an old ledger. For each one:

- `categorizationLines` amounts are **unsigned**, with a `debitCredit`; the write needs **signed** splits that add up to the transaction's signed `amount`. The transaction's own line posts on the source account's `debitCredit` side when `amount` is positive, and on the other side when it's negative. A categorization line on the opposite side from the transaction's own line gets the sign of `amount`; a line on the same side (a refund netted inside a split) gets the opposite sign. Check in code that the splits add up to `amount` exactly.
- Replace the ledger of every line on an old ledger with its target; keep every other line's ledger and amount. Leave `description` and `tagIds` out, so each split keeps those of the line it replaces.
- Send each `journalEntryId` once, at most 100 transactions per call and 100 different ledgers across them.

**Confirming a move.** Mark a move done only after reading the result back, and check that nothing changed since you read it, because the last write wins:

- `categorizeBooksTransactions` is all or nothing per call. `invalidCategorizationItems` lists the items to fix; fix them and resend. A 500 may have applied the call: read the transactions again before retrying. A `transferMatched` item is matched to a transfer: leave it, and its ledger stays. Just before writing, compare each transaction's `categorizationLines` with what you read; if someone changed it, stop and show the user.
- `updateBooksInvoice` can answer HTTP 202 with `syncStatus: "pending"`: don't send it again; read the invoice with `getBooksInvoice` until it shows the new ledgers.
- `bulkUpdateBooksJournalEntries` returns no content: read each entry back with `retrieveBooksJournalEntry`.

## 4. Categorization rules

Read every rule with `getBooksCategorizationRules` (pages of up to 100). There's no tool to edit a rule, so moving one means deleting it and creating it again, and the new rule doesn't keep the old one's place: `createBooksCategorizationRule` places it by how specific its conditions are, and has no status field, so it can't create a rule inactive. Show every affected rule in the plan with that warning.

- **Active rules on an old ledger:** `deleteBooksCategorizationRule`, then `createBooksCategorizationRule` with the same `conditions` and the target ledger (delete first: create refuses conditions the organization already has a rule for). If the create fails, create the original rule again on the old ledger and **stop before the deletes**: that old ledger stays.
- **Inactive or invalid rules on an old ledger:** they categorize nothing, and create can't make an inactive rule. Ask once: delete them, or keep them (their old ledger stays).

The list leaves out rules Books can't represent, such as accounting-integration rules that set a Mercury custom category, and an omitted rule can still take precedence over a listed one. Tell the user to look over the full rule list and its order in Mercury after the run.

## 5. Deleting old ledgers

Just before deleting, run §3's inventory again on every deletion candidate. Anything new since the plan (a transaction categorized in the meantime, a manual entry) stops the deletes: show it and get the user's decision. Then read the candidates with `getBooksLedgers` and `ids` (at most 100 IDs per call, following `nextPageToken`): each should show `deletable: true`.

Call `deleteBooksLedgers` with at most 100 IDs per call, **deepest children first**, so a parent comes after all of its children. Handle each item's `error.code`:

| Code | Meaning | What to do |
|---|---|---|
| `deletingLedgerWithActivity` | Something is still on it | Back to §3: find what's left. If it can't move, the ledger stays. |
| `deletingParentLedger` | A child is still there | Delete the child first, or keep the parent if the child stays. |
| `integrationMapped` | An integration still maps to it | The user hasn't changed the Invoicing mapping yet (`invoice-bill-pay-checks.md`), or another integration maps it: the ledger stays until that's resolved. |
| `deletingLinkedLedger`, `deletingRequiredLedger` | It's a kept ledger | It should never be on the list. Remove it and say so. |

**`deleteBooksLedgers` doesn't stop you from deleting Bill Pay's default ledger, or a ledger Bill Pay vendors or catalog items use.** Never delete a ledger the user names in `invoice-bill-pay-checks.md` checks 3, 6 or 7.

## 6. Order of writes

SKILL.md Step 8 follows this order. Each step reads the live state first, so a rerun picks up where the last one stopped.

1. Rename any old ledger being deleted whose name or number a QBO ledger needs (for example add " (pre-QuickBooks)" and move it to a free number). Then rename, renumber and re-parent reused ledgers, then create the QBO ledgers, parents first.
2. Set opening balances: one final balance per ledger, including `0` on every old ledger that has one.
3. Wait for the user to make the Invoicing and Bill Pay changes in Mercury (`invoice-bill-pay-checks.md`) and confirm them.
4. Save the profit and loss totals for the cutover to today (`getBooksProfitAndLoss`): total revenue, total expenses and net income. The map only moves entries between ledgers of the same type, so these totals must not change. SKILL.md Step 9 checks them.
5. Move categorization rules (§4).
6. Recategorize bank transactions, update invoice and bill lines, and apply the approved manual-entry changes (§3).
7. Delete the old ledgers (§5).
