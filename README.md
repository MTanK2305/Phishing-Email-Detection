# Phishing Email Detection & Investigation

## Project Overview

This project demonstrates a structured Security Operations Center (SOC) investigation of a simulated phishing email. The objective was to identify phishing indicators, collect evidence, analyze email metadata and headers, document Indicators of Compromise (IOCs), and produce investigation reports following SOC analyst documentation practices.

The investigation was conducted in a controlled environment without interacting with the embedded hyperlink, ensuring safe analysis while preserving evidence.

---

## Objectives

- Analyze a suspicious phishing email.
- Collect and preserve investigation evidence.
- Perform email metadata analysis.
- Analyze email headers.
- Identify Indicators of Compromise (IOCs).
- Document the complete investigation process.
- Produce professional SOC investigation reports.

---

## Investigation Workflow

1. Receive suspicious email.
2. Perform initial observation.
3. Collect email metadata.
4. Analyze email headers.
5. Identify phishing indicators.
6. Document Indicators of Compromise (IOCs).
7. Build investigation timeline.
8. Maintain analyst investigation log.
9. Record evidence inventory.
10. Document lessons learned.
11. Produce final incident report.

---

## Project Structure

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
├── Incident Report/
│   └── Incident_Report.pdf
│
├── IOC Report/
│   └── IOC_Report.pdf
│
├── Sample Emails/
│
├── Screenshots/
│   ├── 01_Spam_Folder.png
│   ├── 02_Email_View.png
│   └── 03_Header_View.png
│
└── README.md
```

---

## Tools Used

- Gmail
- Mozilla Thunderbird
- Visual Studio Code
- Git
- GitHub

---

## Skills Demonstrated

- Phishing Email Analysis
- Email Header Analysis
- Email Metadata Analysis
- Indicators of Compromise (IOC) Identification
- Threat Analysis
- Security Documentation
- Incident Investigation
- Evidence Collection
- SOC Investigation Workflow
- Report Writing

---

## Investigation Highlights

- Identified sender impersonation.
- Analyzed suspicious email headers.
- Documented phishing indicators.
- Preserved investigation evidence.
- Created structured investigation reports.
- Maintained complete investigation documentation.

---

## Key Indicators Identified

| Indicator | Observation |
|-----------|-------------|
| Sender Email | Personal Gmail account |
| Display Name | IT Support Team |
| Subject | Password Expiration Notice |
| Hyperlink | Password verification URL |
| Social Engineering | Urgency and impersonation |
| Email Classification | Delivered to Gmail Spam folder |

---

## Screenshots

### Email Delivered to Spam Folder

![Spam Folder](Screenshots/01_Spam_Folder.png)

---

### Phishing Email

![Email View](Screenshots/02_Email_View.png)

---

### Email Header Analysis

![Header](Screenshots/03_Header_View.png)

---

## Lessons Learned

- Verify sender email addresses before trusting messages.
- Be cautious of urgent password-related requests.
- Avoid interacting with suspicious hyperlinks.
- Preserve evidence throughout investigations.
- Follow a structured SOC investigation workflow.

---

## Disclaimer

This project was created for educational and portfolio purposes only. The phishing email analyzed in this repository was part of a controlled simulation and was not associated with any real-world malicious activity.

---

## Author

**Sahil Sonawane**

SOC Analyst Aspirant