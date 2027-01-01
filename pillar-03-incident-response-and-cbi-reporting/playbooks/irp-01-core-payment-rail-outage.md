---
title: IRP-01 — Core Payment Rail & Cloud Availability Zone Outage Playbook
version: "2.0"
last_updated: "2027-01-01"
---

# IRP-01: Core Payment Rail & Cloud Availability Zone Outage
**Playbook ID:** `IRP-01` · **Primary Pillar:** Pillar 3 (`pillar-03-incident-response-and-cbi-reporting/`) · **Regulatory Basis:** DORA Chapter III (Articles 17–23, incl. `Art. 23` payment-related incident alignment) · Delegated Regulation (EU) 2024/1772 (`RTS` Classification) · Delegated Regulation (EU) 2025/301 (`RTS` Content & Timelines) · Implementing Regulation (EU) 2025/302 (`ITS` Templates & Procedures) · Verification of Payee (`VoP`) Regulation (EU) 2024/886 · **Linked Registers:** [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx) & [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx) · **Scorecard Links:** `KRI-01`, `KRI-05`, `KRI-07`, `CHG-2026-05`

> **Timestamp Standard:** Record every event, detection, classification, failover, and filing timestamp in both **UTC and `Europe/Dublin` (GMT/IST)** to prevent DST mismatches across cloud, clearing, and portal logs.

---

## 1. Trigger & Severity Classification (`T+0`)

### Activation Triggers
Activate `IRP-01` immediately upon any of the following telemetry, partner, or operational alerts:
* **SEPA Instant / SCT Clearing Degradation (`CIBS-01`):** API gateway HTTP `5xx` error rate `> 2.0%` for `> 3 consecutive minutes`, P99 transaction latency `> 5,000 ms`, or loss of connectivity to the TIPS / RT1 clearing gateway.
* **Verification of Payee (`VoP`) Failure (`CIBS-01` / `DEP-03`):** Timeout/error spikes on the `VoP` engine blocking mandatory IBAN–name checks on single EUR `SCT` / `SCT Inst` payments (`Regulation (EU) 2024/886`, mandatory since 9 October 2025). **Hard Rule:** Do **not** silently bypass `VoP` checks during failover without formal `PCF-12` (Compliance) and Legal sign-off.
* **Card Authorization, Vault, HSM, or Colocation Outage (`CIBS-02`):** Card authorization decline rate spiking `> 5.0%` due to infrastructure timeout, loss of quorum on the primary FIPS 140-3 Cloud HSM cluster, `EuroPay Vault` (`ICT-003`) outage, or **Equinix colocation / carrier cross-connect failure** (`DEP-07`).
* **Primary Cloud Region / AZ Failure:** AWS `eu-west-1` (Dublin) Availability Zone degradation impacting core ledger, settlement, or safeguarding microservices (`CIBS-01`, `CIBS-03`, `CIBS-05`).

### Pillar 1 Tolerance vs. Internal RTO Targets (`REC-07` Aligned)
Do **not** conflate external Board Impact Tolerances with internal IT recovery targets:

| Service ID | External Business Service | Board Impact Tolerance (Harm Ceiling) | Early-Warning Alert | Internal Peak RTO Buffer (`<= 75%` Floor) | RPO (Max Data Loss) | Open Notes / Drill Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`CIBS-01`** | SEPA Instant Credit Transfers (24/7/365) | **30 mins** | 10 mins | `<= 22 mins` | `0 Transactions` | `[REC-01]`: Reconcile Q4 drill (`21m` WB1 vs. `18m` Scorecard) · Check `EXC-2026-04` `[REC-03]` |
| **`CIBS-02`** | Card Issuing & POS Authorization *(`[REC-02]`: align w/ Scorecard "Card Acquiring")* | **45 mins** | 15 mins | `<= 33 mins` | `0 Transactions` | Q4 drill `14m` · Check `EXC-2026-01` |
| **`CIBS-03`** | Customer Fund Safeguarding & D+1 Reconciliation | **240 mins** | 120 mins | `<= 180 mins` | `EUR 0.00 Variance` | Q4 drill `65m` · Daily peak sweep `07:00–11:00` Dublin time |
| **`CIBS-05`** | Merchant Settlement & Payout Batching | **180 mins** | 60 mins | `<= 135 mins` | `0 Transactions` | Q4 drill `110m` · PSD2 execution-time limits · Check `EXC-2026-02` `[REC-03]` |

### Internal Escalation vs. Statutory `DORA RTS (EU) 2024/1772` Thresholds
* **Conservative Internal Triage Trigger:** Any unrecovered outage on `CIBS-01` or `CIBS-02` lasting **`> 15 minutes`** or impacting **`> 10%` of daily payment volume** triggers **presumptive `MAJOR` mobilization** internally—not because 15 minutes is the statutory EU threshold, but because a 30-minute payment rail leaves zero margin to wait.
* **Actual Statutory Classification Test (`RTS (EU) 2024/1772`, Articles 8–9):** Confirm critical/important functions (`CIBS`) are affected, then test:
  * **Automatic Major Trigger (`Art. 9(5)(b)`):** Successful, malicious, unauthorised access to network/information systems where it may result in data losses *(if confirmed, immediately pivot to **`IRP-02`**)*.
  * **OR `>= 2` Materiality Thresholds (`Art. 9(1)–(6)`):**
    1. *Clients, financial counterparts & transactions:* `> 10%` of clients using the affected service, `> 100,000` clients, `> 30%` of financial counterparts, `> 10%` of daily average transaction count or value, or relevant clients/counterparts.
    2. *Reputational impact:* Media reflection, repetitive complaints, inability to meet regulatory requirements, or likely material client/counterpart loss (`Art. 2(a)–(d)`).
    3. *Duration & service downtime:* Total incident duration **`> 24 hours`**, **OR** service downtime **`> 2 hours`** for ICT services supporting critical/important functions.
    4. *Geographical spread:* Impact in **`>= 2` Member States** (*per ESMA operational instructions, assess **other** Member States—exclude Ireland*).
    5. *Data losses:* Availability, authenticity, integrity, or confidentiality impact harming business objectives/regulatory compliance (or malicious access).
    6. *Economic impact:* Gross direct/indirect costs & losses **`> EUR 100,000`** *(refer to EBA Q&A `2025_7439` for staff-cost calculation)*.
* **No-File / Reclassification Exit Path:** If a `> 15-minute` presumptive escalation recovers before meeting statutory `RTS` thresholds (e.g., recovered at `T+22m` with `< 2` criteria met), document the rationale in `DORA_RTS_Threshold_Triage` and close as **`MINOR`** (feeding the monthly `Art. 8(2)` **6-month recurring-incident assessment**). If an Initial Notification was already filed and criteria are later no longer met, submit a **reclassification/downgrade notice** via the CBI Portal (`ITS (EU) 2025/302`).

---

## 2. Out-of-Band Command & Roles (`CHG-2026-05` / 3LoD Aligned)

| Crisis Role | Line | Designated Owner (PCF Code) | Primary Responsibility During `IRP-01` |
| :--- | :---: | :--- | :--- |
| **Executive Sponsor** | Exec / 1L | **CEO (`PCF-8`)** | Major escalation sign-off, external crisis authority, and Board notification. |
| **Incident Commander (Operations)** | 1L | **COO / Head of Payments Ops (`PCF-42`)** | Owns live service delivery (`CIBS-01`/`02`/`05`), `T+0` transaction-impact data, BCP cutover, and scheme comms. |
| **Technical Recovery Lead** | 1L | **CTO / CIO (`PCF-49`)** & On-Call Principal SRE | Leads AZ/region failover, connection draining, DB fencing, HSM quorum, and `pacs.028` queue drain. |
| **Safeguarding & Treasury Lead** | 1L | **Head of Safeguarding (`PCF-56`)\*** | Verifies `RPO = 0` / `EUR 0.00` ledger parity, intraday liquidity, and depositary bank (`AIB` / `BOI`) fallbacks. |
| **Third-Party Vendor Lead** | 1L | **Head of Procurement / TPRM (`CF1`)** | Pulls incident telemetry & ETA from AWS, `ICT-001` (`CoreLedger`), `ICT-003` (`EuroPay`), Equinix, and clearing partners (`ClearBank` — Azure-hosted). |
| **Crisis Challenge & Classification Lead** | 2L | **CRO (`PCF-14`)** & Head of ICT Risk | Runs independent **45-minute `RTS 2024/1772` triage**, challenges severity, and tracks `CIBS` tolerance buffers. |
| **Regulatory Filing Officer** | 2L | **Head of Compliance / MLRO (`PCF-12` / `PCF-52`)** + **Named Deputy** `[Confirm Name]` | Reviews and submits CBI Portal filings (`EU 2025/302`) — maintains backup hardware `2FA` outside corporate SSO. |
| **Client Communications Lead** | 1L / 2L | Head of Customer Ops *(1L)* + `PCF-12` / Legal *(2L)* | Publishes `status.fintech.ie` updates and `DORA Art. 19(3)` client/merchant notices. |
| **Post-Incident Assurance** | 3L | **Head of Internal Audit (`PCF-13`)** | Independent trace-to-source audit and closure verification for Critical / `TIBER-IE`-linked `CAPAs`. |

*\*`PCF-56` effective 10 February 2026 under `S.I. No. 20/2026`; monitor **CBI Consultation Paper `CP175`** (closes **17 February 2027**, feedback expected Q2 2027) for proposed safeguarding PCF consolidation.*

* **Command Bridge (Eliminating Alerting SPOF):** Open `#inc-cibs-rail-outage` in Slack Enterprise Grid + PagerDuty War Room Bridge. **If AWS `eu-west-1` or SSO degrades Slack/webhooks**, immediately fail over to **Signal Executive Group + PSTN/SMS out-of-band conference bridge**.

---

## 3. Immediate Containment & Technical Failover (`T+0 to T+15 Mins`)

1. **`T+0 to T+10 Mins` — Root-Cause Triage (Infra vs. Cyber):**
   * SecOps checks WAF, CloudTrail, and GuardDuty telemetry to rule out DDoS, credential misuse, or destructive intrusion. **If malicious unauthorised access is detected, immediately pivot to `IRP-02`.**
   * Place outbound ISO 20022 payment queues into **idempotent hold/buffer mode** to prevent duplicate SEPA Instant credit transfers or double-posting to safeguarded client accounts (`RPO = 0`).
2. **`T+5 to T+15 Mins` — Active-Active Failover (`SOP-NET-01`) With Split-Brain Protection:**
   * **Connection Draining & Circuit-Breaking:** Do not rely on `Route53 TTL = 15s` alone (partner banks and long-lived HTTP/TLS pools may cache DNS or keep sockets open). Apply load-balancer draining and gateway circuit-breakers when shifting traffic out of the degraded AWS `eu-west-1` AZ.
   * **Database Fencing & `LSN` Verification:** Before promoting the `eu-central-1` warm standby, **fence the primary writer** and verify replication lag / Log Sequence Number (`LSN`) synchronization so dual-active split-brain ledger writes cannot occur.
   * **Card / Vault / Colocation Path (`CIBS-02`):** Verify secondary FIPS 140-3 Cloud HSM quorum; if Equinix primary cross-connect (`DEP-07`) fails, route scheme traffic over the redundant carrier circuit or initiate **Visa / Mastercard Stand-In Processing (`STIP`)**.
3. **Counterparty Diversification Note:** Distinguish safeguarding depositary banks (`AIB` / `BOI`, `DEP-10`) from clearing partners (e.g., `ClearBank`, hosted on **Microsoft Azure** rather than AWS—preserving cloud diversification for contingency clearing per `KRI-07`).

---

## 4. Business Continuity Go/No-Go Gate (`T+15 Mins` — Before `CIBS-01` Ceiling!)

If automated failover is **not** trending healthy by **`T+15 minutes`** (leaving a **15-minute usable buffer** before `CIBS-01`'s 30-minute Board Impact Tolerance):
1. **Merchant & Client Portal Advisory (`PCF-42` + Customer Ops):** Display an automated banner advising customers to route urgent EUR transfers via standard SEPA Credit Transfer (`SCT`) batch cut-offs or pre-agreed treasury fallback channels.
2. **Card Scheme Fallback (`CIBS-02`):** Confirm `STIP` ceiling limits and fraud-velocity parameters with Visa/Mastercard and `EuroPay Vault` (`ICT-003`).
3. **Safeguarding & Settlement Fallback (`CIBS-03` / `CIBS-05`):** Treasury downloads manual `camt.053` / CSV statements directly from `AIB` / `BOI` portals (`PCF-56` sign-off); prepare priority payout wire path if `CIBS-05` batch window (`16:00–19:00 CET`) approaches its 180-minute tolerance.

---

## 5. Regulatory & Client Notification Clock (`T+45 Mins to T+1 Month`)

Log all dual timestamps (`UTC` + `Europe/Dublin`) in [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx) (`DORA_RTS_Threshold_Triage` and `CBI_4h_72h_30d_Tracker` — feeding **`KRI-05`**):

* **`DORA Art. 23` Single-Channel Rule (No Duplicate `PSD2 Art. 96` Filing):** Since **17 January 2025**, `PSD2 Art. 96(1)–(5)` major operational/security incident reporting no longer applies to DORA-scoped Payment Institutions (replaced by `DORA` Chapter III via `Directive (EU) 2022/2556`). **Do not file a duplicate `PSD2 Art. 96` incident notice.** *(Note: Annual statistical **fraud reporting under `PSD2 Art. 96(6)`** remains in force separately.)*
* **`T + 45 Minutes` (Internal Hard Gate — Classification):**
  * Head of ICT Risk completes deterministic `RTS (EU) 2024/1772` scoring (incl. `VoP`, reputational, economic, and other-Member-State fields). If **`MAJOR`**, alert `PCF-8` (CEO), `PCF-14` (CRO), and `PCF-12` (Compliance) immediately.
* **`<= 4 Hours` from Classification & `<= 24 Hours` from Awareness (CBI Portal Initial Notification — `DORA Art. 19(4)(a)` / `EU 2025/301`):**
  * `PCF-12` (or named deputy) and Head of ICT Risk co-verify and submit the **`EU 2025/302` Annex I** Initial Notification via the **CBI Portal** (internal target: `<= 3h` from classification). Do **not** hold filing for full forensic certainty.
  * *Template Precision Check (`ITS 2025/302` + ESMA Sept 2026 guidance):* Report monetary fields (**`3.11`, `4.13`, `4.14`**) in **thousands of EUR** (e.g., EUR 2,500 → `3` or `2,5`); standardize third-party/financial-entity origin in **Field `2.8`**; report **other Member States only** (exclude Ireland) for geographical spread.
  * *Third-Party Reporting (`Art. 19(5)`):* If outsourced to any vendor, the Payment Institution retains **full statutory responsibility**.
* **Without Undue Delay — Client & Merchant Notice (`DORA Art. 19(3)`, internal target `<= 4h`):**
  * If clients' financial interests are impacted, publish an approved update on `status.fintech.ie` and issue direct webhook/email notices logged in [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx) (`Client_Art19_Comms_Log`).
* **`<= 72 Hours` from Initial Notification (CBI Portal Intermediate Report — `Art. 19(4)(b)` / `EU 2025/301`):**
  * Submit updated impact metrics and recovery status—and submit an **updated Intermediate Report without delay** when regular activities are restored. *(Check `GDPR Art. 33` separately if any personal data integrity/availability breach occurred: DPC clock runs `<= 72h` from **`T+0` awareness**, not from Initial Notification!)*
* **`<= 1 Month` from Latest Intermediate Report (CBI Portal Final Report — `Art. 19(4)(c)` / `EU 2025/301`):**
  * *Internal firm ceiling: **`<= 30 calendar days`**.* Submit completed Root Cause Analysis (`RCA`), actual impact figures (in thousands EUR), and permanent `CAPA` plan.

---

## 6. Recovery Verification & Post-Incident Closure (`T+Recovery to T+30 Days`)

1. **ISO 20022 `pacs.028` Inquiry, Queue Drain & Intraday Liquidity Check:**
   * Before declaring `All Clear`, issue **`pacs.028` (`FIToFIPaymentStatusRequest`)** status inquiries to TIPS/RT1 (expecting `pacs.002` responses) for all in-flight/ambiguous `pacs.008` SEPA Instant messages so zero transactions are duplicated or stuck.
   * Payments Engineering (`PCF-49`/`PCF-42`) and Safeguarding (`PCF-56`) reconcile 100% of buffered messages against the core ledger (`RPO = 0` / `EUR 0.00` variance) and confirm **TIPS/RT1 prefunding & intraday liquidity** positions.
2. **No-Watermelon `CAPA` Closure & Pillar 4 Feed:**
   * Log all permanent fixes in [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx) (`RCA_And_CAPA_Closure_Log`) with strict 30-day owners. Flip status to **Closed (`Y`)** *only* after **2L verification** (or **3L `PCF-13`** for Critical items)—no 1L self-closure.
   * Feed the exact failure mode into **Pillar 4 (`BCDR_Scenario_Scorecard`)** for replay within the governed test cadence (`180 days` for `CIBS-01`/`02`/`03`; `365 days` for `CIBS-05`, per WB1 v2.0).
