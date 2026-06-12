# Proposal Workflow Reference

Detailed breakdown of what each stage does, what it needs, and what it produces.

---

## Stage 1 — Analyze RFP

**Skill:** `analyze-rfp`

### Inputs needed
- RFP text (required)
- Company name (optional — for fit assessment)
- Primary capability area (optional — for fit assessment)

### What analyze-rfp produces
- Issuing organization, contact, date
- Submission requirements (deadline, format, page limits)
- Scope of work and deliverables (numbered list)
- Evaluation criteria with weights
- Mandatory qualifications
- Key dates (Q&A, submission, award)
- Risks and red flags
- Quick scorecard (5 dimensions, 🟢/🟡/🔴)

### What the wizard presents to user
- 3–5 bullet summary of what the client wants
- The 2–3 most critical missing pieces of information
- One question per gap

### State fields updated
```json
{
  "rfp_analysis": {
    "issuer": "...",
    "deadline": "...",
    "scope_summary": "...",
    "deliverables": [],
    "evaluation_criteria": [],
    "mandatory_qualifications": [],
    "risks": [],
    "scorecard": {}
  }
}
```

---

## Stage 2 — Bid Decision

**Skill:** `bid-decision`

### Inputs needed
- RFP analysis (from Stage 1)
- Company capability context (from user answers in Stage 1)
- Optional: strategic priorities, current pipeline load

### What bid-decision produces
- Scored table (6 dimensions, weighted 1–5)
- Weighted total (max 5.0)
- Recommendation: Bid / No-Bid / Conditional
- Rationale (3–5 bullets)
- Hard stop flags

### What the wizard presents
- Recommendation in bold
- Top 3 reasons
- If Conditional: conditions listed, ask for confirmation

### State fields updated
```json
{
  "bid_decision": {
    "recommendation": "BID",
    "score": 3.8,
    "rationale": [],
    "conditions": [],
    "hard_stops": []
  }
}
```

---

## Stage 3 — Assign Team

**Skill:** `assign-team`

### Inputs needed
- RFP scope and deliverables
- Company team information (names, roles — optional)
- Known teaming partners (optional)

### What assign-team produces
- Proposal response team (RACI)
- Proposed delivery team (mapped to RFP roles)
- Gap analysis (missing roles)
- Teaming recommendations
- Reverse timeline to submission

### What the wizard presents
- Proposed team table (role, candidate, gap flag)
- One question if a critical role is missing: "Do you have [role] available?"

### State fields updated
```json
{
  "team_assignment": {
    "proposal_team": [],
    "delivery_team": [],
    "gaps": [],
    "teaming_needed": false,
    "timeline": []
  }
}
```

---

## Stage 4 — Design Solution

**Skill:** `design-solution`

### Inputs needed
- RFP scope, deliverables, constraints
- Evaluation criteria (to align approach)
- Company methodology/tools (from user or assumed)
- Required standards (NIST, Agile, ITIL, etc.)

### What design-solution produces
- Understanding of requirement (client's problem restated)
- Proposed approach / methodology
- Deliverables mapping table
- Tools and technologies table
- QA approach
- Risk table (top 3–5)
- WBS (2-level)
- Win themes (3 statements)
- Gaps and assumptions

### What the wizard presents
- Solution overview (3–4 sentences)
- Win themes
- WBS summary
- 1–2 clarifying questions if technical requirements are ambiguous

### State fields updated
```json
{
  "solution_design": {
    "approach_summary": "...",
    "methodology": "...",
    "wbs": [],
    "win_themes": [],
    "tech_stack": [],
    "risks": [],
    "assumptions": []
  }
}
```

---

## Stage 5 — Build Pricing

**Skill:** `build-pricing`

### Inputs needed
- WBS from Stage 4
- Contract type (FP / T&M / cost-plus)
- Team location (onshore / offshore / mixed)
- Labor categories and rates (optional — `[TBD]` if missing)
- Burden rates (overhead, G&A, fee — optional)
- Competitive intelligence (optional)

### What build-pricing produces
- Labor estimate by WBS element
- Burden rate table
- Option period table
- Price-to-win analysis (if data available)
- Pricing narrative (150–250 words)

### What the wizard presents
- Total price (or range if rates are TBD)
- Cost breakdown by labor category
- Top 2–3 pricing assumptions
- Pricing narrative for proposal use

### State fields updated
```json
{
  "pricing": {
    "contract_type": "T&M",
    "total": 1850000,
    "breakdown": [],
    "narrative": "...",
    "tbd_items": [],
    "assumptions": []
  }
}
```

---

## Stage 6 — Write Proposal

**Skill:** `write-proposal`

### Inputs needed
- All prior stage outputs
- RFP section structure and page limits
- Proposal template (from assets)
- Sample proposals (from examples folder, for tone)

### What write-proposal produces
- Compliance matrix
- All proposal sections (full draft text)
- Word count per section
- Callout box suggestions
- Figure placement suggestions

### Sections produced
1. Executive Summary
2. Technical Approach
3. Management Approach
4. Past Performance
5. Team Qualifications
6. Pricing Volume

### State fields updated
```json
{
  "proposal_draft": "...",
  "compliance_matrix": [],
  "section_word_counts": {}
}
```

---

## Stage 7 — Review Proposal

**Skill:** `review-proposal`

### Inputs needed
- Proposal draft from Stage 6
- Original RFP

### What review-proposal produces
- Compliance matrix (full)
- Evaluator scoring simulation
- Win theme coverage check
- Ghost criteria check
- Readability audit
- Findings: Critical / Major / Minor
- Overall readiness score (1–10)

### What the wizard does
- Auto-applies all Critical fixes
- Asks user about Major fixes (fix all or one at a time)
- Minor fixes are noted but not blocking

### State fields updated
```json
{
  "review_report": {
    "readiness_score": 8,
    "critical_findings": [],
    "major_findings": [],
    "minor_findings": [],
    "compliance_pass": true
  },
  "proposal_draft": "...(improved)"
}
```

---

## Stage 8 — Polish Proposal

**Skill:** `polish-proposal`

### Inputs needed
- Reviewed proposal draft
- RFP formatting requirements (font, margins, page limits)

### What polish-proposal produces
- Formatting compliance table
- Tone and voice improvements
- Acronym list
- Figure and table check
- Final word/page count table
- Submission checklist (10 items)
- Final polished proposal

### What the wizard delivers
- Complete final proposal text
- Submission checklist
- "Ready for submission" confirmation or blocker list

### State fields updated
```json
{
  "final_proposal": "...",
  "submission_checklist": [],
  "polish_complete": true
}
```
