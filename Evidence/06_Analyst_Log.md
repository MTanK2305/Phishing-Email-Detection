# Analyst Investigation Log

## Case Information

| Field | Value |
|-------|-------|
| Case ID | PHISH-001 |
| Investigation Type | Simulated Phishing Email Investigation |
| Analyst | Sahil Sonawane |
| Investigation Date | 31 July 2026 |
| Status | Investigation Completed |

---

# Overview

This analyst log documents the actions performed during the investigation of a simulated phishing email. Maintaining an analyst log provides accountability, supports incident response documentation, and enables other analysts to understand the investigative process.

---

# Investigation Activity Log

| Step | Analyst Action | Outcome |
|------|----------------|---------|
| 1 | Received notification of a suspicious email | Investigation initiated |
| 2 | Verified the email was located in the Gmail Spam folder | Email isolated for analysis |
| 3 | Reviewed the sender email address and display name | Potential impersonation identified |
| 4 | Examined the email subject line | Urgency-based wording observed |
| 5 | Inspected the email body | Password verification request identified |
| 6 | Identified the embedded hyperlink | URL documented without opening the link |
| 7 | Collected email metadata | Metadata recorded for evidence |
| 8 | Reviewed raw email headers | Authentication information analyzed |
| 9 | Identified Indicators of Compromise (IOCs) | IOC list completed |
| 10 | Assessed phishing indicators | Overall phishing risk documented |
| 11 | Completed investigation documentation | Investigation concluded |

---

# Tools Used

| Tool | Purpose |
|------|---------|
| Gmail | Email review |
| Thunderbird | Email analysis |
| Visual Studio Code | Investigation documentation |
| Git | Version control |
| GitHub | Project repository |

---

# Analyst Decisions

- The embedded hyperlink was **not opened** to avoid interacting with potentially malicious content.
- No attachments were present for analysis.
- All findings were documented before concluding the investigation.
- Evidence was preserved throughout the investigation.

---

# Challenges Encountered

- The sender attempted to impersonate an internal IT Support Team.
- The message used urgency to encourage immediate action.
- The email appeared legitimate at first glance because of the trusted display name.

---

# Final Assessment

The investigation followed a structured SOC analysis process that included evidence collection, metadata review, header analysis, IOC identification, and documentation. No interaction occurred with the embedded hyperlink, ensuring that the investigation remained safe while preserving evidence integrity.