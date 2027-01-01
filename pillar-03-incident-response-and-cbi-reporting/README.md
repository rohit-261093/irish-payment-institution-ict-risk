---
title: Pillar 3 — Incident Response, Playbooks & CBI DORA Reporting
---

# Pillar 3: Incident Response, Playbooks & CBI DORA Reporting
**Regulatory Basis:** DORA Chapter III (Articles 17–23, incl. `Art. 23` payment-related incident alignment) · DORA RTS on Major Incident & Cyber Threat Classification (Delegated Regulation (EU) 2024/1772) · DORA RTS on Content & Time Limits for Reporting (Delegated Regulation (EU) 2025/301) · DORA ITS on Reporting Forms, Templates & Procedures (Implementing Regulation (EU) 2025/302) · Central Bank of Ireland (`CBI`) Operational Resilience Guidance (Guidelines 11–13) · GDPR Articles 33–34 · `PSD2` `Art. 96` Harmonisation (check live `CBI` transposition note)

**Repository Links:** [`operating-philosophy.md`](../operating-philosophy.md) · [`board-ict-risk-and-resilience-scorecard.xlsx`](../board-ict-risk-and-resilience-scorecard.xlsx) (`KRI-05`, `BRC-2026-05`, `CHG-2026-05`) · Pillar 1 Tolerances & Harm Calibration

---

## 1. Why Pillar 3 Works This Way (Plain-English Q&A)

### Why enforce a 45-minute triage gate when DORA gives 4 hours to notify the CBI?
**Because waiting 3 hours to decide whether an incident is "Major" leaves no buffer to draft, validate, and file an accurate CBI notice.**
Under **DORA Article 19(4)(a)** and **Delegated Regulation (EU) 2025/301**, once an ICT-related incident is classified as **Major**, the Payment Institution must submit its Initial Notification on the **CBI Portal** within **4 hours of classification** (and **no later than 24 hours from becoming aware** of the incident). Our **45-minute classification hard gate** forces an early, deterministic call so 2nd Line still has over 3 hours to verify facts, complete dual sign-off, and submit cleanly—even at 2 AM or on a bank holiday.

### Why separate technical recovery from regulatory command during an outage?
**Because engineers debugging a live failover cannot simultaneously run EU RTS thresholds, track parallel DPC clocks, or draft client notices.**
Within **15 minutes** of a severe disruption, command splits into two parallel tracks (`DORA Art. 6(4)` Three Lines separation): **1st Line Operations & Engineering (`PCF-42`, `PCF-49`, and `PCF-56` where `CIBS-03` is touched)** own containment, failover, and `T+0` factual telemetry; **2nd Line Risk & Compliance (`PCF-14` / Head of ICT Risk + `PCF-12` / `PCF-52`)** own RTS classification challenge, out-of-band regulatory command, and statutory filings.

### What about payment-related incidents under PSD2 vs. DORA?
**DORA Chapter III harmonises major payment-related incident reporting—avoiding duplicate or conflicting CBI filings.**
Under **DORA Article 23**, operational or security payment-related incidents at in-scope Payment Institutions are classified and reported under the unified DORA framework rather than running a competing parallel `PSD2 Art. 96` major-incident notification. Any fraud, AML/CTF, or scheme-specific notices (e.g., SEPA Instant / Card schemes, Garda Síochána / FIU via `PCF-52`) still run on their own separate tracks.

### What if an incident is minor—do you close the ticket and move on?
**No—recurring minor incidents are assessed monthly across a rolling 6-month lookback (`EU 2024/1772 Art. 8`).**
Repeated short outages sharing the same apparent root cause (for example, intermittent 10-minute payment timeouts) that individually fall below Major thresholds can **collectively trigger Major incident status** within a 6-month window. Every minor incident is logged in [`pillar-03-crisis-comms-and-capa-log.xlsx`](pillar-03-crisis-comms-and-capa-log.xlsx) (`Minor_Incident_Aggregation`) and reviewed monthly to detect systemic patterns and trigger reclassification before a regulator spots them first.

---

## 2. CBI & Parallel Statutory Reporting Clocks

All incident logs capture dual timestamps in **UTC and `Europe/Dublin` local time** to prevent DST or cross-border vendor errors.

| Filing / Notice | Recipient / Channel | Statutory Trigger & Deadline | Internal Firm Gate | Lead Owner (2L / DPO) |
| :--- | :--- | :--- | :--- | :--- |
| **Significant Cyber Threat** *(Voluntary, `DORA Art. 19(2)`)* | **CBI Portal** (`EU 2025/302` template) | Voluntary when threat is assessed as relevant to the financial system, service users, or clients | Evaluate within **24h** of threat confirmation; inform `PCF-14` & `PCF-8` | `PCF-12` + Head of ICT Risk |
| **Initial Notification** *(`DORA Art. 19(4)(a)` / `EU 2025/301`)* | **CBI Portal** (`EU 2025/302` template) | **`<= 4 hours`** from Major classification **and `<= 24 hours`** from becoming aware | Classify in **`<= 45 min`** (`KRI-05` tracked); target filing **`<= 3h`** from classification | `PCF-12` (submitter) + ICT Risk |
| **Client / Payer Notification** *(`DORA Art. 19(3)`)* | Email / Portal / Status Page (`Client_Art19_Comms_Log`) | **Without undue delay** if clients' financial interests are impacted | Target **`<= 4 hours`** for initial advisory alongside CBI notice | Head of ICT Risk (draft) / `PCF-12` + Legal |
| **Personal Data Breach** *(`GDPR Art. 33`)* | **Data Protection Commission (`DPC`)** | **`<= 72 hours`** from **controller awareness (`T+0`)** — *independent of CBI Initial Notice!* | Triage personal-data impact by **`T+4h`**; note `DPC` deadline often falls **4–24h BEFORE** DORA Intermediate! | **DPO** (`R / A`) |
| **Data Subject Notice** *(`GDPR Art. 34`)* | Affected individuals | **Without undue delay** where breach is likely to result in **high risk** to rights & freedoms | Draft alongside `Art. 33` package | **DPO** (`R / A`) + `PCF-12` |
| **Intermediate Report** *(`DORA Art. 19(4)(b)` / `EU 2025/301`)* | **CBI Portal** (`EU 2025/302` template) | **`<= 72 hours`** from **Initial Notification** (plus updates upon significant status changes / recovery) | Freeze draft at **`<= 60h`** post-Initial for dual review (`KRI-05` tracked) | `PCF-12` (submitter) + ICT Risk |
| **Final Report** *(`DORA Art. 19(4)(c)` / `EU 2025/301`)* | **CBI Portal** (`EU 2025/302` template) | **`<= 1 month`** from the **Intermediate Report** (or latest updated Intermediate Report) | Internal ceiling: **`<= 30 calendar days`** (aligned with `CAPA` gate) | `PCF-12` + `PCF-14` / ICT Risk |
| **Reclassification / Downgrade Notice** *(`EU 2025/301`)* | **CBI Portal** | Required if an incident initially filed as Major no longer meets `EU 2024/1772` criteria (or a Minor escalates) | Document rationale + `PCF-14` & `PCF-12` joint sign-off before updating status | `PCF-12` + `PCF-14` |
| **Fraud / Crime / Scheme Hooks** *(Conditional)* | Garda Síochána / FIU (`STR`), SEPA / Card schemes | Per statutory AML/criminal law & scheme rulebooks (ransomware, extortion, payment fraud) | Assess during Step 1–2 for `IRP-01` / `IRP-02` | `PCF-52` (MLRO) / `PCF-42` |

> **Third-Party Reporting (`DORA Art. 19(5)`):** If any reporting task is ever delegated to an external provider/MSSP, the Payment Institution retains **full statutory responsibility** for accuracy, completeness, and timeliness—verify contract wording in Pillar 5. Confirm exact CBI Portal file-format, weekend/public-holiday rule handling, and current `ONR`/Portal instructions directly on the CBI DORA reporting page during quarterly dry-runs.

---

## 3. End-to-End Operating Process & Hard Decision Gates

1. **Step 1 — Detection, Containment & Scenario Playbook Activation (`T+0 to T+15 Mins`):**
   * Alerts from APM/SIEM, MDR, or third-party vendor status pages trigger immediate containment and activate the matching playbook in [`playbooks/`](playbooks/):
     * [`irp-01-core-payment-rail-outage.md`](playbooks/irp-01-core-payment-rail-outage.md) — SEPA Instant / Card service *(align title per `REC-02`)* / AWS AZ failure
     * [`irp-02-ransomware-and-data-extortion.md`](playbooks/irp-02-ransomware-and-data-extortion.md) — Active intrusion, ransomware, evidence preservation & out-of-band containment
     * [`irp-03-enterprise-m365-outlook-outage.md`](playbooks/irp-03-enterprise-m365-outlook-outage.md) — Exchange Online / Entra ID outage, anti-BEC freeze & MFA Client Portal fallback *(ties to open action `BRC-2026-05`)*
     * [`irp-04-third-party-ai-malfunction.md`](playbooks/irp-04-third-party-ai-malfunction.md) — EU AI Act `Art. 26(5)`/`73` API kill-switch & GenAI egress DLP containment
   * **HARD GATE 1 (Out-of-Band & Anti-Fraud Gate):** If corporate email/M365 (`IRP-03`) or domain identity (`IRP-02`) is impacted, command moves immediately to Signal/Slack out-of-band bridges and an all-staff freeze prohibits personal email or consumer messaging workarounds. No email-based payment instruction overrides are permitted outside the approved fallback flow.

2. **Step 2 — Deterministic `DORA RTS 2024/1772` Classification Triage (`T+15 to T+45 Mins`):**
   * 1st Line (`PCF-42`, `PCF-49`, and `PCF-56` if `CIBS-03` safeguarding is touched) delivers `T+0` impact telemetry; 2nd Line (Head of ICT Risk) scores [`pillar-03-dora-incident-cbi-clock.xlsx`](pillar-03-dora-incident-cbi-clock.xlsx) (`DORA_RTS_Threshold_Triage`) across the **`EU 2024/1772` gateway & materiality criteria**:
     * **Criticality Gateway:** Critical/important functions or `CIBS` services affected *(note: **Impact Tolerance** is the Board's external harm ceiling; internal **Peak RTO Design Target** is `<= 50%–60%` of Tolerance per `operating-philosophy.md`, with `15m` min pad on sub-60m rails—never conflate RTO with Tolerance, per `REC-07`)*.
     * **Primary Trigger:** **Malicious, unauthorised access** to network and information systems affecting critical services → **presumed `MAJOR` automatically**.
     * **Six Materiality Criteria:** (1) Clients, financial counterparts & transactions affected, (2) **Reputational impact**, (3) Duration & service downtime *(tested against statutory RTS thresholds)*, (4) Geographical spread, (5) Data losses, and (6) Economic impact (EUR value).
   * **HARD GATE 2 (45-Minute Classification & DPC Check):** Lock `MAJOR` vs. `MINOR` within **45 minutes** of awareness (`T+0`), start the **separate `GDPR Art. 33` awareness clock** if personal data may be impacted, and evaluate whether a threat warrants voluntary **`Art. 19(2)`** notification.

3. **Step 3 — Statutory Filings (`4h` / `72h`), Client Alerts & Out-of-Hours Submission:**
   * For `MAJOR` incidents, **`PCF-12` (Head of Compliance)** and **Head of ICT Risk** execute timestamped filings on the **CBI Portal** and log submission receipts in `CBI_4h_72h_30d_Tracker` (`KRI-05`), while **Client / Merchant notifications** (`DORA Art. 19(3)`) are tracked in `Client_Art19_Comms_Log`.
   * **HARD GATE 3 (Dual-Sign-Off Regulatory Filing Gate):** No CBI Portal or DPC filing may be submitted without joint verification: **Head of ICT Risk** (technical facts & RTS criteria) + **`PCF-12`** (regulatory completeness & legal framing; **DPO** signs `GDPR Art. 33/34`). Never hold an Initial Notification past `T+3h 30m` waiting for forensic certainty—file accurate known facts and update in the `72h` Intermediate Report.

4. **Step 4 — Final Report (`<= 1 Mo` / `30d` Internal), `RCA`, `CAPA` & Monthly `Art. 8` Aggregation:**
   * File the **Final Report (`DORA Art. 19(4)(c)`)** within **`1 month` of the Intermediate Report** (internal target: **`<= 30 calendar days`**), and track root-cause corrective actions (`CAPAs`) in [`pillar-03-crisis-comms-and-capa-log.xlsx`](pillar-03-crisis-comms-and-capa-log.xlsx) (`RCA_And_CAPA_Closure_Log`).
   * **Monthly `Art. 8` Rollup:** Aggregate minor incidents over a **rolling 6-month window** in `Minor_Incident_Aggregation` to catch recurring root causes requiring Major reclassification.
   * **HARD GATE 4 (No-Watermelon `CAPA` Closure Gate):** Flip a `CAPA` to **Closed (`Y`)** *only* with verified closure evidence reviewed by **2nd Line** (`PCF-14` / ICT Risk), or **3rd Line (`PCF-13`)** for Critical / `TIBER-IE`-linked items. Any `CAPA` open past `30 days` automatically flags **`OVERDUE - ESCALATE`** to the monthly `ORRC` and feeds Pillar 4's next test cycle. Re-baselining a missed target date requires a Tier B/C Change Control entry—never overwrite targets silently.

---

## 4. Out-of-Hours & CBI Portal Readiness Checklist

Because `MAJOR` incidents do not respect business hours (`CBI` Guideline 11 / `OPRES-07`):
* **Dual-Submitter Coverage:** At least 2 active CBI Portal authorised submitters (`PCF-12` + named deputy) plus backup `2FA`/hardware tokens stored outside corporate SSO (`IRP-03` resilience).
* **Quarterly 2 AM / Bank-Holiday Dry-Run:** Test the out-of-band bridge, RTS triage calculator, `EU 2025/302` template pre-mapping (entity LEI, `CIBS` tags, contact details), and CBI Portal login/draft flow at least annually—no first-time logins during a live outage.
* **Immutable Evidence Vault:** Preserve SIEM/cloud logs, volatile memory (for `IRP-02`), draft/submitted portal PDFs, and submission acknowledgement IDs with UTC + `Europe/Dublin` timestamps for `PCF-13` audit and CBI inspection.

---

## 5. RACI & Accountability Matrix (3 Lines of Defence — `CHG-2026-05` Aligned)

| Pillar 3 Activity | CEO (`PCF-8`) *(Exec / 1L)* | COO / Payments Ops (`PCF-42`) *(1L)* | CTO / CIO (`PCF-49`) & SRE / SecOps *(1L)* | Head of Safeguarding (`PCF-56`)* *(1L)* | TPRM (`CF1`) *(1L)* | CRO (`PCF-14`) & Head of ICT Risk *(2L)* | Compliance / AML (`PCF-12` / `PCF-52`) *(2L)* | DPO | Internal Audit (`PCF-13`) *(3L)* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Containment, Failover & Kill-Switches** | **I** | **R** (Ops Cmd) | **R / A** (Tech) | **C / R** (`CIBS-03`) | **C** (Vendor) | **C** | **I** | **I** | **I** |
| **45-Min `EU 2024/1772` Triage & `Art. 19(2)` Check** | **I** | **C** (`T+0` Data) | **C** (Telemetry) | **C** (`CIBS-03`) | **C** (3P Data) | **R / A** | **C** | **C** | **I** |
| **CBI Portal Filings (`4h` / `72h` / `1m` / Reclass.)** | **A** (Major Esc.) | **C** | **C** | **C** (`CIBS-03`) | **I** | **R** (Tech Review) | **R / A** (`PCF-12` Submitter) | **C** | **I** |
| **GDPR `Art. 33` DPC (`72h` from `T+0`) & `Art. 34`** | **I** | **C** | **C** | **I** | **C** | **C** | **C** | **R / A** | **I** |
| **Client / Merchant Notices (`DORA Art. 19(3)`)** | **A** | **C** (Ops) | **I** | **C** (`CIBS-03`) | **I** | **R** | **C** (`PCF-12` Legal) | **C** | **I** |
| **Fraud / Extortion / `STR` & Scheme Notices** | **I** | **R** (Scheme) | **C** | **I** | **I** | **C** | **R / A** (`PCF-52` MLRO) | **I** | **I** |
| **30d `RCA`, `CAPA` Closure & `Art. 8` 6-Mo Rollup** | **I** | **R** (Ops Fix) | **R** (Tech Fix) | **C** | **C** (Vendor) | **A** (2L Verify) | **C** | **I** | **A** (3L Crit. Assurance) |

*\*`PCF-56` live from 10 Feb 2026 under S.I. No. 20/2026; monitor `CBI CP175` (closes 17 Feb 2027) for safeguarding PCF consolidation. **R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed.*

---

## 6. Target Pillar 3 KPIs & Scorecard Sync

| Metric / Outcome | Target Benchmark | Workbook / Scorecard Link |
| :--- | :--- | :--- |
| **Mean Time to Classify (`MTTC`)** | `<= 45 minutes` from awareness (`T+0`); `100%` within gate | `DORA_RTS_Threshold_Triage` (`Q4 2026: 28m avg`) |
| **On-Time CBI Portal Filings (`4h` / `72h`)** | `100.0%` on-time submissions | `CBI_4h_72h_30d_Tracker` → **Scorecard `KRI-05`** |
| **On-Time CBI Final Reports (`<= 1 mo` / `30d` int.)** | `100.0%` within `30 calendar days` *(add to Scorecard rollup)* | `CBI_4h_72h_30d_Tracker` |
| **On-Time `GDPR Art. 33` DPC Filings (`<= 72h` from `T+0`)** | `100.0%` when personal data is breached | Add separate `DPC` clock column to tracker |
| **30-Day `RCA` & Verified `CAPA` Closure** | `100.0%` closed w/ 2L (or 3L Critical) evidence | `RCA_And_CAPA_Closure_Log` (No-Watermelon gate) |
| **Monthly `Art. 8` Minor Incident Aggregation** | `100.0%` monthly review (6-month root-cause lookback) | `Minor_Incident_Aggregation` tab |
| **CBI Portal & 2 AM Out-of-Band Dry-Run** | `>= 1` full dry-run / year; `2+` active portal submitters | `CBI_OpRes_Self_Assessment` (`OPRES-07`) |

> **Open Governance Item (`BRC-2026-05`):** Eliminating remaining manual email treasury payment instruction fallbacks (migrating to MFA Client Portal) is currently flagged **`OVERDUE - ESCALATE`** past its `18 Dec 2026` target on the Board Scorecard. Confirm cutover or log a Tier B/C re-baseline at the Q1 2027 `BRC`.

---

## 7. Scenario Playbooks & Companion Excel Registers

### Scenario-Specific Incident Response Playbooks (`playbooks/`)
1. **[`playbooks/irp-01-core-payment-rail-outage.md`](playbooks/irp-01-core-payment-rail-outage.md)** — SEPA Instant / Card service *(`REC-02` naming alignment pending)* / AWS AZ outage (protecting **Board Impact Tolerance** with **Two-Tier Peak RTO** targets & `RPO = 0` queue reconciliation).
2. **[`playbooks/irp-02-ransomware-and-data-extortion.md`](playbooks/irp-02-ransomware-and-data-extortion.md)** — Destructive intrusion, volatile memory preservation, out-of-band Signal command, Garda/FIU hooks, and independent CBI + DPC clocks.
3. **[`playbooks/irp-03-enterprise-m365-outlook-outage.md`](playbooks/irp-03-enterprise-m365-outlook-outage.md)** — Exchange Online / Entra ID disruption, mandatory anti-BEC / Shadow-IT freeze, and MFA Client Portal fallback (`BRC-2026-05`).
4. **[`playbooks/irp-04-third-party-ai-malfunction.md`](playbooks/irp-04-third-party-ai-malfunction.md)** — EU AI Act `Art. 26(5)`/`73` `60-second` API kill-switch, rules-based fallback, and GenAI egress DLP containment.

### Companion Excel Registers *(Next Sync Queue: Upgrade to v2.0)*
1. **[`pillar-03-dora-incident-cbi-clock.xlsx`](pillar-03-dora-incident-cbi-clock.xlsx)** — `Incident_Clock_Dashboard` · `DORA_RTS_Threshold_Triage` · `CBI_4h_72h_30d_Tracker` *(next upgrade: add `Reputational impact`, `Art. 19(2)` threat flag, separate `GDPR T+0` clock, `1-mo` statutory vs. `30d` internal Final Report columns, reclassification status, UTC/`Europe/Dublin` fields & `CHG-2026-05` PCF codes)*
2. **[`pillar-03-crisis-comms-and-capa-log.xlsx`](pillar-03-crisis-comms-and-capa-log.xlsx)** — `Crisis_CAPA_Dashboard` · `Client_Art19_Comms_Log` · `RCA_And_CAPA_Closure_Log` · `Minor_Incident_Aggregation` *(next upgrade: add `GDPR Art. 34` log flag, 6-month `Art. 8` rolling root-cause formula, and 2L/3L No-Watermelon closure verification columns)*
