# Operating Philosophy — ICT Risk, Operational Resilience & AI Governance

> **Scope:** Illustrative reference operating philosophy for an Irish Payment Institution / E-Money Institution across **Pillars 1–6** and **`executive-reporting/`**.  
> **Primary Regulatory Anchors:** **EU DORA** (Regulation (EU) 2022/2554) · **CBI Cross-Industry Guidance on Operational Resilience** (incl. July 2025 update) · **CBI IAF Act 2023** (Conduct Standards & annual F&P certification — *binding*; voluntary SEAR-style "reasonable steps" evidence) · **S.I. No. 20 of 2026** (`PCF-56`, effective 10 Feb 2026; monitoring **CBI CP175**) · **EU AI Act** (Regulation (EU) 2024/1689, amended by **Regulation (EU) 2026/1744**) & **Ireland's Regulation of AI Act 2026** (Act No. 31 of 2026) · **PSD2** *(in force; PSD3/PSR readiness monitored)* · **Instant Payments Regulation (EU) 2024/886** *(9 April 2027 euro instant-payments mandate for PIs/EMIs)*.

---

## 1. Outcome-First, Not Tool-First

Security and resilience exist to protect **real payment outcomes**, not to generate compliance paperwork or satisfy software checklists. Every control, policy, and register in this repository traces directly back to a customer-facing service, a quantified harm ceiling, and a verifiable recovery obligation.

* We run **12 formula-driven Excel registers** across Pillars 1–6 and executive reporting so risk posture updates automatically from operational evidence rather than manual quarterly slide-deck chases.
* External regulatory outputs (`ICT-SAT`, `DORA RoI`, `4h/72h/30d` incident notices, and AI governance packs) are generated as a **by-product** of running the business cleanly.

---

## 2. External `CIBS` vs. Internal `CIF` Boundaries (CBI Guideline 4)

We anchor our resilience architecture to five Board-approved, external-facing **Critical or Important Business Services (`CIBS-01`–`CIBS-05`)**, kept strictly separate from internal **Critical or Important Functions (`CIFs`)**:

| ID | Business Service | Tolerance Ceiling | Internal IT RTO Buffer (`<= 75%`) | Key External Harm |
| :--- | :--- | :--- | :--- | :--- |
| **`CIBS-01`** | **SEPA Instant Credit Transfers (24/7/365)** | `30 mins` / `0` txn loss | `22 mins` (`INT(30 * 0.75)`) | Immediate liquidity & settlement halt *(also impacted by IPR 9 Apr 2027 mandate)* |
| **`CIBS-02`** | **Card Acquiring / Issuing & POS Authorization** `[CONFIRM FINAL NAME]` | `45 mins` / `0` txn loss | `33 mins` (`INT(45 * 0.75)`) | Merchant revenue loss & failed consumer checkout |
| **`CIBS-03`** | **Customer Fund Safeguarding & D+1 Reconciliation** | `4 hours` / `EUR 0.00` variance | `180 mins` (`INT(240 * 0.75)`) | Safeguarding breach & depositary exposure (`PCF-56`) |
| **`CIBS-04`** | **Customer Onboarding & Biometric eKYC** | `4 hours` / `< 5m` session | `180 mins` (`INT(240 * 0.75)`) | Delayed account access & AML/eKYC queue backlog |
| **`CIBS-05`** | **Merchant Settlement & Payout Batching** `[CONFIRM FINAL NAME]` | `3 hours` / `0` txn loss | `135 mins` (`INT(180 * 0.75)`) | Working-capital disruption for SME merchants |

* **Explicit Classification of Non-CIBS / Internal CIFs:** Internal enterprise tools (such as M365/email, HR/payroll, BI analytics, and marketing) are **explicitly logged and excluded as Non-CIBS or Internal CIFs** with documented rationale—never silently ignored.

---

## 3. Deployer-First AI Governance (Early-Readiness Posture)

As a regulated Payment Institution with **zero in-house trained AI models**, we operate strictly as a **Deployer** under **Regulation (EU) 2024/1689 (Art. 3(3)–(4))** while actively monitoring **Ireland's Regulation of AI Act 2026 (Act No. 31 of 2026)**, which granted Ireland's AI Office information powers from **1 December 2026**.

* **Timing Precision (`Regulation (EU) 2026/1744`):** Following the **Digital Omnibus on AI** (in force 27 July 2026):
  * **Already Live:** Prohibited AI practices (**Art. 5**, extended 2 Dec 2026) and transparency obligations (**Art. 50**, live since 2 Aug 2026).
  * **Early-Readiness Target (Deferred to 2 Dec 2027):** Standalone **Annex III high-risk deployer obligations** (including **Art. 26** operational monitoring and **Art. 27** Fundamental Rights Impact Assessments). Pillar 6 enforces these controls **ahead of the deadline** as a governance standard.
* **Annex III Point 5(b) & Art. 25 / 27 Precision:**
  * The explicit **financial fraud detection carve-out** in Point 5(b) applies within creditworthiness/credit-scoring contexts (standalone AML monitoring falls outside Point 5(b) unless it evaluates credit scores; the carve-out does *not* extend to Point 4(b) worker monitoring).
  * We monitor all **three Art. 25(1) Provider-trigger risks**: own-name rebranding, substantial modification, or changing intended purpose to high-risk.
  * **Art. 27 FRIAs** are mandatory for private firms deploying Annex III Points 5(b)/5(c) systems and applied precautionarily to biometric eKYC (`AI-004`), cross-referencing DPIAs under **Art. 27(4)** and supporting **Art. 27(5)** authority notification where required.
* **AI Literacy Training:** Because Regulation (EU) 2026/1744 shifted primary statutory AI-literacy obligations toward Member States/the Commission, we maintain annual Board and PCF AI training as an **internal firm governance standard**.

---

## 4. Crisis Discipline & Statutory Clocks (No Improvisation Under Fire)

When a major ICT or cyber incident hits, decision-making follows pre-tested playbooks (`IRP-01`–`IRP-04`) and deterministic clocks rather than ad-hoc bridge calls:

* **Internal Triage SLA:** **`<= 45 minutes`** Mean Time to Classify (`MTTC`) using `RTS (EU) 2024/1772` criteria.
* **Mandatory DORA Reporting Clocks (`RTS (EU) 2025/301`, Art. 5(1)(a)):**
  * **Initial Notification:** Within **`4 hours` of *classification* as a major incident** (outer cap: **`24 hours` from awareness**).
  * **Intermediate Report:** Within **`72 hours`** of initial notification *(plus updated report without undue delay upon recovery)*.
  * **Final Report:** Within **`1 month`** of the intermediate (or latest updated) report.
* **Hard Containment:** Tested **`60-second` API kill-switches** for degraded AI/vendor integrations and pre-staged manual/MVS fallbacks.

---

## 5. Non-Rolling 90-Day Risk Exceptions & Anti-Reset Rules

Temporary gaps are managed openly—never hidden behind silent renewals:

* **Locked Original Approval Date:** Every Risk Exception tracks its `<= 90-day` expiry against the **Original Approval Date**, preventing teams from resetting the clock by re-dating a cycle.
* **Automatic Escalation:** Any exception remaining open past **90 days total age** *or* requesting **Renewal #2** flips automatically to **`EXPIRED - ESCALATE`** and requires formal **Board Risk Committee (`BRC`)** review.
* **Verified Closure Only:** Closed exceptions are **never deleted** from the register; they remain archived with `Closed? = Y`, `Closure Date`, and independent **`2L Verification Ref`**.

---

## 6. Two-Altitude Translation (Engineering Reality ↔ Board Accountability)

* **To Engineering & Product:** We translate DORA, CBI guidance, and the EU AI Act into concrete tickets, clear SLAs (`<= 7 days` for Critical/KEV patches, **`<= 75%` internal IT RTO buffer** against Board Impact Tolerance—e.g., `<= 22 mins` for SEPA Instant's `30-min` tolerance), and automated CI/CD checks.
* **To the Board & PCF Holders (`IAF` — Voluntary SEAR-Style):** We roll those same metrics up via trace-to-source KRI feeds into **10 Enterprise KRIs (`executive-reporting/`)** showing appetite status (`WITHIN APPETITE`, `WATCH / BREACH`, `BREACH - ESCALATE`), overdue `CAPAs`, and evidence supporting **IAF Conduct Standards**, **annual F&P certification**, and **voluntary SEAR-style "reasonable steps"** accountability *(SEAR itself is not currently scoped to PIs/EMIs)*.
* **Active-Law Citation Rule:** In-force legislation (e.g., **PSD2**) is clearly distinguished from pending or monitored frameworks (e.g., **PSD3/PSR**, **CBI CP175** closing 17 Feb 2027).

---

## 7. How We Stop Dashboards From Turning "Watermelon Green"

Through strict **Three Lines segregation**, **No-Watermelon closures**, and **append-only Tier A / B / C change control**:

* **Segregated Ownership (`DORA Art. 6(4), 6(6)–(7)`):**
  * **1st Line** builds, operates, evidences, and remediates controls (`PCF-42` COO/Ops, `PCF-49` CIO, `PCF-56` Safeguarding, `CF1` Procurement/TPRM, Business Service Owners).
  * **2nd Line** sets appetite/methodology, challenges assumptions, approves exceptions, and submits CBI Portal filings (`PCF-14` CRO, `PCF-12` / `PCF-52` Compliance & AML/CTF, Head of ICT & InfoSec Risk).
  * **3rd Line** (`PCF-13` Head of Internal Audit) independently verifies closures via trace-to-source testing.
* **No Silent Closures or Overrides:** Exceptions, audit actions, and cross-workbook mismatches stay visibly open until **both** a Closure Date and 2L/3L Verification Ref are recorded. Missing inputs remain explicitly blank (`Pending BRC` / `Pending Verify`), and live `TODAY()` formulas expose aging in real time.
* **Tiered Change Control (Append-Only 6-Column Version Log):** Operational edits (**Tier A**, Working Group), internal IT targets/formulas (**Tier B**, `ORRC`), and Impact Tolerances / `CIBS` scope / `> 90d` exceptions (**Tier C**, `BRC`) are appended as `Item | Old Value | New Value | Driver & Evidence | Approver | Effective Date`—**never overwritten** and **never loosened solely to mask slow IT**.
