# Opening balances as one journal entry (fallback)

Use this only when Books' entries start date is **before** the cutover and the user chose not to move it (SKILL.md Step 1, option 3). `setBooksLedgerOpeningBalances` would date the balances on the start date, which is wrong here, so post them yourself on the cutover date.

## Before posting

- Confirm no line entries exist between the start date and the cutover on the ledgers you'll post to (`getBooksLineEntries` or `listBooksJournalEntries` with `startDate`/`endDate` and `ledgerId`). Activity there plus this entry double-counts. If there is activity, stop and ask the user.
- Mercury-linked ledgers can't take manual lines; leave them out exactly as in the default path.
- The balancing line goes to the opening balances ledger: `requiredLedgerPurpose: "openingBalances"` in `getBooksLedgers`.

## The entry

One `bulkCreateBooksJournalEntries` call with one entry:

- `datetime`: cutover date at `00:00:00Z`
- `description`: `Opening balances from QuickBooks as of <cutover − 1 day>`
- `lineEntries`: one line per ledger with a nonzero natural balance:
  - natural balance > 0 → `debitCredit` = the ledger's own `debitCredit`, `amount` = balance
  - natural balance < 0 → the opposite side, `amount` = |balance|
  - one balancing line on the opening balances ledger for the difference between total debits and total credits (normally equal to QBO's Opening Balance Equity)

Compute totals in code. Total debits must equal total credits before you send it. Show the entry in the plan (SKILL.md Step 7) and get the user's yes like any other write.

## Rerun

This path is **not** idempotent. Before posting again, find the earlier entry by its description with `listBooksJournalEntries` (`keywords`), and replace it with `bulkUpdateBooksJournalEntries` or remove it with `bulkDeleteBooksJournalEntries`, with the user's OK.
