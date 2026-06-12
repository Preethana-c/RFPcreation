
PROPOSAL IN RESPONSE TO
Custom UAV Flight Controller Firmware
Submitted to: SkyDrive Robotics Inc.



CONFIDENTIAL — FOR CLIENT USE ONLY

# 1. Executive Summary
AeroCore Embedded Labs proposes a high-performance, safety-critical firmware solution for SkyDrive Robotics' next-generation octocopter UAV platform. Our solution delivers a custom flight controller firmware stack on the STM32H7 running a custom real-time executive, integrating multi-sensor fusion (IMU, barometer, GPS, optical flow), a cascade PID + model predictive controller, MAVLink telemetry, and redundant actuator management with sub-1 ms control loop latency. AeroCore brings direct experience from 3 prior commercial UAV programs and full in-house hardware-in-the-loop simulation capability using X-Plane 12 and a custom HITL harness.

✔  This proposal is submitted in full compliance with the requirements set forth in RFP-2024-EMB-004.
# 2. Company Profile
Company Name: AeroCore Embedded Labs
Headquarters: [City, Country]
Founded: [Year]
Team Size: [X] engineers (embedded firmware, hardware, test)
Certifications: [ISO 9001:2015 / ISO 13485:2016 / CMMI Level 3 — as applicable]
Relevant Domains: [Automotive / Medical / Industrial / Defense / Consumer]

Key credentials relevant to this engagement:
3 prior commercial UAV flight controller programs delivered to final airworthiness stage
In-house HITL lab with X-Plane 12 and real hardware interfaces — full envelope tested before any physical flight
Proprietary EKF2 implementation benchmarked against ArduPilot on identical hardware — 12% lower CPU utilization
Full source code delivery with no third-party black-box components
# 3. Technical Approach
## 3.1 Solution Architecture Overview
Our proposed architecture for the Custom UAV Flight Controller Firmware is described below. All components have been selected based on the requirements stated in RFP-2024-EMB-004 and validated against our prior project baselines.


## 3.2 Implementation Methodology
Our development approach follows an incremental, milestone-gated model with continuous integration and automated regression testing. Key methodology elements:
Bare-metal real-time executive on STM32H743 (480 MHz) — no RTOS overhead on 500 Hz inner control loop
Sensor fusion: Extended Kalman Filter (EKF2) fusing ICM-42688-P IMU (6-axis), BMP581 barometer, u-blox M9N GPS, and PMW3901 optical flow at 1 kHz
Cascade PID attitude + rate controller with anti-windup and motor mixing matrix configurable for X8, H8, and custom frames
MAVLink v2 telemetry over UART + USB CDC; GCS compatibility with QGroundControl and Mission Planner
Actuator output: 8x DSHOT600 ESC control + 4x PWM servo outputs; hardware failsafe relay for motor kill
Redundancy: dual IMU paths with disagreement detection; watchdog-triggered safe landing mode on sensor fault
HITL simulation using X-Plane 12 via UDP physics bridge; flight envelope tested in simulation before any physical flight
Datalogging: 2 MB onboard FRAM circular log of all sensor, control, and event data at 500 Hz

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
The undersigned authorized representative of AeroCore Embedded Labs certifies that the information in this proposal is accurate, complete, and that the company is fully capable of delivering the described solution within the stated timeline and budget.



— END OF PROPOSAL | RFP-2024-EMB-004 | AeroCore Embedded Labs —

| RFP Reference Number | RFP-2024-EMB-004 |
| --- | --- |
| Submitted By (Vendor) | AeroCore Embedded Labs |
| Submitted To (Client) | SkyDrive Robotics Inc. |
| Submission Date | 10 August 2024 |
| Proposed Engagement Duration | 11 months |
| Total Proposed Cost | USD 172,000 |
| Proposal Validity | 90 days from submission date |
| Point of Contact | [Vendor Contact Name, Email, Phone] |


| Parameter | Proposed Solution |
| --- | --- |
| MCU | STM32H743ZIT6 (Cortex-M7, 480 MHz, 2 MB Flash, 1 MB SRAM, FPU+DSP) |
| IMU | TDK ICM-42688-P (6-axis, 32 kHz ODR) — dual instance for redundancy |
| Barometer | Bosch BMP581 (±0.5 Pa noise floor, I2C/SPI) |
| GNSS | u-blox NEO-M9N (GPS+GLONASS+Galileo, 25 Hz nav rate) |
| Motor Control | DSHOT600 (8ch) via DMA-driven timer, hardware failsafe relay |
| Comms | MAVLink v2, UART 921600 baud, USB CDC, S.BUS RC input |
| Toolchain | GCC ARM 13, CMake, custom HITL bridge, X-Plane 12 plugin |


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
| M1 | System Architecture & Interface Control Document | Week 2 |
| M2 | BSP Bring-up, IMU & Barometer Drivers Verified | Week 6 |
| M3 | Sensor Fusion (EKF2) Validated in SIL | Week 14 |
| M4 | PID Controller + Motor Mixing — Bench Tested | Week 20 |
| M5 | HITL Integration & Flight Envelope Verification | Week 30 |
| M6 | MAVLink Telemetry, Failsafe & Datalogging Complete | Week 36 |
| M7 | Flight Testing, Tuning & Final Documentation | Week 44 |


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
| System Architecture & ICD | Lump Sum | USD 10,000 |
| BSP & Sensor Driver Development | Lump Sum | USD 22,000 |
| Sensor Fusion (EKF2) Implementation & SIL Validation | Lump Sum | USD 35,000 |
| Flight Control Laws (PID + Motor Mixing) | Lump Sum | USD 32,000 |
| HITL Rig Setup & Flight Envelope Testing | Lump Sum | USD 28,000 |
| MAVLink, Failsafe, Datalogging, GCS Integration | Lump Sum | USD 28,000 |
| Physical Flight Trials, Tuning & Documentation | Lump Sum | USD 17,000 |
| TOTAL |  | USD 172,000 |


| Field | Vendor Representative | Client Acceptance |
| --- | --- | --- |
| Name |  |  |
| Title |  |  |
| Signature |  |  |
| Date |  |  |
| Company | AeroCore Embedded Labs | SkyDrive Robotics Inc. |
