# 01 - Phishing Email Triage & Social-Engineering Analysis

| Field | Details |
| :--- | :--- |
| **Exercise Type** | Controlled Classroom Blue Team Triage Exercise |
| **Scope** | 8 Fictional Sample Phishing Emails (`.example` test domains only) |
| **Principles Evaluated** | Authority, Intimidation, Consensus, Scarcity, Familiarity, Trust, Urgency |

---

## Executive Summary

Before building simulated campaigns in GoPhish, this foundational analysis evaluates eight controlled phishing scenarios to practice breaking down social-engineering techniques from a defender's perspective. For each sample email, the analysis identifies the psychological principles used, highlights exact wording cues, explains why the lure works on its target audience, flags two rapid suspicious indicators, and recommends a concrete defensive mitigation.

---

## Summary Matrix

| Sample | Impersonated Sender | Primary Principles | Core Lure Theme | Key Mitigation |
| :---: | :--- | :--- | :--- | :--- |
| **Email 1** | HR - Payroll Oversight | Authority, Urgency, Intimidation | Payroll tax discrepancy / wage withholding | Verify payroll issues via bookmarked HR portal |
| **Email 2** | Corporate Security Team | Authority, Intimidation, Urgency | Overseas login / account suspension & legal review | Enforce phishing-resistant MFA & check security portal directly |
| **Email 3** | IT Service Desk | Consensus, Authority, Urgency | 87% of staff completed 2-minute security update | Deploy mandatory updates via MDM/Intune, not email links |
| **Email 4** | Campus Library Services | Scarcity, Urgency | Limited printing credit expiring at 11:59 PM | Apply external/unverified sender banners & verify on campus portal |
| **Email 5** | Department Colleague (`Janet`) | Familiarity, Trust | Casual forwarded Word document (`ProjectPlan.docx`) | Sandbox Office attachments & disable macros by default |
| **Email 6** | Payroll System (`SecurePay`) | Trust, Familiarity | Routine e-paystub notification requiring credentials | Enforce SPF/DKIM/DMARC & train users to log in via bookmarks |
| **Email 7** | Campus Facilities | Urgency, Intimidation, Authority | Access card deactivation within 6 hours | Publish official facilities change notices on intranet |
| **Email 8** | Director's Office | Authority, Urgency, Intimidation, Scarcity | 30-minute urgent vendor payment ("Do not forward") | Require out-of-band dual approval for all vendor payments |

---

## Detailed Email-by-Email Triage

### Email 1: Payroll Tax Form Audit
* **Header:** `From: payroll@nbcc-payroll.example` | `Subject: Action Required: Payroll Tax Form Audit - Immediate Response Needed`
* **Social-Engineering Principles:** **Authority**, **Urgency**, **Intimidation**
* **Exact Wording / Cues:**
  * *Authority:* `"This is Human Resources - Payroll Oversight Office"`
  * *Urgency:* `"Immediate Response Needed"`, `"so we can process your next payment without delay"`
  * *Intimidation:* `"Failure to comply may result in withholding of wages."`
* **Why It Is Effective:** Threatening an employee's paycheck triggers immediate stress and fear of financial disruption. Pairing that threat with an official-sounding HR oversight office pushes recipients to comply quickly rather than question the request.
* **2 Quick Suspicious Indicators:**
  1. Unverified lookalike domain (`nbcc-payroll.example`) instead of the official institutional domain, paired with a generic greeting (`"Good morning"`).
  2. Threatening wage withholding while asking the user to upload a tax form through an embedded email link rather than an established payroll portal.
* **Recommended Mitigation:** Train employees never to submit payroll or tax forms through email links and always navigate directly to the official bookmarked HR/payroll portal to verify account notices.

---

### Email 2: Legal Notice - Unauthorized Login Detected
* **Header:** `From: security-alerts@example-company.example` | `Subject: Legal Notice - Unauthorized Login Detected`
* **Social-Engineering Principles:** **Authority**, **Intimidation**, **Urgency**
* **Exact Wording / Cues:**
  * *Authority:* `"Under company security policy"`, `"Corporate Security Team"`
  * *Intimidation:* `"Legal Notice"`, `"immediate account suspension and legal review"`
  * *Urgency:* `"verify your identity now within 24 hours"`
* **Why It Is Effective:** Fear of being blamed for a security incident or facing legal review causes employees to panic and click the verification link immediately to "clear their name" and avoid losing account access.
* **2 Quick Suspicious Indicators:**
  1. Generic greeting (`"Dear Employee"`) with zero specific incident details (no IP address, timestamp, or ticket number).
  2. Escalating a routine login alert straight to a `"legal review"` threat while directing the user to an external credential-harvesting link (`[Verify identity]`).
* **Recommended Mitigation:** Enforce phishing-resistant MFA (such as FIDO2 security keys or passkeys) and instruct staff to verify login alerts directly inside their official account security dashboard or by calling the IT Security desk via a known internal number.

---

### Email 3: IT Mandatory Security Update
* **Header:** `From: it-helpdesk@example-college.example` | `Subject: Most staff already updated - Quick 2-minute action required`
* **Social-Engineering Principles:** **Consensus**, **Authority**, **Urgency**
* **Exact Wording / Cues:**
  * *Consensus:* `"Most staff already updated"`, `"over 87% of staff have already completed"`, `"finish your update like your colleagues"`
  * *Authority:* `"comply with the new IT policy"`, `"mandatory security update"`, `"IT Service Desk"`
  * *Urgency:* `"Quick 2-minute action required"`
* **Why It Is Effective:** Highlighting that `"over 87%"` of coworkers have already complied creates peer pressure and reassures the recipient that the link must be safe. Framing it as a `"two-minute"` mandatory IT task lowers resistance.
* **2 Quick Suspicious Indicators:**
  1. Legitimate enterprise IT teams push security updates automatically via endpoint management tools (such as Intune, WSUS, or ePO) rather than emailing web links.
  2. Vague references to `"the new IT policy"` with no change ticket number, no personalized greeting (`"Hi"`), and artificial peer-pressure statistics.
* **Recommended Mitigation:** Standardize software and security updates through centralized endpoint management tools and explicitly notify staff that IT will never distribute mandatory security updates via clickable email links.

---

### Email 4: Expiring Library Printing Credit
* **Header:** `From: library-services@example.example` | `Subject: Last chance - Limited printing credit expires tonight`
* **Social-Engineering Principles:** **Scarcity**, **Urgency**
* **Exact Wording / Cues:**
  * *Scarcity:* `"Limited printing credit"`, `"one-time extension offered only to a small number of students"`, `"before it's gone"`
  * *Urgency:* `"Last chance"`, `"about to expire (today at 11:59 PM)"`
* **Why It Is Effective:** Students value free campus resources like printing credits. Framing the offer as both exclusive (`"small number of students"`) and expiring tonight creates fear of missing out (FOMO) and prompts rushed clicking.
* **2 Quick Suspicious Indicators:**
  1. Generic domain (`example.example`) and generic salutation (`"Hello"`) that does not name the student or reference a student account ID.
  2. Artificial scarcity (`"one-time extension offered only to a small number"`) tied to a midnight deadline requiring a click on an external `[Claim credit]` link.
* **Recommended Mitigation:** Enable external-sender warning banners and URL rewriting/reputation inspection at the email gateway, and educate students to check campus service balances only through the official student portal.

---

### Email 5: Casual Forwarded Project Document
* **Header:** `From: janet.mcgill@dept.example` | `Subject: Fwd: FYI - short review needed` | `Attachment: ProjectPlan.docx`
* **Social-Engineering Principles:** **Familiarity**, **Trust**
* **Exact Wording / Cues:**
  * *Familiarity:* Casual first-name exchange (`"Ben - can you take a look..."`, `"- Janet"`), `Fwd: FYI` subject line mimicking routine internal chat
  * *Trust:* Implies an existing working relationship and a harmless request (`"add a couple comments? Thanks!"`)
* **Why It Is Effective:** Unlike obvious high-pressure scams, brief and friendly colleague messages blend naturally into a busy workday. People are inclined to help a known coworker and open a familiar `.docx` file without second-guessing it.
* **2 Quick Suspicious Indicators:**
  1. Unexpected attachment (`ProjectPlan.docx`) with zero context about which project or why it was forwarded (`Fwd: FYI`) without any forwarded email thread underneath.
  2. Unrecognized or subtly mismatched sender domain (`dept.example`) instead of the company's standard internal email domain.
* **Recommended Mitigation:** Configure email gateway attachment sandboxing, disable Office macros by default via Group Policy or Endpoint Security rules, and verify unexpected document requests with the sender over a secondary channel (such as Teams or phone).

---

### Email 6: SecurePay e-Paystub Notification
* **Header:** `From: no-reply@payroll-system.example` | `Subject: Your e-paystub is available in SecurePay`
* **Social-Engineering Principles:** **Trust**, **Familiarity**
* **Exact Wording / Cues:**
  * *Trust:* `"the service we use for payroll distribution"`, `"If you did not expect a paystub, contact payroll@company.example"`
  * *Familiarity:* Routine payroll cadence (`"Your e-paystub is now available"`) mimicking normal automated notifications
* **Why It Is Effective:** Employees expect regular paystub emails and recognize the third-party service name. Including a polite "contact payroll if unexpected" line builds false legitimacy, lowering skepticism before asking for corporate credentials.
* **2 Quick Suspicious Indicators:**
  1. Domain mismatch between the sender (`no-reply@payroll-system.example`) and the listed company contact (`payroll@company.example`), plus a generic `"Dear employee"` greeting.
  2. Direct request to `"sign in with your company credentials at the link below"` rather than instructing the user to log in through the official payroll portal independently.
* **Recommended Mitigation:** Enforce strict SPF, DKIM, and DMARC email authentication policies to block spoofed payroll notifications, and require employees to access payroll portals exclusively through saved browser bookmarks or corporate SSO dashboards.

---

### Email 7: Building Access Card Deactivation
* **Header:** `From: facilities@example-campus.example` | `Subject: URGENT: Mandatory card swipe renewal within 6 hours`
* **Social-Engineering Principles:** **Urgency**, **Intimidation**, **Authority**
* **Exact Wording / Cues:**
  * *Urgency:* `"URGENT"`, `"within 6 hours"`, `"immediately"`
  * *Intimidation:* `"will be deactivated in 6 hours"`, `"To avoid being locked out of campus facilities"`
  * *Authority:* `"Mandatory card swipe renewal"`, `"Campus Facilities"`
* **Why It Is Effective:** Being physically locked out of work or campus buildings disrupts an employee's entire day. The tight 6-hour countdown pushes the target to enter sensitive badge details before thinking to verify the notice.
* **2 Quick Suspicious Indicators:**
  1. Extreme 6-hour deadline with all-caps `"URGENT"` formatting and no personalization (no name, employee ID, or building reference).
  2. Asking employees to type their `"card number"` into an unverified web link; legitimate facilities teams already track issued badge numbers in their physical access control system.
* **Recommended Mitigation:** Communicate legitimate physical-access or badge renewals through official intranet announcements and require staff to confirm badge-deactivation notices directly with the campus security or facilities desk.

---

### Email 8: Director's Emergency Vendor Payment
* **Header:** `From: director-office@example.example` | `Subject: Director's Emergency Request - Immediate approval required`
* **Social-Engineering Principles:** **Authority**, **Urgency**, **Intimidation**, **Scarcity**
* **Exact Wording / Cues:**
  * *Authority:* `"Per the Director's office"`, `"Director's Emergency Request"`
  * *Urgency:* `"Immediate approval required"`, `"within 30 minutes"`
  * *Intimidation:* `"avoid contract termination and heavy penalties"`, `"Do not forward"` (isolation tactic)
  * *Scarcity:* `"Because funds are limited this quarter, this is a one-time authorization"`
* **Why It Is Effective:** This classic Business Email Compromise (BEC) / invoice-fraud lure combines executive pressure, fear of causing costly contract penalties, an extreme 30-minute window, and an explicit `"Do not forward"` instruction designed to stop the employee from double-checking with colleagues.
* **2 Quick Suspicious Indicators:**
  1. Secrecy instruction (`"Do not forward - use the attached approval form"`) specifically crafted to bypass normal accounting reviews and peer verification.
  2. Vague sender identity (`director-office@example.example`, generic `"Team"` greeting, unnamed `"Administrative Office"`) demanding an unverified payment approval in 30 minutes.
* **Recommended Mitigation:** Enforce mandatory dual-approval financial controls and out-of-band verbal verification (calling a known phone number or checking directly in person/Teams) for all urgent invoice approvals or wire/payment changes regardless of claimed executive seniority.
