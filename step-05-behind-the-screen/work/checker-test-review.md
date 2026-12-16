# Check of work/planted.md (the planted test)

Checked on 16 December 2026 with the work-checker skill (catch-up run after the upstream update). The numbers come from the code report below (no AI in it, saved unedited). Claude was not told what was planted.

**What I checked:** `work/planted.md` against `step-04-three-deliverables/work/claude/figures.csv`, keeping only rows with `days_overdue` of 7 or more that aren't disputed, matched on invoice number and amount open (the same comparison as `checker-run-1.md`).
**How the files reached the code:** run in your folder.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-test.md`](checker-test.md) | 4 |

- [ ] **"The totals differ by -129.41"** and **"The row counts differ: 11 against 12"**. These follow from the two below.
- [ ] **"INV-4206 is only in the second file"**. A row missing from planted.md.
- [ ] **"INV-4193: `Amount open` is '2,583.52' in the first file and '2583.78' in the second"**. A changed amount.

## 2. Claude's review: leads to check yourself

- [ ] **Are these your two planted mistakes?** Only you know what you changed. If both are here, and `checker-run-1.md` (0 exceptions) showed nothing else, the tool caught what you planted and nothing more.

## 4. Your decisions

- [ ] Confirm both planted mistakes were found, and log it.
