
PROPOSAL IN RESPONSE TO
Automotive Body Control Module (BCM) Development
Submitted to: Velotek Automotive Systems



CONFIDENTIAL — FOR CLIENT USE ONLY

# 1. Executive Summary
AutoEdge Embedded Technologies proposes a full-cycle development solution for Velotek Automotive Systems' Body Control Module (BCM) targeting next-generation passenger vehicles. Our proposal covers hardware design (custom PCB on the Renesas RH850/F1L), AUTOSAR Classic firmware development, LIN/CAN network stack integration, and ISO 26262 ASIL B compliance documentation. AutoEdge has delivered 6 AUTOSAR-compliant ECUs to OEM Tier-1 suppliers in the last 5 years and maintains a dedicated automotive functional safety team.

✔  This proposal is submitted in full compliance with the requirements set forth in RFP-2024-EMB-002.
# 2. Company Profile
Company Name: AutoEdge Embedded Technologies
Headquarters: [City, Country]
Founded: [Year]
Team Size: [X] engineers (embedded firmware, hardware, test)
Certifications: [ISO 9001:2015 / ISO 13485:2016 / CMMI Level 3 — as applicable]
Relevant Domains: [Automotive / Medical / Industrial / Defense / Consumer]

Key credentials relevant to this engagement:
6 production AUTOSAR ECUs delivered across powertrain, body, and chassis domains
Certified ISO 26262 Functional Safety Engineer (TUV Rheinland) on core team
In-house dSPACE HIL lab — no subcontracting of validation
Existing MICROSAR license and toolchain — eliminates ramp-up cost for client
# 3. Technical Approach
## 3.1 Solution Architecture Overview
Our proposed architecture for the Automotive Body Control Module (BCM) Development is described below. All components have been selected based on the requirements stated in RFP-2024-EMB-002 and validated against our prior project baselines.


## 3.2 Implementation Methodology
Our development approach follows an incremental, milestone-gated model with continuous integration and automated regression testing. Key methodology elements:
AUTOSAR Classic (R22-11) layered architecture on Renesas RH850/F1L with Vector MICROSAR BSW stack
CAN FD network (ISO 11898-1) for body network communications; LIN 2.2A for low-speed actuator clusters (windows, wipers, mirrors)
BCM functions: central locking, interior/exterior lighting control, wiper/washer, power window management, ignition logic
ISO 26262 ASIL B compliance: HARA, FMEA, safety goals, software safety requirements, DFA, verification reports
Hardware: custom 4-layer PCB with Renesas RH850/F1L, 16-channel smart power switch array (BTS7008), wake-up circuits
Hardware-in-the-loop validation using dSPACE SCALEXIO HIL rig simulating vehicle network and actuator loads
EOL (end-of-line) flash programming support and diagnostic services (UDS ISO 14229, KWP2000)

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
The undersigned authorized representative of AutoEdge Embedded Technologies certifies that the information in this proposal is accurate, complete, and that the company is fully capable of delivering the described solution within the stated timeline and budget.



— END OF PROPOSAL | RFP-2024-EMB-002 | AutoEdge Embedded Technologies —

| RFP Reference Number | RFP-2024-EMB-002 |
| --- | --- |
| Submitted By (Vendor) | AutoEdge Embedded Technologies |
| Submitted To (Client) | Velotek Automotive Systems |
| Submission Date | 22 July 2024 |
| Proposed Engagement Duration | 14 months |
| Total Proposed Cost | USD 285,000 |
| Proposal Validity | 90 days from submission date |
| Point of Contact | [Vendor Contact Name, Email, Phone] |


| Parameter | Proposed Solution |
| --- | --- |
| MCU | Renesas RH850/F1L (200 MHz, 2 MB Flash, 128 KB RAM, lockstep core) |
| AUTOSAR BSW | Vector MICROSAR R22-11 (Com, NvM, Dcm, Dem, Wdg, Mcu, Port, Dio) |
| Network | CAN FD (ISO 11898-1), LIN 2.2A, ISO 14229 UDS diagnostics |
| Smart Switches | Infineon BTS7008-2EPA (8x2ch, SPI diagnostics) |
| HIL Platform | dSPACE SCALEXIO with DS6001 automotive Ethernet gateway |
| Toolchain | TASKING VX-toolset, Vector CANoe, AUTOSAR Builder, LDRA |
| Safety Standard | ISO 26262:2018 Part 6, ASIL B (hardware ASIL D decomposed) |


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
| M1 | HARA, Safety Goals & System Architecture | Week 3 |
| M2 | Hardware Design Review & PCB Fabrication | Week 8 |
| M3 | AUTOSAR BSW Configuration & BSP Bring-up | Week 14 |
| M4 | BCM Application Software — Feature Complete | Week 26 |
| M5 | HIL Validation Campaign (1st Iteration) | Week 34 |
| M6 | ISO 26262 Safety Case & Audit Support | Week 46 |
| M7 | Final V&V, EOL Support & Handover | Week 56 |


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
| HARA & System Safety Engineering | Lump Sum | USD 28,000 |
| Hardware Design & PCB Fabrication (5 prototypes) | Lump Sum | USD 45,000 |
| AUTOSAR BSW Configuration & BSP | Lump Sum | USD 52,000 |
| BCM Application Software Development | Lump Sum | USD 68,000 |
| HIL Test Development & Execution | Lump Sum | USD 42,000 |
| ISO 26262 Safety Documentation & Audit Support | Lump Sum | USD 35,000 |
| Documentation & Knowledge Transfer | Lump Sum | USD 15,000 |
| TOTAL |  | USD 285,000 |


| Field | Vendor Representative | Client Acceptance |
| --- | --- | --- |
| Name |  |  |
| Title |  |  |
| Signature |  |  |
| Date |  |  |
| Company | AutoEdge Embedded Technologies | Velotek Automotive Systems |
