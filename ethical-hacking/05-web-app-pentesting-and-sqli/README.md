# Module 05: Web App Pen Testing, SQL Injection, and Vulnerability Scanning

> **Controlled Environment Notice:** Combines **Lab 04: Web App Pen Testing and Vulnerability Scanning** (**100% / 11 of 11**) and **Assignment 7** (Hacksplaining SQL injection lab). All scans and injection tests ran strictly inside `NDG_EH_Pod16`, `NISGTC_EH_Pod16` (`192.168.1.100`), or authorized training platforms (`hacksplaining.com`).

## Lab Objective

Identify and exploit common web application flaws (especially SQL injection), conduct automated vulnerability assessments against web servers and network hosts (`Nikto`, `OWASP ZAP`, `OpenVAS`), inspect client-side browser risk with `BeEF`, and document secure coding remediation using parameterized queries.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Lab VMs / Platforms** | `Kali_Linux_EH_NDG_Pod16`, `OWASP-BWA_EH_NDG_Pod16`, NISGTC SQL Server VM (`192.168.1.100`), Hacksplaining Interactive Lab |
| **Tools Used** | SQL Injection payloads, Nikto, OWASP ZAP, BeEF Framework, OpenVAS |

## Methodology and Execution

### 1. SQL Injection Mechanics and Remediation (Assignment 7 & Lab 04)
- **Hacksplaining Secure Bank Lab:** Analyzed a vulnerable login form concatenating user input directly into backend SQL (`SELECT * FROM users WHERE email = '' AND password = ''`). Injecting `' or 1=1--` closed the string literal, injected an always-true boolean condition, and commented out the remainder of the query to bypass authentication without credentials.
- **NDG Lab 14 & NISGTC Lab 16:** Practiced foundational SQL querying and full SQL injection exploitation paths against lab database servers (resolving lab SSL certificate validation prerequisites on `192.168.1.100` prior to testing).

### 2. Automated Web Scanning (Nikto and OWASP ZAP)
- Ran **Nikto** against the isolated lab web application to enumerate server misconfigurations, outdated components, and insecure HTTP headers/default files.
- Configured **OWASP ZAP** automated scanning and spidering to map application endpoints and flag OWASP Top 10 risk findings.

### 3. Client-Side Exploitation Analysis (BeEF Framework)
- Tested browser-hook behavior inside the isolated NDG pod using the **Browser Exploitation Framework (BeEF)** to demonstrate how cross-site scripting (XSS) turns a victim browser session into an interactive pivot channel.

### 4. Infrastructure Vulnerability Scanning (OpenVAS)
- Executed both quick and customized vulnerability scan profiles in **OpenVAS** to prioritize findings by CVSS severity, service exposure, and remediation effort.

## Defensive Takeaways and Remediation

- **Use Parameterized Queries / ORM:** Replace string concatenation in SQL queries with prepared statements so untrusted user input is strictly bound as literal data, never executable SQL syntax.
- **Implement Least Privilege on DB Accounts:** Restrict web application database accounts from running DDL or OS-level functions (`xp_cmdshell`).
- **Protect Against XSS and Session Hijacking:** Encode output, deploy strict Content Security Policy (CSP) headers, set `HttpOnly` and `Secure` cookie flags, and validate with regular automated scans (OWASP ZAP / OpenVAS).

## MITRE ATT&CK Mapping

- **T1190** (Exploit Public-Facing Application)
- **T1189** (Drive-by Compromise)
- **T1595.002** (Active Scanning: Vulnerability Scanning)

## Verified Lab Evidence

### Figure 1: Hacksplaining Secure Bank login form demonstrating SQL injection input
![Hacksplaining Secure Bank login form demonstrating SQL injection input](./images/01-sqli-payload-input.png)

### Figure 2: Authentication bypass result and vulnerable concatenated SQL query
![Authentication bypass result and vulnerable concatenated SQL query](./images/02-sqli-auth-bypass-result.png)
