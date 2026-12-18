<p align="center"><img src="logo.png" width="96" height="96" alt="nophi.sh logo"></p>

# nophi.sh MCP server

Run phishing simulations and security-awareness training from your AI assistant.

[nophi.sh](https://nophi.sh/en/?utm_source=github&utm_medium=readme) sends realistic simulated phishing e-mails to a
company's employees. Whoever clicks sees the clues they missed and gets a short course. This hosted MCP server lets
Claude, ChatGPT, Codex, Cursor or any MCP client work with your nophi.sh account in plain language: check the security
score, read campaign results, prepare and launch a simulation, assign training and review the e-mails your people reported.

| | |
|---|---|
| Endpoint | `https://app.nophi.sh/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 (authorization code + PKCE S256, dynamic client registration). The public tools work without signing in. |
| Scopes | `read`, `write`, `launch` |
| Registry name | `sh.nophi/nophish` |

This repository holds the documentation and client configuration. The server itself is hosted by nophi.sh; there is
nothing to install or run.

## Connect

**Claude** (claude.ai or desktop): Settings › Connectors › Add custom connector, URL `https://app.nophi.sh/mcp`.

**Claude Code**

```sh
claude mcp add --transport http nophish https://app.nophi.sh/mcp
```

**Claude plugin** (the connector plus three skills: run a phishing simulation, report results, check a suspicious
email; see [plugins/nophish](plugins/nophish)):

```sh
/plugin marketplace add nophi-sh/nophish-mcp
/plugin install nophish@nophish
```

**Gemini CLI** (extension with the server and usage notes):

```sh
gemini extensions install https://github.com/nophi-sh/nophish-mcp
```

**Codex CLI**

```sh
codex mcp add nophish --url https://app.nophi.sh/mcp
codex mcp login nophish
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "nophish": { "url": "https://app.nophi.sh/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "nophish": { "type": "http", "url": "https://app.nophi.sh/mcp" } } }
```

The first account tool call opens the nophi.sh sign-in page. You pick one organization and an access level,
**Read** or **Read and act**, and you can remove the connection at any time in Settings › API access.

## Try asking

- "What is our phishing security score, and which department is most at risk?"
- "Who clicked in our last phishing simulation?"
- "Create a draft phishing simulation for the Finance department with an invoice template."
- "Assign a course to everyone who entered their credentials in the last campaign."
- "Show the e-mails people reported this week and the verdict for each."

## Account tools (sign-in)

| Tool | What it does | Access |
|---|---|---|
| `get_account` | The organization you are connected to | Read |
| `get_security_score` | Security grade (A to E), score out of 100 and number of people per risk level | Read |
| `list_departments` | Departments of the organization | Read |
| `list_collaborators` | People of the organization, with what they received, clicked and reported | Read |
| `add_collaborators` | Adds people | Read and act |
| `list_account_templates` | Simulation templates available to the organization | Read |
| `create_campaign_draft` | Creates a draft campaign; nothing is sent | Read and act |
| `launch_campaign` | Launches a draft after your confirmation; sends simulation e-mails to your people | Read and act |
| `list_campaigns` | Campaigns and their status | Read |
| `get_campaign_results` | Opened, clicked, credentials entered and reported, per campaign and per person | Read |
| `list_account_courses` | Courses and assignments | Read |
| `assign_course` | Assigns a course; people receive an enrollment e-mail | Read and act |
| `list_reported_emails` | E-mails reported by employees, with nophi.sh's verdict | Read |
| `create_email_template`, `update_email_template` | Your own simulation e-mails, with the clues shown after a click | Read and act |
| `list_landing_pages`, `create_landing_page`, `update_landing_page` | Pages shown after a click | Read / Read and act |
| `get_automation`, `preview_automation`, `update_automation` | Automatic campaigns: settings and how many people the next run reaches; once switched on, it sends simulation e-mails on its own | Read / Read and act |
| `get_course`, `create_course`, `update_course`, `add_course_lesson`, `update_course_lesson`, `delete_course_lesson`, `add_quiz_question`, `update_quiz_question`, `delete_quiz_question`, `reorder_course` | Your own training courses; the delete tools remove one lesson or quiz question of your own courses | Read / Read and act |
| `list_course_assignments`, `get_assignment_progress` | Who finished a course, who is overdue | Read |
| `remind_course_assignment`, `remind_overdue_assignments` | Sends training reminder e-mails | Read and act |
| `list_course_triggers`, `create_course_trigger`, `update_course_trigger`, `delete_course_trigger` | Rules that assign a course after a mistake in a simulation | Read / Read and act |
| `update_collaborator`, `set_collaborators_excluded` | Edits a person, or excludes people from simulations and training | Read and act |

## Public tools (no sign-in)

| Tool | What it does |
|---|---|
| `check_email_domain_security` | Live DNS check of a domain's MX, SPF, DKIM, DMARC, BIMI, MTA-STS and TLS-RPT, with each finding's severity and fix |
| `analyze_email_headers` | Reads pasted raw e-mail headers and flags spoofing signs; the headers are never stored |
| `get_overview`, `list_simulation_templates`, `get_template_categories`, `list_courses`, `get_pricing`, `get_security_and_data`, `get_deliverability_prerequisites`, `compare_fit`, `get_getting_started` | Facts about nophi.sh, its catalogue and setup |

## Safety

- The people tested are told. Simulations go to an organization's own employees. The organization is the data controller for their data and tells them beforehand that phishing exercises take place (a step of `get_getting_started`, before the first campaign). Anyone who clicks sees at once a page saying it was a simulation, with the clues they missed.
- No tool scores or ranks a named person. Risk comes as totals: the company's grade, the number of people per risk level, results per department. Per person, the tools return what happened: received, clicked, reported, course progress.
- Simulation e-mails only go to addresses on your organization's verified domains.
- A campaign is always created as a draft; sending it is a separate tool (`launch_campaign`), annotated as destructive so the client can ask for confirmation.
- No tool returns a password, token, tracking link or signed URL.
- Access tokens last one hour; refresh tokens rotate and can be revoked from the nophi.sh console.

## About nophi.sh

- $1 / £1 / €1 per person per month, minimum 10 people, billed monthly, no commitment.
- 14-day free trial, no card needed: [start here](https://nophi.sh/en/?utm_source=github&utm_medium=readme).
- Also available: a REST API with API keys, Microsoft 365 / Entra ID sync and CSV import.

More: [AI agents and MCP](https://nophi.sh/en/ai-agents?utm_source=github&utm_medium=readme) ·
[Pricing](https://nophi.sh/en/pricing?utm_source=github&utm_medium=readme) ·
[Support](https://nophi.sh/en/support) · [Privacy](https://nophi.sh/en/legal/privacy) · [Terms](https://nophi.sh/en/legal/terms)
