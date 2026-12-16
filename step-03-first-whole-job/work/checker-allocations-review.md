# Check of work/claude/payment-matches.csv: allocations

Checked on 16 December 2026 with the work-checker skill (catch-up run after the upstream update). The numbers come from the code report below (no AI in it, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `work/claude/payment-matches.csv` against `copperleaf/payments-week-44.csv` and `copperleaf/invoices.csv`, using the `amount_applied` column: no payment used twice or for more than it is, no invoice overpaid, no unknown invoice.
**How the files reached the code:** run in your folder.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-allocations.md`](checker-allocations.md) | 2 |

- [ ] **"INV-4256 INV-4197 isn't in the invoices file"**. Likely because this row (PAY-9038) puts two invoice numbers in one cell, so the code reads them as one unknown number. Check: `work/claude/payment-matches.csv`, row PAY-9038 (line 39): `amount_applied` is 0.00 and `result` is "needs a person", so nothing was applied to it.
- [ ] **"INV-9999 isn't in the invoices file"**. Likely because the customer quoted an invoice that doesn't exist. Check: row PAY-9042 (line 43): `amount_applied` is 0.00 and the reason says "Reference INV-9999 does not exist".

## 2. Claude's review: leads to check yourself

- [ ] **Neither exception moved money.** Both rows apply 0.00, so no payment was applied to an unknown invoice. Policy 8.1: "It is never applied to an invoice by guesswork." Check both rows yourself.
- [ ] **If PAY-9038's split is approved,** the file would need one row for each invoice (INV-4197 1,395.69 and INV-4256 1,442.92) before the code could check it.

## 3. Not checked

Whether the split is approved. That is Rosa's decision, not the code's.

## 4. Your decisions

- [ ] Look into both exceptions and log what you found in `work/my-checks.md`.
