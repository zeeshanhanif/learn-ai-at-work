# Note to Copperleaf's bank: what customers owe, as of 2 November 2026

As of Monday 2 November 2026, Copperleaf Supply's customers owe 36,878.25 across 40 open invoices from 19 customers.
Of that, 17,765.64 (15 invoices) is overdue and 18,028.55 (24 invoices) is not yet due; the oldest overdue invoice is 1,414.76 at 72 days.
The remaining 1,084.06 (1 invoice) is under dispute and is included in the 36,878.25.

*Figures from the checked figures file `step-04-three-deliverables/work/claude/figures.csv` (sums of its `amount_open` column). Draft only, not sent: needs the accountable person's sign-off before it goes to the bank.*

## Fact-check list

| # | Claim in the note | Exact source | Checked by |
|---|---|---|---|
| 1 | Date: 2 November 2026 | figures.csv: `days_overdue` worked out as of 2026-11-02 (step 04 README, instruction "Save step-04-three-deliverables/work/claude/figures.csv: every invoice still open on Monday 2 November 2026") | |
| 2 | Total owed 36,878.25 | figures.csv: sum of `amount_open`, all 40 rows | |
| 3 | 40 open invoices | figures.csv: 40 data rows, 0 duplicate `invoice_no` | |
| 4 | 19 customers | figures.csv: 19 distinct `customer_id` | |
| 5 | Overdue 17,765.64 (15 invoices) | figures.csv: `age_band` 1-30 (11 rows, 12,441.91) + 31-60 (3 rows, 3,908.97) + 61-90 (1 row, 1,414.76) | |
| 6 | Not yet due 18,028.55 (24 invoices) | figures.csv: `age_band` = Not yet due, 24 rows | |
| 7 | Oldest overdue 1,414.76 at 72 days | figures.csv row `INV-4141,C001,Harbourline Hotels Group,2026-07-23,2026-08-22,1414.76,72,61-90` | |
| 8 | Disputed 1,084.06 (1 invoice), included in total | figures.csv row `INV-4199,C004,Brickyard Bistro,2026-08-31,2026-09-30,1084.06,33,Disputed` | |
| 9 | 17,765.64 + 18,028.55 + 1,084.06 = 36,878.25 | Arithmetic on rows 5, 6 and 8 | |

No policy claims are made in the note.
