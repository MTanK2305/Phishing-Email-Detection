# 🛡️ Phishing Email Detection & Incident Response

![Status](https://img.shields.io/badge/Status-Completed-success)
![Project](https://img.shields.io/badge/Project-SOC%20Analyst-blue)
![MITRE](https://img.shields.io/badge/MITRE-T1566-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📌 Project Overview

This project demonstrates a complete phishing email investigation performed from the perspective of a Security Operations Center (SOC) Analyst.

The investigation follows a structured incident response workflow, including email analysis, header examination, IOC identification, evidence collection, risk assessment, and incident documentation.

The objective is to simulate a real-world phishing investigation while following security best practices.

---

# 🎯 Objectives

- Analyze a suspicious phishing email
- Examine email metadata and headers
- Identify Indicators of Compromise (IOCs)
- Document investigation findings
- Preserve investigation evidence
- Produce professional SOC reports
- Improve phishing detection awareness

---

# 🔍 Investigation Workflow

```text
Suspicious Email
        │
        ▼
Initial Observation
        │
        ▼
Email Metadata Collection
        │
        ▼
Header Analysis
        │
        ▼
IOC Identification
        │
        ▼
Risk Assessment
        │
        ▼
Incident Documentation
        │
        ▼
Evidence Preservation
```

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Gmail | Email analysis |
| Gmail Show Original | Header analysis |
| VS Code | Documentation |
| Git | Version Control |
| GitHub | Portfolio Hosting |
| Markdown | Documentation |
| Windows | Investigation Environment |

---

# 🧩 MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|----|-------------|
| Phishing | T1566 | Initial Access |
| Spearphishing Link | T1566.002 | Credential Harvesting |
| Valid Accounts (Potential) | T1078 | Possible objective after credential theft |

---

# 💡 Skills Demonstrated

- Email Security Analysis
- Email Header Analysis
- IOC Collection
- Threat Analysis
- Phishing Investigation
- Incident Documentation
- Evidence Handling
- Security Reporting
- MITRE ATT&CK Mapping
- SOC Investigation Workflow

---

# 📂 Project Structure

```text
Phishing-Email-Detection/
│
├── Evidence/
│   ├── 01_Observation_Notes.md
│   ├── 02_Email_Metadata.md
│   ├── 03_Email_Header_Analysis.md
│   ├── 04_IOCs.md
│   ├── 05_Timeline.md
│   ├── 06_Analyst_Log.md
│   ├── 07_Evidence_Inventory.md
│   └── 08_Lessons_Learned.md
│
├── IOC Report/
│   └── IOC_Report.pdf
│
├── Incident Report/
│   ├── Incident_Report.md
│   └── Incident_Report.pdf
│
├── Sample Emails/
│   └── Phishing_Email.txt
│
├── Screenshots/
│
├── README.md
└── LICENSE
```

---

# 📸 Screenshots

## Spam Folder

![Spam Folder](Screenshots/01_Spam_Folder.png)

---

## Phishing Email

![Email View](Screenshots/02_Email_View.png)

---

## Email Header

![Header](Screenshots/03_Header_View.png)

---

# 🚨 Indicators of Compromise

| IOC | Value |
|------|-------|
| Sender | securitynoticedemo58@gmail.com |
| Display Name | IT Support Team |
| Subject | Password Expiration Notice |
| URL | https://example.com/m365-password-reset |
| Social Engineering | Urgency / Fear |

---

# 🔎 Key Findings

- Sender impersonated an internal IT support team.
- A personal Gmail account was used instead of a corporate domain.
- The message relied on urgency to influence user behavior.
- The email contained a password verification hyperlink.
- Gmail automatically classified the email as Spam.
- No interaction with the embedded link occurred during the investigation.

---

# 📖 Lessons Learned

- Verify sender email addresses before taking action.
- Avoid clicking unexpected password reset links.
- Inspect email headers during investigations.
- Preserve evidence throughout the investigation.
- Document findings using a structured SOC workflow.

---

# 🚀 Future Improvements

- Analyze additional phishing samples.
- Develop custom Splunk detection rules.
- Create Sigma rules for phishing detection.
- Integrate automated IOC enrichment.
- Expand investigation using VirusTotal and AbuseIPDB.

---

# 👨‍💻 Author

**Sahil Sonawane**

Aspiring SOC Analyst | Cybersecurity Student

GitHub: https://github.com/MTanK2305

---

# ⚠️ Disclaimer

This project is intended solely for educational and portfolio purposes. The phishing email analyzed in this repository was created as a controlled simulation and does not represent a real-world attack.
