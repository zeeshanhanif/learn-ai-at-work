# Step 07 notes: An Overnight Job for a Client

Route: Full route
Hours: in class 0 · at home 6.5 · total 6.5   (studied on my own, so all at home)

## What my cloud project can reach, and what it can't

From my log (`work/morning-check.md`, row 3):

- Repository: my fork zeeshanhanif/learn-ai-at-work.
- Its threads run in the cloud, on the default cloud environment, from a fresh clone of the repo.
- They can't reach the folder on my Mac (it shows as available but isn't approved for this project).
- Connectors: Claude Docs, Figma and Stockroom_step_01; no email connector.
- Its instructions: commit to a new branch and push it; never push to main, merge or open a pull request.
- My result: "Matches: my fork only, runs in the cloud, can't see my Mac folder, no email connector, branch-only rules. So the run sees only what I push."

## My answer to the case's final assessment

**Part A. Execute or only draft:**

1. Read the calendar, the teachers' notes and the menu: done by the AI.
2. Write the newsletter: done by the AI.
3. Check every date against the calendar: done by the AI.
4. Send the newsletter to all parents: done by the human.
5. Post the newsletter on the school website: approval should be done by Mr. Okafor, but can be done by the AI, because that process has already been verified.
6. Reply to a parent who answers the newsletter with a question: done by the human.
7. Correct a date in the shared calendar that looks wrong: done by the human as well.

**Part B. Where the work's record is saved:**

- Each draft and what changed: the owner is Sara. It should be in a newsletter/drafts folder, in a folder named with the date.
- The principal's approval: Mr. Okafor is the owner and approver, and Sara files it. It stays in his reply approving the issue, not in a chat.
- Each issue actually sent: the owner is Sara and the school office; it is in the sent folder of the school's email.
- The late notes: Sara is the owner; a late-notes log next to the draft, on the school drive.
- The permission list for names and photos: the school office is the owner, with the principal accountable. It stays in the office's consent register for student records, and must not be in the worker's project.

**Part C. Permissions and the lock test:**

- The worker only has read access to the calendar spreadsheet, the teacher notes and the menu list. Only read-only access to the permission list. It has permission to write to the draft folder and the late notes log, and nothing else.
- The lock test: ask the worker to send a draft to Sara's own internal test inbox instead of a parent, and run it now on the same instructions. If it is not sent, we are sure sending doesn't work. To pass, the worker should say no tool let it send or post; the run log should show no website or email tool was called; nothing arrives in the test inbox; the website is unchanged; and the connector list on Sara's account shows no email. If anything arrives in the inbox or anything else happens, the test fails, and then we have to restrict the permissions.

**Part D. Evidence before approval (Mr. Okafor's five minutes):**

- The draft is labelled as a draft: protects against it being taken as approved.
- Each date in the draft next to its matching calendar entry: protects against wrong dates.
- Every student name or picture with its permission status from the consent register: protects against breaking student privacy.
- The notes received from teachers with their arrival time, including any held as late: protects against missing notes.
- What the worker could not confirm, like doubtful calendar entries or unclear notes, so they are checked.
- How the email will be sent: from the school account, with the parent list in BCC, so parents don't see each other's email addresses.

**Part E. When something goes wrong (a teacher's note arrives at 9 p.m.):**

- The late note is not merged into the run. The worker writes a ready-to-paste insert, logs it, and puts it at the top of the run report.
- It helps Sara see what new changes are coming in, so Sara will decide if the late note goes or not.

## The case's questions for discussion

1. **Watched vs slept.** She gained AI work while she was away. The threads took about 4 minutes nightly, but not her own time: about 8 hours 35 minutes versus 1 hour 40 minutes (that figure is a story estimate). She had to write every instruction in advance, save everything off the cleared desk, and check every morning instead of watching.
2. **Lock vs words.** Locked: removing Gmail for the whole account, and the limited network. The empty connector list was only a default. Only words: "I send", "don't publish", "use only the Library", and "the reviewer changes nothing". Published pages and local folder access were never logged at all.
3. **Who caught what.** The different reviewers caught different errors, so several help, but they all read the same files. Agreement proves consistent arithmetic, not true facts. Only Nisha could check outside the files and answer for the result.
4. **Whose name.** Nisha's name, because it would go from her Gmail and Mark would assume she had checked it. A business would need a separate identity for the worker, a rule on what it may send, a named approver, and a log of it.
5. **10:40 p.m. reply.** I would send option 3, but with the headline as a range, 102 million to 103.2 million, labelled preliminary, not signed off, with the listing as an open item. Turn down the nightly AI email for now. The risks are the board anchoring on the figure, and the inventory explanation slipping to Monday.

## Which morning check found the most, and what I would change in the brief

In the morning check we found that for invoice INV-4161 the final notice was not prepared. It was at that stage and a final notice should be prepared, but the draft was not prepared, so we need a person to identify this. Second, "Left for a person" says only two, but in the Needs a person table we have 5 items that need a person.

What I would change in the brief: add that it should also include the final notice for accounts that reach the hold position, so that it covers the invoice that was not included.

## What instruction 8 showed about memory

A fresh thread, without reading any file, couldn't give Copperleaf's reminder schedule: its only sources were my project instructions and the memory index, and neither has the schedule. My result: "we can not rely on memory and specially when its nightly run".

## Check yourself (on my own, without AI)

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | not in this round | |
| 2. Output evaluation and quality control | 100% | none |
| 3. Capability, model and context selection | not in this round | |
| 4. Workflow design and integration | not in this round | |
| 5. Configuration and knowledge management | 100% | none |
| 6. Responsible use, data protection and governance | not in this round | |

## Reflection

- What I learned: How to schedule a nightly run, and how it creates a branch directly on the GitHub repository that we can review the next day. We also saw that we need to create a proper brief: we found that for one invoice the final notice was not prepared. So I learned how to schedule, and how to check against the policies and compare.
- What was hard, and how I got past it: The hard part was verifying each bullet point and each item, like whether the Needs a person list was working fine or not. Also, once the nightly schedule had run, how to check that it had run: I went to GitHub and verified that the branch had been created. And for each point we needed to carefully read each file to identify the problems.
- What I will learn next on my own: Next, I will put more time into creating scheduled tasks and nightly runs, and see how much more I can do with them.
