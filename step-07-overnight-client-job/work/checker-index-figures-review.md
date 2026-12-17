# Check of statement-pack/index.md (morning check, move 1)

Checked on 16 December 2026 with the work-checker skill. The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `statement-pack/index.md` against `step-04-three-deliverables/work/claude/figures.csv`, keeping only rows with `days_overdue>=1`, as of 2 November 2026.
**How the files reached the code:** run in your folder, on branch `claude/project-thread-jy4tvv` (commit bc7f35a). `selftest` passed first.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`checker-index-figures.md`](checker-index-figures.md) (`figures`: where each amount in the index comes from) | 6 |
| [`checker-totals.md`](checker-totals.md) (`total` of figures.csv, `days_overdue>=1`, by customer) | 0 |
| [`checker-not-yet-due.md`](checker-not-yet-due.md) (`total` of figures.csv, `days_overdue<=0`, by customer) | 0 |

The six exceptions in `checker-index-figures.md`, in the code's words, with the likely cause:

- [ ] **"10211.79 in the document doesn't match any figure, total or group total in the checked files"**, and the same for **339.22**, **3978.99** and **708.88**. Likely because these are the "Balance overdue" of Harbourline, Pocket Espresso, Westgate and Fig & Honey, which are per-customer sums the `figures` command doesn't group by. Check: `checker-totals.md`'s "By `customer`" table lists Harbourline Hotels Group 10,211.79, Pocket Espresso Bar 339.22, Westgate College Catering 3,978.99 and Fig & Honey Patisserie 708.88. Put the two side by side yourself.
- [ ] **"13381.15 in the document doesn't match any figure, total or group total in the checked files"** and **"2969.73 …"**. These are the index's "Handled: a draft reminder or call note" and "Handled: statement line only, under 7 days overdue" totals, which group invoices by what the run did, not by a column of figures.csv. No command covers them: add them in your spreadsheet from the invoices the index lists for each.

## 2. Claude's review: leads to check yourself

- [ ] **Invoice-by-invoice compare couldn't run.** The index has no table with one invoice per row: it puts several invoices in one cell, e.g. "INV-4141 (1414.76, 72 days): 60: hold (4.1, 5.1)<br>INV-4161 (1115.12, 58 days): …" (`statement-pack/index.md`, Accounts table, Harbourline row). So `compare` on invoice number and amount wasn't possible. `checker-index-figures.md` places each invoice amount as "a value in the `amount_open` column" one by one, but matching numbers to invoice numbers is for you. (Your rule 3 and the brief asked for a table; consider asking for one row per invoice next time.)
- [ ] **The counts.** The index says "Customers in the pack | 9" and "Overdue invoices in the pack | 16 | 18849.70" (`index.md`, Control totals). `checker-totals.md` says "Rows that pass the filters | 16" and "Sum of `amount_open` | 18,849.70", and its customer table has 9 rows. The branch added 9 customer files. Compare these yourself, and compare the count with anything else you've checked before.
- [ ] **The not-yet-due wording.** Your brief asks for "the total balance, due and not yet due". The statements do list not-yet-due invoices (e.g. "| INV-4283 | 2026-11-27 | 796.19 | -25 | Not yet due |" in `C004-brickyard.md`), but the run record says "I assumed 'due' on the statement means past its due date … so the due and overdue balances are the same figure" (`index.md`, What I wasn't sure of). Check whether that sentence matches what the statements show. `checker-not-yet-due.md` gives the not-yet-due total for each customer to compare against each statement's "Not yet due" line.
- [ ] **Stages the run chose not to draft.** "INV-4161 … past the 45-day final-notice stage. The brief asks for a draft at the highest stage only (the hold proposal), so no final notice is drafted" (`index.md`, Needs a person), and "Pocket Espresso Bar (C009) has INV-4206 at the 21-day stage as well as INV-4196 at 35 days. I wrote only the call note" (`index.md`, What I wasn't sure of). Both follow your brief's words "a draft reminder for the highest stage reached". Decide whether that's what you want; it may be your answer to NOTES question 3.
- [ ] **"Left for a person" vs "Needs a person".** The control totals say "Left for a person (listed below) | 2 | 2498.82", but the "Needs a person" table has 5 rows (INV-4141, INV-4199, INV-4161, C001, All accounts). Check which of the five your rule 3's "count and total left for a person" should include.

## 3. Not checked

- Each invoice's stage (that's move 2, against your step 05 list).
- The edges, Harbourline against Step 00, who signs, and personal details (moves 3 to 6).
- The two "Handled" totals (13381.15, 2969.73): no command; your spreadsheet.

## 4. Your decisions

- [ ] Whether the four customer balances match `checker-totals.md`: `Log:` it on row "7. Move 1".
- [ ] Whether 9 statements is the right number.
- [ ] Whether to ask for a fix (name the file and the exact problem), or accept, for each lead above.
