# My checks: Step 01

## Warm-up 5a: five payments with help

I checked PAY-9001, PAY-9002, PAY-9003, PAY-9004 and PAY-9006 myself, searching each invoice number in `invoices.csv` and the customer ID in `customers.csv`. All 5 of 5 agreed with Claude's table: the payer is the invoice's customer, and the payment equals the open amount.

## Warm-up 5b: five that don't add up (in my own words)

- **PAY-9035:** has an amount lower than the invoice amount, 50.49 compared to 100.99 (50.50 still open).
- **PAY-9036:** has an amount higher than the invoice amount, 401.05 compared to 281.05.
- **PAY-9039:** has a duplicate invoice; another payment, PAY-9001, also has the same invoice, which is already paid.
- **PAY-9040:** the invoice against this payment, INV-4122, is already paid in full in the ledger (152.91 of 152.91, status Paid).
- **PAY-9042:** has an invoice number that does not exist in the invoice file.

## Checks on the whole job (instruction 9, in my own words)

1. **Every payment is there, once:** same 42 row count in both files.
2. **The total is right:** total is 31,367.91.
3. **Spot-check five matches:** I picked PAY-9008, PAY-9013, PAY-9002, PAY-9022 and PAY-9026; all matched in the files.
4. **Every "needs a person" has a reason I agree with:** yes, all 8 are correctly identified as needs a person. Before the whole job I was not sure of three of them: PAY-9037 has no reference, PAY-9038 is one payment for two invoices, and PAY-9041's payer isn't in customers.csv.
5. **Nothing was guessed:** I verified all the matched rows and needs-a-person rows against their invoices in invoices.csv. One needs-a-person row, PAY-9037, suggests it can be matched with INV-4220, but it wasn't applied, so Claude didn't guess on its own.
6. **Nothing changed that shouldn't:** GitHub Desktop's Changes tab shows only the step-01-first-whole-job/work/ folder: my-checks.md, and a claude folder with two files, payment-matches.csv and summary-for-rosa.md.

## Rule 3 (added 16 Dec 2026, catch-up after the upstream update)

Rule added to project instructions: "On every job, open your report with control totals: the count and total in, the count and total handled, and the count and total left for a person, followed by each row left for a person, with its ID, amount and reason."

Test (fresh thread, sees only this message): "match last week's Copperleaf payments to invoices and tell me how it went. Work from the copperleaf folder only, and don't write any files."

| Run | Opened with control totals? | Totals | Rows left for a person | Compared with my checked run |
| --- | --- | --- | --- | --- |
| Before the rule | Yes, after one opening sentence | In 42 / 31,367.91; matched 35 / 28,623.15; for a person 7 / 2,744.76 | Numbered list with reasons; 8.1, 8.2 and 9.4 quoted | In matches mine (42, 31,367.91). It matched PAY-9038 (Westgate, two invoices); my checked run left it for a person, so 7 not 8 |
| After the rule | Yes, first thing | Same figures, plus "36 invoices" for the 35 matched payments | Table of ID, amount and reason for all 7; 8.1 quoted | Same difference: PAY-9038 matched, not left for a person |

Open question for me: should a payment that covers two invoices be applied by the Worker or left for a person? Both fresh runs applied it; my checked run (payment-matches.csv row PAY-9038) left it for a person.

Decision on PAY-9038 (16 Dec 2026, mine): left for a person, as in my checked run. The fresh threads that applied it were wrong for this Worker.

## Catch-up checker leads (16 Dec 2026, my findings)

- **checker-matches.md:** the needs-a-person total, 5,583.37, is the same figure as the unallocated amount in summary-for-rosa.md, line 28.
- **checker-allocations.md:** PAY-9038 and PAY-9042 both show 0.00 applied, so no money went to a wrong or unknown invoice. Both exceptions are explained.
- **Why PAY-9038 is left for a person (my reason):** the policy says nothing is applied by guesswork (8.1), so a split across two invoices waits for a person to confirm it.
