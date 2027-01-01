---
title: IRP-04 — Third-Party AI Serious Malfunction, Bias Spike & GenAI DLP Breach Playbook
version: "2.0"
last_updated: "2027-01-01"
owner: "PCF-42 (COO / Payments Ops) & PCF-49 (CIO)"
challenge_owner: "PCF-14 (CRO), PCF-12 (Compliance), PCF-52 (MLRO) & DPO"
review_cycle: "Annual + Post-Incident"
---

# IRP-04: Third-Party AI Serious Malfunction, Bias Spike & GenAI DLP Breach
**Playbook ID:** `IRP-04` · **Primary Pillar:** Pillar 3 & Pillar 6 · **Linked Registers:** [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx), [`pillar-06-eu-ai-act-inventory-and-fria.xlsx`](../../pillar-06-eu-ai-act-governance/pillar-06-eu-ai-act-inventory-and-fria.xlsx), [`pillar-06-vendor-ai-assurance-and-llm-dlp.xlsx`](../../pillar-06-vendor-ai-assurance-and-llm-dlp.xlsx) & `pillar-01-cibs-impact-tolerances.xlsx` (`EXC-2026-03`)

---

## 1. Trigger & Severity Classification (`T+0`)

### Activation Triggers
Activate `IRP-04` immediately upon any of the following telemetry, compliance, or vendor alerts across deployed third-party AI systems (`AI-001` through `AI-006`; `0` in-house trained models per `BRC-2026-04`):
* **Fraud / AML AI False-Positive Spike (`AI-001` / `AI-005`):** Third-party fraud or sanctions API begins falsely blocking `> 10%` of legitimate SEPA Instant (`CIBS-01`, `30m` tolerance / `10m` early-warning) or card authorization (`CIBS-02`, `45m` tolerance / `15m` early-warning) traffic. *(Note: Transaction fraud detection is generally outside EU AI Act Annex III, so outages primarily drive DORA `Art. 19` obligations.)*
* **High-Risk AI Discrimination / Malfunction (`AI-002` Underwriting / `AI-004` Biometric eKYC):** Automated monitoring or vendor advisory detects a sudden demographic false-rejection disparity (`> 3%`), broken `SHAP`/reason-code outputs, or failure of human-in-the-loop override queues. *(Conservatively mapped to high-risk governance & active FRIAs per `BRC-2026-04`; confirm per-system Annex III applicability with Legal — e.g., creditworthiness/credit scoring for natural persons vs. B2B merchant onboarding.)*
* **Customer Chatbot Hallucination, Disclosure Loss or Data Leak (`AI-003`):** Customer support LLM fabricates binding fee/financial commitments, suffers prompt-injection bypass, exposes another customer's session context, **or strips/disables the mandatory AI-interaction disclosure (`EU AI Act Art. 50(1)` — live since `2 Aug 2026`)**.
* **GenAI Egress DLP / Shadow AI Breach (`AI-006` / `GEN-01`–`GEN-04`):** Zscaler CASB / egress DLP proxy detects raw card `PAN`, credentials, or customer `PII` transmitted to an unsanctioned external LLM endpoint without redaction or Zero-Data-Retention (`ZDR`) contractual controls.

### Dual Statutory Regime & Effective-Date Matrix (As of `1 January 2027`)
Under **Ireland's Regulation of Artificial Intelligence Act 2026 (`No. 31 of 2026`)** (signed `21 Jul 2026`; commenced `31 Jul 2026` via **`S.I. No. 403 of 2026`** excluding specified `s. 78` provisions), the **AI Office of Ireland (`Oifig IS na hÉireann`)** (established `31 Jul 2026` via **`S.I. No. 404 of 2026`**; designated MSA via **`S.I. No. 405 of 2026`**) coordinates Ireland's distributed model and serves as EU Single Point of Contact and national AI register holder. The **Central Bank of Ireland (CBI)** is the sectoral market surveillance authority for AI used by regulated financial entities (`S.I. No. 366 of 2025`, as amended) on its **own Central Bank Act 1942 administrative sanctions track (`Part 8, ss. 128–133`)**; the **Irish Data Protection Commission (DPC)** retains supervisory authority over `GDPR` breaches and certain high-risk personal-data uses.

| Regime / Provision | Status on `1 Jan 2027` | Operational Treatment in `IRP-04` |
| :--- | :--- | :--- |
| **`DORA` (`Art. 19`, `RTS 2024/1772`, `RTS 2025/301`, `ITS 2025/302`)** | **LIVE & BINDING** | Primary ICT outage/security clock (`4h` classification / `24h` awareness, `72h` Intermediate, `1 month` Final). |
| **`GDPR` (`Art. 33` / `Art. 34`)** | **LIVE & BINDING** | `72h` DPC personal-data breach notice + data-subject notice without undue delay if high risk. |
| **`EU AI Act Art. 5` (Prohibitions) & `Art. 4` (AI Literacy)** | **LIVE & BINDING** | `Art. 5` incl. new `2 Dec 2026` non-consensual intimate deepfake/CSAM bans; `Art. 4` amended by `Reg. (EU) 2026/1744` to support staff AI literacy. |
| **`EU AI Act Art. 50` (Transparency — Chatbot `AI-003`)** | **LIVE & BINDING** | `Art. 50(1)` customer chatbot disclosure live since `2 Aug 2026`; `Art. 50(2)` pre-existing synthetic-content marking grace ended `2 Dec 2026`. |
| **`EU AI Act` Chapter III (`Arts. 26–27`, `Art. 73`) — Annex III** | **DEFERRED to `2 Dec 2027`** (`Reg. (EU) 2026/1744`)* | **Voluntary Early-Readiness Standard Today (`BRC-2026-04`)** — execute full `Art. 26(5)/(6)` & `Art. 73` playbooks now; legally binding from `2 Dec 2027` (`2 Aug 2028` for Annex I embedded systems). |

*\*Digital Omnibus on AI, `Regulation (EU) 2026/1744` (OJ L `24 Jul 2026`, in force `27 Jul 2026`). Check also `EU AI Act Art. 25`: custom wrappers, fine-tuning, or rebranding on `AI-003` / APIs must not unintentionally convert the firm from **deployer** into **provider**.*

---

## 2. Out-of-Band Command & Roles (`T+0 to T+15 Mins`)

| Crisis Role | Line | Designated Owner (`PCF` Code) | Primary Responsibility During `IRP-04` |
| :--- | :--- | :--- | :--- |
| **Incident Commander (1L)** | 1L | COO / Payments Ops (`PCF-42`) | Coordinates customer/manual-fallback operations across `CIBS-01/02/04` and tracks `EXC-2026-03` queue depth. |
| **Technical Kill-Switch Lead (1L)** | 1L | CIO (`PCF-49`) & Principal API Engineer | Executes `<= 60s` API feature-flag bypass, Zscaler/CASB token revoke, and **immutable state/log snapshot (`Art. 73(6)`)**. |
| **AI & ICT Risk Lead (2L)** | 2L | Head of ICT Risk / CRO (`PCF-14`) | Runs **45-min `DORA` + `Art. 3(49)` triage**, owns `AI-002` challenge, and verifies shadow-mode replay before re-enablement. |
| **Accountable Service / Risk Owner** | 2L | `PCF-52` (MLRO) or `PCF-14` (CRO) | Statutory accountability (`AI-001/004/005` = `PCF-52`; `AI-002` = `PCF-14`); approves fallback rules & vendor suspension. |
| **Regulatory & Privacy Lead (2L)** | 2L | Head of Compliance (`PCF-12`) & DPO | Files CBI Portal `DORA` reports (`ITS 2025/302`), `Art. 26(5)`/`Art. 73` notices, and DPC `GDPR Art. 33` / `Art. 34` notices. |

* **Command Bridge:** Open `#inc-ai-governance-alert` in Slack Enterprise Grid + PagerDuty Bridge (do not use affected `AI-003` tooling or unapproved GenAI tools to draft incident notes or summarize customer `PII`).

---

## 3. Immediate Containment: The 60-Second API Kill-Switch (`T+0 to T+30 Mins`)

1. **Execute Feature-Flag API Kill-Switch (`<= 60 Seconds`) — Preserve Evidence State First (`Art. 73(6)`):**
   * Toggle the API Gateway production feature flag to **route traffic away from** the malfunctioning third-party endpoint — **DO NOT wipe caches, overwrite model-version headers, delete prompt/output traces, or let the vendor push an unlogged hotfix** before capturing forensic snapshots (`EU AI Act Art. 73(6)` non-alteration principle):
     * **`AI-001` (Fraud Scoring) / `AI-005` (AML Screening):** Fail over automatically to the **in-house deterministic rules engine** (velocity, geo-IP, exact sanctions-list matching) so `CIBS-01` (`30m`) and `CIBS-02` (`45m`) continue processing with `0` bypassed sanctions checks.
     * **`AI-002` (Underwriting) / `AI-004` (Biometric eKYC):** Route 100% of pending applications to the **manual human underwriter / AML analyst review queue** (`Pillar 6` human oversight fallback). **Live SLA Caveat (`EXC-2026-03`):** Current secondary eKYC manual fallback SLA is **`45m` vs `30m` target** (active exception expiring `30 Jan 2027` — `29 days` left as of `1 Jan 2027`); activate on-call AML analyst rota immediately to keep `CIBS-04` below the `240m` Board Impact Tolerance.
     * **`AI-003` (Customer Support Chatbot):** Disable the chat widget immediately (or revert to rule-based quick replies) and route customers to Dublin live agents. Verify whether `Art. 50(1)` AI disclosure was suppressed or altered during the failure.
2. **Revoke Egress Tokens & Block Shadow AI (DLP / CASB Breach):**
   * If raw `PAN` or `PII` egressed to an external LLM (`GEN-01`–`GEN-04`), immediately revoke the outbound API key / service token, block the destination domain at the **Zscaler CASB proxy**, capture proxy packet/DLP logs, and submit a contractual data-deletion / zero-retention confirmation demand to the vendor.
3. **Preserve Immutable AI Inference Logs (`EU AI Act Art. 26(6)` vs. Financial/GDPR Law):**
   * Lock input payloads, model-version headers, prompt templates, confidence scores, `SHAP`/reason codes, and human-override timestamps in WORM S3 Object-Lock storage.
   * **Retention Alignment:** `EU AI Act Art. 26(6)` requires logs under deployer control to be kept for **at least `6 months`** (unless Union/national law requires longer). Retaining inference *audit metadata* for **`7 years`** satisfies Irish financial/AML recordkeeping expectations; **however**, confirm with the **DPO** that raw **biometric eKYC imagery / sensitive `PII`** follows `GDPR Art. 5(1)(e)` storage-limitation exemptions rather than blanket 7-year retention.

---

## 4. The Regulatory, Vendor & Client Clock (`T+0 to T+30 Days`)

Track all timestamps and dual-regime obligations in [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx) and [`pillar-06-eu-ai-act-inventory-and-fria.xlsx`](../../pillar-06-eu-ai-act-governance/pillar-06-eu-ai-act-inventory-and-fria.xlsx).

> **Critical Overlap Rule (`EU AI Act Art. 73(9)` & `Art. 26(5)`):** A **`DORA Art. 19` filing does NOT automatically replace `EU AI Act` serious-incident reporting**. Under `Art. 73(9)`, for Annex III systems subject to equivalent EU reporting legislation, `Art. 73` reporting is limited to **`Art. 3(49)(c)` fundamental-rights law infringements** (e.g., discriminatory credit/eKYC declines or data-protection violations) — which pure ICT-outage templates do not capture.

* **`T + 45 Minutes` (Hard Gate — Dual Classification Triage):**
  * Record the exact **`T+0` awareness timestamp** (earliest credible alert or confirmed triage).
  * Assess separately:
    1. **`DORA` Major Incident (`RTS 2024/1772`)?** (Availability/confidentiality/integrity breach on `CIBS-01`–`CIBS-05`, data loss, or malicious access.)
    2. **`EU AI Act Art. 3(49)` Serious Incident / Risk (`Art. 26(5)`)?** Directly or indirectly led to: `(a)` death/serious harm to health; `(b)` serious & irreversible disruption of critical infrastructure; `(c)` **infringement of Union law protecting fundamental rights** (e.g., EU equality / data-protection law); or `(d)` serious harm to property/environment.
* **`<= 4 Hours from Classification` AND `<= 24 Hours from Awareness` (`DORA` Initial Notice + Vendor Notice):**
  * **`DORA`:** `PCF-12` submits the **`Art. 19(4)(a)` Initial Notification** (`ITS 2025/302`) on the CBI Portal (earlier of `4h` from classification or `24h` from awareness per `RTS 2025/301` Art. 5(1)(a)).
  * **Deployer -> Provider (`EU AI Act Art. 26(5)` — internal target `<= 4h`, statutory standard *"without undue delay"*):** Issue formal **Suspension & Serious Risk Notice** to the third-party AI **Provider** (first) and importer/distributor, demanding written causal preservation under `Art. 73(6)`.
* **`EU AI Act Art. 73` Serious-Incident Ceilings (From Awareness — Ceilings, Not Entitlements; Incomplete Initial Report Allowed per `Art. 73(5)`):**
  * *Primary reporter is the **Provider**; if the provider is unreachable or refuses, the **Deployer** submits directly to the **CBI** (`Art. 26(5)` / `Art. 73` mutatis mutandis):*
  * **`<= 2 Days`:** Widespread infringement OR `Art. 3(49)(b)` serious & irreversible disruption of critical infrastructure.
  * **`<= 10 Days`:** Death of a person (`Art. 3(49)(a)`).
  * **`<= 15 Days`:** All other serious incidents, including **`Art. 3(49)(c)` fundamental-rights / discrimination infringements** and `(d)` serious harm to property/environment.
  * *(If `AI-003` / underlying GPAI model presents systemic risk, confirm upstream provider also met `Art. 55(1)(c)` EU AI Office reporting.)*
* **`<= 72 Hours` (`DORA` Intermediate Report, `GDPR` DPC Filing & Customer Remediation):**
  * **`DORA Art. 19(4)(b)`:** Submit Intermediate Report (`ITS 2025/302`) to CBI Portal within `72h` of Initial Notification (plus updates on status change / recovery).
  * **`GDPR Art. 33`:** If customer `PII`, `PAN`-linked identity data, or biometric data was exposed via prompt injection or unredacted LLM egress, the DPO notifies the **Irish DPC** within **`72 hours` of awareness** (and evaluates **`GDPR Art. 34`** data-subject notices without undue delay if high risk).
  * **Affected Clients (`DORA Art. 19(3)` *"without undue delay"* + `<= 72h` Internal Remediation SLA):** Notify impacted customers without undue delay where financial interests are affected, and re-process wrongly declined/blocked transactions or onboarding applications.
* **`<= 30 Calendar Days` Internal Cap (`<= 1 Month` Statutory — `DORA` Final Report & `FRIA` Update):**
  * Submit the Final `DORA` RCA within **1 month of the latest intermediate report** (`<= 30 calendar days` internal cap), obtain the vendor's formal **bias/conformity audit pack**, and update the system's **`Article 27` FRIA** (and `Art. 50(1)` verification for `AI-003`) in Pillar 6.

---

## 5. Re-Enablement Hard Gate (Post-Malfunction)

**No suspended third-party AI API may be re-enabled in production solely on the vendor's verbal assurance — and no causal-evidence state may be altered before authority notification (`Art. 73(6)`).** Before toggling the feature flag back on:
1. Confirm any active **CBI / AI Office of Ireland** inquiry hold is cleared (or forensic image/snapshot is immutably archived and counsel signs off).
2. Receive a written **Vendor Root Cause, Model Patch & Conformity Attestation** confirming the defect, prompt-injection vector, `Art. 50(1)` disclosure bug, or demographic bias drift is remediated (plus signed `ZDR` / deletion confirmation if a DLP breach occurred).
3. Run a **shadow-mode replay** (scoring live traffic asynchronously without blocking customers) for at least **`48 hours`**, proving false-positive / false-reject / demographic-parity metrics sit within Pillar 6 thresholds.
4. Obtain dual sign-off from the accountable 2L owner (**`PCF-52`** or **`PCF-14`**) plus **`PCF-49` (CIO)** / **`PCF-12` (Compliance)** inside [`pillar-06-vendor-ai-assurance-and-llm-dlp.xlsx`](../../pillar-06-vendor-ai-assurance-and-llm-dlp.xlsx).
