# Checker report: step-05-behind-the-screen/work/planted.md against step-04-three-deliverables/work/claude/figures.csv

Made by `the work-checker skill (scripts/check.py)` on 2026-12-16 15:03. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** first: `step-05-behind-the-screen/work/planted.md`; second: `step-04-three-deliverables/work/claude/figures.csv` where days_overdue>=7, age_band!=disputed; matched on `Invoice` = `invoice_no`

## Exceptions to look into (4)

- [ ] The totals differ by -129.41
- [ ] The row counts differ: 11 against 12
- [ ] INV-4206 is only in the second file
- [ ] INV-4193: `Amount open` is '2,583.52' in the first file and '2583.78' in the second

## Results

| | First | Second |
| --- | --- | --- |
| Rows | 11 | 12 |
| Total of `Amount open` / `amount_open` | 14,666.50 | 14,795.91 |
| Keys in both | 11 | |

## Files read

Each file's size, line count and fingerprint, so you can confirm the checker read your copy:

- `step-05-behind-the-screen/work/planted.md`: 4,135 bytes, 36 lines, sha256 6accf9da65a5
- `step-04-three-deliverables/work/claude/figures.csv`: 3,192 bytes, 41 lines, sha256 ca24fcbd55bc

Seal (lets `stepcheck` confirm this report is unedited): ea29a9bc9220d684
