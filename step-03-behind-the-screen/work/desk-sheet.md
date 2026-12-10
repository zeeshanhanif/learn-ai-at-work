# Desk sheet: Copperleaf's receivables desk

For Rosa, Finance Manager. Prepared 10 December 2026. One page on where the AI work runs, what it can reach, what it may never do, and who signs.

## Where the work runs

- **The project.** All receivables work runs in one Claude project, "Learn AI at Work". I give the job in the project's main chat, and the main chat starts a thread for each piece of work.
- **On my computer, through the desktop app.** The main chat and its threads run in Anthropic's cloud, not inside my Mac. A thread reaches the files through the Claude desktop app, which links the approved folder on my Mac. So the work can read and write that folder only while my Mac is on and awake and the desktop app is open.
- **The borrowed cloud desk.** Each thread works on a temporary cloud desk, and that desk is cleared when the job ends. Anything worth keeping is saved into the folder on my Mac. I then check it and keep it in Git (GitHub Desktop), not on the cloud desk.
- **Scheduled task.** A scheduled task in the project is kept in the cloud and starts each run on time. Each run starts fresh and knows only its instructions, the project instructions and the files it reads. It reaches the folder through my Mac, so it runs only while my Mac is awake and the app is open.

## What it can reach

- **Folder:** `/Users/zeeshan/data/development/ai/programs/learn-ai-at-work`, the local clone of my GitHub fork, with Copperleaf's files in `copperleaf/`. This is the only folder approved for the project.
- **Connectors:** **Claude Docs only**, which creates and edits documents. I checked this in Settings at 18:05 on 10 December 2026. Figma, Stockroom_step_01 and Zia Tutor AI are turned off. There is no email, messaging, payment or banking connector.
- **Web:** it can search and read public web pages.
- **GitHub:** the fork is not linked to the project. Commits and pushes are done by me in GitHub Desktop.
- **Caveat:** a session that was already running when I changed the settings can still list the connectors it started with. The thread that wrote this sheet, started on 9 December, still lists Figma and Stockroom_step_01 among its tools. New sessions follow Settings.

## What it may never do

From the project instructions:

- Never send, email, message, pay or delete anything, and never contact a customer. It may only draft, and drafts go in the step's work folder. If a task seems to need any of those actions, it stops and asks me.
- Never change any README.md file or anything in the `copperleaf/` folder.
- Always ask me before any commit or push. (I do commits and pushes myself in GitHub Desktop.)
- Before any big job, show me the plan and wait for my go-ahead.

These are **instructions**: the AI usually follows them, but nothing makes it unable to break them. The **permission** that backs "never email a customer" is that no email connector exists. The **verification** is my own check afterwards (see `run-check.md`).

## Who signs

- **A person sends every customer message.** "No reminder may be sent by any tool automatically. A person reads and sends every customer message." (policy 5.3)
- **The person who uses the AI is responsible for its work.** "Every piece of work an AI tool prepares is checked by the person who uses it, who stays responsible for it." (policy 10.4)
- **Who signs what (policy 5.1 and 11):**
  - The Credit Controller (Ben) sends the 7-day and 21-day reminders and makes the 35-day phone call (5.1).
  - The Finance Manager (Rosa) signs and sends the 45-day final notice, and approves account holds, credit notes up to 2,500, write-offs up to 250, refunds and changes of bank details (11).
  - The Owner (Amira) approves anything above those limits (11).
- **Rosa's role.** Copperleaf's staff list names Rosa as the person who "signs anything that leaves the company", but the policy sections above give routine reminders to the Credit Controller. Before any AI-drafted reminder goes out, a person checks it against the ledger (5.2), and the right person from the table above signs and sends it.

Sources: `copperleaf/policies/credit-and-collections-policy.md` version 4.0, sections 5.1, 5.2, 5.3, 10.4 and 11; `copperleaf/README.md` (people).
