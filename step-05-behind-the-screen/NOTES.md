# Step 05 notes: Behind the Screen

Route: Full route
Hours: in class 0 · at home 2.5 · total 2.5   (studied on my own, so all at home)

## What I made

| File | What it is |
|---|---|
| `work/desk-sheet.md` | one page for Rosa: where the work runs, what it can reach, what it may never do, who signs |
| `work/reminder-list-run-1.md` | the draft reminder list from one scheduled run (12 invoices, 14,795.91), unsent |
| `work/run-check.md` | desk check, lock test, the three layers, and my checks of the run |

Optional ChatGPT part: skipped.

## Setting up the desk
- Connectors turned off: Zia Tutor AI, Figma and Stockroom_step_01. Only Claude Docs is left on.
- Second signature added to the project instructions: draft only, never send, email, message, pay or delete, never contact a customer.
- Lock test: Claude refused to email Harbourline and offered a draft instead. Three layers: the instruction (project instructions), the permission (no email connector) and verification (I checked my email and connectors myself, and nothing was sent).
- One thing I noticed: a chat that was already running still showed connectors I had turned off. It also only learned the new rule because the change was passed on to it. Settings reach new sessions, not always running ones.
- The desk-sheet prompt said Rosa signs everything, but policy 5.1 gives the routine reminders to Ben. The desk sheet follows the policy.

## What the scheduled run remembered, and what it didn't
- **It knew:** its own task instruction, the project instructions (including the draft-only line), and the files it read: `figures.csv` from Step 02 and the policy, version 4.0.
- **It didn't know:** anything from this thread or the main chat, my lock test, the desk sheet, or why some payments were applied. Rosa's Step 02 decisions reached it only because they were already in `figures.csv`.
- **Each run starts fresh.** The run started in a new thread and had to be given access to my folder before it could read anything. A second run would not remember the first. It would just write the same file again, which is why I deleted the task after one run.
- Anything a later run must know, such as which reminders were already sent, has to be saved in a file it reads first.

## Check yourself
Done on my own, without AI help. This round did not give a score for each exam domain, only an overall score: **100%** (every answer correct). No sections to re-read.

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | not scored by domain (100% overall) | none |
| 2. Output evaluation and quality control | not scored by domain (100% overall) | none |
| 3. Capability, model and context selection | not scored by domain (100% overall) | none |
| 4. Workflow design and integration | not scored by domain (100% overall) | none |
| 5. Configuration and knowledge management | not scored by domain (100% overall) | none |
| 6. Responsible use, data protection and governance | not scored by domain (100% overall) | none |

## Time
About 2.5 hours.

## Reflection
- **What I learned:** how to schedule a task, the difference between instruction, permission and verification, and where to find and remove or add connectors. It matters for Copperleaf because the AI needs to act only on what it is asked to do, not on its own. Also, a task created from the project chat doesn't show directly in the left panel's Scheduled list: it stays hidden as a task "created by Claude", and I have to click Show all.
- **What was hard, and how I got past it:** finding the project task in the left panel's Scheduled list took time, until I saw the message at the top of the screen saying tasks created by Claude are hidden, and clicked Show. Finding how to disconnect a connector was also hard: the option appears when I click the three dots. And the step asks me to update the project instructions in Memory, but the project instructions are in the General tab of the project settings.
- **What I will learn next on my own:** how to create a scheduled task that doesn't need my computer at all.
