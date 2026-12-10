# Step 04: review rounds

## Round 1

Reviewer: independent Claude thread (did not write the draft). Reviewed `bank-summary.md` against `goal.md`, with every figure checked against `step-02-three-deliverables/work/claude/figures.csv` and every policy claim against `copperleaf/policies/credit-and-collections-policy.md` (version 4.0). Date: 10 December 2026.

### Figure check

Every figure in the summary matches figures.csv. Recomputed from the 40 rows:

| Figure in the summary | Recomputed | Match |
| --- | --- | --- |
| Total owed 36,878.25, 40 invoices, 19 customers | 36,878.25, 40, 19 | Yes |
| Not yet due 24 / 18,028.55 / 48.9% | 24 / 18,028.55 / 48.89% | Yes |
| 1 to 30 days 11 / 12,441.91 / 33.7% | 11 / 12,441.91 / 33.74% | Yes |
| 31 to 60 days 3 / 3,908.97 / 10.6% | 3 / 3,908.97 / 10.60% | Yes |
| 61 to 90 days 1 / 1,414.76 / 3.8% | 1 / 1,414.76 / 3.84% | Yes |
| Total overdue 15 / 17,765.64 / 48.2% | 15 / 17,765.64 / 48.17% | Yes |
| In dispute 1 / 1,084.06 / 2.9% | 1 / 1,084.06 / 2.94% | Yes |
| Harbourline 10,211.79, 27.7% of total | 10,211.79, 27.69% (next largest: The Lantern Room 6,484.91) | Yes |
| Harbourline bands 5,098.13 / 3,698.90 / 1,414.76 | 5,098.13 / 3,698.90 / 1,414.76 | Yes |
| Harbourline 57.5% of overdue | 57.48% | Yes |
| No amount over 90 days | Oldest is 72 days | Yes |

The bands add to the total owed to the cent (17,765.64 + 1,084.06 + 18,028.55 = 36,878.25). Harbourline has no disputed or not-yet-due invoice, so "All of it is overdue" is right. Policy claims checked: 30 days (2.1), the 7/21/35/45 schedule (5.1), the hold at more than 60 days or more than 10% over the limit (4.1), no new orders on credit (4.2), only the Finance Manager lifts a hold (4.4), reminders stop for a disputed invoice (6.2), effective 1 March 2026 (policy header). All correct, and nothing from the superseded Appendix A.

### Grades

| Criterion | Grade |
| --- | --- |
| 1. Total owed and overdue, by age band | 3 |
| 2. Largest single exposure | 3 |
| 3. What the policy does about late accounts | 2 |
| 4. True to the sources | 2 |
| 5. Clear to a bank on one page | 2 |

Every criterion is at least 2, so by goal.md the summary is ready, but three criteria have room to reach 3.

**1. Total owed and overdue, by age band: 3 (exceeds).**
Earned by the table (every band in figures.csv, a share column, disputed and not-yet-due on their own lines, totals that add up) and by: *"The disputed invoice is shown on its own line and not counted as overdue, because our policy pauses collection of an invoice while a dispute is settled."* Small point: the policy pauses *reminders* (6.2), not "collection" in general, and this sentence gives no section number.

**2. Largest single exposure: 3 (exceeds).**
Earned by: *"Our largest customer balance is Harbourline Hotels Group, at 10,211.79 (27.7% of the total owed). All of it is overdue: 5,098.13 is 1 to 30 days overdue, 3,698.90 is 31 to 60 days overdue, and 1,414.76 is 61 to 90 days overdue."* It names the customer by balance (not by largest invoice), splits it by band and gives its share of the ledger. It could say in words that Harbourline has no disputed amount, since the goal asks for any disputed amount to be shown, but "All of it is overdue" covers it.

**3. What the policy does about late accounts: 2 (meets).**
Meets: all four rules are right, with section numbers (2.1, 5.1, 4.1 and 4.2, 4.4, 6.2). Held back from 3 by the one line linking policy to figures: *"Harbourline Hotels Group's invoice at 61 to 90 days overdue means its account meets the policy's condition for a hold."* It is correct and claims no action, but it is the only stage named. The figures also show invoices past the 45-day final-notice stage (Harbourline's 58-day invoice) and the 35-day phone-call stage (its 38-day invoice, and Pocket Espresso Bar's 37-day invoice). And the summary is silent on the second hold test (more than 10% over the limit), which can't be checked from figures.csv because it has no credit limits. A bank could read the page as saying Harbourline is the only account at hold stage, which these sources can't show.

**4. True to the sources: 2 (meets).**
Every figure traces to figures.csv to the cent, and every rule to the policy; the Sources line names both files. Held back from 3 by: *"To: Copperleaf Supply's bank, for the overdraft renewal"*. "Overdraft renewal" is in neither source (it comes from the step's brief), so a fact-checker using only the two named files can't trace it. Rounding is consistent (cents for amounts, one decimal for shares) and band names map clearly to figures.csv.

**5. Clear to a bank on one page: 2 (meets).**
Meets: one page, formal, dates written out, no customer IDs or invoice numbers, "overdue" defined, addressed to the bank with a signature line for Rosa. The opening line gives the whole position at once: *"On 2 November 2026, Copperleaf's customers owed 36,878.25 across 40 unpaid invoices from 19 customers."* Held back from 3 by: *"Sources: step-02-three-deliverables/work/claude/figures.csv; copperleaf/policies/credit-and-collections-policy.md (version 4.0)."* Those are internal folder paths a banker would have to ask about. The amounts also carry no currency and the signature line has no date; a bank will ask about both.

### The three changes that would most improve it

1. **Finish the policy link (criterion 3).** Add one or two sentences saying which stages the overdue balances have already reached (Harbourline past the hold, final-notice and phone-call stages; Pocket Espresso Bar past the phone-call stage), without saying any reminder or hold was actually carried out. Add that the credit-limit test (more than 10% over the limit) is not covered here because these figures don't include limits, so the bank doesn't read Harbourline as the only possible hold.
2. **Make the Sources line readable to a bank (criteria 4 and 5).** Name the files in plain words, for example "Copperleaf's receivables ledger extract as of 2 November 2026 (figures.csv) and its Credit and Collections Policy, version 4.0", instead of folder paths.
3. **Remove or source anything not in the two files, and close the reader's questions (criteria 4 and 5).** Drop "for the overdraft renewal" (or say Rosa confirms it), say the amounts are in Copperleaf's local currency, add a date next to the signature, and change "pauses collection" to "pauses reminders (section 6.2)".

## Round 2

Reviewer: the same independent Claude thread. Re-read `bank-summary.md` as saved at 15:05 UTC on 10 December 2026 and graded it fresh against `goal.md`. The summary was not edited by the reviewer.

### What changed since Round 1

- "for the overdraft renewal" removed from the To line.
- "All amounts are in Copperleaf's local currency." added to the opening paragraph.
- "pauses collection" changed to "pauses reminders on a disputed invoice until the dispute is settled (section 6.2)".
- A new paragraph links policy stages to the figures and says the credit-limit test isn't covered.
- A date line added next to the signature.
- The Sources line now names the files in plain words instead of folder paths.

### Figure check

The table, the opening paragraph and the Harbourline paragraph are unchanged, and every figure in them still matches figures.csv to the cent (see the Round 1 table). New claims checked against figures.csv and policy section 5.1:

| New claim | figures.csv | Correct |
| --- | --- | --- |
| Harbourline: one invoice past the hold point (more than 60 days) | 72 days overdue | Yes |
| Harbourline: one past the final-notice stage (45 days) | 58 days overdue | Yes |
| Harbourline: one past the phone-call stage (35 days) | 38 days overdue | Yes |
| Pocket Espresso Bar: one past the phone-call stage | 37 days overdue | Yes |
| No other invoice is past 35 days (implied) | Next oldest overdue is 29 days; the 33-day invoice is disputed | Yes |

### Grades

| Criterion | Round 1 | Round 2 |
| --- | --- | --- |
| 1. Total owed and overdue, by age band | 3 | 3 |
| 2. Largest single exposure | 3 | 3 |
| 3. What the policy does about late accounts | 2 | 3 |
| 4. True to the sources | 2 | 3 |
| 5. Clear to a bank on one page | 2 | 3 |

Every criterion is now 3.

**1. Total owed and overdue, by age band: 3 (exceeds).** No change to the table. The explanation is now exact and cites the section: *"The disputed invoice is shown on its own line and not counted as overdue, because our policy pauses reminders on a disputed invoice until the dispute is settled (section 6.2)."*

**2. Largest single exposure: 3 (exceeds).** Unchanged: *"Our largest customer balance is Harbourline Hotels Group, at 10,211.79 (27.7% of the total owed). All of it is overdue: …"*

**3. What the policy does about late accounts: 3 (exceeds).** Earned by: *"Measured against this schedule, Harbourline Hotels Group has one invoice past the hold point (more than 60 days overdue), one past the final-notice stage (45 days) and one past the phone-call stage (35 days). … This shows the stage each invoice has reached under the policy, not which reminders or holds have been carried out. The second hold test, a balance more than 10% over the credit limit, is not covered here, because these figures do not include credit limits."* It links the policy to the figures, claims no action the files don't show, and is honest about the test it can't run.

**4. True to the sources: 3 (exceeds).** The overdraft claim is gone, and every figure and rule traces to the two named files. Amounts are rounded to the cent and shares to one decimal everywhere. Small note: *"All amounts are in Copperleaf's local currency"* traces to `copperleaf/README.md` (line 60), not to the two named sources. It's harmless and a bank needs it, so it doesn't cost the grade.

**5. Clear to a bank on one page: 3 (exceeds).** Earned by the plain-words Sources line (*"Copperleaf's receivables ledger extract as of 2 November 2026 (figures.csv), and its Credit and Collections Policy, version 4.0"*), the currency line, and *"Date: ______________"* beside the signature. The opening two lines still give the whole position, and the heading, table and short paragraphs make every number easy to find.

### Small changes that could still help (none needed for the grade)

1. **Watch the length.** The new policy paragraph makes the page fuller. Print or preview it once to make sure it still fits on one page with the signature.
2. **Describe figures.csv accurately.** "Receivables ledger extract" is a fair plain-words name, but figures.csv was prepared in Step 02 from the invoice and payment files, not exported from a ledger. "Copperleaf's list of open invoices as of 2 November 2026" would be exactly true.
3. **Say where the currency line comes from, or leave it to Rosa.** It's the one sentence a fact-checker can't trace to the two named sources.
