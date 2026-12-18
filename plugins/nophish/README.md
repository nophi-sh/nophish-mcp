# nophi.sh plugin for Claude

Run phishing simulations and security awareness training for your company from Claude.

[nophi.sh](https://nophi.sh/en/?utm_source=claude-plugin) sends realistic simulated phishing emails to a company's
employees. Whoever clicks sees the clues they missed and gets a short course. This plugin connects Claude to the
hosted nophi.sh MCP server and adds three skills that walk Claude through the common jobs.

## What it adds

**Connector**: the nophi.sh MCP server at `https://app.nophi.sh/mcp` (Streamable HTTP, OAuth 2.1 sign-in).

**Skills**

| Skill | What it does |
|---|---|
| `phishing-simulation` | Checks the account, adds the people to test, explains the mail allowlisting, picks or writes a scenario, creates a draft campaign, and launches it only after you confirm. |
| `phishing-results-report` | Turns the security score and campaign results into a one-page report for management, with the departments at risk and next steps. |
| `suspicious-email-check` | Reads the headers of a received email and the sender domain's SPF, DKIM and DMARC records, and says whether it looks like phishing and what to do. |

Example requests:

- "Set up a first phishing simulation for our finance team next week."
- "How did our last three phishing campaigns go? Write it up for the board."
- "Is this email genuine?" followed by the pasted headers.

## Install

In Claude Code:

```sh
/plugin marketplace add nophi-sh/nophish-mcp
/plugin install nophish@nophish
```

Then run `/mcp` and sign in to nophi.sh when Claude first calls an account tool.

## Requirements

- The public tools (email header analysis, domain checks, product facts) work without an account.
- The account tools need a nophi.sh account. Plans cost $1 / £1 / €1 per person per month, minimum 10 people, with a
  14-day free trial and no card. Sign up at [app.nophi.sh/register](https://app.nophi.sh/register?source=claude-plugin).

## What the tools can do

On first use, an owner or admin of the nophi.sh organisation signs in and chooses the access level: "Read" or
"Read and act". The access can be revoked at any time in Settings › API access.

| Tools | What they do | What stops them |
|---|---|---|
| Public tools: `analyze_email_headers`, `check_email_domain_security`, product facts and catalogue | Read only. Header analysis works on the text you paste and doesn't store it; the domain check reads public DNS records. | No account needed. |
| Account reads: `get_account`, `get_security_score`, `list_collaborators`, `list_departments`, `list_account_templates`, `list_landing_pages`, `list_campaigns`, `get_campaign_results`, `list_account_courses`, `list_reported_emails`, `get_automation`, `preview_automation`, `get_course`, `list_course_assignments`, `get_assignment_progress`, `list_course_triggers` | Read the organisation's data. Risk comes as totals (company grade, people per risk level, departments); no tool scores or ranks a named person. Per person, the tools return what happened: received, clicked, reported, course progress. | Sign-in by an owner or admin, "Read" access. |
| Account changes that send nothing: `add_collaborators`, `update_collaborator`, `set_collaborators_excluded`, `create_email_template`, `update_email_template`, `create_landing_page`, `update_landing_page`, `create_campaign_draft`, `update_automation` (settings), `create_course`, `update_course`, `add_course_lesson`, `update_course_lesson`, `add_quiz_question`, `update_quiz_question`, `reorder_course`, `create_course_trigger`, `update_course_trigger` | Add or edit people (addresses only on the organisation's verified email domains) or exclude them from simulations, create or edit the organisation's own templates, pages, courses and course rules, create a draft campaign, change the automation settings. The update tools overwrite the previous content and are annotated as destructive. | "Read and act" access. |
| Tools that delete: `delete_course_lesson`, `delete_quiz_question`, `delete_course_trigger` | Remove one lesson or quiz question of the organisation's own courses, or one course rule. Built-in courses can't be changed. | "Read and act" access, annotated as destructive. |
| Tools that send emails: `launch_campaign`, `assign_course`, `remind_course_assignment`, `remind_overdue_assignments`, `update_automation` when it switches the automation on | Send simulated phishing emails, course enrollment emails or training reminders to the organisation's own collaborators; once switched on, the automation sends simulations on its own. Sent emails cannot be recalled. | "Read and act" access, annotated as destructive so Claude can ask for your confirmation, recipients limited to the organisation's verified domains, an owner or admin with a confirmed email address. The `phishing-simulation` skill asks before launching. |

None of the tools deletes people, campaigns or results, takes a payment, changes who has access to the account, or publishes anything publicly.

## The people tested

Simulations go to an organisation's own employees. The organisation is the data controller for their data and tells them beforehand that phishing exercises take place (a step of `get_getting_started`, before the first campaign). Anyone who clicks sees at once a page saying it was a simulation, with the clues they missed.

## What it sends and where

The plugin runs nothing on your computer. It contains instructions (skills) and the address of the nophi.sh MCP
server. When Claude calls a nophi.sh tool, the request goes to `app.nophi.sh`, operated by NXT Initiative SAS.

## Privacy and support

- Privacy policy: [nophi.sh/en/legal/privacy](https://nophi.sh/en/legal/privacy)
- Documentation: [nophi.sh/en/ai-agents](https://nophi.sh/en/ai-agents)
- Support: contact@nophi.sh

## License

MIT, see [LICENSE](LICENSE).
