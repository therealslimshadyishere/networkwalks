# Mediroza General Hospital — Web Application Penetration Testing

![Security Assessment](https://img.shields.io/badge/Project-Cybersecurity-blue)
![Assessment](https://img.shields.io/badge/Type-Web%20Application%20Pentest-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Environment](https://img.shields.io/badge/Environment-Authorised%20Capstone-lightgrey)

## Overview

A hands-on web application penetration testing project conducted as part of an authorised cybersecurity capstone assessment of a simulated hospital environment.

The assessment focused on identifying security weaknesses in a hospital's public-facing web application, investigating exposed resources, testing authentication mechanisms, evaluating SQL injection vulnerabilities, and assessing the security of encrypted patient-report documents.

The engagement progressed from initial reconnaissance around M1 through M4 scope and artefacts, completing all instructor-assigned tasks.

**Target:** Mediroza General Hospital  
**Application:** Mediroza CMS 1.4.2  
**Web Server:** LiteSpeed  
**Backend:** PHP 8.2.36  
**Assessment Type:** Authorised Web Application Security Assessment

## Objectives

- Perform web reconnaissance and identify potentially exposed resources.
- Examine publicly accessible directories and configuration files.
- Investigate database exposure and information disclosure.
- Evaluate patient portal authentication and session handling.
- Test for SQL injection vulnerabilities.
- Retrieve and assess encrypted PDF documents.
- Evaluate password strength using password-cracking tools.
- Document findings, assess risks and propose remediation measures.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| PowerShell | Command execution and evidence handling |
| curl.exe | HTTP reconnaissance, request manipulation and session handling |
| John the Ripper | Attempted PDF password recovery |
| pdf2john.py | PDF hash extraction attempt |
| Networkwalks Password Cracker | Alternative PDF password recovery |
| Wordlist (`password.txt`) | Dictionary-based password testing |
| Browser Developer Tools | Web application inspection |

## Assessment Workflow

### 1. Reconnaissance

- Examined publicly accessible resources.
- Inspected `robots.txt` for disclosed application paths.
- Identified exposed directories and application endpoints.
- Investigated server responses and application information.

### 2. Directory Enumeration & Database Exposure

- Identified directory indexing on legacy and application paths.
- Discovered a publicly accessible legacy SQL backup.
- Examined the database structure and identified staff and shareholder records.
- Evaluated the confidentiality implications of the exposed information.

### 3. Patient Portal & SQL Injection Testing

- Inspected the patient login interface.
- Used `curl.exe` to perform controlled HTTP POST requests.
- Examined session cookies and authentication responses.
- Identified SQL-related error disclosure.
- Demonstrated an authentication bypass through SQL injection.
- Accessed the patient portal and examined its report listing.

### 4. PDF Retrieval & Password Recovery

- Retrieved three encrypted pathology-report PDFs through the patient portal.
- Initially attempted password recovery using John the Ripper and `pdf2john.py`.
- Encountered errors during the initial workflow.
- Pivoted to Networkwalks Password Cracker.
- Tested built-in password lists and a manually uploaded wordlist containing 3,558 entries.
- Successfully recovered the passwords for all three documents during the assessment.

### 5. Documentation & Risk Assessment

- Consolidated screenshots, HTTP transcripts, SQL evidence and downloaded documents.
- Categorised findings according to their security impact.
- Prepared a formal penetration testing report.
- Developed prioritised remediation recommendations.

## Key Findings

| Finding | Risk |
|---|---|
| Publicly accessible legacy database backup | High |
| SQL injection and authentication bypass | Critical |
| Unauthorised patient report access | Critical |
| Weak PDF password protection | High |
| Sensitive directory and path disclosure | Medium |
| Verbose database error disclosure | Medium |

**Overall Risk Assessment: CRITICAL**

The combination of authentication weaknesses, exposed database backups and inadequate document protection demonstrated significant confidentiality risks.

## Remediation Recommendations

- Implement parameterised SQL queries and prepared statements.
- Enforce server-side authentication and authorisation checks.
- Disable public directory indexing.
- Remove database backups and sensitive files from the web root.
- Implement secure session management.
- Replace weak document passwords with strong, unique credentials.
- Suppress detailed database errors in production.
- Implement access monitoring and security logging.
- Conduct regular vulnerability assessments and penetration testing.

## Repository Structure

```text
Mediroza-Penetration-Testing/
│
├── README.md
│
├── Evidence/
│   ├── hidden_dir.png
│   ├── old_dir.png
│   ├── sql.png
│   ├── patient_dir.png
│   ├── pdf1.png
│   ├── pdf2.png
│   ├── pdf3.png
│   ├── rep1.png
│   ├── rep2.png
│   └── rep3.png
│
└── Reports/
    └── Mediroza_Penetration_Test_Report.docx
```

*The structure above is a suggested clean repository layout. Sensitive raw evidence, session cookies, patient records, recovered passwords and database dumps should not be committed.*

## Learning Outcomes

This project provided practical exposure to:

- Web application reconnaissance.
- HTTP request and response analysis.
- Cookie and session management.
- SQL injection identification and exploitation.
- Authentication and authorisation testing.
- Password recovery and wordlist-based attacks.
- Security risk assessment.
- Technical reporting and remediation planning.

It also reinforced the importance of adapting when a tool or workflow fails and selecting an alternative approach to achieve the assessment objective.

## Disclaimer

This project was conducted as an authorised academic capstone security assessment under instructor direction.

All testing was performed within the assigned scope. This repository is intended for educational and professional portfolio purposes only.

No real patient information, credentials, session tokens, recovered passwords or sensitive database contents should be published.

**The techniques demonstrated here must only be used against systems for which explicit authorisation has been obtained.**
