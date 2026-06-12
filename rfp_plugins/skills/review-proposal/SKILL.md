---
name: review-proposal
description: Compliance and quality review of a drafted proposal. Checks every RFP requirement is addressed, scores the response against evaluation criteria, and produces a red-team findings list with specific revision instructions.
---

# Review Proposal

## When to use
Invoke after `/write-proposal` produces a full draft. Can also be invoked on a partial draft to catch issues early. This is the internal "red team" equivalent.

## What you need from the user
- The full proposal draft (pasted or file path)
- The original RFP (or the analysis from `/analyze-rfp`)
- Optionally: the compliance matrix from `/write-proposal`

## Steps

### 1. Compliance pass
For every requirement in the RFP, verify the proposal contains a direct response. Use the compliance matrix if available; rebuild it if not.

| RFP Requirement | Proposal Location | Addressed? | Quality (1–5) | Finding |
|---|---|---|---|---|
| [Requirement] | [Section / Page] | Yes / No / Partial | | |

Mark **Addressed?** as:
- **Yes** — requirement is clearly and fully addressed
- **Partial** — requirement is mentioned but not fully answered
- **No** — requirement is missing

For every Partial or No: write a one-sentence finding explaining what is missing.

### 2. Evaluator scoring simulation
For each stated evaluation criterion, score the proposal as an evaluator would (1–5 or Outstanding / Good / Acceptable / Marginal / Unacceptable per the RFP's scale):

| Evaluation Criterion | Weight | Simulated Score | Rationale | Improvement |
|---|---|---|---|---|
| Technical Approach | [X]% | | | |
| Management Approach | [X]% | | | |
| Past Performance | [X]% | | | |
| Price / Cost | [X]% | | | |

For any criterion scoring below 4 (or below "Good"): provide a specific revision instruction.

### 3. Win theme check
Verify each win theme from `/design-solution` appears in the proposal:
- Is it in the executive summary? (Yes / No)
- Is it reinforced in the technical approach? (Yes / No)
- Is it supported by a past performance citation? (Yes / No)
- Is it in the team qualifications? (Yes / No)

If a win theme is missing from any of these locations, flag it.

### 4. Ghost criteria check
Ghost criteria are evaluation factors the RFP implies but does not state explicitly. Common ones:
- Transition risk (can you mobilize quickly without disrupting operations?)
- Incumbent risk (if there is an incumbent, why would the client switch?)
- Key personnel risk (what happens if a named person leaves?)
- Price realism (is the price so low it raises quality concerns?)

For each ghost criterion: is it addressed? If not, recommend where to add it.

### 5. Readability and persuasion audit
Review the proposal for:

| Issue | Location | Recommendation |
|---|---|---|
| Passive voice overuse | | Convert to active voice |
| "We will" without evidence | | Add proof point or metric |
| Jargon without definition | | Define or remove |
| Generic claim ("best-in-class") | | Replace with specific evidence |
| Missing callout / win theme | | Insert at [location] |
| Section over page limit | | Cut [N] words from [paragraph] |

### 6. Findings summary
Produce a prioritized findings list:

**Critical (must fix before submission)**
- [Finding 1] — [Location] — [Revision instruction]

**Major (should fix)**
- [Finding 1] — [Location] — [Revision instruction]

**Minor (nice to fix)**
- [Finding 1] — [Location] — [Revision instruction]

### 7. Overall readiness score
**Proposal Readiness: [X]/10**

Scoring guide:
- 9–10: Submit as-is after minor polish
- 7–8: Address Major findings, then submit
- 5–6: Address Critical and Major findings; recommend a second review pass
- < 5: Significant gaps; recommend returning to `/write-proposal`

### 8. Recommended next step
- Score ≥ 7: "Proceed to `/polish-proposal`"
- Score < 7: "Return to `/write-proposal` to address Critical findings: [list them]"

## Output format
Compliance matrix first, then scoring simulation, then the findings list, then the readiness score. Keep findings actionable — every finding must include a specific revision instruction, not just an observation.
