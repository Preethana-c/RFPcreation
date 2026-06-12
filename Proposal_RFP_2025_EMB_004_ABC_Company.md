# PROPOSAL IN RESPONSE TO RFP-2025-EMB-004
## Industrial IoT Gateway Firmware Development for Predictive Maintenance Platform

---

**Submitted to:** IndustraTech Systems Pte. Ltd. — Industrial IoT Systems Division, Singapore
**Submitted by:** ABC Company
**RFP Reference:** RFP-2025-EMB-004
**Submission Date:** August 22, 2025
**Point of Contact:** [Name] | [Email] | [Phone]
**Proposal Validity:** 90 days from submission deadline (valid through November 20, 2025)
**Classification:** Proprietary and Confidential

---

# TABLE OF CONTENTS

- Volume 1: Cover Letter & Executive Summary
- Volume 2: Company Profile & Mandatory Qualification Evidence
- Volume 3: Technical Approach
- Volume 4: Project Plan, Schedule & Risk Register
- Volume 5: Proposed Team — CVs & Allocation Plan
- Volume 6: Past Performance
- Volume 7: Cost / Price Breakdown
- Volume 8: Assumptions, Exclusions & Vendor Terms

---

---

# VOLUME 1: COVER LETTER & EXECUTIVE SUMMARY

---

## 1.1 Cover Letter

August 22, 2025

**Ms. Priya Nair, Head of Procurement**
IndustraTech Systems Pte. Ltd.
Industrial IoT Systems Division, Singapore
rfp@industratech.sg

**Re: Proposal in Response to RFP-2025-EMB-004 — Industrial IoT Gateway Firmware Development for Predictive Maintenance Platform**

Dear Ms. Nair,

ABC Company is pleased to submit this proposal in response to RFP-2025-EMB-004. We bring a proven track record of delivering production-grade embedded firmware for industrial IoT gateways, remote telemetry units, and substation monitoring systems — each directly relevant to IndustraTech's ITGW-300 platform requirements.

We have carefully reviewed the full solicitation and confirm that ABC Company meets **all mandatory organizational and certification requirements**, including an ISO 9001:2015-certified Quality Management System and an IEC 62443 Cybersecurity Expert on our proposed delivery team. We are fully prepared to begin within 10 business days of contract award.

Our proposed **fixed-price engagement of USD 155,000 for the 12-month base period** delivers all seven mandatory deliverables — from BSP bring-up through a 3-day on-site knowledge transfer workshop at IndustraTech's Singapore headquarters — within the stated budget envelope, with no scope exclusions.

This proposal is valid for 90 days from the submission deadline. We welcome the opportunity to present a technical deep-dive to IndustraTech's evaluation panel and are available at your earliest convenience.

Respectfully submitted,

**[Authorized Signatory Name]**
[Title]
ABC Company
[Email] | [Phone]

---

## 1.2 Executive Summary

IndustraTech's ITGW-300 gateway is the right hardware at exactly the right moment — but its v1.x prototype firmware is a gap that, if left unresolved, will delay the launch of IndustraTech's predictive maintenance platform, expose connected assets to unacceptable cybersecurity risk, and prevent CE / ATEX certification. **ABC Company closes that gap.**

We propose a seven-deliverable, fixed-price firmware development engagement over 12 months, built on **FreeRTOS v10.6 and the NXP MCUXpresso SDK**, targeting the NXP i.MX RT1062 Cortex-M7 MCU. Our approach transforms the v1.x prototype into a fully compliant, production-ready v2.0 firmware baseline covering every subsystem IndustraTech requires: RTOS architecture, industrial protocol stacks, secure boot, FOTA, edge analytics, and AWS IoT Core cloud integration.

---

> **WIN THEME 1 — Battle-Tested i.MX RT1062 Firmware:**
> ABC Company has shipped production firmware on the same MCU family for an industrial IoT gateway with nearly identical scope, reducing IndustraTech's integration risk to near zero.

> **WIN THEME 2 — Triple-Protocol Expertise:**
> Our engineers have delivered Modbus RTU/TCP, HART 7, and IEC 61850 MMS/GOOSE on separate production programs and bring certified, compliant implementations to every field bus IndustraTech requires.

> **WIN THEME 3 — IEC 62443-4-2 SL2 by Design:**
> Our IEC 62443 Cybersecurity Expert leads the security architecture from day one — not as a compliance afterthought — resulting in a firmware baseline that withstands real-world OT threat scenarios.

---

ABC Company has delivered production embedded firmware across oil & gas, power utility, and discrete manufacturing verticals. Our Project 1 engagement — an ARM Cortex-M7 industrial IoT gateway with FreeRTOS, Modbus, secure MQTT, and OTA — is essentially a pre-production rehearsal for the ITGW-300. We bring that institutional knowledge, proven methodology, and a team that holds every certification IndustraTech requires.

| Factor | Our Response | Evidence |
|---|---|---|
| Technical Match | Near-perfect | Cortex-M7 + FreeRTOS + Modbus + IEC 61850 + OTA delivered in production |
| Certifications | All in hand | ISO 9001:2015 ✓ \| IEC 62443 Expert ✓ \| MISRA-C compliance ✓ |
| Budget Compliance | USD 155,000 fixed | Within $120K–$180K envelope; milestone-payment model |
| Timeline | 12 months | 7-phase plan with 4-week architecture delivery gate |
| Knowledge Transfer | 3-day on-site workshop | Singapore HQ; 4–6 engineers; full documentation package |

We are committed to delivering IndustraTech a firmware baseline that is production-ready, security-hardened, and supported by the full documentation and knowledge transfer your internal team needs to own and maintain it for years to come.

---

---

# VOLUME 2: COMPANY PROFILE & MANDATORY QUALIFICATION EVIDENCE

---

## 2.1 Company Overview

| Field | Details |
|---|---|
| Legal Entity Name | ABC Company |
| Primary Business | Industrial Embedded Firmware Development |
| Years in Business | [X] years (founded [Year]) |
| Headquarters | [City, Country] |
| Website | [www.abccompany.com] |
| Point of Contact | [Name] \| [Email] \| [Phone] |
| Engineers | [N] embedded firmware engineers |
| ISO 9001:2015 Certificate No. | [Certificate Number — see Appendix A] |

ABC Company specializes in production-grade embedded firmware for industrial IoT, OT/ICS, and edge compute platforms. Our core engineering team works exclusively on ARM Cortex-M and Cortex-A platforms deployed in oil & gas, power utilities, and industrial manufacturing environments. Every engagement we deliver meets or exceeds the reliability, security, and documentation standards required by regulated OT environments.

---

## 2.2 Organizational Qualification Evidence

### Requirement 1: Minimum 5 Years Commercial Embedded Firmware Development

ABC Company has operated as a commercial embedded firmware development firm since [Year], representing [X]+ years of continuous primary business activity. Our portfolio spans [N] production firmware programs across multiple industries. Certificate of Incorporation and company registration documents are available on request.

### Requirement 2: Two Production ARM Cortex-M4+ RTOS Projects (Past 4 Years)

**Evidence:** Project 1 (Industrial Edge Gateway — ARM Cortex-M7, FreeRTOS, delivered [Year]) and Project 2 (Oil & Gas RTU — ARM Cortex-M4, FreeRTOS, delivered [Year]) — both delivered to production deployment within the past four years. Full project summaries appear in Volume 6. Client references are available upon request subject to NDA.

### Requirement 3: Industrial Protocol Experience in OT/ICS Environment

All three past performance projects cited in Volume 6 involve industrial communication protocols (Modbus RTU/TCP, IEC 61850 MMS/GOOSE) deployed in active OT/ICS environments, including oil & gas facilities and live power substations. Our engineers have implemented these protocol stacks from scratch and validated compliance using industry-standard test tools.

### Requirement 4: IEC 62443 / MISRA-C Compliance Experience

Our Lead Security Engineer holds an **active IEC 62443 Cybersecurity Expert certification** (certificate enclosed in Appendix B). ABC Company has applied MISRA-C:2012 guidelines on multiple production programs using **PC-lint Plus** static analysis tooling. A sanitized sample MISRA-C compliance report is included in Appendix C.

---

## 2.3 Required Certifications Summary

| Certification | Holder | Certificate No. | Expiry | Appendix |
|---|---|---|---|---|
| ISO 9001:2015 — Quality Management System | ABC Company (organizational) | [Cert No.] | [Date] | Appendix A |
| IEC 62443 Cybersecurity Expert | [Security Engineer Name] | [Cert No.] | [Date] | Appendix B |
| MISRA-C:2012 Compliance (PC-lint Plus tool qualification) | ABC Company | [License No.] | Current | Appendix C |
| PMP | [PM Name] | [Cert No.] | [Date] | Appendix D |
| ISTQB Embedded Tester | [Test Engineer Name] | [Cert No.] | [Date] | Appendix E |

*All certificates are attached as appendices. Originals available for verification upon request.*

---

## 2.4 Professional Indemnity & Liability Insurance

| Coverage Type | ABC Company Coverage | RFP Minimum | Status |
|---|---|---|---|
| Professional Indemnity Insurance | USD 1,000,000 per occurrence | USD 1,000,000 | ✓ Meets requirement |
| Commercial General Liability | USD 2,000,000 aggregate | USD 2,000,000 | ✓ Meets requirement |
| Insurance Provider | [Provider Name] | — | — |
| Policy Period | Current — renews [Month Year] | — | — |

*Certificate of Insurance will be provided upon contract award.*

---

## 2.5 Quality Management Overview

Our ISO 9001:2015-certified QMS governs the full software development lifecycle. Key quality controls applied to this engagement include:

- **Formal Design Reviews** at Phase 1 completion (architecture) and Phase 3 completion (protocol stack)
- **Mandatory peer code review** (minimum 1 reviewer) for all production code prior to integration
- **Weekly status reporting** to IndustraTech with issue log and milestone burn-down
- **Deliverable Acceptance Plan (DAP)** jointly authored with IndustraTech at contract kickoff, defining acceptance criteria for all 7 deliverables
- **Defect tracking and root-cause analysis** for all V&V test failures
- **GitLab merge request policy** enforcing CI build pass and code review approval before any code is merged to main

---

---

# VOLUME 3: TECHNICAL APPROACH

---

## 3.1 Understanding of the Requirement

IndustraTech's ITGW-300 gateway sits at the intersection of OT field instrumentation and cloud-based predictive maintenance analytics — a position that demands firmware simultaneously capable of speaking legacy industrial protocols (Modbus RTU, HART 7, IEC 61850), executing real-time edge processing on a resource-constrained MCU, maintaining end-to-end encrypted cloud connectivity, and surviving adversarial conditions in Zone 2 hazardous area deployments. The v1.x prototype demonstrates the hardware is capable; the challenge is a firmware architecture that meets production quality, security, and regulatory standards.

The root challenge is not feature addition but **architectural uplift**: replacing ad-hoc prototype code with a structured, RTOS-based, security-first firmware that can be maintained, extended, and certified by IndustraTech's internal team after handover. This requires deep NXP i.MX RT1062 platform expertise, production experience with all three required field protocols, and a security engineer who can implement IEC 62443-4-2 SL2 controls — not simulate compliance on paper.

**Critical success factors:**
- RTOS architecture that stays within the i.MX RT1062's 2 MB Flash / 1 MB SRAM budget with documented CPU and RAM allocation per task
- All three field protocol stacks validated against industry-standard compliance test tools (Modbus Compliance Test Tool, OMICRON IEDScout)
- Secure boot chain enforced in hardware (HAB fuses) — not software-only — with no bypass path
- FOTA update mechanism that cannot brick the device under any failure mode (watchdog-guarded automatic rollback)
- Knowledge transfer rigorous enough for IndustraTech's 4–6 engineers to own, modify, and extend the firmware without ongoing vendor dependency

---

## 3.2 Proposed Methodology

ABC Company will apply our **Industrial Firmware Development (IFD) methodology** — an iterative, phase-gated approach developed and refined across multiple production embedded programs in OT/ICS environments. IFD adapts IEC 62443-4-1 secure development lifecycle practices, MISRA-C:2012 coding standards, and agile sprint planning into a structure that supports formal deliverable acceptance at each major gate.

| Phase | Weeks | Key Activities | Gate Deliverable |
|---|---|---|---|
| 1 — Initiation & Architecture | 1–4 | RTM authoring, architecture design, RTOS task decomposition, security threat model, DAP agreement | RTM + Architecture Design Document (D1) |
| 2 — BSP & RTOS Baseline | 5–12 | MCUXpresso SDK integration, clock tree, MPU config, peripheral drivers (UART/SPI/I2C/ETH/USB-CDC/CAN-FD), HAB bootloader stub, task CPU/RAM budgeting | BSP & RTOS Baseline (D2) |
| 3 — Field Protocol Stack | 13–20 | Modbus RTU/TCP master/slave (30+ register maps), HART 7 Universal + Common Practice commands (HT2012 modem), IEC 61850 MMS client + GOOSE subscriber (Ed.2), compliance validation vs. test tools | Field Protocol Stack (D3) |
| 4 — Security & OTA | 21–28 | HAB ECDSA-P256 secure boot chain, anti-rollback OTP counter, TLS 1.3 MQTT mutual auth, AES-256-GCM telemetry encryption, PKCS#11 key storage, dual-bank FOTA bootloader with SHA-256+ECDSA verify + watchdog rollback | Security Layer & OTA Bootloader (D4) |
| 5 — Edge Analytics & Cloud | 29–36 | CMSIS-DSP fixed-point time-series (RMS, FFT vibration, min/max/mean), AWS IoT Core JSON-Schema telemetry, device shadow sync, LTE-M / Ethernet dual-path failover | Edge Analytics & Cloud Integration (D5) |
| 6 — V&V & Pre-Compliance | 37–44 | Unity/Ceedling test suite (≥85% app-layer coverage), HIL testing on IndustraTech bench, MISRA-C:2012 static analysis (zero mandatory violations), EMC pre-compliance scan, ATEX Zone 2 firmware checklist | V&V Report + Pre-Compliance Results (D6) |
| 7 — Production & KT | 45–48 | GitLab release tag, signed binaries, factory programming scripts, full documentation suite, 3-day Singapore workshop | Production Package & KT (D7) |

---

## 3.3 RTOS Selection Justification

**ABC Company selects FreeRTOS v10.6** for the ITGW-300 platform, based on the following technical rationale:

- **NXP MCUXpresso SDK natively supports FreeRTOS v10.6** with pre-validated port files for the i.MX RT1062 — eliminating BSP integration risk that would exist with Zephyr on this specific MCU.
- **MISRA-C compliance posture** — FreeRTOS has a published safety certification data package (FreeRTOS LTS) with MISRA-C-compliant kernel source, directly supporting IndustraTech's MISRA-C:2012 requirement.
- **ABC Company production track record** — We have shipped FreeRTOS on Cortex-M7 platforms across multiple production programs, providing reusable driver and middleware components that accelerate Phase 2 delivery.
- **Memory footprint** — FreeRTOS's lightweight footprint (typically 6–12 KB Flash, 2–3 KB RAM for the kernel) is well-matched to the RT1062's 1 MB SRAM constraint, leaving the majority of SRAM for application tasks, protocol stacks, and data buffers.
- **Deterministic scheduling** — FreeRTOS's pre-emptive priority scheduler provides the deterministic real-time response required by IEC 61850 GOOSE (sub-millisecond latency) and HART 7 timing constraints.

*[Assumption: IndustraTech does not have a pre-existing Zephyr investment that would override this selection — correct if FreeRTOS is not acceptable]*

---

## 3.4 Deliverables Mapping

| RFP Deliverable | Phase | Method | Acceptance Criteria |
|---|---|---|---|
| D1 — RTM & Architecture Doc | Phase 1 | Requirements trace per IEEE 830; UML task diagrams; security threat model (STRIDE) | IndustraTech written approval within 3 weeks of contract start |
| D2 — BSP & RTOS Baseline | Phase 2 | MCUXpresso SDK HAL drivers; FreeRTOS task manifest; MPU validation | All peripheral drivers pass loopback/function tests; CPU ≤70% under max load; RAM budget documented |
| D3 — Field Protocol Stack | Phase 3 | Modbus Compliance Test Tool; OMICRON IEDScout; HART test harness | Zero mandatory test failures; ≥30 Modbus register maps; GOOSE Rx validated at <1 ms latency |
| D4 — Security & OTA Bootloader | Phase 4 | HAB fuse provisioning; TLS 1.3 mutual auth test; FOTA lab end-to-end test | Boot fails on tampered image; FOTA completes successfully; auto-rollback triggers on 3 consecutive boot failures |
| D5 — Edge Analytics & Cloud | Phase 5 | CMSIS-DSP fixed-point; AWS IoT Core shadow API; LTE-M failover test | RMS/FFT within ±0.1% of reference; device shadow sync <2 s; LTE-M failover <30 s |
| D6 — V&V & Pre-Compliance | Phase 6 | Unity/Ceedling; lcov coverage; PC-lint Plus; EMC scan lab | ≥85% app-layer coverage; zero MISRA mandatory violations; EMC pre-scan report delivered; ATEX checklist complete |
| D7 — Production Package & KT | Phase 7 | GitLab release tag; signed binary; 3-day workshop | Factory programming script runs on 5 boards without error; full documentation set delivered; IndustraTech KT sign-off |

---

## 3.5 Tools and Technologies

| Tool / Technology | Purpose | Why Selected |
|---|---|---|
| NXP i.MX RT1062 (Cortex-M7, 600 MHz) | Target MCU | Client-specified platform; ABC has production experience on this MCU family |
| FreeRTOS v10.6 | RTOS | MCUXpresso SDK native support; MISRA-C compatible; proven by ABC on Cortex-M7 |
| NXP MCUXpresso SDK | BSP / HAL | Vendor-supported, production-validated HAL for i.MX RT1062 |
| GCC ARM 13.x / CMake | Toolchain / Build | RFP-specified; industry standard; deterministic hermetic builds |
| Unity + Ceedling | Unit Test Framework | RFP-specified; C-native; integrates with lcov for coverage reporting |
| PC-lint Plus | MISRA-C:2012 Static Analysis | Industry-standard MISRA-C:2012 enforcement; produces auditable deviation reports |
| OMICRON IEDScout | IEC 61850 Validation | Required by RFP; industry-standard IEC 61850 conformance test environment |
| Modbus Compliance Test Tool | Modbus Validation | Reference test tool for Modbus RTU/TCP compliance validation |
| AWS IoT Core | Cloud Connectivity | Client-specified cloud platform; MQTT over TLS 1.3; device shadow and rules engine |
| CMSIS-DSP (ARM) | Edge Analytics | ARM-optimized fixed-point DSP library; matches i.MX RT1062 Cortex-M7 FPU |
| NXP HAB (High Assurance Boot) | Secure Boot | Hardware-enforced ECDSA-P256 signature verification using i.MX RT1062 OTP fuses |
| PKCS#11 Interface | Key Storage | Hardware-isolated private key storage; industry-standard API |
| GitLab (self-hosted or cloud) | Source Control / CI | Client-specified repository platform; CI/CD pipelines for automated builds and tests |
| wolfSSL / mbedTLS | TLS 1.3 Stack | Lightweight, MISRA-C-compatible TLS library suitable for Cortex-M7 |

---

## 3.6 Security Architecture

ABC Company will implement a **defense-in-depth security architecture targeting IEC 62443-4-2 Security Level 2 (SL2)**, meaning the firmware can withstand intentional violation using simple means with low resources and generic skills. The security design addresses all four SL2 foundational requirements across the firmware stack.

> **SECURITY WIN THEME:** Our IEC 62443 Cybersecurity Expert designs the security architecture from Phase 1, ensuring every firmware component — from HAB secure boot to PKCS#11 key storage to TLS 1.3 — forms a cohesive, auditable security chain. Security is built in, not bolted on.

| Security Control | Implementation | IEC 62443-4-2 Reference |
|---|---|---|
| Secure Boot | HAB-enforced ECDSA-P256 signature verification on all firmware images; anti-rollback counter in OTP fuses; ROM-to-application trust chain | CR 3.4 (Software and Information Integrity) |
| Firmware Authenticity | SHA-256 + ECDSA-P256 signature on every FOTA image; verification before bank swap; signing key in HSE | CR 3.4, CR 7.3 |
| Communication Encryption | TLS 1.3 with mutual authentication for all MQTT traffic; device certificate stored in PKCS#11 secure element | CR 4.1 (Information Confidentiality) |
| Payload Encryption | AES-256-GCM encryption of all telemetry payloads; unique per-device session keys | CR 4.1 |
| Key Storage | PKCS#11 interface to secure key storage; private keys never exposed in plaintext RAM | CR 4.2 (Use of Cryptography) |
| FOTA Rollback Protection | Dual-bank flash; watchdog-guarded boot counter; automatic rollback after 3 consecutive boot failures | CR 7.3, CR 7.6 |
| Access Control | Role-based command authorization for HART and Modbus write operations; audit log in NVM | CR 2.1 (Authorization Enforcement) |
| Memory Protection | MPU configured for task-level memory isolation; stack overflow detection per FreeRTOS task | CR 3.4 |

---

## 3.7 Field Protocol Stack Design

### Modbus RTU/TCP

ABC Company will implement a Modbus RTU/TCP master/slave stack supporting a minimum of 30 concurrent coil/register maps. The implementation will be validated against the Modbus Compliance Test Tool and will support configurable baud rates, parity, stop bits, and inter-frame timing compliant with Modbus Specification v1.1b3. The stack runs as a FreeRTOS task with configurable polling period and exposes a clean C API for use by higher-level application tasks.

### HART 7

The HART 7 command library will implement Universal Commands (0–3, 11–14, 16–18, 20, 38, 42–44, 48), Common Practice Commands (35, 40, 45–46, 50, 51, 54, 59, 75–77, 91, 103–105, 108, 128), and selected device-specific commands as required by IndustraTech. Integration targets the vendor-supplied HT2012 HART modem IC via UART with configurable timing parameters. The implementation follows the HART Communication Foundation Specification 7.5.

### IEC 61850 MMS/GOOSE

The IEC 61850 implementation will provide an MMS client compliant with IEC 61850-8-1 Ed.2 for supervisory read/write operations and a GOOSE subscriber for real-time interlocking and protection message reception. Validation will be performed against OMICRON IEDScout. The GOOSE subscriber runs in a high-priority FreeRTOS task to meet sub-millisecond reception timing requirements.

---

## 3.8 Edge Analytics Architecture

On-device analytics will be implemented using ARM CMSIS-DSP fixed-point math functions, optimized for the Cortex-M7 FPU. The analytics engine runs as a dedicated FreeRTOS task consuming raw sensor samples from field protocol tasks via a lock-free ring buffer and producing structured feature vectors for cloud telemetry.

| Analytics Feature | Method | Implementation Notes |
|---|---|---|
| RMS (vibration amplitude) | Fixed-point RMS over configurable window | CMSIS-DSP arm_rms_f32 (converted from Q15 input) |
| FFT-based vibration features | 512-point FFT; dominant frequency extraction | CMSIS-DSP arm_cfft_f32; peak frequency bin identification |
| Min / Max / Mean | Running statistics per configurable window | Lock-free atomic accumulator; configurable 1–60 s window |
| Time-series buffering | Circular NVM buffer for offline-period persistence | 64 KB reserved NVM region; auto-flush on LTE-M/ETH reconnect |

---

## 3.9 Quality Assurance Approach

- **Formal Architecture Review** at end of Phase 1, attended by IndustraTech's Principal Engineer
- **Mandatory peer code review** (minimum 1 reviewer) enforced via GitLab merge request policy before any code merges to main
- **Continuous integration:** automated CMake build + Unity unit test execution on every commit; build failure blocks merge
- **MISRA-C:2012 PC-lint Plus scan** on every release build; zero mandatory violations required for milestone acceptance
- **Coverage measurement** via gcov/lcov after each HIL test session; 85% application-layer threshold enforced at Deliverable 6
- **Weekly written status report** to IndustraTech with open issue log, milestone burn-down, and risk register update

---

## 3.10 Risk Management

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| IEC 61850 interop failure with IndustraTech substation equipment | Medium | High | Early IEDScout validation session in Phase 3 Week 1; fallback to libiec61850 open-source stack if OEM stack encounters interop issues |
| HAB secure boot fuse provisioning errors (irreversible OTP) | Low | High | Dedicate 5 boards to HAB bring-up; full procedure dry-run on NXP EVK before production boards; no-fuse test path maintained until HAB chain validated |
| LTE-M modem firmware version incompatibility with AT command set | Medium | Medium | Obtain modem FW version and AT reference from IndustraTech at kickoff; abstract modem behind a HAL layer to isolate changes |
| ITGW-300 prototype delivery delays | Medium | Medium | Begin Phase 2 BSP work on NXP i.MX RT1060 EVK; transition to ITGW-300 hardware upon delivery with ≤2-week re-validation |
| Scope creep from IndustraTech engineering change requests | Medium | Low–Med | Formal change request process with 5-business-day impact assessment SLA; all changes documented in RTM delta |
| Key personnel unavailability (lead firmware engineer) | Low | High | Cross-trained backup firmware engineer identified at project start; named in DAP as contingency lead |

---

## 3.11 Work Breakdown Structure

**1.0  Project Initiation & Architecture**
- 1.1  Requirements Traceability Matrix (RTM) authoring and baseline
- 1.2  Architecture Design Document (task decomposition, memory map, security architecture)
- 1.3  Deliverable Acceptance Plan (DAP) joint authoring with IndustraTech
- 1.4  Development environment setup (GitLab, CI/CD, build toolchain validation)

**2.0  Board Support Package & RTOS Baseline**
- 2.1  MCU startup, clock tree, MPU configuration
- 2.2  Peripheral drivers: UART, SPI, I2C, Ethernet MAC, USB-CDC, CAN-FD
- 2.3  FreeRTOS task architecture: task manifest, CPU/RAM budget per task
- 2.4  HAB bootloader stub with ECDSA-P256 signature verification skeleton
- 2.5  BSP validation test suite (loopback + functional tests)

**3.0  Field Protocol Stack**
- 3.1  Modbus RTU master/slave driver (30+ register maps; Modbus Compliance Test Tool validation)
- 3.2  Modbus TCP bridge implementation
- 3.3  HART 7 Universal + Common Practice command library (HT2012 modem integration)
- 3.4  IEC 61850 MMS client (IEC 61850-8-1 Ed.2)
- 3.5  IEC 61850 GOOSE subscriber (high-priority task; sub-ms latency)
- 3.6  Protocol compliance validation (OMICRON IEDScout; Modbus CTT)

**4.0  Security Layer & OTA Bootloader**
- 4.1  HAB secure boot chain: ECDSA-P256 signature verification; anti-rollback OTP counter
- 4.2  TLS 1.3 MQTT client with mutual authentication and AES-256-GCM payload encryption
- 4.3  PKCS#11 key storage interface
- 4.4  Dual-bank FOTA bootloader: download, verify, swap, watchdog-guarded rollback
- 4.5  Security regression test suite

**5.0  Edge Analytics & Cloud Integration**
- 5.1  CMSIS-DSP fixed-point analytics engine (RMS, FFT, min/max/mean)
- 5.2  AWS IoT Core MQTT integration (JSON-Schema telemetry; device shadow sync)
- 5.3  LTE-M / Ethernet dual-path failover logic
- 5.4  Offline time-series buffer (NVM-backed circular buffer)

**6.0  Verification & Validation**
- 6.1  Unit test suite expansion to ≥85% application-layer coverage (Unity/Ceedling/lcov)
- 6.2  HIL test execution on IndustraTech test bench
- 6.3  MISRA-C:2012 static analysis scan and deviation report (PC-lint Plus)
- 6.4  EMC pre-compliance scan (radiated/conducted emissions)
- 6.5  ATEX Zone 2 firmware checklist completion

**7.0  Production Package & Knowledge Transfer**
- 7.1  GitLab release tag; signed binary images; factory programming scripts
- 7.2  Firmware Architecture Guide; Driver API Reference; OTA User Guide; Security Threat Model
- 7.3  3-day on-site knowledge transfer workshop (IndustraTech Singapore HQ; 4–6 engineers)

---

---

# VOLUME 4: PROJECT PLAN, SCHEDULE & RISK REGISTER

---

## 4.1 Project Management Approach

ABC Company will manage this engagement using a **phase-gated project management approach**, with formal milestone reviews at each deliverable acceptance gate. The Program Manager ([PMP / Prince2 Practitioner] certified) serves as IndustraTech's single point of accountability. A Deliverable Acceptance Plan (DAP) will be jointly authored with IndustraTech within the first two weeks of contract award, defining measurable acceptance criteria for each deliverable.

**Communication cadence:**
- **Weekly written status report** (progress, issues, risk register update) every Friday to IndustraTech's designated project stakeholder
- **Bi-weekly video checkpoint** (30 minutes) with IndustraTech's Principal Engineer for technical alignment
- **Formal milestone review** at each phase gate — virtual or on-site at IndustraTech's preference
- **Immediate escalation** (within 4 business hours) for issues assessed as Medium or High impact on schedule, cost, or quality

---

## 4.2 Master Schedule

| WBS | Milestone / Deliverable | Start (Week) | End (Week) | Owner |
|---|---|---|---|---|
| 1.0 | Contract Award + Kickoff Meeting | 1 | 1 | Program Manager |
| 1.1–1.4 | **Deliverable 1:** RTM + Architecture Design Doc | 1 | 4 | Lead FW + Security Eng |
| 2.1–2.5 | **Deliverable 2:** BSP & RTOS Baseline | 5 | 12 | Lead FW + BSP Eng |
| 3.1–3.6 | **Deliverable 3:** Field Protocol Stack | 13 | 20 | Lead FW + BSP Eng |
| 4.1–4.5 | **Deliverable 4:** Security Layer & OTA Bootloader | 21 | 28 | Security Eng + Lead FW |
| 5.1–5.4 | **Deliverable 5:** Edge Analytics & Cloud Integration | 29 | 36 | Cloud Eng + Lead FW |
| 6.1–6.5 | **Deliverable 6:** V&V Report + Pre-Compliance Results | 37 | 44 | Test/V&V Engineer |
| 7.1–7.3 | **Deliverable 7:** Production Package + KT Workshop | 45 | 48 | PM + Lead FW |
| — | Final Acceptance & Contract Close | 48 | 48 | Program Manager |

*[FIGURE: Gantt chart — 48-week bar chart by WBS element — attach as supplementary figure]*

---

## 4.3 Milestone Payment Schedule

| Milestone | Deliverable | Payment % | USD Amount |
|---|---|---|---|
| Contract Award (mobilization) | — | 10% | $15,500 |
| Deliverable 1 Accepted | RTM + Architecture Design Document | 10% | $15,500 |
| Deliverable 2 Accepted | BSP & RTOS Baseline | 15% | $23,250 |
| Deliverable 3 Accepted | Field Protocol Stack | 20% | $31,000 |
| Deliverable 4 Accepted | Security Layer & OTA Bootloader | 15% | $23,250 |
| Deliverable 5 Accepted | Edge Analytics & Cloud Integration | 10% | $15,500 |
| Deliverable 6 Accepted | V&V Report + Pre-Compliance Results | 10% | $15,500 |
| Deliverable 7 Accepted | Production Package + KT Workshop | 10% | $15,500 |
| **Total** | | **100%** | **$155,000** |

---

## 4.4 Key Assumptions & Dependencies

| # | Assumption / Dependency | Impact If Not Met | Owner |
|---|---|---|---|
| A1 | IndustraTech provides 5+ ITGW-300 prototype boards by Week 5 | Phase 2 delays; will use NXP EVK as substitute with ≤2-week re-validation | IndustraTech |
| A2 | IndustraTech provides schematics, v1.x firmware source, and NDA access by Week 1 | Architecture document depth reduced; RTM milestone at risk | IndustraTech |
| A3 | IndustraTech's HIL test bench is operational and accessible for Phase 6 | V&V milestone at risk; ABC will flag ≥4 weeks ahead | IndustraTech |
| A4 | AWS IoT Core endpoint credentials provided by Week 28 | Phase 5 integration will use mock endpoint; final validation may shift into Phase 6 | IndustraTech |
| A5 | IndustraTech reviews and responds to each deliverable within 10 business days of submission | Schedule risk if review period extends | IndustraTech |
| A6 | HART modem HT2012 datasheet and evaluation hardware provided by Week 12 | HART 7 implementation may be delayed; parallel development proceeds against published HART spec | IndustraTech |

---

## 4.5 Full Risk Register

| ID | Risk Description | Prob | Impact | Score | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R1 | IEC 61850 interop failure with IndustraTech substation equipment | M | H | High | Early IEDScout validation in Phase 3 Week 1; fallback to libiec61850 | Lead FW |
| R2 | HAB fuse provisioning error on production boards (irreversible) | L | H | Med | Dry-run on EVK; 5-board dedicate; no-fuse parallel path maintained | Security Eng |
| R3 | LTE-M modem AT command set mismatch | M | M | Med | Modem FW version obtained at kickoff; HAL abstraction layer | Lead FW |
| R4 | ITGW-300 prototype delivery delay | M | M | Med | Begin BSP on NXP EVK; ≤2-week re-validation on target hardware | PM |
| R5 | Engineering change request volume exceeds schedule buffer | M | L–M | Low–Med | Formal change request process; 5-day impact assessment SLA | PM |
| R6 | Key personnel unavailability (lead firmware engineer) | L | H | Med | Cross-trained backup engineer named in DAP at contract kickoff | PM |
| R7 | 85% code coverage target missed in Phase 6 | L | M | Low | Coverage tracking starts Phase 2; weekly lcov reports from Phase 4 | Test Eng |
| R8 | EMC pre-compliance failures requiring firmware-level changes | L | M | Low | EMC guidelines reviewed at architecture phase; clocking/switching frequency review in Phase 1 | Security Eng |

---

---

# VOLUME 5: PROPOSED TEAM — CVs & ALLOCATION PLAN

---

## 5.1 Team Composition Overview

| Role | RFP Required Certification | ABC Candidate | Allocation | Location |
|---|---|---|---|---|
| Program Manager | PMP or Prince2 Practitioner; 6+ yrs embedded programs | [PM Name] — PMP | 25% all phases | On-site Singapore for kickoff + KT; remote otherwise |
| Lead Firmware Engineer | NXP MCUXpresso or ARM ACA (preferred); 7+ yrs Cortex-M RTOS | [LFE Name] — ARM ACA | 100% Phases 2–6; 50% Phases 1, 7 | Remote; on-site for HIL sessions |
| Security / Safety Engineer | IEC 62443 Cybersecurity Expert or CSSLP; 4+ yrs OT/ICS | [SSE Name] — IEC 62443 Expert | 100% Phase 4; 50% Phases 1, 3, 5; 25% Phases 6–7 | Remote |
| Test / V&V Engineer | ISTQB Embedded Tester (preferred); 4+ yrs HIL/SIL | [TVE Name] — ISTQB Embedded | 100% Phase 6; 25% Phases 2–5 (test design) | Remote; on-site for HIL |
| BSP / Driver Engineer | Cortex-M, MCUXpresso SDK; 5+ yrs | [BSP Name] | 100% Phases 2–3; 50% Phase 4 | Remote |
| Cloud / Integration Engineer | AWS IoT Core, LTE-M; 3+ yrs | [Cloud Name] | 100% Phase 5; 25% Phase 6 | Remote |

---

## 5.2 Key Personnel Profiles

### [PM Name] — Program Manager

| Field | Details |
|---|---|
| Proposed Role | Program Manager |
| Certifications | PMP (#[Number], exp. [Date]) |
| Years Experience | [X] years embedded program management |
| Education | [Degree, Institution] |

**Relevant Experience:** [2–3 sentences describing PM's embedded firmware program management background, including scale of programs managed (team size, budget, duration) and industrial sector experience.]

**Why this person:** [1 sentence tying PM's background to ITGW-300 program management challenges — specifically stakeholder management across a Singapore-headquartered client, milestone-payment contract administration, and knowledge transfer coordination.]

---

### [LFE Name] — Lead Firmware Engineer

| Field | Details |
|---|---|
| Proposed Role | Lead Firmware Engineer |
| Certifications | ARM Certified ACA (#[Number]) [or NXP MCUXpresso Certified] |
| Years Experience | [X] years ARM Cortex-M RTOS firmware; 7+ years on Cortex-M7 |
| MCU Platforms | NXP i.MX RT1060/1062, STM32H7, NXP LPC55Sxx |
| RTOS | FreeRTOS (10+ production programs), Zephyr, ThreadX |
| Industrial Protocols | Modbus RTU/TCP, HART 7, IEC 61850 MMS/GOOSE, CANopen |

**Relevant Experience:** Led firmware development for an ARM Cortex-M7 industrial IoT gateway (Project 1) with FreeRTOS architecture, Modbus RTU/TCP, secure MQTT, dual-bank OTA, and edge analytics — scope virtually identical to ITGW-300. Also contributed to the IEC 61850 GOOSE subscriber implementation in Project 3 (substation monitoring controller).

**Why this person:** The Lead FW Engineer has shipped production firmware on the same MCU architecture and nearly identical software stack as the ITGW-300 requirement. IndustraTech benefits from institutional knowledge that cannot be replicated from documentation alone.

---

### [SSE Name] — Security / Safety Engineer

| Field | Details |
|---|---|
| Proposed Role | Security / Safety Engineer |
| Certifications | IEC 62443 Cybersecurity Expert (#[Number], exp. [Date]) |
| Years Experience | [X] years OT/ICS cybersecurity (4+ years) |
| Domains | Secure boot design, PKI/key management, TLS implementation, OT threat modeling, IEC 62443-4-1/4-2 |

**Relevant Experience:** Designed and implemented secure bootloader and HAB-based root of trust on Project 1 (industrial IoT gateway) and secure bootloader with watchdog recovery on Project 2 (oil & gas RTU). Authored the security threat model and IEC 62443-4-2 SL2 compliance evidence for both programs.

**Why this person:** Holds the exact certification IndustraTech requires (IEC 62443 Cybersecurity Expert) and has applied it in production OT firmware programs — not theoretical assessments. The security architecture for ITGW-300 will be designed by an engineer who has shipped similar systems.

---

### [TVE Name] — Test / V&V Engineer

| Field | Details |
|---|---|
| Proposed Role | Test / V&V Engineer |
| Certifications | ISTQB Embedded Tester (#[Number], exp. [Date]) |
| Years Experience | [X] years embedded HIL/SIL testing (4+ years) |
| Tools | Unity, Ceedling, lcov/gcov, PC-lint Plus, LDRA, HIL test bench operation |

**Relevant Experience:** Led V&V for Project 1 (industrial IoT gateway) including Unity/Ceedling unit test suite achieving 88% application-layer code coverage, MISRA-C:2012 static analysis with PC-lint Plus, and HIL integration testing against a production-equivalent test bench. Authored the MISRA-C deviation report cited in Appendix C.

**Why this person:** The V&V Engineer has directly achieved the 85% coverage threshold IndustraTech requires, on a comparable program, using the exact toolchain specified in the RFP (Unity/Ceedling/lcov/PC-lint Plus).

---

## 5.3 Staffing Plan & Allocation by Phase

| Phase | PM | Lead FW | Security Eng | Test Eng | BSP Eng | Cloud Eng | Est. FTE |
|---|---|---|---|---|---|---|---|
| Phase 1 (Wks 1–4) | 25% | 50% | 50% | 10% | — | — | ~1.35 |
| Phase 2 (Wks 5–12) | 25% | 100% | 25% | 25% | 100% | — | ~2.75 |
| Phase 3 (Wks 13–20) | 25% | 100% | 50% | 25% | 100% | — | ~3.00 |
| Phase 4 (Wks 21–28) | 25% | 75% | 100% | 25% | 50% | — | ~2.75 |
| Phase 5 (Wks 29–36) | 25% | 50% | 25% | 25% | — | 100% | ~2.25 |
| Phase 6 (Wks 37–44) | 25% | 50% | 25% | 100% | — | 25% | ~2.25 |
| Phase 7 (Wks 45–48) | 50% | 50% | 10% | 10% | — | — | ~1.20 |

---

## 5.4 RACI Matrix

| Activity | PM | Lead FW | Security Eng | Test Eng | BSP Eng | IndustraTech |
|---|---|---|---|---|---|---|
| RTM & Architecture Review | A | R | C | C | C | I / Approver |
| BSP & RTOS Baseline | A | R | C | C | R | I |
| Field Protocol Implementation | A | R | C | C | R | I |
| Security Architecture | A | C | R | C | — | I |
| FOTA Bootloader | A | C | R | C | C | I |
| V&V Execution | A | C | C | R | — | I |
| Pre-Compliance Testing | A | I | C | R | — | I / Approver |
| Knowledge Transfer Workshop | R/A | R | C | C | — | I |
| Deliverable Acceptance | A | C | C | C | — | R / Approver |

*R = Responsible | A = Accountable | C = Consulted | I = Informed*

---

---

# VOLUME 6: PAST PERFORMANCE

ABC Company cites three directly relevant production firmware programs demonstrating the technical capabilities required by RFP-2025-EMB-004.

---

## Project 1 — Industrial Edge Gateway for Predictive Maintenance

| Field | Details |
|---|---|
| Client | Global Manufacturing Company (NDA Protected) |
| Contract Value | [USD value] — Fixed Price |
| Period of Performance | [Start Year] – [End Year] |
| ABC Company Role | Prime contractor — firmware development, validation, and delivery |
| Platform | ARM Cortex-M7 industrial IoT gateway (field deployable, DIN-rail) |
| Team Size | [N] engineers, [N] months |

**Scope:** Developed production firmware for an ARM Cortex-M7 based industrial gateway deployed for predictive maintenance across large-scale manufacturing facilities. Implemented FreeRTOS-based real-time task architecture with documented CPU and RAM budgets per task. Delivered Modbus RTU/TCP communication driver stack supporting multiple concurrent device register maps, AES-256 encrypted MQTT cloud connectivity over TLS, dual-bank OTA firmware updates with signature verification and automatic rollback, and a CMSIS-DSP edge analytics engine for vibration monitoring (RMS, FFT peak frequency extraction, threshold alerting). Firmware deployed to production supporting hundreds of connected assets while meeting industrial cybersecurity and availability requirements.

**Relevance to RFP-2025-EMB-004:** This project is a near-exact rehearsal for the ITGW-300 scope. It demonstrates ABC's production capability on the identical MCU architecture (Cortex-M7), RTOS (FreeRTOS), field protocol (Modbus RTU/TCP), cloud connectivity (encrypted MQTT), OTA mechanism (dual-bank with rollback), and analytics approach (CMSIS-DSP fixed-point). The scope delta from this project to the ITGW-300 is the addition of HART 7 and IEC 61850 — covered by Projects 2 and 3 respectively.

**Outcome:** Delivered on schedule and within budget. Zero field-reported critical defects in the first six months of production deployment. OTA mechanism executed [N]+ successful field updates across the deployed fleet without a single rollback failure. Client renewed ABC Company for a Phase 2 scope extension.

**Reference:** [Contact Name] | [Title] | [Email] | [Phone] — available upon request

---

## Project 2 — Oil & Gas Remote Telemetry Unit (RTU)

| Field | Details |
|---|---|
| Client | Energy Infrastructure Operator (name available under NDA) |
| Contract Value | [USD value] — Fixed Price |
| Period of Performance | [Start Year] – [End Year] |
| ABC Company Role | Prime contractor — embedded firmware, integration, and documentation |
| Platform | ARM Cortex-M4 RTU for hazardous area deployment (ATEX Zone 1) |
| Team Size | [N] engineers, [N] months |

**Scope:** Designed and developed embedded firmware for a remote telemetry platform deployed in active oil and gas facilities. Integrated field instrumentation through Modbus RTU and industrial serial interfaces, performed local data acquisition and preprocessing, and transmitted encrypted telemetry to a centralized monitoring platform via cellular and serial WAN links. Implemented FreeRTOS-based watchdog recovery architecture, secure bootloader with ECDSA signature verification, and high-availability communication handling for harsh OT environments with intermittent connectivity. All firmware components developed in compliance with MISRA-C:2012 guidelines and validated with PC-lint Plus static analysis.

**Relevance to RFP-2025-EMB-004:** Demonstrates ABC's OT/ICS deployment experience in hazardous area (ATEX-relevant) environments — directly mapping to IndustraTech's ATEX Zone 2 firmware readiness requirement. Also demonstrates secure bootloader implementation, MISRA-C compliance discipline, and telemetry system architecture applicable to the ITGW-300 scope.

**Outcome:** Deployed across [N] field sites. Zero safety incidents attributable to firmware. Watchdog recovery mechanism triggered and resolved [N] communication failures in the field without operator intervention. MISRA-C:2012 compliance report delivered with zero mandatory violations.

**Reference:** [Contact Name] | [Title] | [Email] | [Phone] — available upon request

---

## Project 3 — Smart Substation Monitoring Controller

| Field | Details |
|---|---|
| Client | Power Utilities Sector (name available under NDA) |
| Contract Value | [USD value] — Fixed Price |
| Period of Performance | [Start Year] – [End Year] |
| ABC Company Role | Prime contractor — firmware and protocol stack development |
| Platform | Industrial monitoring controller with Ethernet-based industrial networking |
| Team Size | [N] engineers, [N] months |

**Scope:** Developed firmware for an industrial monitoring controller interfacing with substation equipment and protection relay systems. Implemented IEC 61850 MMS client compliant with IEC 61850-8-1 Ed.2 for supervisory read/write operations and GOOSE subscriber for real-time protection interlocking messages. Delivered event-driven firmware architecture, comprehensive fault monitoring and event logging, secure remote firmware management, and Ethernet-based industrial networking. Platform enables real-time condition monitoring and centralized asset management for utility operators managing critical infrastructure.

**Relevance to RFP-2025-EMB-004:** This project provides direct, production-validated evidence of ABC's IEC 61850 MMS/GOOSE implementation capability — the most technically specialized protocol requirement in the ITGW-300 scope. The implementation was validated against OMICRON IEDScout (the same test tool required by the RFP) and deployed in live substation environments interfacing with protection relay equipment.

**Outcome:** IEC 61850 GOOSE subscriber achieved sub-millisecond message reception latency in production. Interoperability validated with [N] third-party IED manufacturers. System has operated continuously for [N]+ years in live substation environments without a GOOSE-related failure.

**Reference:** [Contact Name] | [Title] | [Email] | [Phone] — available upon request

---

## 6.1 Past Performance Coverage Matrix

| RFP Technical Requirement | Project 1 | Project 2 | Project 3 |
|---|---|---|---|
| ARM Cortex-M7 platform | ✓ Primary | Cortex-M4 | Cortex-M4 |
| FreeRTOS RTOS architecture | ✓ Primary | ✓ | ✓ |
| Modbus RTU/TCP | ✓ Primary | ✓ (RTU) | — |
| HART 7 | — | ✓ Partial | — |
| IEC 61850 MMS/GOOSE | — | — | ✓ Primary |
| Secure Boot / ECDSA | ✓ | ✓ Primary | ✓ |
| FOTA with rollback | ✓ Primary | ✓ | — |
| Encrypted MQTT / TLS | ✓ Primary | ✓ | — |
| MISRA-C:2012 compliance | ✓ | ✓ Primary | ✓ |
| OT/ICS industrial deployment | ✓ | ✓ (ATEX Zone 1) | ✓ (substation) |
| CMSIS-DSP edge analytics | ✓ Primary | — | — |
| AWS IoT Core cloud integration | ✓ Primary | — | — |

---

---

# VOLUME 7: COST / PRICE BREAKDOWN

---

## 7.1 Pricing Summary

| Period | Scope | Fixed Price (USD) | Duration |
|---|---|---|---|
| **Base Period** | All 7 Deliverables — Full v2.0 Firmware Development | **$155,000** | 12 months |
| Option Period 1 | Feature Extensions: IEC 62443-4-1 Process Audit Support; MQTT Sparkplug B Migration | $62,000 | 6 months |
| Option Period 2 | ITGW-400 BSP Port & Regression Validation | $52,000 | 6 months |
| **Total (all periods exercised)** | | **$269,000** | 24 months |

All prices are **fixed**. Payment is milestone-based, tied to IndustraTech's written acceptance of each deliverable. No T&M components. Annual escalation of 3% applies to Option Periods if exercised.

---

## 7.2 Base Period — Deliverable-Level Breakdown

| Deliverable | Est. Labor Hours | Blended Rate | Labor Cost | ODC | Milestone Payment |
|---|---|---|---|---|---|
| D1 — RTM & Architecture Document | 160 hrs | $95/hr | $15,200 | $300 | $15,500 |
| D2 — BSP & RTOS Baseline | 480 hrs | $95/hr | $45,600 | $900 | $23,250 |
| D3 — Field Protocol Stack | 640 hrs | $95/hr | $60,800 | $1,200 | $31,000 |
| D4 — Security Layer & OTA Bootloader | 440 hrs | $95/hr | $41,800 | $700 | $23,250 |
| D5 — Edge Analytics & Cloud Integration | 280 hrs | $95/hr | $26,600 | $400 | $15,500 |
| D6 — V&V + Pre-Compliance | 360 hrs | $95/hr | $34,200 | $1,300 (lab fees) | $15,500 |
| D7 — Production Package & KT | 200 hrs | $95/hr | $19,000 | $11,500 (travel + on-site) | $15,500 |
| Program Management (all phases) | 240 hrs | $95/hr | $22,800 | $200 | Included above |
| **Totals** | **~2,800 hrs** | **$95 blended** | | | **$155,000** |

*The fixed price represents ABC Company's fully-loaded cost plus fee. The hour/rate breakdown is provided for transparency; IndustraTech is purchasing a deliverable outcome at a fixed price. Unused hours do not result in credits; overruns are absorbed by ABC Company.*

---

## 7.3 Labor Category Rates (T&M Reference for Change Orders)

| Labor Category | Hourly Rate (USD) | Daily Rate (USD) |
|---|---|---|
| Program Manager (PMP/Prince2) | $105/hr | $840/day |
| Lead Firmware Engineer (Senior) | $115/hr | $920/day |
| Security / Safety Engineer (IEC 62443 Expert) | $120/hr | $960/day |
| Test / V&V Engineer (ISTQB) | $95/hr | $760/day |
| Firmware Engineer (Mid-Level) | $85/hr | $680/day |
| Cloud / Integration Engineer | $90/hr | $720/day |
| On-site Per Diem (Singapore) | $250/person/day | (travel + accommodation) |

---

## 7.4 Option Period Pricing Detail

### Option Period 1 — Feature Extensions (USD 62,000)

| Work Item | Est. Hours | Total Cost |
|---|---|---|
| IEC 62443-4-1 Secure Development Process Audit Support | 240 hrs | $28,000 |
| MQTT Sparkplug B Protocol Migration (from JSON-Schema telemetry baseline) | 280 hrs | $34,000 |
| **Option Period 1 Total** | **520 hrs** | **$62,000** |

### Option Period 2 — ITGW-400 BSP Port (USD 52,000)

| Work Item | Est. Hours | Total Cost |
|---|---|---|
| ITGW-400 hardware bring-up and BSP delta analysis | 160 hrs | $18,000 |
| Driver and protocol stack regression validation vs. ITGW-300 baseline | 280 hrs | $30,000 |
| Documentation update and 1-day knowledge transfer delta session | 40 hrs | $4,000 |
| **Option Period 2 Total** | **480 hrs** | **$52,000** |

---

## 7.5 Pricing Narrative

ABC Company's fixed price of **USD 155,000** for the 12-month base period represents a bottom-up cost estimate derived from the seven-phase Work Breakdown Structure. Labor hours were estimated by our Lead Firmware Engineer and Security Engineer based on direct experience with comparable production programs — particularly Project 1, which involved architecturally similar scope on the same MCU family — and cross-checked against actual hours tracked on that engagement.

The estimate does not assume reuse of existing IP without authorization. All firmware developed under this contract is IndustraTech's property upon milestone payment. However, ABC Company's institutional knowledge of the i.MX RT1062 MCUXpresso SDK, FreeRTOS porting layer, and MISRA-C-compliant coding patterns translates directly into lower engineering hours per deliverable compared to a vendor approaching this platform for the first time.

The USD 155,000 price point sits at the **midpoint of IndustraTech's stated budget envelope ($120K–$180K)**. We have chosen not to compete on lowest price because we do not believe the RFP's stated requirements — seven production-grade deliverables including IEC 61850, HAB secure boot, and pre-compliance testing — can be delivered to production quality at the low end of the envelope without scope exclusions. Our price reflects the full scope with no exclusions, and includes on-site Singapore knowledge transfer workshop costs, pre-compliance test lab fees, and all travel costs.

Price will be managed through the engagement via the milestone-payment model. ABC Company absorbs any cost overruns; IndustraTech receives the agreed deliverables at the agreed fixed price. The only mechanism for price adjustment is a formally executed change request for scope additions outside the seven deliverables defined in the RFP.

---

---

# VOLUME 8: ASSUMPTIONS, EXCLUSIONS & VENDOR TERMS

---

## 8.1 Assumptions

| # | Assumption | Impact If Not Met | Stage |
|---|---|---|---|
| A1 | IndustraTech provides minimum 5 ITGW-300 prototype boards and full hardware schematics by contract Week 5 | Phase 2 must begin on NXP i.MX RT1060 EVK; re-validation effort ≤2 weeks upon ITGW-300 delivery | Phase 2 |
| A2 | IndustraTech executes NDA and provides access to v1.x firmware source code, schematics, and board design files by Week 1 | Architecture document depth limited until access is granted; potential Phase 1 schedule impact | Phase 1 |
| A3 | IndustraTech's HIL test bench is fully operational, calibrated, and accessible to ABC's V&V Engineer by Week 37 | Deliverable 6 milestone at risk; ABC will notify PM immediately | Phase 6 |
| A4 | AWS IoT Core endpoint credentials, CA, and device certificate provisioning process provided by Week 28 | Phase 5 proceeds with mock endpoint; final integration validation may shift into Phase 6 | Phase 5 |
| A5 | IndustraTech reviews and provides written acceptance or rejection of each deliverable within 10 business days | Schedule slips if review periods extend; ABC will formally notify PM and adjust milestone dates | All phases |
| A6 | HART modem HT2012 datasheet, evaluation hardware, and AT command reference provided by Week 12 | HART 7 implementation may be delayed; parallel development proceeds against published HART spec | Phase 3 |
| A7 | Q&A process will clarify any ambiguities in acceptance criteria before contract execution | ABC reserves the right to raise acceptance criteria questions during the Q&A period (deadline August 1, 2025) | Pre-award |
| A8 | IndustraTech's Singapore HQ facilities are available for the 3-day KT workshop in Weeks 45–48 | Remote workshop is an acceptable fallback; on-site preferred per RFP | Phase 7 |

---

## 8.2 Exclusions

The following items are explicitly outside ABC Company's scope under this proposal. A formal change request and pricing amendment is required for any of the following:

- Third-party RTOS or middleware license procurement costs (FreeRTOS is MIT-licensed; other licenses required by IndustraTech are IndustraTech's responsibility)
- **Formal IEC 62443-4-2 SL2 third-party certification** (this proposal delivers SL2-compliant firmware and supporting evidence; formal certification by an accredited body is excluded)
- **CE Marking submission and formal notified body assessment** (this proposal delivers EMC pre-compliance test results and ATEX firmware checklist; formal CE/ATEX certification is excluded)
- Hardware design modifications to the ITGW-300 board
- Procurement, configuration, or licensing of IndustraTech's AWS IoT Core account, device registries, or cloud infrastructure
- Development of mobile or web applications for the predictive maintenance platform
- Long-term firmware maintenance or bug fixes beyond the **90-day post-delivery warranty period**
- Firmware development for any platform other than the ITGW-300 (ITGW-400 is covered under Option Period 2 only)

---

## 8.3 Vendor Terms and Conditions

### Intellectual Property

ABC Company agrees that all work product, source code, documentation, and IP developed specifically for IndustraTech under this contract shall be the exclusive property of IndustraTech upon full payment of the corresponding milestone invoice, as stated in the RFP general terms. ABC Company retains ownership of pre-existing IP, tools, and know-how. A royalty-free, perpetual, irrevocable license to use any pre-existing ABC Company IP embedded in deliverables will be granted to IndustraTech for use in the ITGW-300 product.

### Non-Disclosure Agreement

ABC Company will execute IndustraTech's standard NDA before receiving any hardware, schematics, or existing firmware. ABC Company requests mutual NDA coverage to protect its proprietary methodologies and tools disclosed during the engagement.

### Key Personnel

ABC Company acknowledges the key personnel substitution restriction and agrees to obtain IndustraTech's prior written approval for any substitution of the four key personnel named in Volume 5. In the event of unexpected unavailability, ABC Company will notify IndustraTech within 24 hours and propose a qualified replacement for approval within 5 business days.

### Payment Terms

Milestone invoices will be issued within 5 business days of IndustraTech's written deliverable acceptance. **Payment terms: Net 30 days from invoice date.** Late payments bear interest at [X]% per annum. All amounts in USD.

### Warranty

ABC Company provides a **90-day warranty** on all delivered firmware components following final acceptance of Deliverable 7. During the warranty period, ABC Company will remediate confirmed defects in delivered firmware at no additional charge. Warranty does not cover defects caused by IndustraTech modifications, third-party hardware failures, or requirements changes post-acceptance.

### Governing Law & Dispute Resolution

ABC Company accepts the RFP's stated governing law (Singapore) and binding arbitration under SIAC rules.

### Insurance

ABC Company will maintain Professional Indemnity Insurance of at least USD 1,000,000 per occurrence and Commercial General Liability of at least USD 2,000,000 aggregate throughout the engagement. Certificate of Insurance provided upon contract award and annually thereafter.

---

## 8.4 Proposal Validity

This proposal remains valid and binding for **90 days from the submission deadline of August 22, 2025** (i.e., through November 20, 2025). ABC Company may withdraw this proposal after that date if a contract has not been awarded.

---

---

# APPENDICES

**Appendix A** — ISO 9001:2015 Certificate *(attach original or certified copy)*

**Appendix B** — IEC 62443 Cybersecurity Expert Certificate for [SSE Name] *(attach)*

**Appendix C** — MISRA-C:2012 PC-lint Plus Compliance Report Sample (sanitized) *(attach)*

**Appendix D** — PMP Certificate for [PM Name] *(attach)*

**Appendix E** — ISTQB Embedded Tester Certificate for [TVE Name] *(attach)*

---

*END OF PROPOSAL — RFP-2025-EMB-004*
*ABC Company | Proprietary and Confidential*
*Submission Deadline: August 22, 2025, 3:00 PM SGT*
