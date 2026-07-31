
# Evidence Inventory

## Case Information

| Field | Value |
|-------|-------|
| Case ID | PHISH-001 |
| Investigation Type | Simulated Phishing Email Investigation |
| Analyst | Sahil Sonawane |
| Investigation Date | 31 July 2026 |
| Status | Evidence Collection Completed |

---

# Overview

This evidence inventory documents all artifacts collected during the phishing email investigation. Maintaining an evidence inventory helps ensure traceability, supports documentation, and enables investigators to locate supporting materials throughout the investigation lifecycle.

---

# Evidence Inventory

| Evidence ID | Evidence Item | Location | Purpose | Status |
|-------------|---------------|----------|---------|--------|
| EV-001 | Observation Notes | Evidence/01_Observation_Notes.md | Initial assessment of the suspicious email | Collected |
| EV-002 | Email Metadata | Evidence/02_Email_Metadata.md | Sender, recipient, subject, and message information | Collected |
| EV-003 | Email Header Analysis | Evidence/03_Email_Header_Analysis.md | Authentication and routing analysis | Collected |
| EV-004 | IOC Documentation | Evidence/04_IOCs.md | Documented Indicators of Compromise | Collected |
| EV-005 | Investigation Timeline | Evidence/05_Timeline.md | Chronological investigation record | Collected |
| EV-006 | Analyst Investigation Log | Evidence/06_Analyst_Log.md | Analyst activities and decisions | Collected |
| EV-007 | Spam Folder Screenshot | Screenshots/01_Spam_Folder.png | Evidence showing email classification | Collected |
| EV-008 | Email Screenshot | Screenshots/02_Email_View.png | Visual evidence of the phishing email | Collected |
| EV-009 | Lessons Learned | `Evidence/08_Lessons_Learned.md'|

| EV-010 | Original Email | `Evidence/Email.eml` *(if exported)*|

| EV-011 | Header Screenshot | `Screenshots/03_Header_View.png` *(if captured)* |

| EV-012 | Final Incident Report | `Incident Report/Incident_Report.pdf` |

---

# Evidence Handling

During the investigation:

- The phishing email remained in the Spam folder.
- The embedded hyperlink was **not opened**.
- No attachments were present.
- All observations were documented before completing the investigation.
- Evidence remained unchanged throughout the investigation.

---

# Evidence Integrity

The investigation followed basic evidence preservation practices:

- Original email content was not modified.
- Documentation was completed during the investigation.
- Supporting screenshots were retained.
- All evidence was stored within the project repository.

---

# Analyst Summary

The evidence collected during this investigation supports the assessment that the email exhibits multiple phishing characteristics, including sender impersonation, urgency-based messaging, and a password verification hyperlink. All evidence has been documented and organized to support future reference, reporting, and learning.