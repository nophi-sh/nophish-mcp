# nophi.sh

The `nophish` MCP server connects you to nophi.sh, which runs phishing simulations and short security awareness
training for the user's own company.

- Public tools work without an account: `analyze_email_headers` (is a received email phishing?),
  `check_email_domain_security` (a domain's SPF, DKIM and DMARC), and product facts (`get_overview`, `get_pricing`,
  `compare_fit`, `get_getting_started`, the template and course catalogues).
- Account tools act on one nophi.sh organisation. The first call opens a sign-in, where an owner or admin chooses the
  organisation and the access level ("Read" or "Read and act").

When the user wants to run a phishing simulation:

1. `get_account`, then `list_departments` or `list_collaborators` to choose who receives it. `add_collaborators`
   adds people and sends no email.
2. `get_deliverability_prerequisites` with the company's mail system, so the emails aren't quarantined.
3. `list_account_templates` to pick a scenario that fits the audience, or `create_email_template`.
4. `create_campaign_draft`, ideally with a `send_window` so people get the email at different times. Show the user
   the number of recipients, the sender and the subject.
5. `launch_campaign` sends real emails that cannot be recalled. Restate what will be sent and to how many people,
   and call it only after the user confirms. The same applies to `assign_course`, which emails each person.

For results, use `get_security_score`, `list_campaigns` and `get_campaign_results` (human interactions only), and
give rates with their counts.

Documentation: https://nophi.sh/en/ai-agents · Support: contact@nophi.sh
