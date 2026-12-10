# Independent review of the bank summary from ChatGPT

## Findings

- **Quote:** “All amounts are in Copperleaf's local currency.”  
**What’s wrong:** Neither `figures.csv` nor the policy identifies a currency. The statement is plausible, but it isn’t supported by the permitted sources.  
**Confidence:** High.
- accepted: no source says which currency it is, so the line comes out of the summary; Rosa can add the currency before she signs.
- **Quote:** “Harbourline Hotels Group has one invoice past the hold point (more than 60 days overdue), one past the final-notice stage (45 days) and one past the phone-call stage (35 days).”  
**What’s wrong:** The phone-call-stage count is incomplete. Harbourline has **two** invoices past 35 days overdue: one at 58 days and one at 38 days. The final-notice count of one is supported.  
**Confidence:** High.
- checked, not a problem because 58 days are already in final-notice stage
- **Quote:** “| Age of the amount | Invoices | Amount | Share of total |”  
**What’s unclear:** These are invoice counts and amounts grouped by invoice age, so “Age of the amount” is imprecise. The goal also asks for age-band names to match `figures.csv`; the table uses expanded labels instead of the source labels (`1-30`, `31-60`, `61-90`). The age ranges are understandable, but less directly traceable.  
**Confidence:** High.
- Accepted, switch the csv lables plus change the header, to make table easier to trace but keep it hard to read for bank
