---
name: assign-team
description: Recommend team composition, roles, and responsibilities for an RFP response. Maps RFP requirements to internal capabilities and flags gaps that need teaming partners or subcontractors.
---

# Assign Team

## When to use
Invoke after a Bid decision has been made to proceed. Produces a RACI-style team plan covering both the proposal response team and the proposed delivery team.

## What you need from the user
- RFP analysis (from `/analyze-rfp`)
- Bid decision (from `/bid-decision`)
- Optionally: list of available staff with their roles/expertise, and known teaming partners

If staff information is not provided, produce a generic role-based recommendation and note where named staff should be filled in.

## Steps

### 1. Identify required roles from the RFP

Read the scope of work and deliverables. Identify every distinct role the contract requires:
- Leadership roles (Program Manager, Principal Investigator, etc.)
- Technical roles tied to specific deliverables
- Support roles (QA, PM, Admin)
- Any roles with stated minimum qualifications (years of experience, certifications)

### 2. Build the Proposal Response Team

This is the internal team producing the bid document, not the delivery team.

| Role | Responsibility | Owner | Hours Est. |
|---|---|---|---|
| Capture Manager | Overall bid strategy and go/no-go gate keeper | [Name / TBD] | |
| Proposal Manager | Schedule, compliance matrix, final assembly | [Name / TBD] | |
| Technical Writer | Drafts approach and solution sections | [Name / TBD] | |
| Subject Matter Expert(s) | Reviews technical accuracy, provides content | [Names / TBD] | |
| Pricing Lead | Cost model and price-to-win analysis | [Name / TBD] | |
| Contracts / Legal | Terms review, certifications, representations | [Name / TBD] | |
| Graphics / Layout | Figures, charts, final formatting | [Name / TBD] | |

Fill in names if provided; otherwise leave as [TBD] with the required skill.

### 3. Build the Proposed Delivery Team

Map each RFP-required role to internal staff or flag as a gap.

| RFP Role | Min Quals Required | Internal Candidate | Gap? |
|---|---|---|---|
| [Role from RFP] | [Quals] | [Name or TBD] | Yes / No |

Mark **Gap** as Yes if no internal candidate meets the qualifications.

### 4. Teaming recommendations
For each gap, suggest:
- Whether a teaming partner or subcontractor is needed
- The type of firm to target (small business, specialty firm, etc.)
- Any known partners from past performance that could fill this role

### 5. RACI summary
Produce a one-page RACI for the top 6–8 proposal activities:

| Activity | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| RFP analysis | | | | |
| Solution design | | | | |
| Pricing | | | | |
| Draft writing | | | | |
| Internal review | | | | |
| Red team review | | | | |
| Final assembly | | | | |
| Submission | | | | |

### 6. Proposed timeline
Given the submission deadline from the RFP analysis, produce a reverse schedule:

| Milestone | Target Date | Owner |
|---|---|---|
| Team kickoff | | Capture Manager |
| Solution design complete | | Tech Lead |
| Pricing model complete | | Pricing Lead |
| First full draft | | Proposal Manager |
| Internal review complete | | All |
| Red team review | | External reviewers |
| Final edits | | Proposal Manager |
| Submission | [RFP deadline] | Proposal Manager |

### 7. Recommended next step
"Proceed to `/design-solution` with [Technical Lead name / TBD] as the primary author."

## Output format
Use tables throughout. No narrative prose beyond the teaming recommendation paragraph.
