# Security Assessment Portfolio – Syed Ashar Hussain

Penetration testing and secure code review work samples by a security engineer with an MS in Information Security (NED University).

📄 **Full report (PDF):** [Penetration_Testing_Portfolio.pdf](Penetration_Testing_Portfolio.pdf)

> All testing was performed on **self-hosted, intentionally vulnerable OWASP training applications**. No production systems, third-party systems or real user data were involved.

---

## Engagements

### 1. OWASP Juice Shop – Web Application VAPT
**Tools:** Nmap, Nikto, Burp Suite, curl · **Overall risk:** Critical

| ID | Finding | Severity | Location |
|----|---------|----------|----------|
| F1 | SQL Injection – authentication bypass (admin account takeover) | Critical | `POST /rest/user/login` |
| F2 | IDOR – access to other users' baskets | High | `GET /rest/basket/{id}` |
| F3 | Missing rate limiting on login | Medium | `POST /rest/user/login` |
| F4 | Permissive CORS policy | Informational | API-wide |

Nikto results were manually triaged to remove false positives. The report includes proof of concept, Burp Suite evidence, impact and remediation for every finding.

### 2. OWASP NodeGoat – Secure Code Review + Penetration Test
**Method:** SAST (manual review + Semgrep) and DAST (Burp Suite) · **Stack:** Node.js, Express, MongoDB · **Overall risk:** Critical

| ID | Finding | Severity | Location |
|----|---------|----------|----------|
| F1 | Plaintext password storage | Critical | `app/data/user-dao.js` |
| F2 | NoSQL injection – partial auth bypass / user enumeration | High | `POST /login` |
| F3 | IDOR – other users' financial data | High | `GET /allocations/{id}` |
| F4 | Server-Side Request Forgery (SSRF) | High | `GET /research` |
| F5 | Open redirect | Medium | `GET /learn` |

Every finding was confirmed with a live proof of concept and mapped back to the vulnerable code, with a fix for each.

---

## Methodology
1. **Reconnaissance:** service and port enumeration (Nmap) and automated surface scanning (Nikto)
2. **False-positive triage:** manual verification of every automated result
3. **Manual and static testing:** authentication, sessions, access control and injection points (Burp Suite), plus source code review (manual and Semgrep)
4. **Exploitation and verification:** each issue confirmed with request/response evidence
5. **Reporting:** severity, location, proof of concept, impact and remediation for each finding

**Skills shown:** OWASP Top 10 · SAST/DAST · Burp Suite · Nmap · Nikto · Semgrep · severity rating · client-style reporting

---

## About
- MS Information Security – NED University of Engineering & Technology
- BS Software Engineering – DHA Suffa University
- Cybersecurity Intern – National Bank of Pakistan (VAPT, SOC monitoring, risk assessment)

**Contact:** asharhusain663@gmail.com · [LinkedIn](https://linkedin.com/in/syedasharhussain) · [Portfolio](https://syedasharhussain.netlify.app) · [GitHub](https://github.com/Ashar-18)
