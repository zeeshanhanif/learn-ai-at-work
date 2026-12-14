# Model choices for Copperleaf jobs

**Date:** 14 December 2026. Models and settings change often, so this is what my Claude app showed today.

**My Claude menu today:** Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. Effort: Low, Medium, High, Extra, Max.

| Job | Model and effort in Claude | Why |
| --- | --- | --- |
| Matching payments | Opus 5.5, Medium | A lot of data and many steps |
| Month-end report | Opus 5.5, Medium | Complex: several files and processes |
| Drafting a reminder | Haiku 5.5, Medium or High | Repeated work from an approved template |
| Summarising a customer email | Sonnet 5.5, Medium | Good for summarising and drafting emails |
| A decision note for Amira | Fable 5.2 or Opus 5.5, High | A big decision needs the strongest model |

## Tested

Four runs on 14 December 2026, each in a fresh incognito chat. Haiku 5.5 at Low effort against Opus 5.5 at its default effort.

| Run | Model | Job | Time | Right? | What it left out or got wrong |
| --- | --- | --- | --- | --- | --- |
| A1 | Haiku 5.5, Low | A: count C001's open invoices | Immediate | Yes: 5, the same five invoices as my own count | Couldn't run code, so it read the file. Added a "$" that isn't in Copperleaf's files |
| A2 | Opus 5.5, default | A | Took noticeably longer | Yes: 5 | Couldn't run code either; gave a script for me to run. Said "past due as of today", using the real date |
| B1 | Haiku 5.5, Low | B: Harbourline, what the policy requires | Immediate | Yes: 4.1, 4.3 and 4.4 match the policy | Didn't say outright that chasing continues (not a dispute) or warn about the old 90-day rule |
| B2 | Opus 5.5, default | B | Took noticeably longer | Yes on 4.1, 4.3 and 4.4 | Added "60 not 90" and "chasing continues", but guessed days overdue from the real date (14 December), not Copperleaf's 2 November |

**Note:** code execution is off in incognito chats and can't be turned on there, so Job A compared reading the file, not code.

**What I found:**
- The invoice count is fine with Haiku. It doesn't have much to do, and I can check it.
- Job B needs Opus, because it explicitly said to use 60, not the old 90 days, and that chasing continues because a payment delay isn't a dispute.
- So for my five jobs: Haiku for the simple, checkable, repeated ones (a count, a reminder from the template, an email summary), and Opus for the judgment ones (the month-end report and the decision note for Amira).
- Always picking the strongest model costs money and also takes more time.
- The limit: if the full context or data isn't provided, no model or effort level can do anything about it. Neither run could tell whether Harbourline is past 60 days without the ledger, and Opus guessed anyway.
