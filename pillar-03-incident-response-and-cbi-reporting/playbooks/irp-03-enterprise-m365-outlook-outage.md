---
title: IRP-03 — Enterprise Microsoft 365 / Exchange Online (Outlook) Outage Playbook
version: "2.0"
last_updated: "2027-01-01"
owner: "PCF-42 (COO / Payments Ops) & PCF-49 (CIO)"
challenge_owner: "PCF-14 (CRO) / Head of ICT Risk & PCF-12 (Compliance)"
review_cycle: "Annual + Post-Incident"
---

# IRP-03: Enterprise Microsoft 365 / Exchange Online (Outlook) Outage
**Playbook ID:** `IRP-03` · **Primary Pillar:** Pillar 3 (`pillar-03-incident-response-and-cbi-reporting/`) · **Linked Registers:** [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx), [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx), [`pillar-05-dora-roi-and-concentration.xlsx`](../../pillar-05-third-party-risk-and-dora-roi/pillar-05-dora-roi-and-concentration.xlsx) & `board-ict-risk-and-resilience-scorecard.xlsx` (`BRC-2026-05`)

> **Illustrative Tooling Note:** Named vendor tools (`Proofpoint` / `Mimecast`, `Slack Enterprise Grid`, `Signal`, `AIB` / `BOI`, `VeriID`, `status.fintech.ie`) represent blueprint defaults — confirm production bindings, portal domains, and contact sheets during annual BCP tabletop testing.

---

## 1. Trigger & Severity Classification (`T+0`)

### Activation Triggers
Activate `IRP-03` immediately upon any of the following conditions:
* **Exchange Online / Outlook Service Loss:** Enterprise-wide inability to send, receive, or authenticate into Microsoft Outlook / Exchange Online across corporate operations for `> 15 minutes` (confirmed via Microsoft 365 Service Health or internal synthetic probes).
* **Entra ID / SSO Dependency Cascade:** Microsoft Entra ID authentication degradation blocking staff access to downstream treasury, client onboarding, safeguarding, or ticketing portals.
* **Mail Gateway Spooling Alert:** Secure Email Gateway (`Proofpoint` / `Mimecast` — `[Confirm Production Tool]`) reports inbound/outbound mail queuing or deferral spikes `> 500` messages.

### Statutory & Operational Impact Mapping
* **Why Outlook Is High-Risk in a Payment Institution:** While core payment rails (`CIBS-01`, `CIBS-02`) operate on isolated cloud APIs, email remains a residual intake channel for client payment instructions, treasury wire sign-offs, safeguarding credit institution advisories (`CIBS-03`), and KYC document submissions (`CIBS-04`).
  * **Live Open Governance Exposure (`BRC-2026-05`):** As of `31 Dec 2026` (baseline snapshot), Board action **`BRC-2026-05`** (*Eliminate Remaining Email-Based Payment Instruction Fallbacks*) passed its `18 Dec 2026` target closure date (`14 days` overdue as of `1 Jan 2027`). Until 2nd Line verifies full migration to the MFA Client Portal (or Q1 2027 BRC formally re-baselines the target), treat email-intake disruption as **active `CIBS-03` / `CIBS-05` friction risk**.
* **CIBS Peak Windows & Early-Warning Anchors (`pillar-01-cibs-impact-tolerances.xlsx`):**
  * **`CIBS-03` (Safeguarding & D+1 Reconciliation):** `240m` Board Impact Tolerance | `120m` early-warning alert | Peak `07:00–11:00 Dublin time (GMT/IST)` daily sweep & `camt.053` cutoff | `EUR 0.00` variance tolerance.
  * **`CIBS-04` (Customer Onboarding & Biometric eKYC):** `240m` Board Impact Tolerance | `60m` early-warning alert | Business-day onboarding bursts | `EXC-2026-03` active (`45m` vs `30m` manual fallback SLA; expires `30 Jan 2027`).
  * **`CIBS-05` (Merchant Settlement & Payout Batching):** `180m` Board Impact Tolerance | `60m` early-warning alert | Daily payout cutoff `16:00–19:00 CET`.
* **DORA `RTS 2024/1772` Third-Party Disruption vs. Compromise:** A benign upstream Microsoft outage is assessed under the quantitative/criticality materiality thresholds across the 7 `RTS 2024/1772` criteria (two or more thresholds met, affecting `CIBS` tolerances or settlement cut-offs). By contrast, a confirmed **tenant compromise, Business Email Compromise (BEC), or DNS hijack** triggers the *successful, malicious and unauthorised access* criterion (potential data loss) and immediately engages the cyber-compromise playbook (`IRP-01` / `IRP-02`) and `GDPR Art. 33` assessment.

---

## 2. Out-of-Band Command & Roles (`T+0 to T+15 Mins`)

| Crisis Role | Line | Designated Owner (`PCF` Code) | Primary Responsibility During `IRP-03` |
| :--- | :--- | :--- | :--- |
| **Incident Commander (1L)** | 1L | Chief Operating Officer / Payments Ops (`PCF-42`) | Declares `IRP-03`, directs business-continuity workarounds across `CIBS-03/04/05`, and coordinates operational notices. |
| **Technical & Identity Lead (1L)** | 1L | Chief Information Officer (`PCF-49`), IT Ops & SecOps | Rules out BEC/DNS hijack, tracks gateway spooling, manages Entra ID fallback, and enforces CASB/DLP blocks. |
| **Safeguarding & Treasury Lead (1L)** | 1L | Head of Safeguarding (`PCF-56`)* | Pulls pending queues from Core Accounting Ledger (`CIBS-03`), switches approvals to banking portals, enforces dual-control callbacks. |
| **ICT Risk Triage Lead (2L)** | 2L | Head of ICT & InfoSec Risk / CRO (`PCF-14`) | Runs the **45-minute `RTS 2024/1772` triage**, independently challenges severity classification, and oversees anti-fraud freeze. |
| **Regulatory & Filing Lead (2L)** | 2L | Head of Compliance (`PCF-12`) & MLRO (`PCF-52`)† | Tracks DORA `4h`/`24h`/`72h`/`1-month` CBI Portal clocks, assesses `GDPR Art. 33` with DPO, and approves client notices. |
| **Vendor & Executive Escalation** | 1L / Exec | Procurement / TPRM (`CF1`) & CEO (`PCF-8`) | Logs Microsoft Severity A ticket (linked to `DORA RoI`), tracks vendor ETA/PIR; `PCF-8` approves Major-incident escalation. |

*\*`PCF-56` live under `S.I. No. 20 of 2026` (effective `10 Feb 2026`); monitor CBI `CP175` consultation (`17 Nov 2026 – 17 Feb 2027`) for proposed safeguarding PCF consolidation.*
*†Dual-hatted role in the Board Scorecard (`PCF-12` owns DORA/CBI regulatory filings; `PCF-52` owns AML/CTF & `CIBS-04` oversight).*

* **Out-of-Band Command Rule:** **Do not rely on Microsoft Teams, Outlook, or an Entra ID–gated SharePoint/Intranet for crisis coordination or staff broadcasts.** Open the pre-configured **Slack Enterprise Grid `#crisis-m365-outage` channel** (using local/backup non-Entra SSO login) and the **Signal Executive Bridge** (distributed via SMS/mass-notification tool).

---

## 3. Immediate Containment & Anti-Fraud Guardrails (`T+15 to T+45 Mins`)

1. **Rule Out Tenant Compromise vs. Benign Vendor Outage (`DORA Art. 17` & `RTS 2024/1772`):**
   * Within `15 minutes`, SecOps inspects Entra ID sign-in logs (via break-glass local admin if SSO is degraded), DNS `MX` / `SPF` / `DKIM` / `DMARC` records, and defender telemetry to verify whether the disruption is an upstream Microsoft outage or a **BEC / credential hijack / DNS takeover**.
   * **Malicious Trigger Pivot:** If unauthorised tenant access or DNS tampering is detected, **immediately escalate to cyber containment** (`IRP-01` / `IRP-02`), preserve forensic audit logs, and notify the **DPO** for `GDPR Art. 33` evaluation.
2. **Issue Mandatory Anti-Fraud & Shadow-IT Freeze (All Staff — Out-of-Band):**
   * Broadcast via **SMS / out-of-band push notification** (NOT Entra-gated Intranet) enforcing two non-negotiable rules:
     * **Zero Personal Email / Consumer Messaging:** Staff are strictly prohibited from forwarding payment files, safeguarding/settlement ledgers, treasury instructions, or customer `PII`/`KYC` records to personal Gmail/Outlook accounts or consumer WhatsApp/Telegram chats (`Pillar 2` & `Pillar 6` DLP/CASB enforcement).
     * **Heightened Callback Fraud Vigilance:** Threat actors actively exploit public M365 outages to spoof urgent "workaround payment" requests. Treasury and Payments Ops must apply **100% out-of-band phone verification** against pre-registered client contact numbers before releasing any urgent manual wire or beneficiary change.
3. **Verify Secure Email Gateway Spooling:**
   * Confirm the Secure Email Gateway (`Proofpoint` / `Mimecast`) is holding all inbound/outbound messages in an encrypted spool queue with **zero bounces / Non-Delivery Notifications (NDNs)** sent to clients, merchants, or **safeguarding credit institutions**. Activate emergency webmail continuity portals only if pre-approved with independent MFA (non-Entra).

---

## 4. The Regulatory & Client Notification Clock (`T+0 to T+1 Month`)

Record every awareness, classification, and filing timestamp in [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx). Note: **`DORA Art. 19` supersedes `PSD2 Art. 96` major-incident reporting** for in-scope Payment Institutions (`PSD2 Art. 96(7)`).

* **`T + 45 Minutes` (Internal Hard Gate — `RTS 2024/1772` Triage):**
  * Record the exact **`T+0` awareness timestamp** (do not wait for vendor confirmation).
  * `PCF-14` / Head of ICT Risk evaluates whether the outage threatens `CIBS-03` (`240m` / `07:00–11:00` sweep cutoff), `CIBS-04` (`240m`), or `CIBS-05` (`180m` / `16:00–19:00 CET` payout cutoff), or hits quantitative `RTS 2024/1772` materiality thresholds (client/transaction counts, duration, data loss, geographical spread, reputational impact, `EUR 100k` economic impact).
  * If **Major** (or projected to breach before Microsoft's published ETA), escalate immediately to **`PCF-8` (CEO)**, **`PCF-12` (Compliance)**, and **`PCF-52` (MLRO)**.
* **`<= 4 Hours from Classification` AND `<= 24 Hours from Awareness` (CBI Portal Initial Notification — `RTS 2025/301` Art. 5(1)(a)):**
  * Both caps apply — **the earlier deadline binds**. `PCF-12` files the **`DORA Art. 19(4)(a)` Initial Notification** using the harmonised **`ITS 2025/302` template** via the **Central Bank of Ireland (CBI) Portal**, identifying Microsoft as the third-party ICT provider (referencing `Pillar 5 DORA RoI`).
* **Internal Target: `<= 2 Hours` (Client & Banking Partner Notice — `DORA Art. 19(3)`):**
  * *Statutory rule:* Notify affected clients **without undue delay** whenever the major incident impacts their financial interests (incl. precautionary measures). Publish an advisory on the external status page (`status.fintech.ie` — `[Confirm Production URL]`) and the Client Portal confirming core rails (`CIBS-01` / `CIBS-02`) are operational and directing urgent payment instructions exclusively to structured portal/API/SFTP channels.
* **`<= 72 Hours from Initial Notification` (Intermediate Report — `DORA Art. 19(4)(b)`):**
  * Submit the `ITS 2025/302` Intermediate Report on the CBI Portal (and send updated intermediate reports without delay if status changes or upon resumption of normal operations). Treat reporting clocks as **24/7 (no weekend deferral assumed)**.
  * *If BEC / personal data breach confirmed:* DPO files **`GDPR Art. 33`** breach notice with the **Irish Data Protection Commission (DPC)** within `72 hours` of awareness (plus `GDPR Art. 34` data-subject notices without undue delay if high risk).
* **`<= 30 Calendar Days` Internal Cap (`<= 1 Month` Statutory Limit — Final Report, `DORA Art. 19(4)(c)`):**
  * Submit the Final Report within **one month of the latest intermediate report** (`<= 30 calendar days` internal target), incorporating Microsoft's official Post-Incident Review (**PIR**), full Root Cause Analysis (`RCA`), quantitative/qualitative impact, and remediation actions.

---

## 5. Business Continuity Workaround Handoff (`BCP`)

> **Anti-Circular-Dependency Check:** Confirm during BCP readiness drills that the **MFA-authenticated Client Portal** and **Safeguarding Banking Portals** use **independent IdP / local MFA authentication** — NOT Microsoft Entra ID federation.

While Exchange Online / Entra ID remains unavailable:
1. **Client Instruction Intake (`CIBS-01` / `CIBS-03` / `CIBS-05`):** Corporate clients and merchants submit urgent payment files, FX instructions, and beneficiary updates exclusively through the **MFA-authenticated Client Portal** or direct **SFTP / API** channels.
2. **Safeguarding & Treasury Approvals (`PCF-56`):** Treasury pulls pending settlement and `camt.053` reconciliation queues directly from the Core Accounting Ledger (`CIBS-03`), tracks exceptions in the offline/CSV reconciliation sheet, and executes dual-control sign-off inside the **safeguarding credit institution portal** (`AIB` / `BOI` — `[Confirm Production Banks]`) rather than via email approval threads.
3. **KYC / Onboarding Submissions (`CIBS-04`):** Customer Operations directs applicants to upload verification documents directly via the encrypted Client Portal upload widget (`VeriID` — `[Confirm Production Tool]`) rather than email attachments. Monitor queue depth against the `45m` fallback SLA (`EXC-2026-03`).

---

## 6. Recovery Verification & Post-Incident Closure (`T+Recovery to T+30 Days`)

1. **Controlled Mail Queue Drain & Duplicate-Payment Prevention:**
   * Once Microsoft restores Exchange Online, release spooled messages from the Secure Email Gateway in controlled batches.
   * Payments Operations (`PCF-42`) and Safeguarding/Treasury (`PCF-56`) must perform a **100% two-way reconciliation** comparing every email instruction queued during the outage against payments already executed via the Client Portal / SFTP / banking portal workaround — preventing duplicate wire transfers.
2. **CAPA, `BRC-2026-05` & Concentration Risk Review (`Pillar 3`, `Pillar 4` & `Pillar 5`):**
   * Log operational gaps and 2nd Line verification refs (`No-Watermelon Closure Rule`) in [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx) (`RCA_And_CAPA_Closure_Log`), accelerating closure of **`BRC-2026-05`** (eliminating remaining email-based payment/treasury instruction paths).
   * Update Microsoft's incident log, SLA credit tracking, and concentration/exit-readiness scoring in **Pillar 5 (`DORA_RoI_Master_Register`)**; evaluate whether recurring disruptions trigger `DORA Art. 28` alternative-provider / exit planning.
