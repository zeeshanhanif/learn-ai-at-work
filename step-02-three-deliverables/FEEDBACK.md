# Feedback for Step 02: Three Deliverables

Suggested changes for the bootcamp author, from a learner working through this step. Started 9 December 2026.

## 1. Instruction 4 and Check it, "Three ages, by hand"

- **Type:** Unclear
- **What we noticed:** Instruction 4 only says "Do the first three checks in Check it now", so the how is all in one line of Check it: "Work out each one's days overdue yourself from its due date to 2 November 2026, and check its band." A beginner isn't told how to count days between two dates, where the due dates are (the due date column in `figures.csv`), or where the band edges fall (is day 30 in 1 to 30? is an invoice due on 2 November "not yet due"?). We only understood it after walking through a worked example.
- **Suggested change:** Add a short worked example under the check, with made-up dates so it gives nothing away. For example: *"An invoice due on 15 October 2026 is 18 days overdue on 2 November (16 days left in October plus 2 in November), so it's in the 1 to 30 band. One due on 10 November isn't due yet."* Then state the band edges in one line (0 or fewer days: not yet due; 1 to 30; 31 to 60; 61 to 90; over 90), and give an easy way to count, such as typing both dates in a spreadsheet and subtracting one from the other. Also say to write the three results in `work/my-checks.md`.
- **Also:** Say plainly that days overdue are counted from the **due date** to the **report date, 2 November 2026**, not from the invoice date and not to today's date. With four dates in play, learners mix them up.
- **Status:** Open

## 2. Instruction 3, Rosa's decisions

- **Type:** Unclear
- **What we noticed:** The figures prompt follows the learner's own notes under "Rosa's decisions" exactly, so a slip there carries into all three deliverables. Our first draft left out that 281.05 of PAY-9036 is applied, which would have left INV-4242 open.
- **Suggested change:** Ask learners to write one line per payment (amount applied, which invoice, what is left unallocated), add up the unallocated amounts themselves, and compare that with the total Claude reports before going on.
- **Status:** Open

## 3. Instruction 6, the memo prompt

- **Type:** Unclear
- **What we noticed:** "The accounts with any invoice more than 30 days overdue" doesn't say whether the disputed INV-4199 counts. It is 33 days past its due date (30 September) on 2 November, but instruction 3 keeps disputed invoices out of the bands.
- **Suggested change:** Add one clause, for example "(leave out disputed invoices, which the memo should mention separately)", or whichever rule is intended.
- **Status:** Open

## 4. Instruction 7, the slides prompt

- **Type:** Wording
- **What we noticed:** "Every number must come from figures.csv" can't hold on slide 5, which needs the policy's 60-day hold trigger and facts from the emails.
- **Suggested change:** "Every figure must come from figures.csv; any policy rule or email fact must name its source."
- **Status:** Open

## 5. Instruction 8, opening the files

- **Type:** Add
- **What we noticed:** Our first sheet opened with its formulas in place but showed no amounts.
- **Suggested change:** Add to instruction 8, or to Check it: "Check that the totals show numbers, not blanks or errors. If they don't, tell Claude what you see."
- **Status:** Open
