# 02 - Target Personas & OSINT Attack Mapping

| Field | Details |
| :--- | :--- |
| **Fictional Organization** | **CaribLink Systems** (Information Technology Services, Quispamsis, NB) |
| **Fictional Email Domain** | `@cariblink-systems.ex` |
| **Profiles Engineered** | 6 Diverse Personas (Basic, External, Elevated, and Executive Access Levels) |
| **Governance Control** | Instructor review and written/verbal approval required before GoPhish import |

> **Ethical & Safety Compliance:** All personas below are 100% fictional characters built strictly for an authorized classroom GoPhish simulation. No living person's name, photo, email, address, SIN, or phone number was used. All phone numbers follow the reserved `555-01xx` fictional format, and all domains use non-routable lab/example extensions (`.ex`, `.example`).

---

## Target Organization Profile

**CaribLink Systems** is a fictional managed-IT and technology-services provider headquartered in **Quispamsis, New Brunswick**, serving clients across Atlantic Canada and Ontario. Creating a shared fictional enterprise allowed Group 5 to model realistic cross-departmental workflows across six distinct units:

* Operations and Facilities
* Client Fulfillment and Accounts
* Infrastructure and Security Operations
* Executive Leadership
* Finance and Accounting
* Sales and Business Development

---

## Persona Matrix

| Persona | Role & Department | Location | Access Level | Mapped Principles | Simulated Attack Vector |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Daniel Ortiz** | Senior Facilities & Physical Security Coordinator (Operations & Facilities) | Saint John, NB | **Elevated** | Authority, Urgency | Urgent RFID badge-audit notice tied to Q3 access upgrade |
| **Emily Lopez** | Senior Logistics & Supply Chain Specialist (Client Fulfillment & Accounts) | Moncton, NB | **External** | Trust, Scarcity | Logistics partner customs-hold notice with shipment assessment portal |
| **Peter Pascal** | Junior Network Security Intern (Infrastructure & Security Operations) | Saint John, NB | **Basic** | Familiarity, Consensus | Urgent Wi-Fi 6 / VLAN project checklist linking to fake project workspace |
| **Marshall Allenson** | Chief Technology Officer (Executive Leadership) | Quispamsis, NB | **Executive** | Authority, Familiarity, Time Pressure | Personalized external supplier partnership leveraging public sauna-building interest |
| **Ciara Jones** | Accounts Payable Coordinator (Finance & Accounting) | Miramichi, NB | **Elevated** | Authority, Urgency, Familiarity | Head of Accounting year-end reconciliation request before Christmas break |
| **Kathy Cowan** | Senior Client Relations Manager (Sales & Business Development) | Toronto, ON | **Elevated** | Familiarity, Reciprocity, Authority | CEO same-day review request with attached Managed Services Agreement PDF |

---

## Detailed Fictional Persona Profiles

### 1. Daniel Ortiz - Senior Facilities & Physical Security Coordinator
* **Email:** `daniel.ortiz@cariblink-systems.ex` | **Access Level:** Elevated | **Preferred Channels:** Email, Phone
* **Recent Project:** Campus RFID Card Access Upgrade Q3
* **Interests:** Gym, smart-home technology, cycling
* **Role Context:** Coordinates building maintenance, physical access badging, and contractor logistics.
* **Risk & Tactic Mapping (`Authority`, `Urgency`):** Facilities coordinators routinely handle time-sensitive safety and access-control matters. Even protocol-focused staff can be tested when an urgent notice mimics an internal senior-management mandate tied directly to an active RFID rollout.

### 2. Emily Lopez - Senior Logistics & Supply Chain Specialist *(Golden Phish Showcase)*
* **Email:** `emily.lopez@cariblink-systems.ex` | **Access Level:** External | **Preferred Channels:** Email
* **Work / Personal Phone (Fictional):** `555-018-1010` / `555-018-1011` | **Profile URL:** `https://linkedin.example/elopez`
* **Recent Project:** Atlantic Region Hardware Dispatch Overhaul
* **Interests:** Marathon running, specialty coffee, online shopping
* **Role Context:** Oversees institutional hardware delivery contracts, freight logistics, and client invoice reconciliation across Atlantic Canada.
* **Risk & Tactic Mapping (`Trust`, `Scarcity`):** Although cautious with generic attachments, Emily manages a high volume of daily vendor and carrier correspondence. A contextual customs-hold notice impersonating a logistics partner and referencing her active dispatch overhaul tests whether she independently validates sender domains, shipment IDs, and unexpected payment portals.

### 3. Peter Pascal - Junior Network Security Intern
* **Email:** `peter.pascal@cariblink-systems.ex` | **Access Level:** Basic | **Preferred Channels:** Slack, Email
* **Recent Project:** Wi-Fi 6 AP Staging & VLAN Testing
* **Interests:** Chess, homelab clustering, gaming
* **Role Context:** Second-year cybersecurity diploma student supporting switch patching, ticket queues, and student Wi-Fi onboarding.
* **Risk & Tactic Mapping (`Familiarity`, `Consensus`):** Junior technical staff frequently collaborate over fast-moving channels and want to avoid holding up team deliverables. Referencing his active Wi-Fi 6 / VLAN work tests whether technical familiarity overrides checking ticket numbers and sender authenticity.

### 4. Marshall Allenson - Chief Technology Officer (CTO)
* **Email:** `marshall.allenson@cariblink-systems.ex` | **Access Level:** Executive | **Preferred Channels:** Phone, Microsoft Teams, Email
* **Recent Project:** Private cloud expansion; AI-assisted service management initiative
* **Interests:** Mountain biking, weight training, woodworking, DIY construction, sauna building, outdoor activities
* **Role Context:** Founder and CTO responsible for executive technology direction, with publicly visible personal building/sauna interests.
* **Risk & Tactic Mapping (`Authority`, `Familiarity`, `Time Pressure`):** Demonstrates the OSINT risk of blending publicly visible personal interests with corporate email accounts. A polished external procurement inquiry referencing custom outdoor sauna construction tests executive boundary discipline and vendor validation.

### 5. Ciara Jones - Accounts Payable Coordinator
* **Email:** `ciara.jones@cariblink-systems.ex` | **Access Level:** Elevated | **Preferred Channels:** Email, Microsoft Teams
* **Recent Project:** Accounts reconciliation initiative; finance reporting process modernization
* **Interests:** Pottery, escape rooms, astronomy, cooking
* **Role Context:** Manages supplier records, expense documentation, invoice processing, and month-end financial reporting.
* **Risk & Tactic Mapping (`Authority`, `Urgency`, `Familiarity`):** Finance roles are prime targets during seasonal reporting crunches. Framing a priority reconciliation request from the Head of Accounting right before the Christmas break tests whether real calendar deadlines bypass link inspection and out-of-band verification.

### 6. Kathy Cowan - Senior Client Relations Manager
* **Email:** `kathy.cowan@cariblink-systems.ex` | **Access Level:** Elevated | **Preferred Channels:** Phone, Microsoft Teams, Email
* **Recent Project:** Customer experience redesign; managed-services renewal strategy
* **Interests:** Interior design, tennis, historical fiction, wine tasting
* **Role Context:** Builds commercial partnerships, negotiates renewals, and reviews client agreements.
* **Risk & Tactic Mapping (`Familiarity`, `Reciprocity`, `Authority`):** Client-facing managers regularly review contracts on tight turnaround times. Sending a proposed Managed Services Agreement PDF signed by the CEO with a same-day deadline tests whether relationship-driven staff verify attachment provenance and contract approval workflows.

---

## Key Design Takeaways

* **Role Diversity Matters:** Including Basic, External, Elevated, and Executive personas highlights that susceptibility is driven by **workflow alignment**, not lack of technical skill.
* **OSINT Hygiene:** Publicly sharing project names, vendor relationships, or personal side hobbies gives attackers the exact vocabulary needed to make a pretext feel routine.
