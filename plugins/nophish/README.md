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
- On first use, you choose the nophi.sh organisation and the access level: "Read" or "Read and act". Only owners and
  admins of the organisation can connect. You can revoke the access at any time in Settings › API access.

## What it sends and where

The plugin runs nothing on your computer. It contains instructions (skills) and the address of the nophi.sh MCP
server. When Claude calls a nophi.sh tool, the request goes to `app.nophi.sh`, operated by NXT Initiative SAS, with
data hosted in France. Account tools read or change data in your nophi.sh organisation, as you ask. Header analysis
works on the text you paste and doesn't store it. The domain check reads public DNS records.

Sending a campaign (`launch_campaign`) and assigning a course (`assign_course`) send real emails to your colleagues.
Both tools are annotated as destructive, so Claude can ask for your confirmation, and the `phishing-simulation` skill
asks before launching.

## Privacy and support

- Privacy policy: [nophi.sh/en/legal/privacy](https://nophi.sh/en/legal/privacy)
- Documentation: [nophi.sh/en/ai-agents](https://nophi.sh/en/ai-agents)
- Support: contact@nophi.sh

## License

MIT, see [LICENSE](LICENSE).
