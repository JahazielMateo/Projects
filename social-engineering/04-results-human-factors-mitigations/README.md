# 04 - Campaign Metrics, Human-Factor Analysis & Mitigations

| Field | Details |
| :--- | :--- |
| **Evaluation Dates** | December 7 - 11, 2026 (Classroom Lab Period) |
| **Tracking Platform** | GoPhish Admin Console (`https://127.0.0.1:3333`) + Raw CSV Event Exports |
| **Measurement Methods** | GoPhish Lab Telemetry (12 Sent) + Qualitative Classroom Voting (6 Persona Scenarios) |
| **Primary Takeaway** | 100% open/click and 83.3% submission rates with 0% reporting underscore the need for layered technical and human-centered controls |

---

## 1. Pre-Flight Governance & Safety Checklist

Before launching any campaign in GoPhish, Group 5 verified all classroom governance boundaries:

| Control Item | Status | Verification / Lab Notes |
| :--- | :---: | :--- |
| **Team Consent & Coordination** | Confirmed | Verbal confirmation recorded on Microsoft Teams |
| **Instructor-Provided SMTP Service** | Confirmed | Isolated classroom mail server (`10.1.2.25`) |
| **Instructor Approval of Personas** | Confirmed | All 6 fictional CaribLink Systems profiles verified prior to launch |
| **Peer Review of Personas** | Confirmed | Published and reviewed via classroom Discussion Post #3 |
| **Isolated Sandbox Scope** | Confirmed | Restricted to fictional accounts and lab virtual machines only |
| **Demonstration-Only Inputs** | Confirmed | Only fixed dummy/demo strings entered; zero real credentials or card numbers |

---

## 2. Campaign Results & Telemetry

### A. GoPhish Dashboard Metrics (Lab Simulation Totals)

Across the 12 simulated messages tracked in the GoPhish dashboard (2 per target persona across campaign runs), the platform recorded:

| Metric | Count | Rate (of 12 Sent) |
| :--- | :---: | :---: |
| **Emails Sent** | 12 | 100.0% |
| **Emails Opened** | 12 | 100.0% |
| **Links Clicked** | 12 | 100.0% |
| **Data Submitted (Demo Values)** | 10 | 83.3% |
| **Emails Reported** | 0 | 0.0% |

![GoPhish Dashboard showing 12 Sent, 12 Opened, 12 Clicked, 10 Submitted, and 0 Reported](images/01-gophish-dashboard-overview.png)

![GoPhish Recent Campaigns breakdown table](images/02-gophish-recent-campaigns.png)

### B. Raw Event Log Verification (`Emily - Events.csv`)

Exporting raw GoPhish event logs validated per-event timestamps, recipient tracking IDs (`rid`), client user agents (`Thunderbird/159.0` for initial link click, `Firefox/158.0` for subsequent browser landing-page interactions), source lab IP (`10.1.2.25`), and harmless demonstration interaction payloads (`tell-demo-account-01`, `demo_account_interaction_clicked`).

![GoPhish individual results for Emily Lopez alongside raw Emily-Events.csv telemetry in GVIM](images/03-gophish-emily-results-and-csv.jpg)

### C. Classroom Peer Voting vs. Lab Telemetry

During the in-class evaluation session, all **6 of 6** persona scenarios received a **100% "Yes (Likely to Click)"** vote from peers. It is important to distinguish these two measures cleanly:
* **Class Voting** reflects qualitative peer judgment of how believable each pretext appeared in context.
* **GoPhish Metrics** reflect simulated execution events inside a small, controlled classroom lab rather than a live enterprise workforce sample.

---

## 3. Human-Factor Interpretation

Across all six scenarios, one pattern stood out above all others: **aligning a pretext with normal day-to-day job responsibilities makes an unexpected request feel routine.**

* **Operational Urgency & Authority (`Daniel Ortiz`, `Ciara Jones`):** Even when obvious warning signs exist (all-caps threats, grammar errors, missing ticket IDs, or malformed URLs), referencing an active RFID rollout or a real Christmas year-end financial crunch attracts immediate attention.
* **Supplier Trust & Operational Friction (`Emily Lopez`):** Roles with heavy external vendor communication face constant pressure to keep shipments moving. A plausible customs hold with a realistic reference number smoothly transitions a routine status check into a payment-capture trap.
* **Technical Familiarity & Team Consensus (`Peter Pascal`):** Technical knowledge alone does not prevent phishing clicks. Junior staff eager to unblock a shared Wi-Fi 6 / VLAN deliverable may act before verifying ticket ownership.
* **OSINT Blending Personal & Executive Context (`Marshall Allenson`):** Publicly visible hobbies (such as custom sauna building) allow attackers to craft persuasive multi-step external business portals that bypass routine corporate skepticism.
* **Attachment-Driven Trust (`Kathy Cowan`):** In contract and client-relations workflows, PDF attachments signed by senior leadership feel standard, proving that link-only awareness leaves attachment vectors exposed.
* **The Zero-Reporting Gap:** Recording **0 reported emails** is just as critical as the click rate. Without an obvious one-click reporting path and a no-blame culture, security operations teams stay blind to active campaigns targeting multiple employees.

---

## 4. Layered Recommendations & Mitigations

Because awareness training alone cannot eliminate human error under workload pressure, organizations should deploy defense-in-depth across three layers:

### 4.1 Technical Controls
* **Email Authentication:** Enforce **SPF, DKIM, and DMARC** (`p=quarantine` / `p=reject`) and monitor alignment failures to curb domain spoofing.
* **Visual Trust Cues:** Apply clear **External Sender** banners and full sender-domain indicators so staff immediately notice lookalike domains (such as `@tell.ex` or `@cariblinkk-help.test`).
* **URL & Attachment Inspection:** Enable time-of-click URL rewriting/reputation filtering, block newly registered domains, sandbox inbound PDF/Office attachments, and disable active content/macros by default.
* **Phishing-Resistant Identity Controls:** Enforce **phishing-resistant MFA** (FIDO2 / passkeys) with Conditional Access and session-risk monitoring, especially for Executive, IT, and Finance accounts.
* **Least Privilege & Approval Guardrails:** Restrict third-party integrations, supplier onboarding, and finance portal modifications behind role-based access and explicit approval workflows.

### 4.2 Human-Centered Controls
* **Role-Specific Training:** Tailor drills to actual job risks: change-ticket verification for Facilities/IT, carrier portal verification for Logistics, dual-approval invoice checks for Finance, external-proposal vetting for Executives, and contract provenance checks for Client Relations.
* **Pause-and-Verify Habits:** Train staff to pause whenever an email combines **urgency, authority, scarcity, or unexpected personal details**, inspect full sender addresses/URLs, and confirm requests over an independent channel (known phone number or internal chat).
* **Dual Approval for High-Risk Actions:** Require two-person verification for payment changes, new vendor onboarding, year-end financial adjustments, and contract amendments.
* **No-Blame Reporting Culture:** Deploy a prominent **Report Phishing** button in email clients and recognize prompt reporting as a positive security behavior rather than penalizing single simulation clicks.

### 4.3 Detection & Response Operations
* **Centralized Telemetry:** Forward email gateway, identity/SSO, endpoint, and phishing-simulation logs into a centralized SIEM/XDR platform.
* **Behavioral Alerting:** Correlate suspicious link clicks with unusual MFA prompts, attachment execution, or sudden access to finance and vendor systems.
* **Standardized Phishing Playbook:** When an employee reports a message, preserve headers/attachments, detonate URLs in a sandbox, hunt for identical indicators across all mailboxes, purge matching messages, and notify affected users quickly.
* **Balanced Program Metrics:** Measure **reporting rate** and **mean time to report (MTTR)** alongside click and submission rates to track real defensive maturity by department.

---

## 5. References

1. Canadian Centre for Cyber Security. (2025). *Email security best practices (ITSM.60.002)*. Government of Canada. https://www.cyber.gc.ca/sites/default/files/ITSM.60.002-email-security-best-practices-en.pdf
2. GoPhish. (n.d.). *Building your first campaign*. GoPhish User Guide. https://docs.getgophish.com/user-guide/building-your-first-campaign
3. GoPhish. (n.d.). *Campaigns*. GoPhish User Guide. https://docs.getgophish.com/user-guide/documentation/campaigns
4. Hoxhunt. (2025). *10 email security best practices that actually change behavior*. https://hoxhunt.com/blog/email-security-best-practices
5. MITRE ATT&CK. (2026). *Phishing (T1566) & Input Capture (T1056)*. https://attack.mitre.org/
6. Naqvi, B. (2023). Mitigation strategies against phishing attacks: A systematic literature review. *Computers & Security*, 129, 103152. https://doi.org/10.1016/j.cose.2023.103152
7. SoSafe Awareness. (2025). *Real-world data: Effectiveness of phishing simulations on employee behavior*. https://sosafe-awareness.com/blog/real-world-data-effectiveness-phishing-simulations/
