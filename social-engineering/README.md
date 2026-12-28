# Social Engineering & Phishing Simulation (Golden Phish Project)

**Recognition:** 1st Place - Golden Phish Award (December 2026)  
**Team (Group 5):** Jahaziel Manuel Mateo Perez & Danielea Lindsay  
**Environment:** Isolated Academic Lab (GoPhish on Kali Linux, Instructor-Provided SMTP Server `10.1.2.25`, Thunderbird Client)  
**Fictional Target Organization:** CaribLink Systems (`@cariblink-systems.ex`, Quispamsis, New Brunswick)

> **Controlled Environment & Ethics Notice:** Every phase of this project was executed strictly inside an isolated, instructor-approved classroom lab environment. All six employee profiles, company names, domains (`@cariblink-systems.ex`, `@tell.ex`, `@dj-irvyn.example`), phone numbers (`555-01xx`), and form submissions are completely fictional demonstration artifacts. No real individuals, real PII, live credentials, or production networks were involved.

---

## Project Overview

This project examines the human factor in cybersecurity from both offensive simulation and defensive engineering perspectives. Using **GoPhish** in a controlled lab, Group 5 designed six realistic fictional employee personas across different organizational departments and privilege levels, mapped each role to specific social-engineering principles, executed tailored email simulations, analyzed engagement telemetry, and translated the findings into practical technical, human-centered, and detection mitigations.

## Writeup Index

| # | Section | Focus Area | Key Artifacts & Outcomes |
| :---: | :--- | :--- | :--- |
| **01** | **[Phishing Email Triage & Social-Engineering Analysis](./01-phishing-email-analysis/)** | Blue Team Triage & Principle Mapping | Structured analysis of 8 controlled phishing samples covering Authority, Intimidation, Consensus, Scarcity, Familiarity, Trust, and Urgency, with exact cues, suspicious indicators, and mitigations. |
| **02** | **[Target Personas & OSINT Attack Mapping](./02-target-personas-and-osint-mapping/)** | Fictional Profiling & Risk Modeling | Full profiles for all 6 fictional CaribLink Systems personas (Basic, External, Elevated, Executive), mapping job duties and recent projects to targeted principles under strict safety rules. |
| **03** | **[GoPhish Campaign Lures, Landing Pages & Golden Phish Highlight](./03-gophish-campaign-and-tactics/)** | Campaign Design & Delivery Vectors | Complete email lure gallery, custom demonstration landing pages, PDF attachment delivery path, and the 1st Place Golden Phish customs-review simulation (`Emily Lopez`) with 13 lab screenshots. |
| **04** | **[Campaign Metrics, Human-Factor Analysis & Mitigations](./04-results-human-factors-mitigations/)** | Telemetry Evaluation & Defense | Pre-flight safety checklist, GoPhish dashboard results (12 sent, 12 opened, 12 clicked, 10 submitted, 0 reported), raw CSV event evidence, class voting comparison, and layered defensive controls. |

## Campaign Highlights at a Glance

| Metric / Aspect | Recorded Result | Scope Note |
| :--- | :--- | :--- |
| **Award Outcome** | **1st Place - Golden Phish Competition** | Judged on persona realism, contextual lure quality, execution, and defensive analysis |
| **Personas Targeted** | 6 Fictional Roles (Basic, External, Elevated, Executive) | All profiles reviewed and approved by the instructor prior to launch |
| **GoPhish Lab Totals** | 12 Sent / 12 Opened (100%) / 12 Clicked (100%) / 10 Submitted (83.3%) / 0 Reported (0%) | Recorded inside the isolated lab simulation with demonstration-only inputs |
| **Class Voting Evaluation** | 6 of 6 Scenarios Voted 100% "Likely to Click" | Qualitative peer assessment separate from GoPhish lab telemetry |
| **MITRE ATT&CK Mapped** | `T1566.001` (Spearphishing Attachment), `T1566.002` (Spearphishing Link), `T1056` (Input Capture - Simulated Training Output) | Used to anchor defensive detection and awareness controls |

## Core Skills Demonstrated

* **Social Engineering Analysis:** Identifying and neutralizing Authority, Intimidation, Consensus, Scarcity, Familiarity, Trust, Reciprocity, and Urgency triggers.
* **Authorized Phishing Simulation:** End-to-end GoPhish campaign setup, HTML email template engineering, landing page design, attachment-based delivery tracking, and CSV event log auditing.
* **Human-Factor Risk Interpretation:** Evaluating how routine operational workflows (freight customs holds, year-end finance reconciliation, Wi-Fi staging, contract renewals) lower user skepticism.
* **Defensive Architecture:** Mapping observed weaknesses to SPF/DKIM/DMARC authentication, external sender banners, phishing-resistant MFA, dual-approval financial workflows, and no-blame phishing reporting.
