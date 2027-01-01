---
title: IRP-02 — Ransomware, Destructive Intrusion & Data Extortion Playbook
version: "2.0"
last_updated: "2027-01-01"
---

# IRP-02: Ransomware, Destructive Intrusion & Data Extortion
**Playbook ID:** `IRP-02` · **Primary Pillar:** Pillar 3 (`pillar-03-incident-response-and-cbi-reporting/`) · **Regulatory Basis:** DORA Chapter III (`Art. 17–23`, incl. `19(2)` threat notice & `Art. 45` peer sharing) · `RTS (EU) 2024/1772` · `RTS (EU) 2025/301` · `ITS (EU) 2025/302` · `GDPR` Articles 33–34 · Criminal Justice Act 2011 (`s.19`) & Criminal Justice (Offences Relating to Information Systems) Act 2017 · `PCI DSS` Req. 12.10 · **Linked Registers:** [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx) & [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx) · **Scorecard Links:** `KRI-04`, `KRI-05`, `KRI-06`, `CHG-2026-05`

> **Timestamp & Safety Standard:** Log all timestamps in **UTC and `Europe/Dublin` (GMT/IST)**. **Never** click links in extortion notes, reply to threat actors, or visit dark-web leak sites from corporate devices or IP addresses (use DFIR/counsel isolated sandboxes only).

---

## 1. Trigger & Severity Classification (`T+0`)

### Activation Triggers
Activate `IRP-02` immediately upon any confirmed or high-confidence indicator of malicious encryption, unauthorized lateral movement, or data staging/exfiltration:
* **EDR / MDR Critical Containment Alert:** CrowdShield 24/7 MDR or EDR detects mass file encryption, shadow-copy deletion (`vssadmin`), C2 beaconing, **EDR tamper-protection disablement**, or unauthorized privilege escalation (`PAM` bypass).
* **CDE / Vault / Core Ledger Anomaly (`CIBS-01`, `CIBS-02`, `CIBS-03`):** Unauthorized access attempt against the PCI Tokenization Vault (`ICT-003`), FIPS 140-3 Cloud HSM cluster, or core PostgreSQL databases.
* **Extortion Demand / Dark-Web Leak:** Receipt of a ransom note, extortion email, or threat-intel alert (`FS-ISAC` / `NCSC-IE`) showing Payment Institution data on a leak site (immediately triggers the `RTS 2024/1772` **Reputational impact** criterion as well).

### Statutory Presumptions & Independent Parallel Clocks
* **Automatic `MAJOR` Incident (`DORA Art. 18` & `RTS 2024/1772 Art. 9(5)(b)`):** Any confirmed successful, malicious, unauthorised access to network/information systems affecting `CIBS-01`–`CIBS-05` where data loss *may* occur is **automatically `MAJOR`**—no second threshold required.
* **Encryption Alone = GDPR Availability Breach:** Under GDPR, ransomware encryption of personal data constitutes a personal data breach **even with zero confirmed exfiltration**.
* **Do Not Conflate Reporting Clocks:** `GDPR Art. 33` runs **`<= 72h` from awareness (`T+0`)**; `DORA` Intermediate runs **`<= 72h` from Initial Notification**. With a 45-minute triage + 4-hour initial notice, **the DPC deadline hits 4 hours 45 minutes BEFORE the DORA Intermediate deadline** (and up to **24 hours earlier** if DORA reaches its `T+24h` outer initial cap).

---

## 2. Out-of-Band Command & 3LoD Roles (`DORA Art. 6(4)` & `CHG-2026-05` Aligned)

| Crisis Role | Line | Designated Owner (PCF Code) | Primary Responsibility During `IRP-02` |
| :--- | :---: | :--- | :--- |
| **Executive Sponsor** | Exec / 1L | **CEO (`PCF-8`)** | Chairs Executive Crisis Committee; holds emergency rail-halt co-authority; escalates to Full Board. |
| **Technical Containment Lead** | 1L | **CTO / CIO (`PCF-49`)**, CISO, SecOps & Principal SRE | Executes host isolation, IAM/token/secret revocation, backup verification, clean-room rebuild, and live kill-switches *(no 2L self-grading)*. |
| **Operations & Payment-Rail Lead** | 1L | **COO / Head of Payments Ops (`PCF-42`)** | Manages live rail suspension/degraded ops (`CIBS-01`/`02`/`05`), merchant comms ops, and `T+0` impact data. |
| **Safeguarding Freeze Lead** | 1L | **Head of Safeguarding (`PCF-56`)\*** | Coordinates treasury holds with depositary banks (`AIB` / `BOI`) to block unauthorized outbound sweeps (`CIBS-03`). |
| **Vendor & Insurer Coordination** | 1L | **Head of Procurement / TPRM (`CF1`)** & Finance/Risk | Contacts cyber insurer (**before incurring unapproved spend**), affected critical vendors, and `EuroPay Vault` (`ICT-003`). |
| **2L Crisis Governance & Challenge** | 2L | **CRO (`PCF-14`)** & Head of ICT Risk | Independent `RTS 2024/1772` challenge, risk/extortion escalation, rail-halt co-approval, and clean-room sign-off challenge. |
| **Regulatory, AML & Legal Lead** | 2L | **Head of Compliance / MLRO (`PCF-12` / `PCF-52`)** + **Named Deputy** `[Confirm Name]` + **External Breach Counsel** | Submits CBI Portal filings (`EU 2025/302`), `s.19` Garda/`GNCCB` notice, FIU `STR` assessment, sanctions check, and card-brand legal coordination. |
| **Data Protection Officer** | 2L / Indep. | **DPO** | Leads `GDPR Art. 33` (DPC) and `Art. 34` (data subjects) notifications and PII/PAN impact scoping. |
| **PR / Crisis Comms & HR** | Support | External Crisis PR Retainer & Head of HR | Monitors dark-web leaks, handles media/dual-extortion comms, employee-data breaches, and insider-threat HR controls. |
| **Post-Incident Assurance** | 3L | **Head of Internal Audit (`PCF-13`)** | Independent trace-to-source audit and closure verification (`KRI-06` / No-Watermelon gate). |

*\*`PCF-56` live from 10 February 2026 under `S.I. No. 20/2026`; monitor **`CP175`** (closes **17 February 2027**) for proposed safeguarding PCF consolidation.*

* **Out-of-Band Command Rule:** **Assume corporate M365, Slack, and VoIP are compromised/monitored.** Run all command exclusively on the pre-provisioned **Signal Executive Crisis Group** and isolated PSTN/out-of-band bridge.

---

## 3. Immediate Containment, Kill-Switches & Forensic Preservation (`T+0 to T+45 Mins`)

1. **Live Payment-Rail Kill-Switch Decision Gate:**
   * If active intrusion reaches production payment paths, `CoreLedger` (`ICT-001`), or depositary API credentials, **jointly authorize pausing live SEPA Instant, Card Auth, and treasury sweeps** (`PCF-8` + `PCF-49` + `PCF-56` + `PCF-14`) and call `AIB` / `BOI` + clearing partners to place **manual dual-auth holds** on outbound treasury movements.
2. **Surgical Isolation & Evidence Preservation (Do Not Reboot or Wipe):**
   * Verify **EDR tamper-protection** status first. Quarantine compromised hosts via EDR network isolation **without powering off or rebooting** (preserving volatile RAM). Do **not** log into compromised hosts as root/admin.
   * **Chain-of-Custody Logging:** Export and **`SHA-256` hash** CloudTrail, VPC Flow Logs, WAF, Entra ID audit logs, immutable DB transaction logs, and `pacs.008`/bank audit trails to an isolated forensic vault—record collector, timestamp (`UTC` + `Europe/Dublin`), and hash.
3. **Full-Spectrum Identity & Secret Revocation (Not Just SSO):**
   * Sever east-west VPC peering, bastion tunnels, and CI/CD pipelines touching `CIBS-02` / Core Ledger.
   * Revoke Entra ID OAuth/SSO refresh tokens **AND** rotate/disable **AWS IAM static access keys, service principals, app registrations, SAML/OIDC signing certificates, SSH/API keys, CI/CD & GitHub secrets**, and break-glass PAM credentials (`Pillar 2`)—enforcing hardware FIDO2 re-auth for admins.
4. **Cross-Account Immutable Backup Verification:**
   * Confirm `S3 Object-Lock` (**Compliance Mode**) backups and offline HSM key-quorum backups reside in a **logically isolated AWS Backup/Recovery Account** protected by **Organizations SCPs and separate hardware-MFA root** (never the compromised production account).
5. **External Retainers & Legal Privilege Setup:**
   * **Cyber Insurer First:** Notify the cyber insurer within the policy window (typically `24–72h`, `[Confirm Policy Window]`) **before** engaging non-panel advisers or committing major spend.
   * **Privilege Structure:** **External breach counsel directly retains** the DFIR firm (not IT/SecOps) to support legal professional privilege over advisory work product. *(Remember: raw logs, statutory DORA/CBI facts, and operational status records are **not** privileged merely because counsel is copied.)*
   * **Card-Brand / PCI Forensic Investigator (`PFI`):** If PAN/cardholder or PIN data exposure is suspected (`CIBS-02`), engage a **PCI SSC-listed independent `PFI`** (cannot be the firm's existing QSA!) alongside `Visa` / `Mastercard` / acquiring-partner breach notification (`PCI DSS Req. 12.10`).

---

## 4. Parallel Regulatory, Law Enforcement & Threat-Sharing Clocks

Log every filing timestamp (`UTC` + `Europe/Dublin`) in [`pillar-03-dora-incident-cbi-clock.xlsx`](../pillar-03-dora-incident-cbi-clock.xlsx) (`KRI-05`):

| Clock / Authority | Legal Basis | Deadline & Trigger | Owner & Execution Rule |
| :--- | :--- | :--- | :--- |
| **Internal Classification** | `RTS (EU) 2024/1772 Art. 9(5)(b)` | **`T + 45 mins`** from `T+0` awareness | `PCF-14` / ICT Risk locks **`MAJOR`**; brief `PCF-8`, `PCF-12/52`, DPO. |
| **CBI Portal — Initial Notification** | `DORA Art. 19(4)(a)` / `EU 2025/301` | **`<= 4h` from classification** *(and **`<= 24h` from awareness**)* | `PCF-12` (or deputy) + ICT Risk; **`EU 2025/302` Annex I**; monetary fields **`3.11/4.13/4.14` in EUR thousands**; **other Member States only**; `Field 2.8` origin. |
| **CBI — Voluntary Cyber Threat Notice** *(If applicable before/alongside intrusion)* | **`DORA Art. 19(2)`** | Voluntary *(internal check: `<= 24h`)* | Sent **to the CBI** via Portal *(CBI forwards to CSIRTs/ESAs/ECB under `Art. 19(6)` — do not confuse with `Art. 45`!)*. |
| **An Garda Síochána (`GNCCB`)** | **Criminal Justice Act 2011, `s.19`** *(incl. **2017 Information Systems Act** cyber offences)* | **"As soon as it is practicable"** *(internal target: `<= 24h`)* | **Counsel-led formal `s.19` letter.** Failure without reasonable excuse is a criminal offence (natural persons & corporate entities: **unlimited fine and/or up to 5 years' imprisonment**). |
| **NCSC-IE (National CSIRT)** | Voluntary CSIRT coordination *(pending NIS2)* | As appropriate (`<= 24h` target if active campaign) | Ireland's **National Cyber Security Bill 2026** (Cabinet approved publication **1 Dec 2026**) is **not yet enacted**; `S.I. No. 360/2018` (`NIS 1`) continues to apply to already-designated entities, with `NCSC-IE` (Dept. of Justice, `S.I. No. 234/2025`) as CSIRT. |
| **Peer Threat-Intel Sharing (`FS-ISAC`)** | **`DORA Art. 45`** | Voluntary (`TLP`-tagged sanitized IoCs/TTPs only) | Share inside vetted trusted communities under confidentiality/GDPR/competition rules *(notify CBI under `Art. 45(3)` on joining/leaving)*. |
| **Card Brands & `PFI` *(If `CIBS-02` PAN/PIN)*** | `PCI DSS Req. 12.10` / Scheme rules | Immediate / per scheme rules | Notify Visa/Mastercard & acquirer; launch independent `PFI` *(PIN-security review if PIN compromise suspected)*. |
| **DPC Personal Data Breach** | **`GDPR Art. 33`** | **`<= 72h` from awareness (`T+0`)** — *independent of CBI!* | **DPO** (`R / A`) — **hits `4h 45m` to `24h` BEFORE DORA Intermediate!** Phased filing allowed if forensics continue. |
| **Data Subject Notice** | **`GDPR Art. 34`** | **Without undue delay** *(if **high risk** to rights/freedoms)* | **DPO** (`R / A`) + `PCF-12` + External Breach Counsel. *(Check employee data too.)* |
| **CBI Portal — Intermediate Report** | `DORA Art. 19(4)(b)` / `EU 2025/301` | **`<= 72h` from Initial Notice** *(+ update upon recovery)* | `PCF-12` + ICT Risk; update without delay when regular activities are restored. |
| **Client & Partner Notices** *(2-Stage)* | **`DORA Art. 19(3)`** | Stage 1: **Without undue delay** (protective warning: API keys/phishing) · Stage 2: Counsel-approved update (`<= 72h`) | Avoid tipping off un-evicted attackers or disclosing unpatched flaws. Log in `Client_Art19_Comms_Log`. |
| **CBI Portal — Final Report** | `DORA Art. 19(4)(c)` / `EU 2025/301` | **`<= 1 month` from latest Intermediate Report** *(internal ceiling: **`<= 30 days`**)* | DFIR-verified `RCA`, actual impact figures (EUR thousands), `CAPA` plan. *(Note `Art. 23`: no duplicate `PSD2 Art. 96` filing; `Art. 96(6)` annual fraud data unaffected.)* |

---

## 5. Extortion Governance & Clean-Room Rebuild Rules

1. **Default Anti-Extortion Prohibition (Consistent Policy):**
   * The Payment Institution **does not pay ransom demands** by default and relies on clean-room recovery from verified immutable backups.
   * **Note on Irish Law & Absolute Floor:** Although Irish law does not generally prohibit ransom payments, **any payment to a sanctioned person/group (EU/UN/relevant sanctions regimes) or terrorist financing is a criminal offence**, and payment **never** removes CBI/DPC notification duties or guarantees deletion of stolen data.
   * **Extraordinary Exception Gate *(Only if existential/sanctions-clear)*:** Requires **Full Board resolution** *(never CEO or CRO alone)*, written external legal advice, documented **EU/UN/UK/OFAC sanctions screening**, cyber-insurer sign-off, and **`PCF-52` (MLRO)** assessment for a **Suspicious Transaction Report (`STR`)** to FIU Ireland / Revenue.
2. **Clean-Room Rebuild & Supply-Chain Integrity:**
   * **Never restore in place.** Rebuild all workloads into a **new, clean AWS account/VPC** with fresh HSM-generated cryptographic keys (`Pillar 2`).
   * **Verify IaC & Images Before Redeploying:** Audit **`Terraform` / IaC repositories for tampered commits** (commit signatures/hashes), run secret scanning, and rebuild golden container/AMI images from trusted upstream sources.
   * **Dwell-Time Check:** Confirm with DFIR that backup snapshots chosen for restore **predate attacker dwell time** (no re-introducing dormant backdoors).

---

## 6. Recovery Verification & Post-Incident Closure (`T+Recovery to T+60 Days`)

1. **Forensic Clean-Bill-of-Health Gate:**
   * External DFIR leads, `PCF-49` (1L), and `PCF-14` / Head of ICT Risk (2L challenge) must co-sign a written **Clean-Room Verification Certificate** (zero persistence, rotated keys/secrets, patched initial vector, `PFI` clearance if `CIBS-02`) before reconnecting any `CIBS` to SEPA or card schemes.
2. **No-Watermelon `CAPA` Closure & `KRI-06` Purple-Team Replay (`<= 60 Days`):**
   * Log all structural remediations in [`pillar-03-crisis-comms-and-capa-log.xlsx`](../pillar-03-crisis-comms-and-capa-log.xlsx) (`RCA_And_CAPA_Closure_Log`). Critical / `TIBER-IE`-linked items require **3L (`PCF-13`) verification** before flipping Closed (`Y`).
   * Feed the threat actor's exact `MITRE ATT&CK` TTPs into **Pillar 4 (`TIBER_IE_And_Pentest_Findings`)** and verify detection/blocking via **Purple-Team replay within `60 days`** (aligned with Scorecard **`KRI-06`**).
