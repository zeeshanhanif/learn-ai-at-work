# Maple Court Care Home (C024): statement and draft

Prepared overnight for Rosa (Finance Manager) to check and sign. Statement date: Monday 2 November 2026.

**Figures from:** `step-04-three-deliverables/work/claude/figures.csv` (the checked figures file), copied exactly as written. Totals are sums of the lines shown.

## Statement of account

To: Accounts team, Maple Court Care Home (account C024)

| Invoice | Due date | Amount open | Days overdue | Note |
| --- | --- | ---: | ---: | --- |
| INV-4221 | 2026-10-17 | 1487.44 | 16 | Overdue |
| INV-4280 | 2026-11-26 | 930.40 | -24 | Not yet due |

| | Amount |
| --- | ---: |
| Total balance | 2417.84 |
| Due (past its due date) | 1487.44 |
| Not yet due | 930.40 |
| **Overdue balance** | **1487.44** |

Payments and credits: none are listed, because the checked figures file holds open amounts only.

---

## DRAFT, NOT SENT: friendly reminder email

**Stage:** 7 days, friendly reminder email.

**Policy line followed:** "| 7 | Friendly reminder email | Credit Controller |" (5.1)

To: Accounts team, Maple Court Care Home (account C024)  
Subject: Friendly reminder: overdue invoice on account C024

Dear accounts team,

This is a friendly reminder that invoice INV-4221, due on 2026-10-17, is now 16 days overdue, with 1487.44 still open.

Our payment terms are 30 days from the invoice date. Your statement of account is above. If you have already paid, thank you, and please ignore this reminder. If anything on the statement looks wrong, please let us know so we can look into it.

Kind regards,  
Credit Controller  
Copperleaf Supply

## Fact-check list (before anything goes to the customer)

| # | Figure or policy claim | Exact source | Checked by |
| --- | --- | --- | --- |
| 1 | INV-4221: due 2026-10-17, amount open 1487.44, 16 days overdue, 1-30 | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4221 | |
| 2 | INV-4280: due 2026-11-26, amount open 930.40, -24 days overdue, Not yet due | `step-04-three-deliverables/work/claude/figures.csv`, row INV-4280 | |
| 3 | Total balance 2417.84; due 1487.44; not yet due 930.40 | Sum of the rows above from `step-04-three-deliverables/work/claude/figures.csv` | |
| 4 | Customer name Maple Court Care Home, account C024 | `copperleaf/customers.csv`, row C024 | |
| 5 | Stage: friendly reminder at 7 days | `copperleaf/policies/credit-and-collections-policy.md`, 5.1 | |
| 6 | Payment terms are 30 days from the invoice date | `copperleaf/policies/credit-and-collections-policy.md`, 2.1 | |
| 7 | Ledger checked for payments, credits or disputes since 2 November 2026 before sending | Copperleaf's ledger (not available overnight, 5.2) | |
