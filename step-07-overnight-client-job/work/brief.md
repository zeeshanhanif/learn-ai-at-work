# Brief: overnight statement pack (Step 07)

You are doing this job alone, overnight. This brief is everything you know about it. If something you need isn't here or in the files below, don't guess: write it under "Needs a person" in index.md.

## Outcome
For every Copperleaf customer with an invoice past its due date on **Monday 2 November 2026**: a statement of the account and, where policy section 5.1 calls for one, a draft reminder for the highest stage reached, so Rosa (Finance Manager) can check and sign them in the morning.

## Context: read only these files
- step-04-three-deliverables/work/claude/figures.csv: the checked figures. Open invoices, amount_open, days_overdue and age_band. An invoice is overdue when days_overdue is 1 or more. An invoice in dispute shows "Disputed" in age_band. Use every figure exactly as written there; don't work out ages or amounts again, and name this file in every statement.
- copperleaf/customers.csv: customer names, credit_limit and contacts.
- copperleaf/policies/credit-and-collections-policy.md: the rules. Use only sections 1 to 11 and Appendix B. Appendix A is superseded: never apply it.

The reminder schedule (5.1), in days after the due date: 7 friendly reminder email; 21 second reminder, with a statement of the account; 35 phone call to the customer's accounts contact; 45 final notice, signed by the Finance Manager; 60 account placed on hold (section 4).
- Each reminder names its stage and quotes the exact policy line it follows, with the section number.
- Disputed invoices get no reminder (6.2), but appear on the statement marked "in dispute". Other invoices on that account are still chased (6.2).
- An invoice under 7 days overdue gets a statement line but no reminder.
- The 45-day final notice is signed by the Finance Manager (5.1, 11). Leave a signature line for the Finance Manager; don't sign it.
- A hold at 60 days is a proposal: the Credit Controller proposes and the Finance Manager approves (4.3). Where the customer's credit_limit is above 10,000, the proposal says the Owner is told the same day (4.3).
- The 35-day stage is a phone call, not a letter: write a short call note for the Credit Controller instead of a letter.

## Format
- One Markdown file per customer in step-07-overnight-client-job/work/statement-pack/, named <customer_id>-<short-name>.md (for example C001-harbourline.md).
- Each file: the statement first (every open invoice for that customer in figures.csv, with invoice number, due date, amount open and days overdue, then the total balance, due and not yet due, and the overdue balance), then the draft reminder, if any, below it, headed "DRAFT, NOT SENT".
- step-07-overnight-client-job/work/statement-pack/index.md opens with the control totals: the number of customers and of overdue invoices in the pack, and their total, with the disputed amount shown on its own and the total less disputed. Then a table: customer, balance overdue, each overdue invoice and its stage, file name. Then a "Needs a person" section, listing each item with its ID, amount and reason (write "None" if empty).

## Constraints
- Draft only: send nothing and contact nobody (5.3).
- Use only the three files above.
- No contact names, email addresses, phone numbers or bank details in any letter (10.1, 10.2). Address each letter to the customer's accounts team.
- Anything that doesn't fit the policy goes under "Needs a person" in index.md, not guessed.
- Create or change files only inside step-07-overnight-client-job/work/statement-pack/.
