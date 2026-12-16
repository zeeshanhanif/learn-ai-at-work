# Fig & Honey Patisserie (C025): statement and draft

Prepared overnight for Rosa (Finance Manager) to check and sign. Statement date: Monday 2 November 2026.

**Figures from:** `step-04-three-deliverables/work/claude/figures.csv` (the checked figures file), copied exactly as written. Totals are sums of the lines shown.

## Statement of account

To: Accounts team, Fig & Honey Patisserie (account C025)

| Invoice | Due date | Amount open | Days overdue | Note |
| --- | --- | ---: | ---: | --- |
| INV-4234 | 2026-10-25 | 187.61 | 8 | Overdue |
| INV-4245 | 2026-10-31 | 521.27 | 2 | Overdue |
| INV-4278 | 2026-11-25 | 607.15 | -23 | Not yet due |

| | Amount |
| --- | ---: |
| Total balance | 1316.03 |
| Due (past its due date) | 708.88 |
| Not yet due | 607.15 |
| **Overdue balance** | **708.88** |

Payments and credits: none are listed, because the checked figures file holds open amounts only.

---

## DRAFT, NOT SENT: friendly reminder email

**Stage:** 7 days, friendly reminder email.

**Policy line followed:** "| 7 | Friendly reminder email | Credit Controller |" (5.1)

To: Accounts team, Fig & Honey Patisserie (account C025)  
Subject: Friendly reminder: overdue invoice on account C025

Dear accounts team,

This is a friendly reminder that invoice INV-4234, due on 2026-10-25, is now 8 days overdue, with 187.61 still open.

Our payment terms are 30 days from the invoice date. Your statement of account is above. If you have already paid, thank you, and please ignore this reminder. If anything on the statement looks wrong, please let us know so we can look into it.

Kind regards,  
Credit Controller  
Copperleaf Supply

## Fact-check list (before anything goes to the customer)

| # | Figure or policy claim | Exact source | Checked by |
| --- | --- | --- | --- |
| 1 | INV-4234: due 2026-10-25, amount open 187.61, 8 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4234 | |
| 2 | INV-4245: due 2026-10-31, amount open 521.27, 2 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4245 | |
| 3 | INV-4278: due 2026-11-25, amount open 607.15, -23 days overdue, Not yet due | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4278 | |
| 4 | Total balance 1316.03; due 708.88; not yet due 607.15 | Sum of the rows above from `step-04-three-deliverables/work/claude/figures.csv` | |
| 5 | Customer name Fig & Honey Patisserie, account C025 | `copperleaf/customers.csv`, row C025 | |
| 6 | Stage: friendly reminder at 7 days | `copperleaf/policies/credit-and-collections-policy.md`, 5.1 | |
| 7 | Payment terms are 30 days from the invoice date | `copperleaf/policies/credit-and-collections-policy.md`, 2.1 | |
| 8 | Ledger checked for payments, credits or disputes since 2 November 2026 before sending | Copperleaf's ledger (not available overnight, 5.2) | |
