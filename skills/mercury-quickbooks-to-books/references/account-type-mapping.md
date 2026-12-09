# QBO accounts → Mercury Books ledgers

The rules come from Mercury's "COA Conversion for Books" workbook (the spreadsheet customers use to turn a QBO account list into a Books import file), adapted to the Books API. Apply them in this order: **leave-out list → type mapping → detail-type overrides → normal balance → numbering → names**.

QBO names a type two ways: the API value that the MCP server returns (`AccountType: "Other Current Asset"`, `AccountSubType: "AllowanceForBadDebts"`), and the display name in the QBO export ("Other Current Assets", "Allowance for Bad Debts"). Both are listed below. Match either, case-insensitively.

## 1. Accounts Books creates itself: don't create these

### Bank and credit card accounts: never created

Books creates a ledger for every Mercury account and card and every connected bank or card. **Never create a ledger for a QBO `Bank` or `Credit Card` account.** Map it to the ledger Books made for it instead (SKILL.md Step 4, rule 1). If Books has no ledger for it yet, the user connects it first.

The exception is **cash on hand** (`Bank` + `CashOnHand`): it has no feed, so Books never makes a ledger for it. Reuse an old Books cash ledger without a `financialAccountType` (such as Petty Cash), renamed to the QBO account, or create one as asset / currentAssets, with the user's confirmation.

### QBO system accounts: left out, balance moves to Books' own ledger

Match on the exact QBO account name. QBO can hold several accounts with the same system name (for example, several "Reconciliation Discrepancies" accounts); handle each by its `Id`. The QBO account itself is never created. A nonzero balance goes to the Books ledger in the right-hand column.

| QBO account (exact name) | What to do | A nonzero balance goes to |
|---|---|---|
| Retained Earnings | Leave out | The Books ledger with `requiredLedgerPurpose: retainedEarnings` (SKILL.md Step 6) |
| Opening Balance Equity | Leave out. Usually zero by the cutover | Nowhere: Books' opening balances ledger absorbs it (SKILL.md Step 6) |
| Accounts Receivable (A/R) | Leave out | Books' Accounts Receivable (default number 12000) |
| Accounts Payable (A/P) | Leave out | Books' Accounts Payable (default number 20000) |
| Undeposited Funds | Leave out | Books' Undeposited Funds (default number 10600) |
| Reconciliation Discrepancies | Leave out | Books' Cash - Adjustments (default number 10900) |
| Uncategorized Income | Leave out | `requiredLedgerPurpose: uncatInflow` (Uncategorized Cash Inflow) |
| Uncategorized Expense | Leave out | `requiredLedgerPurpose: uncatOutflow` (Uncategorized Cash Outflow) |
| Unapplied Cash Payment Income | Leave out. Only used for cash-basis reports | Should be zero on accrual. If not, stop and ask |
| Unapplied Cash Bill Payment Expense | Leave out. Only used for cash-basis reports | Should be zero on accrual. If not, stop and ask |
| Uncategorized Asset | **Keep**, as asset / `uncategorizedAssets` | Itself |
| Inventory Asset | Keep only if the company tracks inventory. Ask | Itself, or leave out if it's zero and unused |

Find each Books target by `requiredLedgerPurpose` or by name. Use the default numbers only as a hint: a chart that has been edited may number them differently.

**Missing targets.** Many Books charts have no A/R, A/P, Undeposited Funds or Cash - Adjustments ledger, and none of them is a required ledger there. When one is missing, offer to create it as an **ordinary ledger**, and tell the user it isn't required, so Books won't stop it being renamed or deleted:

| Ledger | `type` / `subType` | `debitCredit` | Number |
|---|---|---|---|
| Accounts Receivable | asset / currentAssets | debit | 12000 |
| Accounts Payable | liability / currentLiabilities | credit | 20000 |
| Undeposited Funds | asset / currentAssets | debit | 10600 |
| Cash - Adjustments | asset / currentAssets | debit | 10900 |

12000 and 20000 are on the reserved list (§5) because they're these ledgers' numbers, so using them here isn't a reserved-number error. If Books refuses a number, use the next free one. Don't create an A/R ledger when open invoices are recreated (`open-invoices.md` §3). For any other missing target, say so and ask where the balance goes.

A QBO account the user marks "don't bring this over" is also left out. Its balance has to go somewhere: ask where, or don't leave it out.

## 2. Type mapping: by QBO account type

| QBO `AccountType` (display name) | Books `type` | Books `subType` |
|---|---|---|
| `Bank` (Bank) | asset | currentAssets (never created, see §1) |
| `Accounts Receivable` (Accounts receivable (A/R)) | asset | currentAssets |
| `Other Current Asset` (Other Current Assets) | asset | currentAssets |
| `Fixed Asset` (Fixed Assets) | asset | nonCurrentAssets |
| `Other Asset` (Other Assets) | asset | nonCurrentAssets |
| `Accounts Payable` (Accounts payable (A/P)) | liability | currentLiabilities |
| `Credit Card` (Credit Card) | liability | currentLiabilities (never created, see §1) |
| `Other Current Liability` (Other Current Liabilities) | liability | currentLiabilities |
| `Long Term Liability` (Long Term Liabilities) | liability | nonCurrentLiabilities |
| `Equity` (Equity) | equity | equity |
| `Income` (Income) | revenue | operatingRevenues |
| `Other Income` (Other Income) | revenue | otherIncome |
| `Cost of Goods Sold` (Cost of Goods Sold) | expense | costOfGoodsSold |
| `Expense` (Expenses) | expense | operatingExpenses |
| `Other Expense` (Other Expense) | expense | otherExpenses |

An account type not in this table is **UNMAPPED**. Stop and ask. Never guess.

## 3. Detail-type overrides

Every QBO detail type maps to its type's row above, except these:

| QBO type + detail type (API `AccountSubType`) | Books `subType` | Why |
|---|---|---|
| Equity + Retained Earnings (`RetainedEarnings`) | retainedEarnings | Books' own Retained Earnings. See §1 |
| Expenses + Finance costs (`FinanceCosts`) | otherExpenses | Books' standard chart keeps interest under Other Expenses (59000) |
| Expenses + Interest Paid (`InterestPaid`) | otherExpenses | Same as above |
| Other Expense + Depreciation (`Depreciation`) | operatingExpenses | Books' standard chart treats depreciation and amortization as operating expenses (56200 / 56250) |
| Other Expense + Amortization (`Amortization`) | operatingExpenses | Same as above |

Books' `transfersBetweenAccounts` subtype is for its own transfer ledgers. Never map a QBO account onto it.

## 4. Normal balance (`debitCredit`)

Search the account's **name and detail type** together, case-insensitively:

- **Assets and expenses** are `debit`, unless the text contains `Accumulated` or `Allowance`. Those are contra accounts and are `credit`: accumulated depreciation, amortization and depletion, and allowance for bad debts.
- **Liabilities, equity and revenue** are `credit`, unless the text contains `Refund`, `Discount`, `Draw`, `Distribution`, `Treasury`, `Chargeback`, `Dividends Paid`, `Issuance Cost` or `Returns`. Those are `debit`: discounts and refunds given, owner draws, partner distributions, treasury stock.

Every contra account goes in the plan's review list so the user can confirm it. A wrong side flips the sign of its opening balance.

## 5. Account numbers (`sortCode`)

Books uses 5-digit numbers. The ranges below are Books' standard chart (step 100 between top-level accounts):

| Books `subType` | Range | Books' standard range |
|---|---|---|
| currentAssets | 10000–15999 | 10000–15000 |
| nonCurrentAssets | 16000–18999 | 16000–18000 |
| transfersBetweenAccounts | 19000–19499 | Books' own ledgers only |
| uncategorizedAssets | 19500–19999 | Not in the standard chart; placed at the top of assets |
| currentLiabilities | 20000–26999 | 20000–24990 |
| nonCurrentLiabilities | 27000–29999 | 27000–27900 |
| equity | 30000–38999 | 31000–38000 |
| retainedEarnings | 80000–80999 | Books' own ledgers only (80100–80300) |
| operatingRevenues | 40000–42999 | 41000–42300 |
| otherIncome | 43000–49999 | 43000–43600 |
| costOfGoodsSold | 50000–52999 | 51000–51900 |
| operatingExpenses | 53000–58999 | 53000–56900 |
| otherExpenses | 59000–69999 | 59000–60100 |

**Taken numbers** are every `sortCode` in the live Books chart, plus the numbers Books keeps for its own ledgers even when they're missing: 12000, 19000, 20000, 24150, 24400, 24910, 24920, 24930, 24940, 24950, 24980, 24990, 43600, 53010, 53020, 53040, 53180, 53200, 53201, 53260, 53400, 53540, 53720, 55930, 59900, 80100, 80200, 80300.

Match reused old ledgers (SKILL.md Step 4, rules 4–6) before numbering anything. A QBO number equal to the number of the old ledger it reuses isn't a collision. A number held by an old ledger that will be deleted is taken until that ledger is renamed out of the way (`replace-books-chart.md` §6).

Numbering an account:

1. **QBO number given.** A 4-digit number is multiplied by 10 (1200 → 12000), so the numbering stays recognizable. Ask once whether to keep QBO numbers exactly as they are instead; if the user says keep, don't multiply. A 5-digit number is used as is. If the live Books chart already has user-made ledgers with 4-digit numbers (an earlier import kept QBO's numbers), recommend keeping them, so the chart doesn't end up with two numbering schemes.
2. **Collision.** If that number is taken, try +1 … +9. If those are taken too, number it as a new account (step 3). Either way, list the change in the plan. A non-numeric QBO number is treated as missing.
3. **New top-level account.** The next free slot in its subtype's range, counting up by 100.
4. **Sub-account.** Its parent's number +1, +2, … +9, in QBO order. If those run out, or the account is more than 4 levels deep, number it from its subtype's range like a top-level account.
5. A new number outside its subtype's usual range goes in the review list.

The plan can't go ahead while two accounts share a number, or while a number lands on a Books reserved number.

## 6. Names and parents

- Keep QBO's names. A sub-account takes its full QBO path with `Parent: Child` spacing: QBO `Fixed Assets:Computers` becomes `Fixed Assets: Computers`. It's also created with `parentId` set to its parent.
- A child must have its parent's `type` and `subType`. If the mapped subtypes differ, create the child top-level (keeping the `Parent: Child` name) and note it.
- Names must be unique in Books, **case-insensitively** (`Payroll expenses` clashes with `Payroll Expenses`). Check every planned name against every ledger that will remain before creating anything. A QBO account whose name matches a kept ledger of the same type maps to that ledger, and its sub-accounts are created under it (SKILL.md Step 4, rule 3). Two QBO accounts that end up with the same Books name, or one that clashes with a ledger of a different type, go in the review list. Never rename one on your own.

## 7. Review list (everything the user must look at before Step 7)

Build it from the steps above, and don't show the plan as ready while any **blocking** item is open:

| Flag | Blocking? |
|---|---|
| UNMAPPED account type | Yes |
| DUPLICATE account number | Yes |
| RESERVED number used | Yes |
| Duplicate Books name (case-insensitive) | Yes |
| Bank or card with a balance but no Books ledger yet | Yes, until the account is connected or the user decides |
| Left-out account with a nonzero balance but no Books target | Yes, until the user says create it as an ordinary ledger or where the balance goes |
| Open-invoice customer with no Mercury customer (`open-invoices.md` §2) | No; that invoice's balance goes on the A/R ledger instead |
| Near match to an old Books ledger (SKILL.md Step 4, rule 6) | Yes, until the user picks reuse or create |
| Old ledger with entries but no same-type target (`replace-books-chart.md` §2) | Yes, until the user picks a target |
| Manual entry on an old ledger with no answer to its proposal | Yes, until the user approves, changes or skips it |
| Invoicing or Bill Pay check that needs the user (`invoice-bill-pay-checks.md`) | Not for the plan; blocks the deletes in SKILL.md Step 8 until the user confirms |
| Cash on hand with no Books cash ledger chosen | Yes, until the user picks a ledger or says create |
| Contra account (normal balance reversed) | No; confirm |
| QBO number changed (×10 or moved off a collision) | No; inform |
| Sub-account moved to top level | No; inform |
| New number outside the usual range | No; inform |
| Inactive account carrying a balance | No; inform |
