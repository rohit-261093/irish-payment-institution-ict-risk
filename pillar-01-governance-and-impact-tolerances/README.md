# Pillar 1: Operational Resilience Governance, CIBS & Impact Tolerances

**Regulatory Basis:** DORA Chapter II (Articles 4–16; proportionality, governance, ICT RMF, Three Lines segregation, strategy & awareness) · Central Bank of Ireland (CBI) Cross-Industry Guidance on Operational Resilience (Guidelines 1–15; core Pillars 1 mappings: G1, G4–G6, G8, G11, G13) · CBI Individual Accountability Framework (`IAF`) Act 2023 (Conduct Standards & annual F&P certification — *binding*; voluntary SEAR-style "reasonable steps" discipline) · S.I. No. 20/2026 (`PCF-56`, live 10 Feb 2026; monitoring CBI CP175, 17 Nov 2026 – 17 Feb 2027) · CBI `ICT-SAT` · EU AI Act (Art. 4 literacy) & Ireland Regulation of AI Act 2026 · PSD2 *(in force; PSD3/PSR readiness monitored)*

> **Three Lines Independence Note (DORA Art. 6(4)):** 1st Line (`PCF-42`, `PCF-49`, `PCF-56`, `CF1`, Business Service Owners) delivers services, dependency maps, recovery drills, compensating controls, and exception requests. 2nd Line (`PCF-14`, `PCF-12 / PCF-52`, Head of ICT & InfoSec Risk) sets independent appetite/methodology, challenges, holds veto rights on exceptions, and oversees regulatory filings. 3rd Line (`PCF-13`, Head of Internal Audit) provides independent assurance and validates closure of Critical/TLPT findings. No line grades its own work.

---

## 1. Why Pillar 1 Works This Way (Plain-English Q&A)

### Why start with Critical or Important Business Services (`CIBS`) instead of an IT server list?
Regulators and customers care about disrupted payment outcomes, not individual servers. If a microservice crashes and fails over invisibly, that is an IT event; if SEPA Instant clearing halts beyond tolerable limits, customers cannot move money and regulatory obligations are breached. Pillar 1 anchors Pillars 2–6 to five Board-approved external **`CIBS` (`CIBS-01`–`CIBS-05`)**, kept strictly separate from internal **Critical or Important Functions (`CIFs`)** and mapped down to applications, people, processes, data stores, cloud regions, facilities, and 4th-party subcontractors.

### How is an Impact Tolerance different from an IT `RTO` or `RPO`?
They are **not** the same metric:
* **Impact Tolerance (Board-owned, Tier C):** The maximum tolerable level of disruption to an external **business outcome** (maximum duration, failed transaction volume/value, or safeguarding variance) before intolerable harm occurs—anchored to quantitative harm bands and **peak operating windows** (e.g., Friday payday evening for `CIBS-01`, D+1 bank sweep cutoff for `CIBS-03`).
* **Internal IT `RTO` / `RPO` Target (Operational/Tactical, Tier B):** Tighter engineering recovery targets set **inside** the Impact Tolerance—aligned to Pillar 4's unified **`<= 75%` of Impact Tolerance** buffer rule (`CHG-2026-03`)—so normal failover noise never breaches the Board ceiling.
* **Minimum Viable Service (`MVS`) / Degraded Fallback:** Documented manual or reduced-capacity mode (e.g., AML analyst queue fallback for `CIBS-04`) that limits customer harm while primary systems recover.

### How do we set Impact Tolerances without guesswork?
In `Impact_Harm_Calibration` (`pillar-01-board-governance-and-harm-calibration.xlsx`), disruption harm is scored `1–5` (`4–5` = intolerable) across time buckets covering every approved tolerance (`15m`, `30m`, **`45m`**, `1h`, **`3h`**, `4h`, `24h`) and five dimensions: **Customer Harm**, **Safeguarding & Liquidity Integrity**, **Financial Stability / Contagion / Scheme Penalty**, **Regulatory / Legal Breach**, and **Reputational / Franchise / Data Integrity**—tested under severe-but-plausible **peak-window** conditions. The tightest intolerable tipping point across dimensions caps the Board-approved tolerance.

### What happens when a team genuinely cannot fix a control gap on time?
Silent risk acceptance is prohibited. Teams must log a time-boxed **Risk Exception (`<= 90 days`)** in `Risk_Exception_Register` with verified compensating controls, an explicit 1L remediation owner, independent 2L review/approval, and a non-rolling expiry date linked to its **Original Approval Date**. Exceptions cannot roll forward silently; any renewal past 90 days (or a second renewal) requires formal **Board Risk Committee (`BRC`)** approval. Closed items are never deleted—they stay in the register with `Closed? = Y`, closure date, and 2L verification evidence.

---

## 2. End-to-End Operating Process & Hard Decision Gates

1. **Step 1 — `CIBS` vs. `CIF` Classification & Scope Documentation (`Annual & Trigger-Based`):**
   * 1L Business Service Owners propose and document in-scope external rails (`CIBS-01`–`CIBS-05`) **plus exclusion rationale** for non-CIBS services; 2L (`PCF-14`) challenges classification; `BRC` approves.
   * *Current Portfolio `[CONFIRM CIBS-02 & CIBS-05 titles across all repos]`*:
     * `CIBS-01`: SEPA Instant Credit Transfers (24/7/365) — `30m` tolerance / `0` txn loss *(1L: `PCF-42`)*
     * `CIBS-02`: `[CONFIRM: Card Acquiring vs. Card Issuing & POS Authorization]` — `45m` tolerance / `0` txn loss
     * `CIBS-03`: Customer Fund Safeguarding & D+1 Reconciliation — `4h` tolerance / `EUR 0.00` variance *(1L: `PCF-56`)*
     * `CIBS-04`: Customer Onboarding & Biometric eKYC — `4h` tolerance / `< 5m` session *(1L: Onboarding Ops; 2L oversight: `PCF-52`)*
     * `CIBS-05`: `[CONFIRM: Merchant Settlement & Payout Batching vs. Merchant Working Capital]` — `3h` tolerance / `0` txn loss
   * **Hard Gate 1 (New Product / Material Change Launch Gate):** No new payment rail, customer product, material vendor, or AI-enabled flow enters production until classified (`CIBS` vs. `CIF`), assigned a 1L owner + 2L overseer, mapped to dependencies, and given Board-approved tolerances.
2. **Step 2 — End-to-End Dependency & Concentration Mapping (`Quarterly Target Refresh`):**
   * 1L Engineering (`PCF-49`), Ops (`PCF-42`), and TPRM (`CF1`) map every `CIBS` end-to-end across **people** (key-person / 24×7 rota), **processes**, **applications/data stores/backups**, **facilities**, **cloud regions**, and **DORA RoI Vendor IDs + 4th-party subcontractors** (cross-linked to Pillar 5 `B_01–B_99`), flagging **Single Points of Failure (`SPOFs`)** and correlated blast radii (e.g., shared `CoreLedger` / `AWS eu-west-1`).
   * *Maturity note:* `OPRES-04` sits at Maturity `3` (target `4`) while 4th-party, people, and facilities layers are completed.
   * **Hard Gate 2 (SPOF / Concentration Gate):** Any `CIBS` dependency lacking active-active redundancy or a tested failover/MVS path must carry an active, compensating-controlled Risk Exception or Board waiver.
3. **Step 3 — Harm Calibration, ICT RMF Alignment & Tolerance Approval (`Annual & Out-of-Cycle`):**
   * 2L Risk (`PCF-14`) facilitates calibration workshops with 1L owners, Treasury, and `PCF-56`, verifies binding constraints against quantitative harm anchors, and submits Impact Tolerances, internal `RTO/RPO` targets, risk appetite thresholds, and the **ICT RMF / Digital Operational Resilience Strategy** (incl. multi-vendor strategy, DORA Art. 6(8)–(9)) to the `BRC`.
   * **Hard Gate 3 (Trigger-Based Recalibration Gate):** Out-of-cycle review is mandatory after any major ICT incident, material vendor exit/failure, M&A/re-platforming, high-risk AI deployment, or drill exceeding `75%` of Impact Tolerance. **Hard rule:** Never loosen an Impact Tolerance solely to mask slow IT recovery.
4. **Step 4 — `IAF` Attestations, `ICT-SAT`, Budget & Exception Governance (`Quarterly / Annual`):**
   * Accountable roles (`Exec / 1L`, `2L`, `3L`) complete **90-day `IAF` reasonable-steps attestations** and **annual DORA Art. 5(4) & EU AI Act Art. 4 literacy training** (plus all-staff awareness per DORA Art. 13(6)). Annual `ICT-SAT` / CBI OpRes Self-Assessment and ICT budget/headcount sign-off (Art. 5(2)(g)) go to the `BRC`.
   * **Hard Gate 4 (90-Day Exception Expiry Gate):** Any unclosed exception reaching `> 90 days` from original approval (or requesting Renewal #2) triggers `EXPIRED - ESCALATE` and mandatory `BRC` review.
   * **Hard Gate 5 (No-Watermelon Closure Gate):** No Risk Exception, `OPRES` remediation action, or Board action flips to `Closed = Y` until 2L verifies closure evidence (or 3L `PCF-13` for Critical/TIBER-IE items).

---

## 3. Delegated Change Control (`Tier A / B / C`)

Every change to governed Pillar 1 artefacts is appended to `Change_Control_Log` (never overwritten silently):

| Tier | Scope | Approver | Required Evidence |
| :--- | :--- | :--- | :--- |
| **Tier A — Operational** | CMDB tags, contact/rota edits, PCF label alignment, SOP typos | Working Group *(2L informed)* | Change ticket + log entry |
| **Tier B — Tactical** | Internal IT `RTO/RPO` targets, warning/RAG bands, drill schedule, dashboard formulas | `ORRC` / ExCo (`PCF-49` + `PCF-14` + `PCF-12`) | 1-page Change Request + 2L challenge + log entry |
| **Tier C — Strategic** | Adding/retiring `CIBS`, Impact Tolerances, materiality thresholds, `> 90d` exceptions, Policy/AI Charter | **Board Risk Committee (`BRC`) / Board** | 1-page Change Request + 2L opinion + Board minute ref |

---

## 4. RACI & Three Lines Accountability Matrix (`IAF` Aligned)

*(**R** = Responsible · **A** = Accountable · **C** = Consulted / Challenge · **I** = Informed)*

| Pillar 1 Activity | `BRC` / Board | CEO (`PCF-8`) | 1L Business & Tech (`PCF-42`, `PCF-49`, `PCF-56`, `CF1`) | 2L Risk & Compliance (`PCF-14`, `PCF-12 / PCF-52`) | 3L Internal Audit (`PCF-13`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Approve ICT RMF, Strategy, Budget & Self-Assessment (`ICT-SAT`)** | **A** | **C** | **R** *(inputs/costing)* | **R** *(compile & challenge)* | **I** *(assure)* |
| **Classify `CIBS` vs. `CIF` & Approve Impact Tolerances** | **A** | **C** | **R** *(service proposals)* | **C** *(independent challenge)* | **I** *(assure)* |
| **End-to-End Dependency & 4th-Party Mapping** | **I** | **I** | **R / A** *(data hygiene)* | **C** *(challenge & SPOF check)* | **I** *(sample test)* |
| **Time-Bucket Harm Calibration Workshops** | **A** *(tolerances)* | **C** | **C** *(impact inputs)* | **R** *(methodology & scoring)* | **I** |
| **Risk Exception (`<= 90d`) Approval & Compensating Controls** | **I** | **I** | **R** *(remediation plan)* | **A** *(`PCF-14` veto/sign-off)* | **I** |
| **Risk Exception Renewal (`> 90d` / Renewal #2)** | **A** | **C** | **C** *(updated plan)* | **R** *(escalation memo)* | **I** *(verify Critical)* |
| **Trace-to-Source Audit & Closure Verification (Art. 6(6)–(7))** | **A** *(oversight)* | **I** | **C** *(evidence)* | **C** | **R** *(independent)* |

*Note:* Regulatory precision — `PCF-8` replaces `PCF-1` (Executive Director); `PCF-49` (CIO) replaces `PCF-46` (Investor Money Oversight); `PCF-12` (Compliance) and `PCF-52` (AML/CTF) are tracked explicitly alongside `PCF-42` (COO/Payments Ops), `PCF-56` (Safeguarding), `PCF-14` (CRO), `PCF-13` (Internal Audit), and non-PCF `CF1` (Procurement/TPRM).

---

## 5. Pillar 1 KPIs & Board Scorecard Roll-Up

| Metric / KRI | Target Benchmark | Board Roll-Up | Source Tab |
| :--- | :--- | :--- | :--- |
| **`CIBS` Live Impact Tolerance Breaches** | `0` outages > Impact Tolerance | `KRI-01` (`BREACH - ESCALATE`) | `CIBS_Dependency_Matrix` |
| **Expired Risk Exceptions (`> 90d`, Open)** | `0` open `> 90d` without `BRC` renewal | `KRI-02` (`BREACH - ESCALATE`) | `Risk_Exception_Register` |
| **Drill Recovery vs. Tolerance Buffer** | `100%` of tested `CIBS` `<= 75%` of Tolerance *(+ `0` stale drills)* | Leading / Pillar 4 feed | `CIBS_Dependency_Matrix` |
| **Dependency Mapping Completeness** | `100%` end-to-end incl. 4th parties, people & facilities | `OPRES-04` (currently `3/4`) | `CIBS_Dependency_Matrix` |
| **CBI OpRes / DORA Ch. II Self-Assessment** | `>= 4.0` avg maturity (`0` overdue CAPAs) | Annual `ICT-SAT` pack | `CBI_OpRes_Self_Assessment` |
| **90-Day `IAF` Attestations & Annual Training** | `100%` current *(Amber flag `<= 30d` to due)* | Scorecard `IAF` KPI | `PCF_IAF_And_Board_Training` |
| **Exceptions Expiring Soon (`<= 14d`)** | Proactive escalation / closure plan active | Leading indicator | `Risk_Exception_Register` |

---

## 6. Annual Board Governance Calendar

* **Q1 (Jan–Mar):** ICT security & resilience budget/headcount sign-off (Jan); Q1 `IAF` attestations due late Jan/early Feb; Annual `CIBS`, Harm Calibration, `ICT-SAT` & CBI OpRes Self-Assessment approval (Feb); Scenario test & TIBER-IE plan check (Mar).
* **Q2 (Apr–Jun):** Q2 `IAF` attestations; H1 `CIBS` dependency refresh & `SPOF` review; all-staff security/AI awareness launch.
* **Q3 (Jul–Sep):** Q3 `IAF` attestations; annual Board/PCF DORA Art. 5(4) & EU AI Act Art. 4 training; `CIBS` peak-window calibration prep.
* **Q4 (Oct–Dec):** Q4 `IAF` attestations; `BRC` annual Tolerance re-attestation & `Change_Control_Log` audit; year-end exception & `OPRES` CAPA sweep; `ICT-SAT` pre-filing readiness.

---

## 7. Cross-Pillar Dependencies & Supporting Registers

* **Pillar 2 (Protection):** Consumes `CIBS-01–05` criticality & `RTO/RPO` tiers for patching/PAM prioritization.
* **Pillar 3 (Incidents):** Consumes Impact Tolerances & customer/safeguarding thresholds for major-incident triage and the CBI 4h/72h clock.
* **Pillar 4 (Testing):** Tests drills against the `<= 75%` internal buffer target and feeds results back into `CIBS_Dependency_Matrix`.
* **Pillar 5 (Third-Party & RoI):** Supplies `B_01–B_99` DORA RoI Vendor IDs, 4th-party subcontractors, and exit-drill coverage.
* **Pillar 6 (EU AI Act):** Registers AI-assisted `CIBS` workflows (e.g., Fraud AI, `AI-004` eKYC) and shares Art. 4 literacy tracking.

**Supporting Excel Registers *(exact live tabs; optional consolidation into one master workbook)*:**
1. **`pillar-01-cibs-impact-tolerances.xlsx`** — `Executive_Summary` · `CIBS_Dependency_Matrix` · `Risk_Exception_Register` *(add: `Pillar_1_KRI_Feed`, `Change_Control_Log`, `Reference_Lists`)*
2. **`pillar-01-board-governance-and-harm-calibration.xlsx`** — `Board_Governance_Dashboard` · `Impact_Harm_Calibration` · `CBI_OpRes_Self_Assessment` · `PCF_IAF_And_Board_Training`

**Companion Policy Artefacts (recommended inside `pillar-01-governance-and-impact-tolerances/`):**
`01-governance-charter-and-raci.md` · `02-impact-tolerance-and-harm-methodology.md` · `03-risk-exception-and-change-control-policy.md` · `04-regulatory-traceability-matrix.md` *(plus pointer to signed Board minutes/evidence index)*
