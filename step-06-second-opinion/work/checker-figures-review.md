# Check of work/bank-summary.md

Checked on 16 December 2026 with the work-checker skill (catch-up run after the upstream update). The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** every amount in `work/bank-summary.md` against `step-04-three-deliverables/work/claude/figures.csv`, and then Harbourline's rows (C001) by age band.
**How the files reached the code:** run in your folder.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-figures.md`](checker-figures.md) | 3 |
| [`work/checker-harbourline.md`](checker-harbourline.md) | 0 |

- [ ] **"10,211.79 in the document doesn't match any figure, total or group total in the checked files"**. Likely because it is one customer's total, which the first report doesn't group by. `checker-harbourline.md`, filtered to `customer_id=C001`: 5 rows, sum 10,211.79.
- [ ] **"5,098.13 …"** and **"3,698.90 …"**. Likely because they are Harbourline's own band totals. `checker-harbourline.md`: 1-30 is 5,098.13 (2 rows) and 31-60 is 3,698.90 (2 rows).

## 2. Claude's review: leads to check yourself

- [ ] **The sentence they come from.** Quote: "Our largest customer balance is **Harbourline Hotels Group, at 10,211.79 (27.7% of the total owed)**" (`work/bank-summary.md`, line 27). Your fact-check rows 12, 15 and 16 (`work/fact-check.md`) already checked these by filter. Check that "largest" still holds; no command compared every customer here.
- [ ] **27.7%** is a percentage, so the code doesn't trace it. Check it in your spreadsheet.

## 3. Not checked

That Harbourline is the largest balance, and the 27.7%.

## 4. Your decisions

- [ ] Log what you found in `work/fact-check.md` or your notes.
