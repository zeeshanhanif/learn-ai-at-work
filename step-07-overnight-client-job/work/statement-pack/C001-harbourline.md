# Harbourline Hotels Group (C001): statement and draft

Prepared overnight for Rosa (Finance Manager) to check and sign. Statement date: Monday 2 November 2026.

**Figures from:** `step-04-three-deliverables/work/claude/figures.csv` (the checked figures file), copied exactly as written. Totals are sums of the lines shown.

## Statement of account

To: Accounts team, Harbourline Hotels Group (account C001)

| Invoice | Due date | Amount open | Days overdue | Note |
| --- | --- | ---: | ---: | --- |
| INV-4141 | 2026-08-22 | 1414.76 | 72 | Overdue |
| INV-4161 | 2026-09-05 | 1115.12 | 58 | Overdue |
| INV-4193 | 2026-09-25 | 2583.78 | 38 | Overdue |
| INV-4207 | 2026-10-04 | 2852.39 | 29 | Overdue |
| INV-4238 | 2026-10-28 | 2245.74 | 5 | Overdue |

| | Amount |
| --- | ---: |
| Total balance | 10211.79 |
| Due (past its due date) | 10211.79 |
| Not yet due | 0.00 |
| **Overdue balance** | **10211.79** |

Payments and credits: none are listed, because the checked figures file holds open amounts only.

---

## DRAFT, NOT SENT: hold proposal (internal, not for the customer)

**Stage:** 60 days, account placed on hold.

**Policy line followed:** "| 60 | Account placed on hold (section 4) | Finance Manager |" (5.1), with "An account is placed **on hold** when either: any invoice is more than **60 days overdue**, or the balance is more than **10 percent over** the credit limit." (4.1) and "The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day." (4.3)

From: Credit Controller  
To: Finance Manager (for approval)  
Account: Harbourline Hotels Group (C001)

I propose that this account is placed on hold. INV-4141 (1414.76) is 72 days overdue, which is more than 60 days overdue (4.1). While on hold, no new orders are delivered on credit (4.2).

Other overdue invoices on the account: INV-4161 (1115.12, 58 days; 45: final notice (5.1)); INV-4193 (2583.78, 38 days; 35: phone call (5.1)); INV-4207 (2852.39, 29 days; 21: second reminder (5.1)); INV-4238 (2245.74, 5 days; Under 7 days: statement only). Overdue balance 10211.79 of a total balance of 10211.79.

The credit limit is 25000 (from `copperleaf/customers.csv`), which is above 10,000, so **the Owner is told the same day** the hold is approved (4.3).

Only the Finance Manager may lift the hold, once the cause in 4.1 is cleared or a written payment plan is agreed (4.4).

Proposed by: Credit Controller ____________________  Date: ________

Approved by: Finance Manager ____________________  Date: ________

Owner told on (same day): ________

## Fact-check list (before anything goes to the customer)

| # | Figure or policy claim | Exact source | Checked by |
| --- | --- | --- | --- |
| 1 | INV-4141: due 2026-08-22, amount open 1414.76, 72 days overdue, 61-90 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4141 | |
| 2 | INV-4161: due 2026-09-05, amount open 1115.12, 58 days overdue, 31-60 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4161 | |
| 3 | INV-4193: due 2026-09-25, amount open 2583.78, 38 days overdue, 31-60 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4193 | |
| 4 | INV-4207: due 2026-10-04, amount open 2852.39, 29 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4207 | |
| 5 | INV-4238: due 2026-10-28, amount open 2245.74, 5 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4238 | |
| 6 | Total balance 10211.79; due 10211.79; not yet due 0.00 | Sum of the rows above from `step-04-three-deliverables/work/claude/figures.csv` | |
| 7 | Customer name Harbourline Hotels Group, account C001 | `copperleaf/customers.csv`, row C001 | |
| 8 | Credit limit 25000, above 10,000 | `copperleaf/customers.csv`, row C001; `copperleaf/policies/credit-and-collections-policy.md`, 4.3 | |
| 9 | Hold when an invoice is more than 60 days overdue; proposer, approver, Owner told | `copperleaf/policies/credit-and-collections-policy.md`, 4.1, 4.3, 11 | |
| 10 | Ledger checked for payments, credits or disputes since 2 November 2026 before sending | Copperleaf's ledger (not available overnight, 5.2) | |
