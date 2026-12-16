# Check of work/claude/payment-matches.csv

Checked on 16 December 2026 with the work-checker skill (catch-up run after the upstream update). The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** the week's payments file (`copperleaf/payments-week-44.csv`) for your control totals, then `work/claude/payment-matches.csv` against them, totalled by `result`, with duplicates checked on `payment_id`.
**How the files reached the code:** run in your folder.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-payments.md`](checker-payments.md) | 0 |
| [`work/checker-matches.md`](checker-matches.md) | 0 |

Control totals from `checker-payments.md`: 42 payments, 31,367.91, 42 distinct `payment_id` values. `checker-matches.md` has the same 42 rows and 31,367.91: matched 34 (25,784.54), needs a person 8 (5,583.37).

## 2. Claude's review: leads to check yourself

- [ ] **Totals by result against your summary.** Your summary for Rosa says unallocated money is 5,583.37 before her decisions. Quote: "unallocated money falls from 5,583.37" (`work/claude/summary-for-rosa.md`, line 28). Check that this is the same figure as the needs-a-person total above.
- [ ] **PAY-9038 (Westgate, one payment for two invoices).** Your run left it for a person. Two fresh threads on 16 December applied it instead (see the Rule 3 section of `work/my-checks.md`). Policy 8.1: "A payment that is more than the invoice, or that we cannot match to an invoice, is recorded in the unallocated payments account. It is never applied to an invoice by guesswork." Check: is a split that the remittance email confirms "guesswork"?

## 3. Not checked

Whether each "needs a person" reason is the right reason. That needs the policy and your judgement, not code.

## 4. Your decisions

- [ ] Log the control totals and PAY-9038 in `work/my-checks.md` (type `Log:` in your Step 03 thread).
