# Web Application Security – Vulnerability Assessment & Exploitation

## Overview

This project involved a security assessment of **WackoPicko**, a deliberately vulnerable web application, as part of the Cybersecurity Master's Degree at IMF Smart Education.

The objective was to identify and analyze web application vulnerabilities, perform controlled exploitation, evaluate their potential impact, and propose mitigation measures for each finding.

## Testing Environment

- **Attacker OS:** Kali Linux
- **Target Application:** WackoPicko
- **Security Testing Tool:** OWASP ZAP

## Assessment Scope

The assessment included semi-automated vulnerability scanning and subsequent analysis of common web application security weaknesses.

OWASP ZAP was configured to perform an active scan against the target application.

### OWASP ZAP Scan Results

The automated scan identified **15 alerts**, distributed across the following severity levels:

| Severity | Alerts |
|---|---:|
| High | 1 |
| Medium | 3 |
| Low | 7 |
| Informational | 4 |
| **Total** | **15** |

### Identified Vulnerability Categories

The alerts were classified into the following categories:

**Authentication and Session Management**
- Session Management Response Identified
- Authentication Request Identified

**Sensitive Information Disclosure**
- In Page Banner Information Leak
- Server Leaks Information via X-Powered-By
- Server Leaks Information via Server
- Timestamp Disclosure
- Sensitive Information in URL

**Security Misconfiguration**
- Content Security Policy Header Not Set
- Missing Anti-Clickjacking Header
- Cookie No HttpOnly Flag
- Cookie Without SameSite Attribute
- X-Content-Type-Options Header Missing

**Access Control**
- Absence of Anti-CSRF Tokens

**Cross-Site Scripting (XSS)**
- Cross Site Scripting
- User Controllable HTML Element Attribute

## Methodology

1. **Automated Vulnerability Scanning:** Configured and executed an active scan using OWASP ZAP.
2. **Alert Analysis:** Reviewed the identified alerts and classified them by severity and vulnerability category.
3. **Vulnerability Assessment:** Analyzed the security weaknesses identified in the application.
4. **Controlled Exploitation:** Tested the identified vulnerabilities to assess their potential impact.
5. **Mitigation:** Proposed preventive measures for the vulnerabilities analyzed.

## Skills Demonstrated

- Web Application Security
- OWASP ZAP
- Automated Vulnerability Scanning
- Vulnerability Assessment
- Security Misconfiguration Analysis
- Sensitive Information Disclosure
- Authentication and Session Management
- Access Control Assessment
- Cross-Site Scripting (XSS)
- Security Remediation

## Project Information

- **Type:** Academic Practical Project
- **Field:** Web Application Security
- **Target:** WackoPicko
- **Institution:** IMF Smart Education

## Report

📄 **[View Web Application Security Assessment Report (PDF)](Secure%20Development%20-%20Lucas%20Otero%20Spina.pdf)**

## Disclaimer

All testing activities were conducted in a controlled academic environment against the intentionally vulnerable WackoPicko application. Testing was limited to the authorized scope of the project.
