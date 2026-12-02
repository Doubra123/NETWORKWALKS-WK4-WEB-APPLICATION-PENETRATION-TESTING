![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red)
![Penetration Testing](https://img.shields.io/badge/Type-Penetration%20Testing-blue)
![Web Security](https://img.shields.io/badge/Domain-Web%20Application%20Security-green)
![Networkwalks](https://img.shields.io/badge/Program-Networkwalks-orange)

# NETWORKWALKS WEEK 4 – WEB APPLICATION PENETRATION TESTING

## 1. Introduction

This repository documents the practical work completed during Week 4 of the Networkwalks Cybersecurity Internship. The exercise focused on assessing the security of a healthcare web application through authorized black-box penetration testing.

The assessment involved identifying vulnerabilities, examining their potential impact, collecting evidence, and documenting appropriate remediation measures.

## 2. Project Overview

The exercise simulated a real-world web application security assessment, focusing on authentication weaknesses, SQL injection, sensitive file exposure, and information disclosure.

Testing was conducted within the boundaries of the authorized lab scope.

## 3. Objectives

- Identify weaknesses in the application's authentication mechanism.
- Assess the application for SQL injection vulnerabilities.
- Examine access controls protecting sensitive documents.
- Evaluate PDF password security and document metadata.
- Identify exposed directories and backup files.
- Assess the impact of sensitive information disclosure.
- Document findings and recommend remediation measures.

## 4. Lab Environment

| Component | Details |
|---|---|
| Assessment Type | Black-box Web Application Penetration Testing |
| Target | Lab-provided healthcare web application |
| Operating System | Parrot Security OS |
| Tools | Nmap, Web Browser, John the Ripper, QPDF, ExifTool |
| Testing Approach | Manual testing and command-line analysis |

## 5. Methodology

1. **Reconnaissance:** Examined the target application and identified relevant pages and functionality.
2. **Authentication Testing:** Investigated login behaviour and identified username enumeration and authentication bypass weaknesses.
3. **SQL Injection Testing:** Assessed the login mechanism for SQL injection vulnerabilities.
4. **Sensitive File Access:** Investigated access to patient report documents following the authentication bypass.
5. **PDF Security Analysis:** Extracted password hashes, performed wordlist-based password recovery, and examined document metadata.
6. **Directory and Backup Discovery:** Identified an exposed legacy directory and an accessible database backup.
7. **Information Disclosure Analysis:** Examined the exposed backup for sensitive information and documented the security implications.

## 6. Findings Summary

| # | Finding | Severity |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Authentication Bypass | Critical |
| 3 | Unauthorized Access to Encrypted Patient Reports | High |
| 4 | Weak PDF Password Protection | High |
| 5 | Sensitive Metadata Exposure | Medium |
| 6 | Exposed Legacy Backup Directory | Critical |
| 7 | Sensitive Information Disclosure Through SQL Backup | Critical |

## 7. Key Takeaways

This exercise demonstrated how seemingly separate security weaknesses can combine to create a much larger security risk.

It also reinforced the importance of:

- Secure authentication and input validation.
- Proper access controls for sensitive documents.
- Strong encryption and password management.
- Removing obsolete files and backup directories from public web roots.
- Protecting sensitive information from unauthorized disclosure.
- Maintaining clear evidence and documentation during security assessments.

## 8. Evidence and Documentation

Screenshots and supporting evidence are included to demonstrate the testing process and identified findings.

Sensitive patient information, employee details, financial records, recovered passwords, and raw database contents are intentionally excluded from this public repository.

## 9. Conclusion

The Week 4 assessment provided practical experience in identifying and analysing web application vulnerabilities. It demonstrated the importance of looking beyond individual vulnerabilities and understanding how multiple weaknesses can lead to unauthorized access and sensitive information exposure.

The exercise strengthened my understanding of web application security testing, vulnerability analysis, evidence collection, and remediation reporting.

## 10. Acknowledgement

This exercise was completed as part of the Networkwalks Cybersecurity Internship under the guidance of Sir Waqas Karim.

**Author:** Doubra  
**Program:** Networkwalks Cybersecurity Internship  
**Module:** Week 4 – Web Application Penetration Testing
