# 03 - GoPhish Campaign Lures, Landing Pages & Golden Phish Highlight

| Field | Details |
| :--- | :--- |
| **Platform** | GoPhish (Kali Linux lab VM) + Instructor-Provided SMTP (`10.1.2.25`) + Thunderbird Client |
| **Delivery Vectors Tested** | Spearphishing Links (`MITRE ATT&CK T1566.002`) & Spearphishing Attachment (`T1566.001`) |
| **Landing / Outcome Paths** | 3 Custom Interactive Demo Pages, 1 Awareness Warning Screen, 1 Frozen-Screen Simulation, 1 PDF Attachment |
| **Competition Outcome** | **1st Place - Golden Phish Award (December 2026)** |

> **Lab Boundary Reminder:** All email lures, HTTP lab URLs (`http://10.1.5.30/...`), and static demonstration pages were hosted strictly for instructor-approved classroom testing. Every form submitted fixed demonstration markers only; no real payment data, real credentials, or system modifications occurred.

---

## Featured Case Study: Emily Lopez (Golden Phish Showcase)

To model a high-realism external vendor pretext, Group 5 created a branded logistics scenario impersonating **Tell Business Technology** (`tellbusiness@tell.ex`) targeting Emily Lopez's active **Atlantic Region Hardware Dispatch Overhaul**.

### Stage 1: Contextual Customs-Hold Email Lure
* **Subject:** `Your Action is Needed - Customs Review Pending`
* **Principles Used:** **Trust** (familiar supplier styling and project reference `TR-ATL-2026-1184`) and **Scarcity / Operational Pressure** (shipment held pending customs assessment before release).
* **Why It Worked:** In a busy logistics inbox, a clean HTML notice with a matching project title and shipment reference looks like a routine operational dependency rather than an attack.

![Customs Review Pending email sent to Emily Lopez in Thunderbird](images/02-email-emily-lopez.png)

### Stage 2: Simulated Shipment Assessment Landing Page
Clicking **Review Shipment Assessment** redirected the lab browser to `http://10.1.5.30/?rid=...`, displaying a branded shipment summary (`CAD $86.40`) and demonstration-only payment review fields. This illustrates how a benign-looking operational review can smoothly escalate into sensitive financial data collection (`T1056.003` Web Portal Capture concept).

![Simulated Shipment Assessment Review landing page on lab server 10.1.5.30](images/07-landing-emily-shipment.png)

### Stage 3: Post-Interaction Educational Warning Screen
Submitting demonstration values triggered an immediate **Simulated Security Incident - Training Only** screen (`PAYMENT SECURITY WARNING`), displaying a simulated terminal impact readout mapped to **MITRE ATT&CK `T1056` (Input Capture)** sub-techniques (`T1056.001` Keylogging, `T1056.002` GUI Input Capture, `T1056.003` Web Portal Capture, `T1056.004` Credential API Hooking), paired with clear reassurance (`No real payment or system change occurred`) and actionable next steps (`Contact IT` and verify charges directly with the carrier).

![Post-interaction Payment Security Warning training page mapped to MITRE ATT&CK T1056](images/08-landing-emily-security-warning.png)

---

## Additional Persona Scenarios & Observed Outcomes

### 1. Daniel Ortiz - Building Badge Audit Notice (`Authority`, `Urgency`)
* **Subject:** `FINAL WARNING!!! RFID ACCESS WILL BE DELETE`
* **Tactic & Cues:** Tied directly to Daniel's *Campus RFID Card Access Upgrade Q3*, claiming a mandatory senior-management request while intentionally embedding classic red flags (all-caps threat, grammatical errors, unverified sender `tellbusiness@tell.ex`, missing ticket number, and mismatched destination link).
* **Observed Post-Click Outcome:** Clicking the link resulted in a simulated frozen screen rather than a web form, demonstrating why analysts must track click events separately from landing-page loads.

![Building Badge Audit Final Notice email sent to Daniel Ortiz](images/01-email-daniel-ortiz.png)

---

### 2. Peter Pascal - Wi-Fi 6 Staging Checklist (`Familiarity`, `Consensus`)
* **Subject:** `WIFI 6 CHECKLIST MUST BE DONE NOW!!!`
* **Tactic & Cues:** Referenced Peter's *Wi-Fi 6 AP Staging & VLAN Testing* project under a typosquatted support name (`CaribLinkk Tech Supprt`, `wifi-review@cariblinkk-help.test`), combining team-project familiarity with urgent language claiming the project would be blocked.
* **Landing Page Outcome:** Directed to a dark-themed **CaribLink Systems - Wi-Fi 6 AP Staging & VLAN Testing** demonstration workspace showing AP inventories, VLAN tables (`110`, `120`, `130`), and a `Sign in to GitHub` / `Download project repository` prompt.

![Wi-Fi 6 Checklist email sent to Peter Pascal](images/03-email-peter-pascal.png)

![Wi-Fi 6 AP Staging and VLAN Testing demonstration workspace landing page](images/09-landing-peter-wifi6-workspace.jpg)

---

### 3. Marshall Allenson - Executive Supplier Partnership (`Authority`, `Familiarity`, `Time Pressure`)
* **Subject:** `Potential Partnership: Supporting Growth in Outdoor Wellness`
* **Tactic & Cues:** Sent from `frankie.mcflurry@dj-irvyn.example` (fictional *D.J. Irvyn Industrial & Hospitality Group*), blending a professional procurement inquiry with Marshall's publicly visible personal interest in custom outdoor sauna construction.
* **Landing Page Outcome:** Led to a full multi-section **Regional Outdoor Wellness Expansion** supplier portal featuring an initiative overview, sauna showcase, a `Create a Supplier Account` demonstration sign-in form, and a detailed supplier business-profile intake workflow. This scenario highlights the danger of multi-stage pretexts that extend credibility well beyond the initial email.

![Potential Partnership email sent to CTO Marshall Allenson](images/04-email-marshall-allenson.png)

![D.J. Irvyn Regional Outdoor Wellness Expansion landing page overview](images/10-landing-marshall-wellness-overview.jpg)

![D.J. Irvyn Create a Supplier Account demonstration login section](images/11-landing-marshall-supplier-account.jpg)

![D.J. Irvyn Supplier Business Profile intake form](images/12-landing-marshall-business-profile.png)

---

### 4. Ciara Jones - Year-End Financial Reconciliation (`Authority`, `Urgency`, `Familiarity`)
* **Subject:** `Year-End Reporting - Priority Reconciliation Review`
* **Tactic & Cues:** Impersonated `Shelby Moore, Head of Accounting` (`shelby.moore@cariblink-systems.ex`), requesting urgent supplier reconciliation ahead of the Christmas break for the 2026 annual financial report. Noticeable technical cue: a malformed destination URL (`https://https://sites.google.com/view/cariblink/home`) pointing outside an established enterprise finance portal.
* **Observed Post-Click Outcome:** Clicking the link displayed a stark `"You Have Been Hacked!"` awareness simulation screen to serve as an immediate teachable moment on verifying executive finance requests out of band.

![Year-End Reporting Priority Reconciliation email sent to Ciara Jones](images/05-email-ciara-jones.jpg)

![Post-click awareness simulation screen shown to Ciara Jones](images/13-landing-ciara-simulation-warning.jpg)

---

### 5. Kathy Cowan - Proposed Managed Services Agreement (`Familiarity`, `Reciprocity`, `Authority`)
* **Subject:** `Action Required: Proposed Managed Services Agreement`
* **Tactic & Cues:** Signed by `Michael Bennett, Chief Executive Officer` (`michael.bennett@cariblink-systems.ex`), requesting same-day review of a PDF contract (`Client Services.pdf` / `Proposed Managed Services Agreement.pdf`) ahead of upcoming client discussions.
* **Observed Outcome (Attachment Vector - `T1566.001`):** Because this scenario intentionally delivered a harmless downloadable PDF attachment instead of a web link, no landing page was involved. It demonstrates that email security controls must inspect attachments and enforce document provenance alongside link filtering.

![Proposed Managed Services Agreement email with PDF attachment sent to Kathy Cowan](images/06-email-kathy-cowan.png)
