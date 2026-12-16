# Brickyard Bistro (C004): statement and draft

Prepared overnight for Rosa (Finance Manager) to check and sign. Statement date: Monday 2 November 2026.

**Figures from:** `step-04-three-deliverables/work/claude/figures.csv` (the checked figures file), copied exactly as written. Totals are sums of the lines shown.

## Statement of account

To: Accounts team, Brickyard Bistro (account C004)

| Invoice | Due date | Amount open | Days overdue | Note |
| --- | --- | ---: | ---: | --- |
| INV-4199 | 2026-09-30 | 1084.06 | 33 | In dispute |
| INV-4283 | 2026-11-27 | 796.19 | -25 | Not yet due |

| | Amount |
| --- | ---: |
| Total balance | 1880.25 |
| Due (past its due date) | 1084.06 |
| Not yet due | 796.19 |
| **Overdue balance** | **1084.06** |
| of which in dispute | 1084.06 |
| Overdue balance less amount in dispute | 0.00 |

Payments and credits: none are listed, because the checked figures file holds open amounts only.

---

## No draft reminder

No reminder is drafted for this account: the overdue invoice is in dispute, and reminders stop for a disputed invoice (6.2). The statement above is the whole of this file.

## Fact-check list (before anything goes to the customer)

| # | Figure or policy claim | Exact source | Checked by |
| --- | --- | --- | --- |
| 1 | INV-4199: due 2026-09-30, amount open 1084.06, 33 days overdue, Disputed | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4199 | |
| 2 | INV-4283: due 2026-11-27, amount open 796.19, -25 days overdue, Not yet due | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4283 | |
| 3 | Total balance 1880.25; due 1084.06; not yet due 796.19 | Sum of the rows above from `step-04-three-deliverables/work/claude/figures.csv` | |
| 4 | In dispute 1084.06; overdue less disputed 0.00 | `step-04-three-deliverables/work/claude/figures.csv`, age_band "Disputed" | |
| 5 | Customer name Brickyard Bistro, account C004 | `copperleaf/customers.csv`, row C004 | |
| 6 | No reminder for a disputed invoice | `copperleaf/policies/credit-and-collections-policy.md`, 6.2 | |
| 7 | Ledger checked for payments, credits or disputes since 2 November 2026 before sending | Copperleaf's ledger (not available overnight, 5.2) | |
