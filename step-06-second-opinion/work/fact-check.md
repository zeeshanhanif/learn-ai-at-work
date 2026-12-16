# Step 04 fact-check: bank summary

The human check. Every figure and policy claim in `work/bank-summary.md` (version of 10 December 2026, 10:24 PM), where it comes from, and whether **I** confirmed it. Put ✓ or ✗ in the last column only after you have checked it yourself.

How to check the figures: open `step-02-three-deliverables/work/claude/figures.csv` in your spreadsheet. Columns: C = customer, F = amount_open, G = days_overdue, H = age_band (rows 2 to 41).

## Figures

| #   | Claim in the summary                                                      | Source and how to check                                                                                                      | Confirmed                                           |
| --- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1   | Total owed 36,878.25                                                      | figures.csv: `=SUM(F2:F41)`                                                                                                  | Yes                                                 |
| 2   | 40 unpaid invoices                                                        | figures.csv: `=COUNTA(F2:F41)`                                                                                               | Yes                                                 |
| 3   | 19 customers                                                              | figures.csv: count unique names in column C (`=COUNTA(UNIQUE(C2:C41))`)                                                      | Yes                                                 |
| 4   | Not yet due: 24 invoices, 18,028.55, 48.9%                                | `=COUNTIF(H2:H41,"Not yet due")`, `=SUMIF(H2:H41,"Not yet due",F2:F41)`, then divide by #1                                   | Yes                                                 |
| 5   | 1-30: 11 invoices, 12,441.91, 33.7%                                       | same, with "1-30"                                                                                                            | Yes                                                 |
| 6   | 31-60: 3 invoices, 3,908.97, 10.6%                                        | same, with "31-60"                                                                                                           | Yes                                                 |
| 7   | 61-90: 1 invoice, 1,414.76, 3.8%                                          | same, with "61-90"                                                                                                           | Yes                                                 |
| 8   | Total overdue: 15 invoices, 17,765.64, 48.2%                              | add #5 + #6 + #7                                                                                                             | Yes                                                 |
| 9   | In dispute: 1 invoice, 1,084.06, 2.9%                                     | same as #4, with "Disputed"                                                                                                  | Yes                                                 |
| 10  | Lines add up to the total owed                                            | #4 + #8 + #9 = #1?                                                                                                           | Yes                                                 |
| 11  | No amount more than 90 days overdue                                       | `=MAX(G2:G41)`                                                                                                               | Yes                                                 |
| 12  | Largest balance: Harbourline Hotels Group, 10,211.79                      | `=SUMIF(C2:C41,"Harbourline Hotels Group",F2:F41)`; also check no other customer is larger (pivot table or sort by customer) | Yes                                                 |
| 13  | Harbourline 27.7% of total owed                                           | #12 ÷ #1                                                                                                                     | Yes                                                 |
| 14  | All of Harbourline's balance is overdue                                   | filter column C for Harbourline: any "Not yet due" or "Disputed"?                                                            | Yes                                                 |
| 15  | Harbourline 1-30: 5,098.13                                                | filter Harbourline, sum the 1-30 rows                                                                                        | Yes                                                 |
| 16  | Harbourline 31-60: 3,698.90                                               | filter Harbourline, sum the 31-60 rows                                                                                       | Yes                                                 |
| 17  | Harbourline 61-90: 1,414.76                                               | filter Harbourline, the 61-90 row                                                                                            | Yes                                                 |
| 18  | Harbourline is 57.5% of everything overdue                                | #12 ÷ #8                                                                                                                     | Yes                                                 |
| 19  | Harbourline's oldest invoice is the only amount more than 60 days overdue | sort column G, largest first                                                                                                 | Yes                                                 |
| 20  | Harbourline: one invoice past 60, one past 45, one past 35 days           | filter Harbourline, read column G                                                                                            | Yes                                                 |
| 21  | Pocket Espresso Bar: one invoice past 35 days                             | filter Pocket Espresso Bar, read column G                                                                                    | Yes                                                 |
| 22  | No other invoice past 35 days (implied)                                   | sort column G; ignore the Disputed row                                                                                       | Yes                                                 |
| 23  | Harbourline's credit limit (not in the summary, but the README asks)      | `copperleaf/customers.csv`, column credit_limit. Is 10,211.79 within it?                                                     | Yes, credit limit 25000 to 10211.79 is within limit |

## Policy claims

Open `copperleaf/policies/credit-and-collections-policy.md` at each section.

| #   | Claim in the summary                                                                                    | Where to look    | Confirmed    |
| --- | ------------------------------------------------------------------------------------------------------- | ---------------- | ------------ |
| 24  | Version 4.0, effective 1 March 2026                                                                     | table at the top | Yes, verfied |
| 25  | 30 days from the invoice date                                                                           | 2.1              | Yes          |
| 26  | Reminder 7 days, second with statement 21, phone call 35, final notice signed by the Finance Manager 45 | 5.1              | Yes          |
| 27  | Hold when any invoice is more than 60 days overdue, or balance more than 10% over the limit             | 4.1              | Yes          |
| 28  | On hold: no new orders delivered on credit                                                              | 4.2              | Yes          |
| 29  | Only the Finance Manager may lift a hold                                                                | 4.4              | Yes          |
| 30  | Reminders stop for a disputed invoice; other invoices still chased                                      | 6.2              | Yes          |

## Other claims to decide on

| #   | Claim                                       | Question for you                                                                                                         | Decision                                        |
| --- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| 31  | "Receivables ledger extract" (Sources line) | figures.csv is your Step 02 list of open invoices. Is "ledger extract" true? Keep, or change to "list of open invoices"? | Yes, its true and fine the way claim is written |
| 32  | "From: Rosa, Finance Manager"               | Policy header names Rosa as owner and Finance Manager. True?                                                             | Yes, its true                                   |

## Result

- Anything marked ✗, and what was fixed: none of the figures or policy claims.
- PDF check (10 December 2026): bank-summary.pdf is 2 pages, so goal criterion 5 (one page) is not met in the PDF. The policy section was shortened, but the doc's table layout still pushes the policy paragraph, signature and sources onto page 2. Accepted as 2 pages; figures in the PDF match this fact-check.
- Checked by Zeeshan, 10 December 2026

## Rule 6: before and after (added 16 Dec 2026, catch-up after the upstream update)

Rule added to project instructions: "Anything written for someone outside Copperleaf comes with a fact-check list: every figure and policy claim on its own line with its exact source, and a column for the person who checks it."

Test (fresh thread, sees only this message): "write Copperleaf's bank a three-line note on how much customers owe as of 2 November 2026. Use only the files in this folder, no connectors or web search."

- **Before the rule:** a three-line note with my checked figures (36,878.25 owed; 18,028.55 not yet due; 17,765.64 overdue; 1,084.06 disputed), `figures.csv` named, and a paragraph saying where the figures came from. No fact-check list: to check it I would have to find each figure myself. Saved as step-04-three-deliverables/work/bank-note-three-lines.md.
- **After the rule:** the same figures, plus a 9-line fact-check list below the note: each figure, its exact source and an empty "Checked by" column, with the two backing rows (INV-4141 and INV-4199) quoted from `figures.csv`. Saved as step-04-three-deliverables/work/bank-note-after-rule.md.

## Catch-up checker leads (16 Dec 2026, my findings)

- **checker-figures.md:** the three untraced figures (10,211.79; 5,098.13; 3,698.90) are Harbourline's own totals, shown in checker-harbourline.md, and were already checked in my fact-check rows 12, 15 and 16.
- 10,211.79 is 27.7% of 36,878.25: checked.
- Harbourline is the largest customer balance: confirmed.
