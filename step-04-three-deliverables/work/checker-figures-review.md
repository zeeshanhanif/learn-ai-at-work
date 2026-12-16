# Check of work/claude/figures.csv

Checked on 16 December 2026 with the work-checker skill (catch-up run after the upstream update). The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `work/claude/figures.csv`: the total of `amount_open` by `age_band`, with duplicates checked on `invoice_no`; then every row's days overdue and band worked out again from its due date, as of 2026-11-02.
**How the files reached the code:** run in your folder.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-figures.md`](checker-figures.md) | 0 |
| [`work/checker-ages.md`](checker-ages.md) | 0 |

40 invoices, 36,878.25, no duplicates. Bands: not yet due 24 (18,028.55), 1-30 11 (12,441.91), 31-60 3 (3,908.97), 61-90 1 (1,414.76), disputed 1 (1,084.06). Every age worked out again agrees with the file.

## 2. Claude's review: leads to check yourself

- [ ] **Your deliverables against these totals.** The README's check is that "open now" and each band total in the sheet, memo and slides equal these. Open each copy in `work/claude/` and compare.
- [ ] **It ties to last week's cash.** The README asks that applied plus unallocated equal your Step 03 control total, 31,367.91 (`step-03-first-whole-job/work/checker-payments.md`). This run had no command for it: check the figures in your memo or sheet.

## 3. Not checked

The applied-plus-unallocated tie-out, and the wording of the deliverables.

## 4. Your decisions

- [ ] Log the result in `work/my-checks.md`.
