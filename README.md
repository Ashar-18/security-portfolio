# Security Assessment Portfolio — Syed Ashar Hussain

Penetration Tester & Security Engineer | MS in Cybersecurity (NED University) | Full-Stack Developer

This repository contains full, self-directed security assessments demonstrating hands-on penetration testing and secure code review skills, combining static code analysis (SAST) with live exploitation (DAST).

📄 **[Read the combined portfolio PDF](./Penetration_Testing_Portfolio.pdf)**

---

## Engagements

### 1. OWASP Juice Shop — Web Application VAPT
Manual penetration test of a deliberately vulnerable web application, focused on authentication, access control, and API-level security.

| Finding | Severity |
|---|---|
| SQL Injection — Authentication Bypass | Critical |
| Insecure Direct Object Reference (IDOR) — Basket Access | High |
| Missing Rate Limiting on Login | Medium |
| Permissive CORS Policy | Informational |

**Tools:** Nmap, Nikto, Burp Suite, sqlmap, manual verification

---

### 2. OWASP NodeGoat — Secure Code Review + Penetration Test
Combined static code review and live exploitation of a Node.js/Express/MongoDB application, demonstrating the full workflow from reading source code to proving real, exploitable impact.

| Finding | Severity |
|---|---|
| Plaintext Password Storage | Critical |
| NoSQL Injection — Partial Authentication Bypass / User Enumeration | High |
| IDOR — Unauthorized Access to Other Users' Financial Data | High |
| Server-Side Request Forgery (SSRF) | High |
| Open Redirect | Medium |

**Tools:** Manual source code review, Semgrep, Nmap, Burp Suite

---

## Methodology

Every finding in both reports was independently verified through live proof of concept, not based on scanner output or static analysis alone. Automated tool results (Nikto, Semgrep) were manually triaged to separate real findings from false positives before inclusion.

1. **Reconnaissance** — service enumeration and automated surface scanning
2. **False-positive triage** — manual verification of every automated finding
3. **Manual + static testing** — source code review combined with live request manipulation via Burp Suite
4. **Exploitation & verification** — confirmed via request/response evidence
5. **Reporting** — severity-rated findings with proof of concept, impact analysis, and remediation guidance

## About

MS in Information Security (NED University), BS in Software Engineering (DHA Suffa University). Cybersecurity internship at National Bank of Pakistan (application security, infrastructure security, SOC operations). Cybercrime Investigations certification (Maltego).

Both assessments in this repository were performed against self-hosted, intentionally vulnerable training applications maintained by OWASP. No production systems or real user data were involved.

**Contact:** asharhusain663@gmail.com | [LinkedIn](https://www.linkedin.com/in/syedasharhussain/) | [GitHub](https://github.com/Ashar-18)
