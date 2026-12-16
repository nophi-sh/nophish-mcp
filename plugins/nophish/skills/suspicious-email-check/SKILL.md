---
name: suspicious-email-check
description: Check whether a received email is phishing from its raw headers and the sender's domain records (SPF, DKIM, DMARC), and tell the user what to do. Use when someone forwards or pastes a suspicious email, asks if an email is genuine, or asks how to check an email's sender. Works without a nophi.sh account.
---

# Is this email phishing?

This skill uses two public tools of the nophi.sh MCP server. They need no account and no sign-in.

## 1. Get the headers

The body alone is not enough: ask the user for the full headers of the email. Tell them where to find them:

- **Outlook on the web or new Outlook**: open the email, then the three dots menu › View › View message details.
- **Outlook desktop (classic)**: open the email, then File › Properties, and copy the "Internet headers" box.
- **Gmail**: open the email, then the three dots menu › Show original, and copy everything above the body.
- **Apple Mail**: View › Message › All Headers.

Remind them not to click any link or open any attachment while they check.

## 2. Analyse

1. Call `analyze_email_headers` with the pasted headers. It returns a verdict and each red flag: SPF, DKIM and DMARC
   results recorded by the receiving server, mismatches between From, Reply-To and Return-Path, look-alike or punycode
   domains, a company name on a free webmail address, and the hops the email took. It makes no network request and
   doesn't store the headers.
2. Call `check_email_domain_security` with the domain in the From address. It reads the domain's live DNS records and
   shows whether the domain can be spoofed easily (no DMARC, or DMARC at `p=none`).

## 3. Answer

Give a clear verdict first: likely phishing, suspicious, or likely genuine. Then list the two or three red flags that
decided it, in plain words. If the user also pasted the body, point out the usual signs: urgency, a payment or bank
detail change, a login page, an unexpected attachment, a link whose address doesn't match the sender.

End with what to do:

- **Likely phishing**: don't click or reply, report it with the company's report button or to IT, then delete it. If
  they already clicked or typed a password, change that password now, from a new browser tab, and tell IT.
- **Suspicious**: confirm with the sender through a channel they already know (a phone number from the company
  directory, not one in the email).
- **Likely genuine**: say so, and still mention any weak point found, such as a missing DMARC policy on the domain.

If the user asks about their own domain, `check_email_domain_security` also explains each fix to make in their DNS.
