---
title: Governance, Change Control & End-to-End Reporting Framework
---

# Governance, Change Control & End-to-End Reporting Framework

**Applies To:** Pillars 1–6 (`CIBS-01` to `CIBS-05`) · **Regulatory Anchors:** DORA (Reg. (EU) 2022/2554), CBI Cross-Industry Guidance on Operational Resilience & Outsourcing, CBI `IAF/SEAR`, EU AI Act (Reg. (EU) 2024/1689) & Ireland's *Regulation of Artificial Intelligence Act 2026*, BCBS 239 Reporting Principles, and the Three Lines Model.

> **Companion Artefacts:** Live quarterly metrics roll up into [`board-ict-risk-and-resilience-scorecard.xlsx`](board-ict-risk-and-resilience-scorecard.xlsx) and sample executive narrative in [`q4-2026-board-risk-committee-pack.md`](q4-2026-board-risk-committee-pack.md).

---

## 1. Architecture: Telemetry In, Supervisory Assurance Out

Rather than chasing spreadsheets ahead of each committee or inspection, operational records across Pillars 1–6 flow up **one reporting pipeline** across distinct governance altitudes. External regulatory filings (`ICT-SAT`, `DORA RoI`, `4h/72h/30d` incident notices, and `EU AI Act` audit packs) are generated as a **by-product** of that same pipeline.

```mermaid
flowchart TB
    L4["Tier 4: Full Board & Annual Supervisory Pack (Annual)<br/>CIBS Tolerances, ICT-SAT, DORA RoI Sign-Off & Art. 4 Literacy"]
    L3["Tier 3: Board Risk Committee — BRC (Quarterly, 40-min Slot)<br/>~20% Status / ~80% Challenge, Tier C Approvals & PCF Attestations"]
    L2["Tier 2: Operational Risk & Resilience Committee — ORRC (Monthly)<br/>KRI Exceptions, CapEx/OpEx Options, Tier B Approvals & Pre-BRC Lock"]
    L1["Tier 1: Weekly Security & Resilience Flash (Live / Weekly)<br/>KEV Patch SLAs, PAM, BCDR Logs, 45m Triage & Shadow AI Blocks"]
    CMT["Event-Driven: Crisis Management Team (IRP-01 to IRP-04)<br/>Containment, 60s AI Kill-Switch & CBI 4h/72h/30d Clock"]
    IA["3rd Line: Internal Audit & Independent Assurance (Annual + Qtrly)<br/>Trace-to-Source Verification & Closure Replay"]

    L1 -->|"Formula-Driven KRI Roll-Up (Pillars 1–6)"| L2
    L2 -->|"Exception Memos & Locked Pack"| L3
    L3 -->|"Statutory Attestations & Charters"| L4
    CMT -.->|"PIR / CAPA (<= 30d) & Art. 8(2) Roll-Up"| L2
    CMT -.->|"Major Incident Briefing"| L3
    IA -.->|"Independent Opinion"| L3
```

---

## 2. Governance Forums, Objectives, Cadence & Reporting Altitude

| Forum & Tier | Line / Core Attendees | Frequency | Core Objective | Key Standing Inputs / Outputs | Change & Approval Scope |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Security & Resilience Flash** | **1st & 2nd Line Leads:** `PCF-46` (CTO), `PCF-52` (MLRO), `PCF-14` (CRO), Head of ICT & InfoSec Risk | **Weekly** *(plus live 24/7 alerts)* | Catch operational drift early, confirm backup/failover tooling, keep Pillar 1–6 registers current at source. | Live workbooks, patch SLA feed, `45m` MTTC log, CI/CD & Zscaler CASB DLP blocks → Timestamped evidence logs | **Tier A** (asset tags, LEI corrections, runbooks) |
| **Tier 2: Operational Risk & Resilience Committee (`ORRC`)** | **Executive Committee:** `PCF-1`, `PCF-14`, `PCF-46`, `PCF-52`, `PCF-56`, Head of ICT & InfoSec Risk *(Chair/Presenter)* | **Monthly** *(60 min)* + Pre-BRC lock | Resolve `WATCH / BREACH` KRIs, aggregate `DORA Art. 8(2)` minor incidents, price Good/Better/Best remediation options, track `< 90-day` exceptions, and pre-clear the BRC pack. | Pillar 1–6 exception view, `CAPA` tracker (`<= 30d`), DDQ/`Art. 30` turnaround (`<= 7 bus. days`), draft 1-page memos → Funded backlog & `ORRC` action log | **Tier B** (IT RTO/RPO, test calendar, RAG warning bands) & endorses Tier C |
| **Tier 3: Board Risk Committee (`BRC`)** | **Oversight:** `INEDs` (Chair), `PCF-1`, `PCF-14`, `PCF-46`, `PCF-52`, `PCF-56`, Head of ICT & InfoSec Risk, Internal Audit *(observer)* | **Quarterly** *(40-min ICT/OpRes slot)* | Fulfil `IAF/SEAR` & Board oversight: active NED challenge, Risk Appetite ownership, funding approvals, and minute-backed accountability. | `Board_Risk_Scorecard`, `KRI-01`–`KRI-10` rollup, `BRC` 1-page decision memos, `PCF` attestations → Signed minutes & `BRC` action IDs | **Tier C** (Impact Tolerances, `CIBS` scope, `>= 90-day` exceptions, Policy) |
| **Tier 4: Annual Supervisory & Board Charter Pack** | **Full Board & CBI** | **Annual** *(adds ~25 min to Q4/Q1 cycle)* | Complete statutory approvals, re-attest risk tolerances and `ICT-SAT` maturity, and authorise annual regulatory portal filings. | Annual `CIBS` harm matrix, `ICT-SAT`, `DORA RoI` XBRL (`EBA DPM 4.0`), `Art. 11(6)` testing/incident report, `Art. 4` AI literacy log → Signed Board attestations & CBI filings | Full Board statutory approval |
| **Ad-Hoc A: Crisis Management Team (`CMT`)** | `PCF-1` (Esc.), `PCF-46` (Containment), `PCF-52` (CBI Filing), Head of ICT Risk (Triage), Ops & Comms | **Event-driven** *(30–60 min bridge cadence)* | Contain `CIBS` harm inside RTO using `IRP-01`–`IRP-04` and AI `60s` kill-switches; hit DORA `45m / 4h / 72h / 30d` clocks. | `T+0` start time, affected `CIBS`, `RTS 2024/1772` criteria calculator → CBI Portal notices, `Art. 19(3)` client comms & PIR | Severity classification, kill-switch & portal notices |
| **Ad-Hoc B: Internal Audit & 2nd-Line Assurance** | **3rd Line (Chair)** reporting functionally to Audit/`BRC` | **Annual plan** + quarterly findings check | Trace dashboard metrics back to raw logs (BCBS 239 accuracy), audit Version Logs, and verify Purple-Team / `CAPA` replay closures. | Read-only Pillar 1–6 registers, `BRC` minutes, XBRL validation logs, FRIA & vendor audit packs → Audit ratings & independent opinion | Audit ratings & closure verification |

---

## 3. Quarterly `BRC` Detailed Agenda (40-Minute Standing Slot)

Every `BRC` agenda item is tagged explicitly as **For Noting**, **For Challenge**, or **For Decision / Approval**—keeping status updates to **~20%** and challenge/approvals to **~80%**:

| # | Agenda Item | Time | Tag | Pack Content (Board Altitude) | Minute-Ready Output |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **1** | **Enterprise Posture & KRI Strip** | 5 min | **For Noting** | 1-page `Board_Risk_Scorecard` (`KRI-01`–`KRI-10`), Pillar 1–6 RAG ratings, QoQ trend, and `IAF/SEAR` `PCF` attestation status (`+90d` clock). | Confirms baseline risk exposure before debate. |
| **2** | **Exceptions, Incidents & Testing Verification** | 10 min | **For Challenge** | Deep dive **only on non-green items**: `WATCH / BREACH` or `BREACH - ESCALATE` KRIs, major ICT incidents & `4h/72h` compliance, BCDR failover % vs. RTO target, `TIBER-IE` `60-day` Purple-Team closures, and `AI-001`–`AI-005` serious malfunctions. | Specific `INED` challenge questions recorded in minutes. |
| **3** | **Strategic Decisions, Funding & Tier C Changes** | 15 min | **For Decision / Approval** | 1-page decision memos for: (a) `> 90-day` risk exception renewals; (b) remediation funding (tiered options: build vs. recurring OpEx); (c) **Tier C** changes (Impact Tolerances, `CIBS-01`–`05` scope, materiality gates, Charter/Policy updates). | Formal vote, named `PCF` owner, target date or expiry date. |
| **4** | **Third-Party Concentration, RoI & AI Supply Chain** | 5 min | **For Challenge** | 4th-party hyperscaler/depositary concentration (`AWS eu-west-1`, `ClearBank`), `EBA DPM 4.0` 20-char LEI accuracy, rolling `365-day` exit drills, and quarterly AI vendor bias/conformity packs + `Zscaler CASB` Shadow AI blocks. | Concentration appetite confirmed; exit-plan gaps logged. |
| **5** | **Regulatory Horizon, Actions & Audit Status** | 5 min | **For Noting** | Open `BRC` action tracker (e.g. `BRC-2026-05`), Internal Audit findings, CBI correspondence, and upcoming statutory clocks (`DORA RoI`, `ICT-SAT`, `TIBER-IE`). | Visibility on slippages; escalates overdue items. |

> **Minute Quality Standard:** Every non-green KRI or Tier C approval generates one line in the `BRC` minutes capturing **four facts**: *(1) Exposure / change driver, (2) Independent `INED` challenge raised, (3) Decision / time-bound acceptance & expiry, and (4) Named `PCF` owner & return date.*

---

## 4. "No Watermelon" Controls & 3-Tier Change Control

### A. Automated Dashboard Integrity Rules
1. **Locked Impact Tolerances:** Board-approved `CIBS-01`–`CIBS-05` Impact Tolerances are read-only in operational trackers. Engineering cannot widen a tolerance cell to flip a breach back to green.
2. **Exact Formula Roll-Up Alignment:** Summary dashboards must count **both** `"WATCH / BREACH"` and `"BREACH - ESCALATE"` (i.e., `<> "WITHIN APPETITE"`) so high-severity Pillar 1/2/3/5/6 breaches can never disappear from the Board rollup.
3. **Hard Escalation Gates:** Zero manual overrides on deterministic thresholds (`45m` MTTC, `<= 7d` Critical/KEV patch SLA, `<= 60d` TIBER-IE replay, `90-day` risk exception expiry, `365-day` exit drills).

### B. 3-Tier Change Control (Evolving Tolerances, Scope & Rules Safely)
Tolerances, `CIBS` lists, and materiality thresholds legitimately evolve—**only because the external world changed** (volume growth, regulatory deadline, empirical Year-1 recalibration, or a proven offline fallback), **never to mask slow IT**.

| Change Tier | Examples of What Changes | Approving Authority | Required Artefact |
| :--- | :--- | :--- | :--- |
| **Tier A — Operational** | CMDB asset tags, `LEI` syntax fixes, runbook tweaks, on-call contacts | **Tier 1 / 2nd Line** | Change ticket + log entry |
| **Tier B — Tactical** | Internal IT RTO/RPO targets, scenario test calendar, RAG warning bands, `IRP` playbook steps | **`ORRC` (Monthly)** + 2nd-line challenge | 1-page Change Request |
| **Tier C — Strategic** | `CIBS` Impact Tolerances, adding/retiring `CIBS-01`–`05`, materiality gates, `> 90-day` risk exceptions, Policy/AI Charter | **`BRC` / Full Board** | 1-page Change Request + 2nd-line opinion + **Board minute ref** |

Every governed change is **appended (never overwritten)** to a 6-column **Version Log**:
`Item | Old Value | New Value | Driver & Evidence | Approver | Effective Date`

---

## 5. 4-Tier Governance Documentation Stack

1. **Tier 1 — Policy & Entity Charters (`Board-Approved`, Annual):** Core Operational Resilience & ICT Risk Policy (locking Impact Tolerance change rules, "No Watermelon" reporting, and Pillar 6 `0` in-house model deployer posture) + `EU AI Act` Charter.
2. **Tier 2 — Committee Terms of Reference (`Committee Chair`, Annual):** `ORRC` and `BRC` ToRs hard-coding membership, quorum, the 5 standing agenda items above, and mandatory breach escalation triggers.
3. **Tier 3 — Operating Standards (`ORRC` / 2nd Line, Annual or Reg Change):** `CIBS` harm-calibration scoring matrix, `KRI-01`–`KRI-10` formula definitions, `RTS 2024/1772` classification rules, `Art. 30` / `EBA DPM 4.0` data fields, and `Art. 26/27` FRIA gates.
4. **Tier 4 — Playbooks & SOPs (`1st Line Leads`, Bi-Annual / Post-Incident):** `IRP-01`–`IRP-04` (including `IRP-03` M365/Outlook disruption), CBI Portal `4h/72h/30d` filing runbook, `60s` AI kill-switch SOP, and XBRL RoI export checklist.

---

## 6. Illustrative Escalation & Tiered Budget Options Walkthrough

**Scenario (Illustrative Breach Drill):** During a Pillar 4 drill on **`CIBS-01` (SEPA Instant, locked `30-min` RTO)**, an external fraud-scoring dependency (`AI-001`) degrades failover recovery to **48 minutes** (`160%` of Impact Tolerance)—exceeding both the `30m` tolerance and the Pillar 4 failover buffer target.

| Tier / Step | Action Taken Across Governance & Budget |
| :--- | :--- |
| **Tier 1 (`Weekly Flash`)** | Failover timestamp (`48m`) logs straight into Pillar 4 scorecard; `KRI-01` / Pillar 4 breach logic flags **`BREACH - ESCALATE`**. Locked `30m` tolerance cannot be widened. |
| **Tier 2 (`ORRC`)** | Rather than requesting a blanket budget, 1st & 2nd Line price **three options** (separating one-off build from recurring OpEx) and validate the interim `60-second` API kill-switch / rule-based fallback. |
| **Tier 3 (`BRC`)** | `BRC` reviews one concise exception memo, challenges whether the manual/rule-based fallback holds under peak volume, approves **Option B** + a time-bound `< 90-day` / remediation-tracked risk acceptance, and logs `BRC` action ID, owner, and expiry in minutes. |

**How Budget Decisions Are Presented (Options, Not Wishes):**

| Option | Technical Approach | Cost Profile (Illustrative) | Outcome vs. `30m` Tolerance | Recommendation |
| :--- | :--- | :--- | :--- | :--- |
| **A. Gold-Plated** | Full dual-vendor Active-Active scoring on every live txn | High build + **2× permanent OpEx** | Near-zero RTO (beyond need) | **Reject** — over-engineered |
| **B. Right-Sized** | Secondary vendor in **Warm Standby** (pre-integrated + automated failover) | Moderate one-off build + low retainer OpEx | **`~18m` RTO** (`60%` of `30m`) | **Recommend** — best harm reduction/€ |
| **C. Defer** | Rely on interim fallback rule-set only | €0 new spend (elevated false-decline risk) | Remains **outside tolerance** | **Reject** — unacceptable CBI/harm risk |

*(Director-level budget discipline separates **Direct OpEx**—team, GRC/RoI tooling, TIBER-IE/TLPT testing—from **Influenced Tech Budget**—cloud redundancy, HSMs, immutable backups, dual-vendor failovers—tracking spend by **risk burn-down**, not dollars spent.)*

---

## 7. Annual Governance & Supervisory Calendar (2027 Cycle)

| Window | Key Governance & Regulatory Checkpoints | Primary Forum |
| :--- | :--- | :--- |
| **31 Dec 2026** *(Ref. Date)* | Freeze data snapshot for `DORA RoI` (`EBA DPM 4.0` `B_01.01`–`B_07.01`); reconcile against AP/procurement spend & close/re-baseline `BRC-2026-05`. | Tier 1 & `ORRC` |
| **Jan 2027** | Complete next 90-day **`IAF/SEAR` `PCF` control attestations** (`PCF-46` due **23 Jan**, `PCF-56` **25 Jan**, `PCF-1`/`PCF-14` **26 Jan**, `PCF-52` **27 Jan 2027**); execute XBRL pre-submission checks. | `ORRC` → `BRC` |
| **Q1 2027** | Submit annual **`DORA RoI` (XBRL)** to CBI Portal (`KRI-08`); assess domestic CBI Outsourcing Register obligations (**28 Feb 2027** resumption window for non-DORA scope if applicable) & align policy to final **CP173** third-party guidance; run annual **`ICT-SAT`**, Board `Art. 4` AI literacy report, and `Art. 11(6)` review. | Tier 4 (`BRC` / Full Board) |
| **Q2 2027** | Run H1 BCDR failovers & `CIBS` scenario tests; quarterly `PAM` & `AI` vendor bias/audit pack reviews; start **Q2–Q3 budget demand capture** (red/amber gaps, SPOFs, contracts 9–12 mos pre-renewal). | Tier 1, `ORRC` & `BRC` |
| **Q3 2027** | Run H2 BCDR drills, `TIBER-IE` / pen-test cycle (`<= 60d` replay gate), & stressed exit drills (`AWS eu-west-1`, `ClearBank`); **price Good/Better/Best options** with Finance for Annual Operating Plan. | `ORRC` → `BRC` |
| **Q4 2027** | Lock Annual Operating Plan funding into `BRC` minutes; run pre-year-end `RoI` dry run (20-char LEIs, 4th-party links, Shadow AI egress audit); approve annual `CIBS` Impact Tolerance re-attestation & `Q4 2027` Board pack. | `ORRC` → Tier 4 |
