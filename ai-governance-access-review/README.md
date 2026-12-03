# AI Governance Access Review — Personal Project

## What this project is

Every account I use has third-party apps connected to it: tools I signed in with Google, apps I gave permission to read my email, my files, or my calendar, and services I tested once and forgot about. Each one of those connections is access, and access that nobody reviews is how accounts get abused.

Organizations handle this with an access review: inventory who has access, check it against what is actually needed, remove what is not, and write down every decision. This project runs that same process on my own Google account, using AI tools as the working agents and me as the human who makes every final decision.

The point is simple: govern AI and third-party app access the way an organization governs any access. Inventory first. Least privilege second. Documented decisions last.

## The method: three agents, one human

I modeled the workflow as three agents, each with one job:

- **A1 — Discovery.** Takes the list of apps connected to my Google account and turns it into a structured inventory: each app, what it is connected to, the permissions it holds, and a risk flag on anything broad, like read/write/share access or full account access.
- **A2 — Access Reviewer.** Takes the inventory plus a short note on what I actually use each app for, and recommends keep or revoke for each one, with least-privilege reasoning. It recommends only. It does not decide.
- **A3 — Audit Logger.** Takes the decisions I made and writes them into an audit log: app, permissions, decision, my rationale, the date, and whether I verified the change afterwards.

The human role is not a formality. I make every keep/revoke call myself, I click every revoke myself on my own account, and anything the agents are unsure about stays in place until I look at it again.

## Skills demonstrated

- **Identity and access management (IAM):** access inventory, permission scoping, least-privilege review, access removal and verification.
- **GRC:** periodic access review as a control, documented decision-making, audit trail discipline.
- **AI governance:** using AI tools inside a controlled workflow, with defined roles, human approval points, and a rule that the AI works only from the data it is given and invents nothing.
- **Audit documentation:** a log that a third party could read later and reconstruct what was decided, why, and when.

## Tools

- Structured AI prompts as the "agents" (in `agent-prompts.md`). They are written to be tool-neutral, so the same workflow runs in Grok, Claude, or ChatGPT.
- The Google Account third-party access page (myaccount.google.com/permissions) as the data source. That page is the ground truth; the agents only organize and assess what it shows.
- Blank working documents: `inventory-template.md` for the review table and `audit-log-template.md` for the decision log.
- `run-sheet.md` for the step-by-step live run.

## Honest framing

This is a personal project, done on my own accounts, with my own data. It is training and proof of work, not employment experience, and I describe it that way. The agents are structured prompts, not software I built; the value of the project is the governance method around them: a defined process, least-privilege reasoning, human decisions, and an audit trail.

## RESULTS

Completed from the live run of December 2, 2026. The full working records are kept private; the public record for this run is `results-summary-redacted.md` in this folder.

- Date of live run: December 2, 2026
- Apps inventoried: 54 (the account page reports 59 linked apps; roughly 5 entries fell in screenshot gaps and are carried as an open item, not silently dropped)
- Apps flagged high-risk: 2 — Muse (meta.ai), holding full Gmail, Calendar, and Drive access; and ECAL, holding full Google Calendar edit/share/delete access since June 13, 2020
- Decisions: kept 49 / revoked 5 (HAXCAMP, Whop, Shift, labelbox-id-platform.com, Changed: Debt Payoff Manager — all unrecognized by me and all sign-in only)
- Verified after change: yes, completed the same evening — I performed every removal myself and saw Google's confirmation for each as it completed; screenshots captured 2 of the 5 confirmations, and the audit log states that basis plainly instead of dressing the rest up as screenshot evidence
- Notes: Three findings carried the run. First, my early risk scores, assigned by app category before any permission detail was captured, overstated the risk: every finance and money app I checked (Monarch Money, Upstart, Credible, Sendwave, Taptap Send, Changed) held Sign in with Google only, and the scores were corrected in the inventory with the reason recorded. Second, the broadest access in the account belonged to my own AI assistant, and the review treated it like any other access: flagged HIGH, recommended for revocation on least-privilege grounds, and kept only as my documented exception because the job-search work runs on it. Third, I overruled the reviewer twice, on both high-risk items (Muse and ECAL), and both overrules are in the audit log as my decisions, with the reviewer's reasoning preserved next to them. Second-look items: permission detail for Shop and GoDaddy Login was not captured; both were provisionally kept.
