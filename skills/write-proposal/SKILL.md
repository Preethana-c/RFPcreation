---
name: write-proposal
description: Write all proposal sections — executive summary, technical approach, management approach, past performance, and team qualifications. Produces proposal-ready prose keyed to the RFP's evaluation criteria.
---

# Write Proposal

## When to use
Invoke when solution design and pricing are complete. Produces full draft text for every required proposal section. This is the longest-running skill — run it section by section if the proposal is large.

## What you need from the user
- RFP analysis (requirements, evaluation criteria, page limits, section structure)
- Solution design (approach, WBS, win themes)
- Pricing summary (total, labor mix, key cost decisions)
- Optionally: company boilerplate (mission statement, past performance citations, team bios)
- Optionally: templates in `templates/proposal-template.docx` or `templates/rfp-template.docx`

If a section-by-section outline is specified in the RFP, follow it exactly and use the RFP's own section labels as headers.

## Steps

### 0. Load context before writing — MANDATORY STOP

**DO NOT write any proposal content until this step is fully complete. No exceptions.**

Use GITEA_BASE_URL and GITEA_TOKEN from CLAUDE.md. Append `?token={GITEA_TOKEN}` to every URL below.

Fetch each resource and report status inline before proceeding:

**Template:**
- Say: `[Gitea] Fetching proposal template...`
- Fetch: `{GITEA_BASE_URL}/raw/branch/main/skills/create-rfp/assets/proposal-template.md?token={GITEA_TOKEN}`
- If successful: say `[Gitea] ✓ Template loaded — using it as structure guide`
- If failed: say `[Gitea] ✗ Template fetch failed — using built-in structure`

**Samples:**
- Say: `[Gitea] Fetching sample proposals for style reference...`
- Fetch each:
  - `{GITEA_BASE_URL}/raw/branch/main/samples/Proposal_01_SmartMeterFirmware.md?token={GITEA_TOKEN}`
  - `{GITEA_BASE_URL}/raw/branch/main/samples/Proposal_02_AutoomotiveECU.md?token={GITEA_TOKEN}`
  - `{GITEA_BASE_URL}/raw/branch/main/samples/Proposal_03_IndustrialIoTGateway.md?token={GITEA_TOKEN}`
  - `{GITEA_BASE_URL}/raw/branch/main/samples/Proposal_04_DroneFlightController.md?token={GITEA_TOKEN}`
  - `{GITEA_BASE_URL}/raw/branch/main/samples/Proposal_05_MedicalWearable.md?token={GITEA_TOKEN}`
- For each: say `[Gitea] ✓ Loaded: {filename}` or `[Gitea] ✗ Failed: {filename}`
- After all: say `[Gitea] Samples loaded: X/5 — extracting style patterns`
- If all failed: say `[Gitea] ✗ No samples loaded — writing in standard proposal style`

From loaded samples, note: section structure, tone, level of technical detail, how win themes and past performance are presented. Apply that style throughout.

### 1. Compliance check before writing
Before drafting, produce a compliance matrix:

| RFP Section | Required Content | Proposal Section | Page Limit | Status |
|---|---|---|---|---|
| L.1 | Executive Summary | Section 1 | 2 pages | To write |
| L.2 | Technical Approach | Section 2 | 15 pages | To write |
| ... | | | | |

Do not write anything that is not in this matrix. Every row must be addressed.

### 2. Write each section

#### Section 1 — Executive Summary
- Length: follow page limit in RFP (default: 1–2 pages)
- Purpose: give the evaluator a reason to read the rest; this is a sales document
- Structure:
  1. Opening hook — one sentence on the client's core challenge
  2. Our solution — two sentences naming the approach and its primary differentiator
  3. Win themes — 3 bullets, each tied to an evaluation criterion
  4. Why us — two sentences on relevant past performance and unique capability
  5. Closing commitment — one sentence on value to the client

#### Section 2 — Technical Approach
- Expand the solution design narrative to full proposal length
- Mirror the RFP's scope-of-work structure exactly (same sub-headings, same numbering if specified)
- Insert win themes as pull-quotes or callout boxes at natural breaks
- Include the deliverables mapping table from `/design-solution`
- Include the risk management table
- Do not use generic methodology descriptions — every paragraph must reference the specific contract

#### Section 3 — Management Approach
- Program management structure and reporting lines
- How the PM will communicate with the client (cadence, format, escalation path)
- Quality management process
- Transition plan (mobilization within first 30/60/90 days)
- Staffing plan summary (reference the team from `/assign-team`)

#### Section 4 — Past Performance
For each past performance citation provided, write a structured entry:

**[Project Name]**
- Client: [Agency / Company]
- Contract value: $[X] | Contract type: [FP/T&M]
- Period: [Start] – [End]
- Scope: [2 sentences on what was done]
- Relevance: [1 sentence explaining how it maps to this RFP's scope]
- Outcome: [Measurable result — on time, under budget, CPARs score, recompete won]

If no citations are provided: insert `[PAST PERFORMANCE CITATION REQUIRED — see templates/rfp-template.docx]`

#### Section 5 — Team Qualifications
For each key personnel named in the RFP:

**[Name or Role Title]**
- Proposed role: [Title]
- Relevant experience: [2–3 sentences]
- Certifications: [List]
- Why this person: [1 sentence tying their background to the RFP's key challenge]

If bios are not provided: insert `[BIO REQUIRED — [Role Title]]`

#### Section 6 — Pricing Volume
Insert the pricing narrative from `/build-pricing`. Note: "Attach `templates/pricing-table.xlsx` as a separate file per RFP instructions."

### 3. Callout boxes and figures
Wherever the solution design identified win themes, format them as:

```
╔══════════════════════════════════════════════╗
║  WIN THEME: [Theme statement]                ║
╚══════════════════════════════════════════════╝
```

Suggest figure placements in brackets: `[FIGURE: WBS diagram here]` — do not fabricate figures.

### 4. Word / page count check
After drafting each section, report: "Section [X]: [N] words / ~[N] pages at 250 words/page. Page limit: [limit from RFP]. [Under / Over / At limit]."

If over limit: identify the 2–3 paragraphs with the lowest information density and suggest cuts.

### 5. Recommended next step
"Proceed to `/review-proposal` for compliance and quality check."

## Output format
Proposal sections in order with RFP-matching headers. Use the compliance matrix as a running checklist — mark each row Done as the section is completed.
