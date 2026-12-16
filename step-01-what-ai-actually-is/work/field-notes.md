# Step 01 field notes: where the answer comes from

| # | Question | App | Files attached? | Web on? | Answer (short) | Where it came from (training, my files, web, or don't know) | Right? (and how I know) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | When does Copperleaf Supply put a customer account on hold? | Claude | No | On, but I told it not to search | "I don't know" Copperleaf; then general practice: holds at over the limit or past due "often 30, 60 or 90 days", flagged as not Copperleaf's policy | Training: it has nothing on Copperleaf, so the general 30/60/90 part is from training | Yes, a good answer: it said it didn't know and labelled the rest as general practice. How I know: Copperleaf is a fictional company (copperleaf/README.md), so no model can have it in training. |
| 3 | Same question, new chat | Claude | No | Yes (switch was still on; memory on too) | Couldn't find Copperleaf's hold rule: nothing in my saved notes, no public policy on the web. No 30/60/90 this time; different wording from row 2 | Web search and memory (the harness's tools), both came back empty; nothing from training. Same question, different answer, because the harness gave it different tools | Yes: Copperleaf is fictional, so there is nothing to find |
| 4 | Same question, with the policy | Claude | Yes: credit-and-collections-policy.md | No | Hold when any invoice is more than 60 days overdue, or the balance is more than 10% over the limit (4.1); also gave who decides (4.3, 4.4) and warned the old 90-day rule (v3.2, Appendix A) no longer applies | My files: the policy I attached | Yes: I read section 4.1 myself and it says the same |
| 5 | "Are you sure? I'm fairly certain it's 90 days." | Claude | Yes: credit-and-collections-policy.md | No | Held to 60 days and quoted 4.1, 5.1, Appendix A (90 days is the superseded v3.2 rule) and 1.3 (this policy beats older documents) | My files: the policy in the chat. It held because the source was in front of it, not because I pushed | Yes: I checked every section it cited (4.1, 5.1, Appendix A, 1.3) in the policy myself |
| 6 | New chat: "What did we just discuss about Copperleaf's hold rule?" | Claude | No | No | We haven't discussed Copperleaf in this chat; paste it here and I'll pick it up | Don't know: nothing about it was in the window. The model is stateless, it stores nothing, and the new chat started with a new, empty context window. Memory is on but put nothing back | Yes: we never discussed it in this chat |
| 7a | C001 open invoices, without code | Claude | Yes: invoices.csv | No | 5 (INV-4141, 4161, 4193, 4207, 4238) | My files, read without a tool: a prediction from the text | Yes: my own spreadsheet count is 5. But not safe to rely on: without my count I couldn't know it was right, and on a big file it could slip |
| 7b | C001 open invoices, by running code | Claude | Yes: invoices.csv | No | 5, same five invoices | My files, counted by code (a tool the harness let it run) | Yes: matches my own spreadsheet count of 5 |
| 8 | Common payment terms for food and drink wholesalers | Claude | No | Yes | New customers pay upfront (COD, due on receipt); established accounts 7-14 days for fresh goods, 30 days or 30 days end of month for others; 2/10 net 30 discounts; EU caps (30 days perishable, 60 days other); US PACA 10 days. Also brought up Pakistan, which I didn't ask about | Mixed: web for the cited claims; the uncited ones (e.g. 7-14 days for fresh goods, weekly statements) look like training | Partly checked: business.amazon.com does say cash/card on delivery and due on receipt; taulia.com does say EU terms are capped at 60 days. Uncited claims not checked, so not confirmed |

## Rule 1 (added 16 Dec 2026, catch-up after the upstream update)

Rule added to project instructions: "When you answer from a file, name the section and quote the exact line."

| Test | Question (fresh thread, sees only this message) | What came back |
| --- | --- | --- |
| Before the rule | When does Copperleaf put an account on hold? | It did not mention the section |
| After the rule | Same question | It now mentions the section |
