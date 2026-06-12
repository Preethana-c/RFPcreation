---
name: build-pricing
description: Build a cost model and pricing narrative from the solution design. Produces a labor-hour estimate by WBS element, a fully-loaded cost table, and a price-to-win analysis with narrative justification.
---

# Build Pricing

## When to use
Invoke after `/design-solution` is complete and the WBS is defined. The output feeds the pricing volume of the proposal and the pricing table template in `templates/pricing-table.xlsx`.

## What you need from the user
- WBS from `/design-solution`
- RFP period of performance and contract type (fixed price / T&M / cost-plus)
- Optionally: labor categories and bill rates, overhead and G&A rates, profit target
- Optionally: any price-to-win intelligence (competitor rates, historical awards, budget ceiling)

If rates are not provided, use placeholder values and clearly mark them `[RATE TBD]`.

## Steps

### 1. Identify the contract type and pricing constraints
- **Fixed Price**: price risk is yours; build in contingency
- **Time & Materials**: bill rates are evaluated; competitiveness matters more than total
- **Cost-Plus**: actual costs plus fee; auditable cost buildup required
- Note any page limits on the pricing volume or required forms (e.g., GSA rate sheets, SF-1411)

### 2. Build the labor estimate by WBS

For each WBS element from the solution design:

| WBS | Task | Labor Category | Hours | Rate | Labor Cost |
|---|---|---|---|---|---|
| 1.1 | | Senior Engineer | | $[TBD]/hr | |
| 1.2 | | Project Manager | | $[TBD]/hr | |
| ... | | | | | |
| **Total** | | | | | |

Rules:
- Assign the most cost-effective qualified labor category to each task
- Do not pad hours; the estimate must be defensible in a debrief
- Round hours to the nearest half-day (4 hours) per task

### 3. Apply burden rates

| Cost Element | Basis | Rate | Amount |
|---|---|---|---|
| Direct Labor | Sum of labor costs | — | |
| Fringe / Benefits | Direct Labor | [X]% | |
| Overhead | Direct Labor + Fringe | [X]% | |
| Other Direct Costs (ODC) | Travel, materials, licenses | — | |
| G&A | Total before fee | [X]% | |
| Fee / Profit | Total cost | [X]% | |
| **Total Contract Value** | | | |

Flag each rate as `[TBD]` if not provided by the user.

### 4. Option periods
If the RFP includes option periods, produce a separate cost table for each period. Apply an annual escalation factor (default 3% if not specified) to labor rates.

| Period | Labor | ODC | Overhead | G&A | Fee | Total |
|---|---|---|---|---|---|---|
| Base Year | | | | | | |
| Option 1 | | | | | | |
| Option 2 | | | | | | |
| **Total Contract** | | | | | |

### 5. Price-to-win analysis
If any competitive intelligence is available:

- Stated budget or IGCE (Independent Government Cost Estimate): `$[X]`
- Estimated competitor price: `$[X]` (source and confidence)
- Our total: `$[X]`
- Gap: `$[X]` — recommend [reduce hours in WBS 2.x / lower labor category / reduce fee]

If no intelligence is available: "No PTW data available. Price based on defensible cost buildup."

### 6. Pricing narrative (for proposal volume)
Write a 150–250 word narrative explaining:
- How the price was derived (bottom-up estimate from WBS)
- Why the price represents best value (not cheapest, but justified)
- Any cost reduction strategies used (labor mix, automation, reuse of existing assets)
- How the price will be managed through the period of performance

This narrative goes directly into the pricing volume of the proposal.

### 7. Recommended next step
"Proceed to `/write-proposal`. Pricing volume is ready; attach `templates/pricing-table.xlsx` with the values populated."

## Output format
Tables first, narrative last. Mark every placeholder value clearly as `[TBD]` or `[RATE TBD]` so reviewers know what still needs to be filled in.
