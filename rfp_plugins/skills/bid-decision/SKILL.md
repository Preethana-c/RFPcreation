---
name: bid-decision
description: Run a structured go/no-go decision framework against an analyzed RFP. Scores the opportunity across win probability, strategic fit, cost to bid, and risk. Outputs a clear Bid / No-Bid / Conditional recommendation.
---

# Bid Decision

## When to use
Invoke after `/analyze-rfp` has produced its analysis. The user wants a data-driven recommendation on whether to pursue the opportunity.

## What you need from the user
- The RFP analysis (from `/analyze-rfp`, or pasted directly)
- Optionally: company win themes, current pipeline load, and strategic priorities

If the analysis is not available, ask the user to run `/analyze-rfp` first or paste the key findings.

## Steps

### 1. Score each dimension (1–5 scale)

Score the opportunity on the following dimensions. Use the RFP analysis as evidence for each score.

| Dimension | Weight | Score (1–5) | Weighted Score | Evidence |
|---|---|---|---|---|
| Win probability | 25% | | | |
| Strategic fit | 20% | | | |
| Technical capability match | 20% | | | |
| Past performance alignment | 15% | | | |
| Competitive position | 10% | | | |
| Bid cost vs. contract value | 10% | | | |

**Scoring guide:**
- 5 = Strong advantage / perfect fit
- 3 = Neutral / average
- 1 = Significant gap or disadvantage

### 2. Calculate weighted total
Sum all weighted scores. Maximum possible = 5.0.

Thresholds:
- **≥ 3.5** → Bid
- **2.5 – 3.4** → Conditional (proceed with mitigation)
- **< 2.5** → No-Bid

### 3. Identify hard stops
Regardless of score, flag as **No-Bid** if any of the following are true:
- A mandatory certification or clearance is missing and cannot be obtained before submission
- The deadline is fewer than 5 business days away and a quality response cannot be produced
- The contract contains unlimited liability with no cap
- There is an incumbent with a sole-source justification in the RFP

### 4. Output the decision

**Recommendation: [BID / NO-BID / CONDITIONAL BID]**

Followed by:
- Score table (filled in)
- 3–5 bullet rationale for the recommendation
- If Conditional: list specific conditions that must be met before committing (e.g., teaming partner secured, legal review of IP clause)
- If No-Bid: one sentence explaining the primary reason, framed constructively

### 5. Recommended next step
- If Bid or Conditional: "Proceed to `/assign-team`"
- If No-Bid: "Document in pipeline tracker and revisit if requirements change"

## Output format
Start directly with **Recommendation:** in bold. No preamble.
