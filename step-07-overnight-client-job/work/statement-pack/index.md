# Statement pack: overdue accounts on Monday 2 November 2026

Drafts for Rosa (Finance Manager) to check and sign. Nothing has been sent (5.3). All figures from `step-04-three-deliverables/work/claude/figures.csv`, exactly as written; totals are sums of those figures.

## Control totals

| | Count | Total |
| --- | ---: | ---: |
| Open invoices in the checked figures file (in) | 40 | 36878.25 |
| Customers in the pack | 9 | |
| Overdue invoices in the pack | 16 | 18849.70 |
| of which in dispute | 1 | 1084.06 |
| Overdue total less disputed | 15 | 17765.64 |
| Handled: a draft reminder or call note for Rosa to check | 11 | 13381.15 |
| Handled: statement line only, under 7 days overdue | 3 | 2969.73 |
| Left for a person (listed below) | 2 | 2498.82 |

Every overdue invoice has a statement line, and each invoice that has reached a stage (7, 21, 35, 45 days) is named in the draft for its account; one draft per account, at the highest stage reached.

Rows left for a person: INV-4141, 1414.76; INV-4199, 1084.06. Each is listed with its reason under "Needs a person".

## Accounts

| Customer | Balance overdue | Overdue invoices and stage | File |
| --- | ---: | --- | --- |
| Harbourline Hotels Group (C001) | 10211.79 | INV-4141 (1414.76, 72 days): 60: hold (4.1, 5.1)<br>INV-4161 (1115.12, 58 days): 45: final notice (5.1)<br>INV-4193 (2583.78, 38 days): 35: phone call (5.1)<br>INV-4207 (2852.39, 29 days): 21: second reminder (5.1)<br>INV-4238 (2245.74, 5 days): Under 7 days: statement only | [C001-harbourline.md](C001-harbourline.md) |
| Brickyard Bistro (C004) | 1084.06 | INV-4199 (1084.06, 33 days): In dispute: no reminder (6.2) | [C004-brickyard.md](C004-brickyard.md) |
| Morning Tide Coffee (C005) | 202.72 | INV-4237 (202.72, 5 days): Under 7 days: statement only | [C005-morning-tide.md](C005-morning-tide.md) |
| Pocket Espresso Bar (C009) | 339.22 | INV-4196 (210.07, 37 days): 35: phone call (5.1)<br>INV-4206 (129.15, 29 days): 21: second reminder (5.1) | [C009-pocket-espresso.md](C009-pocket-espresso.md) |
| Riverside Deli (C010) | 495.46 | INV-4220 (495.46, 17 days): 7: friendly reminder (5.1) | [C010-riverside.md](C010-riverside.md) |
| Westgate College Catering (C019) | 3978.99 | INV-4224 (3037.99, 15 days): 7: friendly reminder (5.1)<br>INV-4231 (941.00, 9 days): 7: friendly reminder (5.1) | [C019-westgate.md](C019-westgate.md) |
| Maple Court Care Home (C024) | 1487.44 | INV-4221 (1487.44, 16 days): 7: friendly reminder (5.1) | [C024-maple-court.md](C024-maple-court.md) |
| Fig & Honey Patisserie (C025) | 708.88 | INV-4234 (187.61, 8 days): 7: friendly reminder (5.1)<br>INV-4245 (521.27, 2 days): Under 7 days: statement only | [C025-fig-and-honey.md](C025-fig-and-honey.md) |
| Seven Bridges Hostel (C030) | 341.14 | INV-4217 (341.14, 19 days): 7: friendly reminder (5.1) | [C030-seven-bridges.md](C030-seven-bridges.md) |

## Needs a person

| ID | Amount | Reason |
| --- | ---: | --- |
| INV-4141 | 1414.76 | Hold proposal for Harbourline Hotels Group (C001): needs the Finance Manager's approval, and the Owner told the same day because the limit is 25000 (4.3). |
| INV-4199 | 1084.06 | In dispute (Brickyard Bistro, C004): no reminder drafted (6.2). The dispute's log, reason and status are not in my files. |
| INV-4161 | 1115.12 | Harbourline (C001), 58 days overdue, past the 45-day final-notice stage. The brief asks for a draft at the highest stage only (the hold proposal), so no final notice is drafted. Decide whether a final notice, signed by the Finance Manager, should also go (5.1, 11); I can't see whether one was already sent. |
| C001 | 10211.79 | Harbourline's account_status in the customer list is "Active - under review". The policy doesn't say what "under review" means for reminders or a hold, so I didn't act on it. |
| All accounts | 18849.70 (all overdue) | Section 5.2 says reminders are drafted from the approved templates and checked against the ledger before sending. I have neither the templates nor the ledger, so each draft needs moving onto the template and checking for payments, credits or new disputes since 2 November. No reminder history was in my files either, so I can't tell which stages were already sent. |

## Run record

**Finished:** Wednesday 16 December 2026, 18:20 UTC.

**Files read:**

- `step-07-overnight-client-job/work/brief.md` (the brief)
- `step-04-three-deliverables/work/claude/figures.csv` (the checked figures)
- `copperleaf/customers.csv`
- `copperleaf/policies/credit-and-collections-policy.md` (sections 1 to 11 and Appendix B used; Appendix A not applied)

No other file was opened. Files created: `index.md` and the nine customer files in this folder; nothing outside it was changed.

**What I wasn't sure of:**

- "Highest stage reached" for Harbourline (C001) is the 60-day hold, which is an internal proposal, not a letter. So Harbourline has no customer letter in the pack; whether a final notice (45 days, INV-4161) or second reminder should also go is listed under "Needs a person".
- Pocket Espresso Bar (C009) has INV-4206 at the 21-day stage as well as INV-4196 at 35 days. I wrote only the call note (the highest stage) and put both invoices in it, so the 21-day "second reminder with a statement" was not drafted separately.
- The statement shows open invoices only. Appendix B defines a statement as also listing payments and credits, which the checked figures file doesn't hold.
- I assumed "due" on the statement means past its due date (days_overdue 1 or more), so the due and overdue balances are the same figure; no invoice in the file is due exactly on 2 November.
- The friendly reminders say "Our payment terms are 30 days from the invoice date" (2.1); that sentence isn't required by the brief, so delete it if the approved template doesn't use it.
- I had no approved templates, ledger or reminder history (5.2), so I can't tell which reminders were already sent or whether anything was paid after the figures were checked.
