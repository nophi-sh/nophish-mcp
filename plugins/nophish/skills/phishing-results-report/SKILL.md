---
name: phishing-results-report
description: Summarise the company's phishing simulation results and security score from nophi.sh into a short report for management, with the departments at risk and next steps. Use when the user asks how their phishing campaigns went, for a security awareness report, or for figures to present to leadership, an auditor or an insurer.
---

# Phishing results report from nophi.sh

Build a short report the user can share. Use only the figures the tools return, and say when a figure is missing or
the sample is too small. All tools here are read-only, except `assign_course`, which you only call if the user asks.

## 1. Collect the figures

1. `get_security_score`: the A to E grade, the score out of 100, people per risk tier, and the recent click rate.
   If the status is `first_measurement` or `no_data`, say that too few people have been tested for a grade.
2. `list_campaigns` with `status` set to `completed` (and `active` for the running ones if the user wants them).
3. `get_campaign_results` for each campaign in the period, usually the last three. It counts human interactions only:
   clicks from mail scanners and security gateways are already set aside.
4. `list_reported_emails` for the emails employees reported, with the verdict on each.

## 2. Write the report

Keep it to one page, in the user's language, with these parts:

- **Headline**: the grade and score, and the trend if there are several campaigns.
- **Campaigns**: one line each with the date, the scenario, people reached, and the click, password-entry and report
  rates. A report rate that rises matters as much as a click rate that falls.
- **Where the risk is**: departments with the highest click or password-entry rates, compared with the company average.
  Name groups, not individuals, unless the user asks for names.
- **What people missed**: the template clues the clickers didn't spot, in plain words.
- **Training**: who has been assigned a course and how many completed it.
- **Next steps**: two or three concrete actions, such as a refresher course for one department, a harder scenario for
  a department that did well, or the next campaign date.

Explain rates with their counts ("4 of 25 people, 16 %"), because small teams make percentages jump.

## 3. Optional follow-up

If the user wants to train the people who clicked, call `get_campaign_results` with `recipients` set to `clicked` or
`credentials`, propose a course from `list_account_courses`, and ask for confirmation before `assign_course`: each
person receives an enrollment email.
