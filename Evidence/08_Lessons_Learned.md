
# Lessons Learned

## Case Information

| Field | Value |
|-------|-------|
| Case ID | PHISH-001 |
| Investigation Type | Simulated Phishing Email Investigation |
| Analyst | Sahil Sonawane |
| Investigation Date | 31 July 2026 |
| Status | Investigation Closed |

---

# Overview

This document summarizes the key observations, lessons learned, and recommendations identified during the simulated phishing email investigation. Documenting lessons learned helps improve future detection capabilities, analyst procedures, and user awareness.

---

# Key Findings

The investigation identified several characteristics commonly associated with phishing emails:

- The sender used a personal Gmail account while impersonating an internal IT Support Team.
- The display name was intended to appear trustworthy.
- The email used urgency by claiming that the recipient's password would expire.
- A password verification hyperlink was included in the email body.
- Gmail automatically classified the email as Spam before it reached the Inbox.

---

# Lessons Learned

## 1. Verify the Sender

Users should verify the sender's actual email address rather than relying solely on the display name.

---

## 2. Be Cautious of Urgent Requests

Unexpected messages requesting immediate action, especially those involving passwords or account verification, should be treated with caution.

---

## 3. Inspect Hyperlinks Before Clicking

Users should examine hyperlinks carefully and avoid opening suspicious links received through email.

---

## 4. Email Security Controls Are Important

Email filtering solutions can reduce phishing risk by identifying suspicious messages before they reach users.

---

## 5. Structured Documentation Improves Investigations

Maintaining observation notes, metadata, header analysis, IOC documentation, timelines, and evidence inventories helps ensure investigations are organized, repeatable, and easy to review.

---

# Recommendations

Based on this investigation, the following security improvements are recommended:

- Continue user awareness training on phishing attacks.
- Encourage users to report suspicious emails.
- Implement or maintain SPF, DKIM, and DMARC email authentication.
- Develop SIEM detection rules for common phishing indicators.
- Review email gateway filtering policies regularly.

---

# Skills Demonstrated

This investigation demonstrates practical experience in:

- Phishing Email Analysis
- Email Header Analysis
- IOC Identification
- Security Documentation
- Incident Investigation
- Threat Analysis
- Evidence Collection
- SOC Investigation Workflow

---

# Analyst Reflection

This project provided practical experience in documenting and investigating a simulated phishing email using a structured SOC investigation workflow. The investigation emphasized evidence collection, technical analysis, documentation, and reporting while following safe analysis practices by avoiding interaction with suspicious links.