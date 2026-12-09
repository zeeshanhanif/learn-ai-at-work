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
