# Phishing Email Incident Report

## Executive Summary

A simulated phishing email investigation was conducted to analyze a suspicious email that attempted to impersonate an internal IT Support Team. The investigation focused on identifying phishing characteristics, collecting evidence, documenting Indicators of Compromise (IOCs), and following a structured Security Operations Center (SOC) investigation workflow.

The investigation confirmed multiple phishing indicators, including sender impersonation, urgency-based messaging, and a password verification hyperlink. No interaction occurred with the embedded hyperlink during the investigation.

---

# Case Information

| Field | Value |
|-------|-------|
| Case ID | PHISH-001 |
| Incident Type | Phishing Email |
| Analyst | Sahil Sonawane |
| Investigation Date | 31 July 2026 |
| Severity | Medium |
| Status | Closed |

---

# Scope

The objective of this investigation was to:

- Analyze the suspicious email.
- Collect supporting evidence.
- Review email metadata.
- Perform email header analysis.
- Identify Indicators of Compromise (IOCs).
- Document the investigation.
- Recommend security improvements.

---

# Investigation Methodology

The investigation followed the workflow below:

1. Initial observation
2. Email metadata collection
3. Email header analysis
4. IOC identification
5. Risk assessment
6. Documentation
7. Evidence preservation

---

# Investigation Findings

The investigation identified the following phishing characteristics:

- Sender impersonation using a trusted display name.
- Personal Gmail account used instead of an organizational domain.
- Urgent password expiration message.
- Embedded password verification hyperlink.
- Email automatically classified as Spam by Gmail.

---

# Risk Assessment

| Category | Assessment |
|----------|------------|
| Credential Theft | High |
| Social Engineering | High |
| Malware Delivery | Low |
| User Impact | Medium |

---

# Indicators of Compromise

| IOC | Observation |
|------|-------------|
| Sender Email | securitynoticedemo58@gmail.com |
| Display Name | IT Support Team |
| Subject | Password Expiration Notice |
| URL | https://example.com/m365-password-reset |

---

# Recommendations

- Verify sender email addresses before responding.
- Avoid clicking unexpected password reset links.
- Continue phishing awareness training.
- Maintain SPF, DKIM, and DMARC protections.
- Review email gateway filtering rules regularly.

---

# Conclusion

The investigation successfully documented the phishing email using a structured SOC investigation methodology. Multiple phishing indicators were identified, evidence was preserved, and no interaction occurred with the embedded hyperlink. The investigation demonstrates practical skills in phishing analysis, email security, IOC identification, and incident documentation.