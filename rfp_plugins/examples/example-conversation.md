# Example Wizard Conversation

This is a full end-to-end example conversation using the RFP in `example-rfp.md`.
Use this to understand what the wizard experience looks and feels like.

---

**User:** Create a proposal for this RFP. [attaches example-rfp.md]

---

**Wizard:**

─────────────────────────────────────
[Stage 1 of 8 — RFP Analysis]
─────────────────────────────────────

I've reviewed RFP DHS-CIO-2026-0047. Here's what DHS is looking for:

- Migration of **52 legacy applications** to AWS GovCloud with zero downtime
- **FedRAMP High** authorization maintained throughout
- Full O&M for 12 months post-migration
- 24-month base period + 2 option periods
- Deadline: **July 15, 2026 at 2:00 PM ET**

Evaluation is weighted heavily toward Technical Approach (35%) and Past Performance (25%). Price is only 10%.

**Two things before I continue:**

1. Does your company hold **APN Advanced or Premier tier** status? (This is a hard mandatory requirement.)
2. Have you completed a **FedRAMP High migration** for a federal agency?

---

**User:** Yes, we're an AWS Premier Partner. We've done two FedRAMP High migrations — one for USAF and one for HHS.

---

**Wizard:**

─────────────────────────────────────
[Stage 2 of 8 — Bid Decision]
─────────────────────────────────────

**Recommendation: BID**

Score: 4.2 / 5.0

Top reasons:
- ✅ All mandatory qualifications met (APN Premier, FedRAMP High experience, need to confirm clearances)
- ✅ Strong technical fit — 2 directly relevant past performance citations
- ✅ Evaluation heavily weighted on technical factors where you can score well
- ⚠️ Price is competitive (only 10% weight) but we need a realistic cost model

One condition to note: all key personnel must hold active clearances. Do your proposed PM and architects have at least **Secret** clearance?

---

**User:** PM has TS/SCI. Lead architect has Secret. Rest of the team is Secret-eligible but not yet cleared.

---

**Wizard:**

Noted — I'll flag Secret-eligible staff as pending and recommend you initiate clearance processing on award. Moving to team assignment.

─────────────────────────────────────
[Stage 3 of 8 — Team Assignment]
─────────────────────────────────────

Proposed delivery team based on the RFP scope:

| Role | Clearance | Status |
|---|---|---|
| Program Manager | TS/SCI | ✅ Cleared |
| Cloud Solution Architect | Secret | ✅ Cleared |
| Migration Engineers (×3) | Secret-eligible | ⚠️ Processing |
| FedRAMP/Security Specialist | Secret | Need to confirm |
| DevOps / SRE (×2) | Secret-eligible | ⚠️ Processing |
| Training Lead | Secret | Need to confirm |

Do you have a **FedRAMP/Security Specialist** and **Training Lead** with Secret clearances available?

---

**User:** Yes, we have both. Sarah Chen is our FedRAMP lead (active Secret), and Marcus Rivera handles training (active Secret).

---

**Wizard:**

Team locked. Moving to solution design.

─────────────────────────────────────
[Stage 4 of 8 — Solution Design]
─────────────────────────────────────

[Assumption: Agile delivery with 2-week sprints — correct if you use a different methodology]
[Assumption: Client provides application documentation within 15 days of award]

Proposed approach overview:

**Three-phase migration:**
1. **Assess & Plan** (Months 1–3): Application assessment, dependency mapping, migration strategy per app (rehost / replatform / refactor / replace)
2. **Migrate & Validate** (Months 4–18): Wave-based migration (10–12 apps per wave), zero-downtime blue/green deployments, continuous FedRAMP validation
3. **Operate & Transfer** (Months 19–24): Full O&M, knowledge transfer, training for 35 DHS staff

**Win themes I've identified:**
1. *Zero-downtime delivery* — proven blue/green methodology from your USAF and HHS migrations
2. *FedRAMP expertise* — continuous authorization maintained, not bolted on at the end
3. *Knowledge transfer* — 35 DHS staff trained and self-sufficient at contract end

What **cloud-native tools** does your team primarily use for migration (AWS MGN, CloudEndure, native AWS tools, third-party)?

---

**User:** We use AWS MGN for rehost/replatform and do custom refactoring with our own runbooks. We also use AWS Security Hub and GovCloud-native tooling for FedRAMP.

---

**Wizard:**

Solution design locked. Moving to pricing.

─────────────────────────────────────
[Stage 5 of 8 — Build Pricing]
─────────────────────────────────────

Two quick questions:

1. Is this a **fixed price or T&M** bid?
2. Is your team **onshore, offshore, or mixed**?

---

**User:** Fixed price. Fully onshore team.

---

**Wizard:**

[Assumption: Blended rate ~$195/hr, fully burdened — update if your actual rates differ]
[Assumption: 3% annual escalation for option periods]

Pricing summary:

| Period | Labor | ODC | Overhead + G&A | Fee | **Total** |
|---|---|---|---|---|---|
| Base (24 mo) | $3.2M | $180K | $720K | $240K | **$4.34M** |
| Option 1 (12 mo) | $1.1M | $60K | $250K | $85K | **$1.495M** |
| Option 2 (12 mo, O&M) | $850K | $40K | $190K | $65K | **$1.145M** |
| **Total Contract** | | | | | **$6.98M** |

[RATE TBD — confirm actual blended rate and burden percentages with your finance team]

Moving to proposal writing.

─────────────────────────────────────
[Stage 6 of 8 — Writing Proposal]
─────────────────────────────────────

Writing all sections now using the proposal template and your inputs...

*(Section by section output — Executive Summary → Technical Approach → Management → Past Performance → Team → Pricing narrative)*

Progress: ✅ Executive Summary  ✅ Technical Approach  ✅ Management  ✅ Past Performance  ✅ Team  ✅ Pricing

All sections complete. Running review...

─────────────────────────────────────
[Stage 7 of 8 — Proposal Review]
─────────────────────────────────────

**Readiness Score: 8/10**

Critical findings (auto-fixed):
- ✅ D6 (Cloud Operations Runbook) was missing from deliverables mapping — added

Major findings:
- ⚠️ Past Performance Citation 2 (HHS) needs contract value and CPAR score
- ⚠️ Training section (D7) is thin — only 1 paragraph vs. 35-person requirement

Should I fix all major findings, or review each one with you?

---

**User:** Fix them all.

---

**Wizard:**

Fixed. Final polish...

─────────────────────────────────────
[Stage 8 of 8 — Polish Proposal]
─────────────────────────────────────

─────────────────────────────────────
✅ Proposal Complete — Ready for Submission
─────────────────────────────────────

**Sections:** 6 + appendices
**Total:** 9,847 words · ~39 pages (limit: 40)
**Assumptions:** 6 (4 verified, 2 flagged — confirm billing rates and clearance timelines)

**Submission checklist: 9/10**
⚠️ One item: Confirm actual burden rates with finance before submitting pricing volume.

[Full final proposal follows below]

---
*(full proposal text)*
