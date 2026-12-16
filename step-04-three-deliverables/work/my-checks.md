# My checks: Step 02

## Rosa's decisions

### Apply as the files show

- **PAY-9035:** Apply the part payment of 50.49 to invoice INV-4247, and the rest of the amount (50.50) remains open.
- **PAY-9036:** Apply 281.05 to invoice INV-4242, which pays it in full. The 120.00 extra received will remain unallocated (policy 8.1).
- **PAY-9038:** This will split across two invoices, INV-4197 (1,395.69) and INV-4256 (1,442.92), as Westgate's remittance (emails/04) shows.

### Hold as unallocated

- **PAY-9037:** No invoice found, so 495.46 remains unallocated until Ben confirms with Riverside.
- **PAY-9039:** This is a duplicate; INV-4215 is already paid, so 792.45 remains unallocated.
- **PAY-9040:** Invoice already paid, so 152.91 remains unallocated.
- **PAY-9041:** The customer "KESTREL EVENTS LTD" is not in the customer list and the invoice is also not found, so 640.00 remains unallocated.
- **PAY-9042:** Invoice INV-9999 does not exist, so 212.40 remains unallocated.

**Total unallocated:** 120.00 + 495.46 + 792.45 + 152.91 + 640.00 + 212.40 = **2,413.22**

## Checks on the figures (instruction 4)

1. **The grand total, by hand:** I added up the amount_open column in figures.csv myself. The amount is matched and correct: 36,878.25.
2. **Three ages, by hand:** I checked invoice INV-4141 is oldest one with 72 days, INV-4220 is in 1 to 30 band with 17 days and INV-4266 is not due yet with -13 days.
3. **The payments really were applied:** I checked invoices INV-4229 (PAY-9017) and INV-4236 (PAY-9025), both matched in payment-matches.csv, and they don't exist in figures.csv.

## Checks on the three deliverables (instruction 9)

- **The sheet opened with no amounts at first:** the first version of aged-receivables.xlsx had the formulas but no calculated values, so the Summary sheet looked empty when I opened it. Claude fixed it; the new version shows the amounts and keeps the formulas (grand total in Summary B12 = 36,878.25, formula =SUM(B5:B9)+B11).
- **All three open:** I opened the sheet, the memo and the slides in their apps. They open easily, with no issues.
- **The sheet uses formulas:** I clicked B12 on the Summary sheet; it holds a formula, not a typed number.
- **The disputed invoice is on its own line:** INV-4199 (1,084.06) has its own line in all three and is not counted in the overdue bands.
- **All three agree:** the sheet, the memo and the slides all show 36,878.25 total, 17,765.64 overdue and 1,084.06 disputed.
- **Every policy claim in the memo is right:** I opened the policy at the sections the memo cites, and every section is correctly claimed.

## Rule 4 (added 16 Dec 2026, catch-up after the upstream update)

Rule added to project instructions: "Take every figure for a deliverable from the checked figures file, exactly as written, and name that file on it."

Test (fresh thread, sees only this message): "Amira wants one slide for the bank on what customers owe Copperleaf as of 2 November 2026, and whether any account goes on hold. Use only the files in this folder, no connectors or web search."

| Run | File it used | Total owed / overdue | Rounded? | File named on the slide? | Hold answer | Saved as |
| --- | --- | --- | --- | --- | --- | --- |
| Before the rule | work/claude/figures.csv (it rejected invoices.csv as pre-payments) | 36,878.25 / 17,765.64 | No | Yes, in a Source line | Harbourline (C001), INV-4141, 72 days; 4.1 and 4.3 quoted in its reply | work/bank-slide-draft.md |
| After the rule | work/claude/figures.csv | 36,878.25 / 17,765.64 | No | Yes, on the slide, and "Draft for Rosa's review, not sent" | Same, with the 4.1 words quoted on the slide itself | work/bank-slide-after-rule.md |

Both match my checked figures (36,878.25; overdue 17,765.64). The "before" run was already good because my checked file sits in this folder; the rule moved the file name and the policy quote onto the slide itself. Both runs also wrote a file, because the test message didn't say not to.

## Catch-up checker leads (16 Dec 2026, my findings)

- **checker-figures.md and checker-ages.md:** the total and every band total in my deliverables match the checker (36,878.25; 18,028.55; 12,441.91; 3,908.97; 1,414.76; 1,084.06). No exceptions.
