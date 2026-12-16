# Westgate College Catering (C019): statement and draft

Prepared overnight for Rosa (Finance Manager) to check and sign. Statement date: Monday 2 November 2026.

**Figures from:** `step-04-three-deliverables/work/claude/figures.csv` (the checked figures file), copied exactly as written. Totals are sums of the lines shown.

## Statement of account

To: Accounts team, Westgate College Catering (account C019)

| Invoice | Due date | Amount open | Days overdue | Note |
| --- | --- | ---: | ---: | --- |
| INV-4224 | 2026-10-18 | 3037.99 | 15 | Overdue |
| INV-4231 | 2026-10-24 | 941.00 | 9 | Overdue |
| INV-4266 | 2026-11-15 | 720.54 | -13 | Not yet due |

| | Amount |
| --- | ---: |
| Total balance | 4699.53 |
| Due (past its due date) | 3978.99 |
| Not yet due | 720.54 |
| **Overdue balance** | **3978.99** |

Payments and credits: none are listed, because the checked figures file holds open amounts only.

---

## DRAFT, NOT SENT: friendly reminder email

**Stage:** 7 days, friendly reminder email.

**Policy line followed:** "| 7 | Friendly reminder email | Credit Controller |" (5.1)

To: Accounts team, Westgate College Catering (account C019)  
Subject: Friendly reminder: overdue invoices on account C019

Dear accounts team,

This is a friendly reminder that these invoices are now overdue:

- INV-4224, due 2026-10-18, 3037.99 open, 15 days overdue
- INV-4231, due 2026-10-24, 941.00 open, 9 days overdue

Our payment terms are 30 days from the invoice date. Your statement of account is above. If you have already paid, thank you, and please ignore this reminder. If anything on the statement looks wrong, please let us know so we can look into it.

Kind regards,  
Credit Controller  
Copperleaf Supply

## Fact-check list (before anything goes to the customer)

| # | Figure or policy claim | Exact source | Checked by |
| --- | --- | --- | --- |
| 1 | INV-4224: due 2026-10-18, amount open 3037.99, 15 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4224 | |
| 2 | INV-4231: due 2026-10-24, amount open 941.00, 9 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4231 | |
| 3 | INV-4266: due 2026-11-15, amount open 720.54, -13 days overdue, Not yet due | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4266 | |
| 4 | Total balance 4699.53; due 3978.99; not yet due 720.54 | Sum of the rows above from `step-04-three-deliverables/work/claude/figures.csv` | |
| 5 | Customer name Westgate College Catering, account C019 | `copperleaf/customers.csv`, row C019 | |
| 6 | Stage: friendly reminder at 7 days | `copperleaf/policies/credit-and-collections-policy.md`, 5.1 | |
| 7 | Payment terms are 30 days from the invoice date | `copperleaf/policies/credit-and-collections-policy.md`, 2.1 | |
| 8 | Ledger checked for payments, credits or disputes since 2 November 2026 before sending | Copperleaf's ledger (not available overnight, 5.2) | |
