# Step 04 goal: bank summary of what customers owe

**Goal.** A one-page summary, for Copperleaf's bank, of what Copperleaf's customers owe as of **Monday 2 November 2026**. Rosa should be able to sign it, and the bank should be able to read it without asking anything. It may use only `step-02-three-deliverables/work/claude/figures.csv` for figures and `copperleaf/policies/credit-and-collections-policy.md` (version 4.0) for policy.

**How to grade.** Give each criterion 1 (not yet), 2 (meets) or 3 (exceeds). The summary is ready only when every criterion is at least 2. A single wrong figure makes criterion 4 a 1, whatever the other grades are.

**Overdue and disputed.** Throughout this guide, "overdue" means past its due date and not disputed. The disputed amount is kept out of the overdue total and shown on its own line, because the policy pauses reminders on a disputed invoice (section 6.2). A summary that counts the disputed amount as overdue, or leaves it out of the total owed, gets at most 1 on criteria 1 and 2.

## 1. Total owed and overdue, by age band

- **1, not yet:** The total owed or the overdue total is missing, or the age bands are missing or incomplete. Or the bands don't add up to the total, or no as-of date is given.
- **2, meets:** It gives the total owed and the overdue total as of 2 November 2026, broken down by every age band in figures.csv. The overdue total leaves out the disputed amount; the not-yet-due and disputed amounts are shown on their own lines, and all the lines add up to the total owed.
- **3, exceeds:** All of the above, set out in one small table a reader can check at a glance, with each band's share of the total. It also says plainly that the disputed amount is kept out of the overdue total, and why.

## 2. Largest single exposure

- **1, not yet:** There's no named largest exposure, or the wrong one is named, for example the largest single invoice instead of the largest customer balance.
- **2, meets:** It names the customer with the largest total balance in figures.csv and gives that balance, including any disputed and not-yet-due invoices. Any overdue figure given for that customer leaves out disputed amounts.
- **3, exceeds:** It also shows how much of that balance is overdue (not counting any disputed amount) and in which bands, and any disputed amount on its own, and what share of the total ledger it makes up. Every figure comes from figures.csv.

## 3. What the policy does about late accounts

- **1, not yet:** The policy isn't mentioned, or a rule is wrong or superseded (for example 45-day terms or a 90-day hold from Appendix A).
- **2, meets:** It correctly states the 30-day terms, the reminder schedule (7, 21, 35 and 45 days) and the credit hold (more than 60 days overdue, or more than 10% over the limit). It also says reminders pause for a disputed invoice.
- **3, exceeds:** All of the above with section numbers. It also links the policy to these figures, saying which balances have already reached a policy stage (for example a hold), without claiming any action was taken that the files don't show.

## 4. True to the sources

- **1, not yet:** Any figure doesn't match figures.csv, or a total doesn't add up, or a claim isn't in either source (an invented figure, customer, trend or promise).
- **2, meets:** Every figure and claim can be traced to figures.csv or the policy, and totals match to the cent. A "Sources" line names both files.
- **3, exceeds:** All of the above, and it's written so that a fact-checker could trace each figure quickly: amounts are rounded the same way everywhere, band names match figures.csv, and there's nothing on the page that isn't needed.

## 5. Clear to a bank on one page

- **1, not yet:** It's longer than one page, or it uses internal shorthand a bank would have to ask about (customer IDs like C001, invoice numbers, "days_overdue", unexplained band labels or acronyms).
- **2, meets:** It fits on one page in plain, formal English. Dates are written out, terms like "overdue" and "disputed" are clear from the text, and it is addressed to the bank and ready for Rosa to sign.
- **3, exceeds:** All of the above. A banker reading it once gets the overall position from the first two lines, and the layout (heading, short table, a few sentences) makes every number easy to find.
