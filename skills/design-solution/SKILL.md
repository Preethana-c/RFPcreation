---
name: design-solution
description: Draft the technical or service solution approach that directly answers the RFP scope of work. Produces a structured solution narrative, methodology, and work breakdown structure ready for proposal writing.
---

# Design Solution

## When to use
Invoke after team assignment is complete. The output of this skill feeds directly into `/write-proposal` as the technical approach section.

## What you need from the user
- RFP analysis (scope, deliverables, evaluation criteria)
- Optionally: company's existing methodologies, frameworks, tools, and differentiators
- Optionally: any technical constraints or required standards (NIST, ITIL, Agile, etc.)

If methodologies or differentiators are not provided, design a best-practice solution and flag placeholders where company-specific content should be inserted.

## Steps

### 1. Understand what the evaluator wants to see
Re-read the evaluation criteria from the RFP analysis. The solution design must map directly to the highest-weighted criteria. List the top 3 criteria and note what a winning response must demonstrate for each.

### 2. Define the solution approach

Write a structured solution narrative covering:

**Understanding of the Requirement**
- Restate the client's problem in your own words (demonstrates comprehension without parroting)
- Identify the root cause or underlying challenge the RFP is trying to solve
- Note any constraints or context the evaluator likely cares about

**Proposed Approach / Methodology**
- Name the methodology or framework (Agile, PMBOK, custom, etc.)
- Describe how it will be applied to this specific contract — not a generic description
- Explain the key phases: what happens in each, what the output is, who is responsible
- Call out anything that differentiates this approach from a commodity response

**Deliverables Mapping**
Produce a table mapping each RFP-required deliverable to the approach phase that produces it:

| RFP Deliverable | Approach Phase | Method | Acceptance Criteria |
|---|---|---|---|
| [Deliverable 1] | | | |
| [Deliverable 2] | | | |

**Tools and Technologies**
List specific tools, platforms, or technologies proposed and why each was selected:

| Tool / Technology | Purpose | Why Selected |
|---|---|---|
| | | |

**Quality Assurance**
- How will quality be verified for each deliverable?
- What review gates or checkpoints are built into the approach?
- Who is responsible for QA sign-off?

**Risk Management**
Identify the top 3–5 technical or delivery risks and the mitigation for each:

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| | L / M / H | L / M / H | |

### 3. Work Breakdown Structure (WBS)
Produce a two-level WBS for the contract:

```
1.0  [Phase / Work Area]
  1.1  [Task]
  1.2  [Task]
2.0  [Phase / Work Area]
  2.1  [Task]
  ...
```

Each WBS element should map to at least one RFP deliverable.

### 4. Win themes
Draft 3 win theme statements — one sentence each — that tie the solution to the evaluation criteria. Format:
> "[Company] will [do X] using [method/tool], resulting in [measurable outcome for the client], because [differentiator]."

These will be used as pull-quotes or callout boxes in the proposal.

### 5. Gaps and assumptions
List any assumptions made in the design (e.g., "Assumes client will provide system access within 5 business days of award"). Flag anything that requires clarification via the Q&A process.

### 6. Recommended next step
"Proceed to `/build-pricing` using the WBS as the basis for the cost model."

## Output format
Sections in order as defined above. Use tables and the WBS code block. Keep the approach narrative to 600–900 words — it will be expanded in `/write-proposal`.
