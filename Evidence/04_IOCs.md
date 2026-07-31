# Indicators of Compromise (IOCs)

## Case Information

| Field | Value |
|-------|-------|
| Case ID | PHISH-001 |
| Investigation Type | Simulated Phishing Email Investigation |
| Analyst | Sahil Sonawane |
| Investigation Date | 31 July 2026 |
| Status | IOC Collection Completed |

---

# Overview

Indicators of Compromise (IOCs) are digital artifacts collected during an investigation that may indicate malicious activity. These indicators can be used by Security Operations Center (SOC) analysts to detect similar attacks, improve email filtering, and support future threat hunting activities.

The following IOCs were identified during the investigation of a simulated phishing email.

---

# IOC 1 – Sender Email Address

| Field | Value |
|-------|-------|
| IOC Type | Email Address |
| Value | securitynoticedemo58@gmail.com |
| Source | Email Header |
| Confidence | Medium |
| Status | Observed |

### Description

The phishing email originated from a personal Gmail account while impersonating an internal IT Support Team.

### Security Significance

Official password reset notifications are normally sent from an organization's corporate email domain. The use of a personal email account is a common phishing indicator.

### Analyst Recommendation

Monitor future emails originating from this address and verify whether similar messages are received by other users.

---

# IOC 2 – Sender Display Name

| Field | Value |
|-------|-------|
| IOC Type | Display Name |
| Value | IT Support Team |
| Source | Email Header |
| Confidence | Medium |
| Status | Observed |

### Description

The email used the display name "IT Support Team", which may increase the likelihood that recipients perceive the message as legitimate.

### Security Significance

Attackers frequently impersonate IT departments because users are more likely to trust security-related notifications.

### Analyst Recommendation

Users should always verify the sender's actual email address instead of relying solely on the display name.

---

# IOC 3 – Subject Line

| Field | Value |
|-------|-------|
| IOC Type | Subject |
| Value | Password Expiration Notice |
| Source | Email Header |
| Confidence | Medium |
| Status | Observed |

### Description

The subject line attempts to create urgency by suggesting immediate action is required.

### Security Significance

Urgency-based subject lines are frequently observed in credential harvesting campaigns.

### Analyst Recommendation

Create email detection rules to identify similar subject patterns for further review.

---

# IOC 4 – Embedded URL

| Field | Value |
|-------|-------|
| IOC Type | URL |
| Value | https://example.com/m365-password-reset |
| Source | Email Body |
| Confidence | Medium |
| Status | Observed |

### Description

The email contains a hyperlink directing the recipient to a password verification page.

### Security Significance

The email contained a hyperlink requesting password verification. Such hyperlinks are commonly used in phishing campaigns to direct recipients to fraudulent login pages.

### Analyst Action

The hyperlink was intentionally not opened during the investigation to preserve evidence and follow safe analysis procedures.

---

# IOC 5 – Social Engineering Technique

| Field | Value |
|-------|-------|
| IOC Type | Attack Technique |
| Value | Urgency / Fear |
| MITRE ATT&CK | T1656 (Phishing) |
| Status | Observed |

### Description

The email attempts to pressure the recipient into immediate action by warning about password expiration and possible account suspension.

### Analyst Observation

The sender email address uses a personal Gmail account rather than an organizational domain.

### Analyst Assessment

This discrepancy increases suspicion because legitimate password reset notifications are typically sent from corporate-managed domains.

### Recommendation

Verify the sender through approved communication channels before taking any action.


Creating urgency is a common social engineering technique designed to reduce critical thinking and increase the likelihood of credential theft.

---

# IOC 6 – Email Delivery Behavior

| Field | Value |
|-------|-------|
| IOC Type | Email Filtering |
| Value | Automatically Classified as Spam |
| Source | Gmail |
| Status | Observed |

### Description

The phishing email was delivered directly to the Spam folder instead of the Inbox.

### Security Significance

The email filtering system detected characteristics commonly associated with phishing emails.

### Possible Contributing Factors

- Newly created sender account
- Low sender reputation
- Urgent subject line
- Presence of a phishing-style hyperlink

---

# IOC Summary

| IOC | Value | Risk |
|------|-------|------|
| Sender Email | securitynoticedemo58@gmail.com | High |
| Display Name | IT Support Team | Medium |
| Subject | Password Expiration Notice | Medium |
| URL | https://example.com/m365-password-reset | High |
| Social Engineering | Urgency / Fear | High |
| Spam Classification | Yes | Informational |

---

# Detection Opportunities

The collected IOCs can be used to:

- Detect similar phishing emails.
- Improve email filtering rules.
- Support threat hunting activities.
- Create custom SIEM detection rules.
- Develop user awareness training.
- Enhance incident response investigations.

---

# Analyst Conclusion

The investigation identified multiple indicators commonly associated with phishing attacks, including sender impersonation, urgency-based social engineering, and a password verification hyperlink. Although this was a controlled phishing simulation, the collected IOCs demonstrate the process used by SOC analysts to identify, document, and assess suspicious email activity. These indicators can be leveraged to strengthen email security controls and improve future phishing detection capabilities.