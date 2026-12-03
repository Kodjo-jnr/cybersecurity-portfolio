# Run Sheet — Live Access Review (One Sitting, ~45–60 Minutes)

Everything you need is in this folder: `agent-prompts.md`, `inventory-template.md`, `audit-log-template.md`. You need your Google account signed in and one AI chat open (Grok, Claude, or ChatGPT).

## Before you start — safety rules

- **Check before revoking anything your job search depends on: job boards and applicant portals you sign in to with Google, your email, and LinkedIn-connected services. If a connection might be how you get into an account you need, keep it and note it for a second look.**
- **When unsure, keep the access and write "second look" in the inventory notes. A kept access can be revoked next review; a revoked access you actually needed is a locked door at the worst moment.**
- **Never grant new access to any app for the sake of this project. The review only removes or keeps; it never adds.**
- **Every revoke click is yours, on your own account. The AI agents recommend and record; they never decide and never act.**

## The run

**Step 1 — Pull the source list (5 min)**
Open myaccount.google.com/permissions while signed in to your Google account. This page lists every third-party app with access, and what each one can do. Copy the full list: app names and the permissions shown for each.

**Step 2 — Run A1, Discovery (10 min)**
Open `agent-prompts.md`, paste the A1 prompt into the AI chat with your copied list in the marked space. Check the output table against the permissions page: every app on the page should be in the table, and no app should be in the table that is not on the page. Fill in `inventory-template.md` from the table, including the risk levels and the HIGH flags.

**Step 3 — Add your usage notes (5–10 min)**
Go down the inventory and write one line per app on what you actually use it for. Honest answers include "use it weekly," "signed in once to test it," and "do not recognize this." The unrecognized ones matter most; look at them carefully before Step 4.

**Step 4 — Run A2, Access Reviewer (10 min)**
Paste the A2 prompt with the inventory and your usage notes. Read every recommendation and its reasoning. Agree or disagree; the recommendation is advice, not an instruction. Mark your decision for each app in the inventory's Decision column.

**Step 5 — Make the changes yourself (10 min)**
Back on myaccount.google.com/permissions, work through your revoke decisions one at a time and remove access for each. Go slowly. If anything on the page looks different from the inventory (an app you do not remember deciding on), stop on that one, keep it, and note it.

**Step 6 — Run A3, Audit Logger (5 min)**
Paste the A3 prompt with your decisions and a one-line reason for each. Copy the output into `audit-log-template.md`. Where you disagreed with A2, your rationale should say so in a few words; that is exactly what an audit log is for.

**Step 7 — Verify (5 min)**
Refresh myaccount.google.com/permissions. Confirm every revoked app is gone and every kept app is still there. Update the "Verified after change?" column in the audit log to Y for each entry you confirmed, and fill in the summary line.

**Step 8 — Close out (2 min)**
Fill in the RESULTS section of `README.md` with the real numbers from this run: date, apps inventoried, apps flagged high-risk, kept/revoked counts, verification done. Only numbers from this run; if something was left for a second look, say so in the notes.

## After the run

- Anything marked "second look" goes on the list for the next review.
- A reasonable rhythm is to repeat this review every few months, and right after any period of heavy app testing or new sign-ins.
