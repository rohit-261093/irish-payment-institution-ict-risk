# Executive Brief — Operational Resilience, ICT Risk & EU AI Act Blueprint

> **Reading Guide:** This is the single executive front door for this repository.  
> **30 seconds:** Read *Executive Summary* and *Strategic Posture by Pillar*.  
> **2 minutes:** Review *Executive Decision Gates* and *Risk & Escalation Boundaries*.  
> **Deep dive:** Use `README.md` for program overview, `index.md` for cross-pillar architecture & CBI mapping, and pillar folders for controls and live `.xlsx` registers.

---

## 1. Executive Summary
* **Mandate:** Enable a Central Bank of Ireland (CBI)–authorised Payment Institution to operate real-time payment rails (`SEPA Instant`, card acquiring, safeguarding ledgers) and third-party AI APIs with defensible compliance across **DORA**, **CBI Operational Resilience & Outsourcing Guidance**, **IAF/SEAR**, and the **EU AI Act / Ireland's Regulation of Artificial Intelligence Act 2026**.
* **Strategic Objective:** Protect customer outcomes and supervisory credibility without slowing commercial delivery—replacing static policy binders with **hard decision gates** and **single-source-of-truth supervisory telemetry** across 6 pillars and 12 live registers.
* **AI Operating Posture:** **100% Third-Party AI Deployer (`0` in-house trained models)**—eliminates provider-level model-training overhead and focuses strictly on **EU AI Act Article 26** deployer obligations.
* **Overall Status:** 🟢 **Design Complete** *(All 6 pillars, operating guides, and 12 formula-driven registers are built; populate live RAG status per cycle prior to Board Risk Committee review.)*

---

## 2. Strategic Posture by Pillar
*How each pillar converts regulatory mandate into business protection, and where executive attention is required.*

| Pillar | Strategic Outcome (What Is Protected) | Posture | Executive Ask / Gate |
| :--- | :--- | :---: | :--- |
| **[01. Governance & Impact Tolerances](pillar-01-governance-and-impact-tolerances/README.md)** | Board-approved `CIBS-01` to `CIBS-05` harm limits and clear `IAF/SEAR` (`PCF`) accountability | 🟢 Ready | Annual Board RTO/RPO approval & 90-day risk exception sign-off |
| **[02. ICT Protection & Change Control](pillar-02-ict-protection-and-change-control/README.md)** | Uninterrupted core payment rails via crypto/PAM hygiene and automated pre-release gates | 🟢 Ready | Exception approval only for deferred Critical/KEV fixes (`> 7d`) |
| **[03. Incident Response & CBI 4-Hour Clock](pillar-03-incident-response-and-cbi-reporting/README.md)** | Defensible supervisory credibility during outages (`45m` triage, `4h` CBI notice, `72h` intermediate, `30d` RCA) | 🟢 Ready | Major incident escalation sign-off (`PCF-1` / `PCF-14`) & client notice approval |
| **[04. Resilience Testing & TIBER-IE TLPT](pillar-04-resilience-testing-and-tiber-ie/README.md)** | Proven failover capacity (`<= 75%` of RTO) and validated cyber-attack resilience | 🟢 Ready | Annual test plan / TLPT sign-off & `<= 60d` finding-closure confirmation |
| **[05. Third-Party Risk & DORA RoI](pillar-05-third-party-risk-and-dora-roi/README.md)** | Controlled vendor/cloud concentration, enforceable `Art. 30` terms, and exit readiness | 🟢 Ready | Annual **EBA DPM 4.0 RoI** Board approval & `CIF`-critical vendor exit sign-off |
| **[06. EU AI Act Deployer Governance](pillar-06-eu-ai-act-governance/README.md)** | Safe adoption of third-party AI APIs with zero accidental `Art. 25` Provider reclassification or Shadow AI exposure | 🟢 Ready | Pre-go-live `Art. 27` FRIA sign-off & high-risk API approval (`AI-002`, `AI-001/004/005`) |

---

## 3. Executive Decision Gates (Where Leadership Engages)
*Directors and Pre-Approval Controlled Function (`PCF`) holders are engaged **only** at these decision gates—never on routine execution.*

| # | Decision Gate | Primary Accountable Role (`IAF/SEAR`) | Trigger / Cadence | Consequence if Delayed |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Impact Tolerances & Risk Exceptions** | Board Risk Committee (`INEDs`) | Annual / 90-day exception expiry | Operating outside Board-approved harm limits |
| **2** | **Major ICT Incident Escalation** | CEO (`PCF-1`) & CRO (`PCF-14`) | `<= 45m` triage breach of EU RTS thresholds | Missed `4-hour` CBI Portal statutory clock |
| **3** | **TIBER-IE / TLPT Scope & Closure** | Board Risk Committee (`INEDs`) | Annual / `60d` post-test replay | Unvalidated resilience on `CIBS-01` to `CIBS-05` |
| **4** | **DORA Register of Information (RoI)** | Board Risk Committee (`INEDs`) | Annual CBI XBRL submission | Non-compliant `EBA DPM 4.0` regulatory filing |
| **5** | **High-Risk Third-Party AI Go-Live** | CRO (`PCF-14`) / MLRO (`PCF-52`) | Pre-production / quarterly audit pack | Exposure under **Irish AI Act 2026** market surveillance |

---

## 4. Risk Posture & Escalation Boundaries
* **Within Tolerance (Team-Handled — Do Not Escalate):** Routine asset/vendor logging, minor incident aggregation (`Art. 8(2)`), scheduled quarterly PAM/BCDR drills, and `Art. 30` / DDQ reviews within the `7-business-day` SLA.
* **Escalate Immediately (Executive Trigger):** Any regulatory inquiry or supervisory ambiguity, expired 90-day risk exception, Major Incident triggering the `4-hour` CBI clock, critical third-party/AI API kill-switch activation, or `> 60-day` overdue TIBER-IE/CAPA remediation.
* **Strategic Cross-Pillar Interlocks:**
  * **Customer Harm Spine:** `CIBS-01` to `CIBS-05` (Pillar 1) anchor all assets, incidents, tests, vendors, and AI APIs.
  * **AI-to-DORA Escalation:** Any serious third-party AI malfunction (Pillar 6) automatically triggers the `45-minute` triage and `4-hour` CBI clock (Pillar 3).

---

## 5. Pillar Transition & Exit Standard
A pillar is considered **closed for executive purposes** when three conditions hold:
1. **Mandate Alignment:** Scope, materiality boundaries, and `CIBS` mappings are acknowledged by the accountable `PCF` / Board committee.
2. **Exception Clarity:** Every out-of-tolerance gap is either remediated or formally accepted with a named owner and expiry date.
3. **Traceable Evidence:** All executive dashboard metrics trace directly to the companion `.xlsx` register with zero broken ownership.

---

## 6. Repository Navigation (By Audience)
* **Board, Directors & Sponsors:** Start and end here (`EXECUTIVE_BRIEF.md`). Only click deeper for a specific decision gate or Amber/Red exception.
* **Program & Regulatory Leads:** Open [`index.md`](index.md) for cross-pillar integration, CBI inspection mapping, and the full `IAF/SEAR` RACI matrix.
* **Operators, Risk & Audit Teams:** Open [`README.md`](README.md) and individual pillar folders (`pillar-01` through `pillar-06`) for workflows, KPIs, and the 12 Excel registers.
