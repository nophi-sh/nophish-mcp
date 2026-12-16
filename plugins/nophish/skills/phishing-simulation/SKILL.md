---
name: phishing-simulation
description: Plan, draft and launch a phishing simulation campaign for the user's own company in their nophi.sh account. Use when the user wants to test employees with a simulated phishing email, start a phishing awareness programme, or send a campaign to a team or department.
---

# Run a phishing simulation with nophi.sh

A phishing simulation sends a realistic but harmless phishing email to the company's own employees. Whoever clicks
sees a debrief page with the clues they missed and can be assigned a short course. The tools below come from the
nophi.sh MCP server bundled with this plugin. The first account tool call asks the user to sign in to nophi.sh and
choose the organisation and the access level ("Read" or "Read and act"). Launching needs "Read and act".

Work through these steps in order, and show the user what you found at each step.

## 1. Check the account

Call `get_account`. Note the organisation name and domain, the plan and subscription status, the trial end date,
the number of collaborators against the plan limit, and this connection's access level. If the trial has ended or
the access is "Read" only, tell the user what to change before going further. Simulations can only go to addresses
on the organisation's verified email domains.

If the user has no nophi.sh account yet, `get_getting_started` explains how to create one (14-day trial, no card).

## 2. Pick who receives it

Call `list_departments`, and `list_collaborators` if the user names people or wants a count per department.

If the people are not in the account yet, ask the user for the list (email, and ideally first name, last name and
department), then call `add_collaborators`. It sends no email. Report the addresses it refused (outside the
verified domains) and anyone left out by the plan limit.

For a first campaign, suggest starting small: one department, or a few volunteers, including the user.

## 3. Make sure the emails arrive

Ask which mail system the company uses and call `get_deliverability_prerequisites` with `mail_provider`
(`microsoft_365`, `google_workspace`, `ovh` or `other`). Summarise the allowlisting steps the admin has to do once.
With Microsoft 365, the advanced delivery settings for phishing simulations matter most: without them Defender can
quarantine the emails or click every link, which shows up as false clicks.

## 4. Choose the scenario

Call `list_account_templates`, filtered by `language` and, if useful, `category` or `difficulty`. Match the scenario
to the audience: invoices and payment changes for finance, payslips and HR forms for everyone, shared documents and
password expiry for office staff, parcel notices for warehouses. Start with an easy or medium difficulty for a first
campaign.

If nothing fits, offer to write one with `create_email_template`. A template needs a subject, an HTML body that uses
`{{phishing_link}}` for the link, a category, and the clues an employee should have spotted (sender, subject, body,
link). Keep it plausible for the company, and never reuse a real email from a real person.

## 5. Create the draft

Call `create_campaign_draft` with a name, the `template_id`, and the `departments` or `collaborators`. Add a
`send_window` so each person gets the email at a random time and colleagues can't warn each other, for example
`{"mode": "days", "days": 3, "start": "09:00", "end": "17:00"}`.

Show the user the result: how many people it reaches, the sender and subject as they will see them, and the console
link to review the draft. Nothing is sent at this stage.

## 6. Launch only on an explicit yes

`launch_campaign` sends real emails that cannot be recalled. Before calling it, restate the campaign name, the number
of recipients, the scenario and the timing, and ask the user to confirm. Call it only after a clear yes in the
conversation. Use `scheduled_at` to send later.

If the launch is refused, explain the code it returns (`email_unverified`, `recipients_not_allowed`, `no_targets`,
a subscription refusal) and what fixes it.

## 7. Follow up

Results build up over a few days. Offer to come back with `get_campaign_results`, or use the
`phishing-results-report` skill of this plugin for a summary the user can share with management.
