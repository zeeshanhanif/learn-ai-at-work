# Check of work/reminder-list-run-1.md

Checked on 16 December 2026 with the work-checker skill (catch-up run after the upstream update). The numbers come from the code report below (no AI in it, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `work/reminder-list-run-1.md` against your checked `step-04-three-deliverables/work/claude/figures.csv`, keeping only rows with `days_overdue` of 7 or more that aren't disputed, matched on invoice number and amount open.
**How the files reached the code:** run in your folder.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-run-1.md`](checker-run-1.md) | 0 |

12 invoices in both, 14,795.91 in both, every key in both.

## 2. Claude's review: leads to check yourself

- [ ] **The planted test hasn't been run yet.** The new README tests the tool before you trust it: copy the list as `work/planted.md`, change one amount by a few cents, delete one row, then ask for `work/checker-test.md`. Until then, this report is untested.
- [ ] **Stages are not compared here.** The code matched amounts, not the "Stage reached" column. Your `work/run-check.md` holds your stage checks.

## 3. Not checked

Each invoice's stage and action against policy 5.1.

## 4. Your decisions

- [ ] Do the planted test, then log both results.
