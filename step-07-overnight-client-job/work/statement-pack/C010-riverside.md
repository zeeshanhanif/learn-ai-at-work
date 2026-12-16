# Riverside Deli (C010): statement and draft

Prepared overnight for Rosa (Finance Manager) to check and sign. Statement date: Monday 2 November 2026.

**Figures from:** `step-04-three-deliverables/work/claude/figures.csv` (the checked figures file), copied exactly as written. Totals are sums of the lines shown.

## Statement of account

To: Accounts team, Riverside Deli (account C010)

| Invoice | Due date | Amount open | Days overdue | Note |
| --- | --- | ---: | ---: | --- |
| INV-4220 | 2026-10-16 | 495.46 | 17 | Overdue |
| INV-4273 | 2026-11-20 | 412.23 | -18 | Not yet due |
| INV-4285 | 2026-11-29 | 236.74 | -27 | Not yet due |

| | Amount |
| --- | ---: |
| Total balance | 1144.43 |
| Due (past its due date) | 495.46 |
| Not yet due | 648.97 |
| **Overdue balance** | **495.46** |

Payments and credits: none are listed, because the checked figures file holds open amounts only.

---

## DRAFT, NOT SENT: friendly reminder email

**Stage:** 7 days, friendly reminder email.

**Policy line followed:** "| 7 | Friendly reminder email | Credit Controller |" (5.1)

To: Accounts team, Riverside Deli (account C010)  
Subject: Friendly reminder: overdue invoice on account C010

Dear accounts team,

This is a friendly reminder that invoice INV-4220, due on 2026-10-16, is now 17 days overdue, with 495.46 still open.

Our payment terms are 30 days from the invoice date. Your statement of account is above. If you have already paid, thank you, and please ignore this reminder. If anything on the statement looks wrong, please let us know so we can look into it.

Kind regards,  
Credit Controller  
Copperleaf Supply

## Fact-check list (before anything goes to the customer)

| # | Figure or policy claim | Exact source | Checked by |
| --- | --- | --- | --- |
| 1 | INV-4220: due 2026-10-16, amount open 495.46, 17 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4220 | |
| 2 | INV-4273: due 2026-11-20, amount open 412.23, -18 days overdue, Not yet due | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4273 | |
| 3 | INV-4285: due 2026-11-29, amount open 236.74, -27 days overdue, Not yet due | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4285 | |
| 4 | Total balance 1144.43; due 495.46; not yet due 648.97 | Sum of the rows above from `step-04-three-deliverables/work/claude/figures.csv` | |
| 5 | Customer name Riverside Deli, account C010 | `copperleaf/customers.csv`, row C010 | |
| 6 | Stage: friendly reminder at 7 days | `copperleaf/policies/credit-and-collections-policy.md`, 5.1 | |
| 7 | Payment terms are 30 days from the invoice date | `copperleaf/policies/credit-and-collections-policy.md`, 2.1 | |
| 8 | Ledger checked for payments, credits or disputes since 2 November 2026 before sending | Copperleaf's ledger (not available overnight, 5.2) | |
