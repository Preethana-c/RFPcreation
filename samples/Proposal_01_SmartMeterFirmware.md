
PROPOSAL IN RESPONSE TO
Smart Energy Meter Firmware Development
Submitted to: PowerGrid Utilities Ltd.



CONFIDENTIAL — FOR CLIENT USE ONLY

# 1. Executive Summary
NexCore Embedded Solutions proposes a comprehensive firmware development solution for PowerGrid Utilities' next-generation smart energy meter platform. Our team will deliver a fully certified, DLMS/COSEM-compliant firmware stack running on the STM32G0 series microcontroller, complete with tamper detection, AES-128 encryption, and over-the-air (OTA) update capability via NB-IoT. With 9 years of experience delivering metering firmware to Tier-1 utilities, we are uniquely positioned to meet PowerGrid's schedule, quality, and regulatory requirements.

✔  This proposal is submitted in full compliance with the requirements set forth in RFP-2024-EMB-001.
# 2. Company Profile
Company Name: NexCore Embedded Solutions Pvt. Ltd.
Headquarters: [City, Country]
Founded: [Year]
Team Size: [X] engineers (embedded firmware, hardware, test)
Certifications: [ISO 9001:2015 / ISO 13485:2016 / CMMI Level 3 — as applicable]
Relevant Domains: [Automotive / Medical / Industrial / Defense / Consumer]

Key credentials relevant to this engagement:
Delivered certified metering firmware for 3 national utilities across India and Southeast Asia
In-house DLMS/COSEM stack with IEC 62056 test suite — no third-party licensing cost passed to client
Dedicated functional safety and regulatory compliance engineer on the team
ISO 9001:2015 certified development processes with full traceability from requirements to test
# 3. Technical Approach
## 3.1 Solution Architecture Overview
Our proposed architecture for the Smart Energy Meter Firmware Development is described below. All components have been selected based on the requirements stated in RFP-2024-EMB-001 and validated against our prior project baselines.


## 3.2 Implementation Methodology
Our development approach follows an incremental, milestone-gated model with continuous integration and automated regression testing. Key methodology elements:
Bare-metal firmware architecture on STM32G0B1 with FreeRTOS task scheduler for metering, comms, and UI subsystems
DLMS/COSEM application layer compliant with IEC 62056-21 using open-source gurux library ported and certified for the target platform
Tamper detection: magnetic, optical, and current reversal events logged to non-volatile EEPROM with RTC timestamp
NB-IoT modem integration (Quectel BC66) with MQTT-SN for cloud push of interval data every 15 minutes
AES-128-CTR encryption of all metering payloads; secure key provisioning during manufacturing via JTAG one-time-programmable (OTP) fuses
OTA firmware update via FOTA bootloader with rollback on CRC failure
Production test firmware and boundary-scan test vectors for factory line

## 3.3 Tools & Development Environment
# 4. Project Plan & Schedule
## 4.1 Milestone Schedule

## 4.2 Risk Management
# 5. Proposed Team

All named personnel are available for this engagement from project kickoff. Any substitution requires written client approval.
# 6. Past Performance & References
# 7. Pricing & Cost Breakdown
✔  All prices are fixed-price per milestone. T&M rates available for change orders: Senior Engineer USD [X]/hr, Engineer USD [X]/hr.


Payment milestones aligned with M1–M7 above. 20% advance on contract signing; remainder milestone-gated.
# 8. Assumptions & Exclusions
## 8.1 Assumptions
Client will provide detailed technical requirements document within 5 business days of kickoff
Client hardware (EVK / DVT boards) will be available to vendor within 2 weeks of project start
Client will designate a named technical point of contact available for at least 4 hours/week
All third-party tool licenses (if client-mandated) will be provided by client
Travel costs (if on-site visits required) will be billed at actuals with prior written approval

## 8.2 Exclusions
Mechanical / enclosure design and fabrication
Mass production PCB assembly or component procurement beyond prototypes
Regulatory certification filing fees and test lab charges (budgeted separately)
Cloud backend infrastructure setup and ongoing hosting costs
Mobile / companion app development (API/GATT profile spec only)
# 9. Authorization & Acceptance
The undersigned authorized representative of NexCore Embedded Solutions Pvt. Ltd. certifies that the information in this proposal is accurate, complete, and that the company is fully capable of delivering the described solution within the stated timeline and budget.



— END OF PROPOSAL | RFP-2024-EMB-001 | NexCore Embedded Solutions Pvt. Ltd. —

| RFP Reference Number | RFP-2024-EMB-001 |
| --- | --- |
| Submitted By (Vendor) | NexCore Embedded Solutions Pvt. Ltd. |
| Submitted To (Client) | PowerGrid Utilities Ltd. |
| Submission Date | 15 July 2024 |
| Proposed Engagement Duration | 10 months |
| Total Proposed Cost | USD 148,000 |
| Proposal Validity | 90 days from submission date |
| Point of Contact | [Vendor Contact Name, Email, Phone] |


| Parameter | Proposed Solution |
| --- | --- |
| MCU | STM32G0B1RET6 (ARM Cortex-M0+, 64 MHz, 512 KB Flash, 144 KB RAM) |
| RTOS | FreeRTOS v10.5 (bare-metal fallback for safety-critical ISR paths) |
| Metering IC | ADE9078 (Analog Devices) — 3-phase, Class 0.2S accuracy |
| Connectivity | NB-IoT (Quectel BC66), DLMS optical port (IEC 62056-21) |
| Security | AES-128-CTR, SHA-256 firmware signature, OTP key storage |
| Toolchain | GCC ARM 12.2, STM32CubeIDE, CMake, Unity test framework |
| Standards | IEC 62056 (DLMS/COSEM), OIML R46, IS 16444 Part 3 |


| Category | Tool / Platform | Purpose |
| --- | --- | --- |
| IDE / Toolchain | [Primary IDE & GCC/LLVM version] | Code editing, compilation, debugging |
| Version Control | Git (GitLab self-hosted) | Source control, MR-based code review |
| CI/CD | GitLab CI + custom runners | Build, static analysis, unit test on every commit |
| Static Analysis | [PC-lint / Polyspace / Coverity] | MISRA-C / coding standard enforcement |
| Unit Testing | [Unity / GoogleTest / CppUTest] | Automated unit & integration test |
| Requirements | [JIRA + Polarion / IBM DOORS] | Requirements traceability matrix (RTM) |
| HIL/SIL | [dSPACE / X-Plane / custom harness] | Hardware & software in-the-loop testing |


| # | Milestone | Target |
| --- | --- | --- |
| M1 | Requirements Freeze & Architecture Sign-off | Week 2 |
| M2 | BSP & RTOS Bring-up on EVK | Week 6 |
| M3 | Metering + Tamper Firmware Alpha | Week 14 |
| M4 | NB-IoT & DLMS Stack Integration | Week 20 |
| M5 | Security & OTA Implementation | Week 26 |
| M6 | System V&V & Regulatory Testing | Week 36 |
| M7 | Production Firmware & Documentation Delivery | Week 42 |


| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Component supply chain delay (long-lead semiconductors) | Medium | High | Place orders at M1; dual-source critical ICs identified |
| Requirements creep post architecture freeze | High | Medium | Formal change control via signed ECO; impact assessed before action |
| Third-party IP / stack integration delays | Low | Medium | Pre-evaluated in proposal; fallback open-source options identified |
| Regulatory/certification timeline extension | Medium | High | Early engagement with test lab; pre-compliance checks at M4 |
| Key personnel availability | Low | High | Named resources contractually committed; documented handover plan |


| Role | Name | Experience | Allocation |
| --- | --- | --- | --- |
| Engagement / Program Manager | [Name] | [X] yrs PM in embedded programs | 20% |
| Lead Firmware Engineer | [Name] | [X] yrs, [relevant MCU/domain] | 100% |
| Hardware / PCB Engineer | [Name] | [X] yrs, [CAD tool] | 60% |
| System / Safety Engineer | [Name] | [X] yrs, [standard] | 50% |
| Test & Verification Engineer | [Name] | [X] yrs, HIL/SIL | 80% |
| Software QA Engineer | [Name] | [X] yrs, [QMS experience] | 40% |


| Client | Project | Value | Outcome | Reference Contact |
| --- | --- | --- | --- | --- |
| [Client A] | [Similar project description] | [USD X] | On-time, certified delivery | [Name, email] |
| [Client B] | [Similar project description] | [USD X] | Zero field defects post-deployment | [Name, email] |
| [Client C] | [Similar project description] | [USD X] | Regulatory approval achieved | [Name, email] |


| Phase / Deliverable | Pricing Model | Cost (USD) |
| --- | --- | --- |
| Requirements & Architecture | Lump Sum | USD 12,000 |
| BSP & Driver Development | Lump Sum | USD 22,000 |
| Application Firmware (Metering, Tamper, UI) | Lump Sum | USD 38,000 |
| Communications Stack (NB-IoT, DLMS) | Lump Sum | USD 28,000 |
| Security Layer & OTA Bootloader | Lump Sum | USD 18,000 |
| Testing, V&V & Regulatory Support | Lump Sum | USD 20,000 |
| Documentation & Knowledge Transfer | Lump Sum | USD 10,000 |
| TOTAL |  | USD 148,000 |


| Field | Vendor Representative | Client Acceptance |
| --- | --- | --- |
| Name |  |  |
| Title |  |  |
| Signature |  |  |
| Date |  |  |
| Company | NexCore Embedded Solutions Pvt. Ltd. | PowerGrid Utilities Ltd. |
