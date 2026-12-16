# nophi.sh for Hermes

Run phishing simulations and security awareness training for your company from Hermes.

[nophi.sh](https://nophi.sh/en/ai-agents) sends realistic simulated phishing emails to a company's employees. Whoever
clicks sees the clues they missed and gets a short course. This package connects Hermes to the hosted nophi.sh MCP
server (`https://app.nophi.sh/mcp`, Streamable HTTP). It is configuration only (`plugin.json` + `mcp.json`): no local
code, no local process, no keys in the configuration.

## Install

```sh
hermes plugins install nophish
hermes mcp login nophish
```

`hermes mcp login nophish` opens the nophi.sh sign-in page (OAuth 2.1, authorization code + PKCE S256, dynamic client
registration). You pick one organization and an access level, **Read** or **Read and act**; Hermes stores and refreshes
the token. You can remove the connection at any time in the nophi.sh console, Settings › API access.

The public tools work without signing in.

## Tools

Public, no account (11): `check_email_domain_security` (live DNS check of MX, SPF, DKIM, DMARC, BIMI, MTA-STS and
TLS-RPT), `analyze_email_headers` (flags spoofing signs in pasted raw headers), `list_simulation_templates`,
`get_template_categories`, `list_courses`, `get_pricing`, `get_overview`, `get_security_and_data`,
`get_deliverability_prerequisites`, `compare_fit`, `get_getting_started`.

Account, after sign-in (18): `get_account`, `get_security_score`, `list_departments`, `list_collaborators`,
`add_collaborators`, `list_account_templates`, `create_email_template`, `update_email_template`,
`list_landing_pages`, `create_landing_page`, `update_landing_page`, `create_campaign_draft`, `launch_campaign`,
`list_campaigns`, `get_campaign_results`, `list_account_courses`, `assign_course`, `list_reported_emails`.

## What to know before installing

- Every tool call goes to app.nophi.sh. Account tools read and change data in the nophi.sh organization you signed in
  to: people, departments, templates, landing pages, campaigns, courses and reported emails.
- `launch_campaign` sends simulated phishing emails to your people and `assign_course` sends enrollment emails. Both are
  annotated destructive. Simulation emails only go to addresses on your organization's verified domains, and a
  campaign is always created as a draft first.
- The package marks the server `untrusted`, so Hermes asks before its tool calls run.
- No tool returns a password, token, tracking link or signed URL.
- The tool set is served by the remote server at runtime.

## Pricing

$1 / £1 / €1 per person per month, minimum 10 people. 14-day free trial, no card.

Docs: [nophi.sh/en/ai-agents](https://nophi.sh/en/ai-agents) · [Privacy](https://nophi.sh/en/legal/privacy) ·
contact@nophi.sh
