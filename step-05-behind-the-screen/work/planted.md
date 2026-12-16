Source: step-02-three-deliverables/work/claude/figures.csv (open invoices, days overdue as of Monday 2 November 2026) and copperleaf/policies/credit-and-collections-policy.md, Version 4.0 (effective 1 March 2026), sections 5 and 6.2.

# Copperleaf Supply: draft payment reminder list, as of Monday 2 November 2026

**DRAFT ONLY.** Nothing has been sent and nobody has been contacted. Under policy 5.2 and 5.3, a person checks each line against the ledger and sends every reminder.

Stage = the highest point on the section 5 schedule (7, 21, 35, 45 or 60 days overdue) that the invoice has reached.

| #   | Invoice  | Customer                         | Due date   | Amount open | Days overdue | Stage reached | Action                                           | Who               |
| --- | -------- | -------------------------------- | ---------- | ----------: | -----------: | ------------- | ------------------------------------------------ | ----------------- |
| 1   | INV-4141 | Harbourline Hotels Group (C001)  | 2026-08-22 | 1,414.76    | 72           | 60 days       | Account placed on hold (section 4)               | Finance Manager   |
| 2   | INV-4161 | Harbourline Hotels Group (C001)  | 2026-09-05 | 1,115.12    | 58           | 45 days       | Final notice, signed by the Finance Manager      | Finance Manager   |
| 3   | INV-4193 | Harbourline Hotels Group (C001)  | 2026-09-25 | 2,583.52    | 38           | 35 days       | Phone call to the customer's accounts contact    | Credit Controller |
| 4   | INV-4196 | Pocket Espresso Bar (C009)       | 2026-09-26 | 210.07      | 37           | 35 days       | Phone call to the customer's accounts contact    | Credit Controller |
| 6   | INV-4207 | Harbourline Hotels Group (C001)  | 2026-10-04 | 2,852.39    | 29           | 21 days       | Second reminder, with a statement of the account | Credit Controller |
| 7   | INV-4217 | Seven Bridges Hostel (C030)      | 2026-10-14 | 341.14      | 19           | 7 days        | Friendly reminder email                          | Credit Controller |
| 8   | INV-4220 | Riverside Deli (C010)            | 2026-10-16 | 495.46      | 17           | 7 days        | Friendly reminder email                          | Credit Controller |
| 9   | INV-4221 | Maple Court Care Home (C024)     | 2026-10-17 | 1,487.44    | 16           | 7 days        | Friendly reminder email                          | Credit Controller |
| 10  | INV-4224 | Westgate College Catering (C019) | 2026-10-18 | 3,037.99    | 15           | 7 days        | Friendly reminder email                          | Credit Controller |
| 11  | INV-4231 | Westgate College Catering (C019) | 2026-10-24 | 941.00      | 9            | 7 days        | Friendly reminder email                          | Credit Controller |
| 12  | INV-4234 | Fig & Honey Patisserie (C025)    | 2026-10-25 | 187.61      | 8            | 7 days        | Friendly reminder email                          | Credit Controller |

12 invoices, total 14,795.91.

## Left out

- **INV-4199, Brickyard Bistro (C004), 1,084.06, 33 days overdue: disputed.** Reminders stop until the dispute is settled (section 6.2).
- **Overdue but under 7 days, so no stage reached yet:** INV-4237 Morning Tide Coffee (5 days), INV-4238 Harbourline Hotels Group (5 days), INV-4245 Fig & Honey Patisserie (2 days).
- **Not yet due:** the 24 invoices with negative days overdue.

## Notes for the person checking

- Harbourline Hotels Group (C001) has five overdue invoices at four different stages. INV-4141 is past 60 days, so under 4.1 the whole account goes on hold: the Credit Controller proposes it and the Finance Manager approves (4.3). Their other invoices are still chased.
- The stage is the highest one reached on 2 November. This list does not show whether earlier stages were actually done; check the chase history before acting.
- figures.csv is the Step 02 working file. Check each invoice against the ledger before any reminder goes out, in case it has since been paid, credited or disputed (5.2).
- The 10-percent-over-limit hold trigger (4.1) needs customers.csv and was not checked here.
