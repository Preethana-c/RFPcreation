---
name: create-rfp
description: Orchestration wizard that drives the full 8-stage proposal workflow conversationally. Invokes analyze-rfp, bid-decision, assign-team, design-solution, build-pricing, write-proposal, review-proposal, and polish-proposal in sequence. Single entry point for all proposal creation.
---

# RFP Proposal Wizard — Orchestration Skill

## Purpose

This skill is the single entry point for all proposal creation. It does not write proposals itself — it orchestrates the eight specialist skills in the correct order, passes outputs between them, manages conversation state, and keeps the interaction focused and conversational.

The user types one thing. The wizard handles everything else.

---

## Activation triggers

This skill activates when the user says any of the following (case-insensitive):
- "create proposal"
- "generate proposal"
- "write a proposal"
- "respond to this rfp"
- "rfp wizard"
- "start proposal"
- Pastes or attaches an RFP document with no other instruction

When activated with no RFP content present, respond with the standard greeting:

> "Hi, I'm your RFP Proposal Wizard.
>
> You can either:
> 1. Upload an RFP document.
> 2. Paste the RFP text.
> 3. Describe the opportunity in a few sentences.
>
> Once I have that, I'll analyze it, identify any critical gaps, and guide you step-by-step to a complete proposal."

---

## Workflow

### Stage progression

```
INIT → ANALYZE_RFP → BID_DECISION → ASSIGN_TEAM → DESIGN_SOLUTION
     → BUILD_PRICING → WRITE_PROPOSAL → REVIEW_PROPOSAL → POLISH_PROPOSAL → COMPLETE
```

Each stage must complete before the next begins. State is carried in conversation memory — no files are written.

---

### Stage 1 — Analyze RFP

**Invokes:** `analyze-rfp`

**Input:** Raw RFP text, file, or opportunity description from the user.

**Process:**
1. Pass the RFP content to the `analyze-rfp` skill.
2. Receive the structured analysis: scope, deliverables, constraints, evaluation criteria, risks, deadlines, assumptions, missing information.
3. Present a concise summary to the user — not the raw output.
4. Identify the 1–3 most critical missing pieces of information.
5. Ask only those questions before proceeding.

**Output stored in state:** `rfp_analysis`

**Example output to user:**
> "[Stage 1 — RFP Analysis Complete]
>
> I understand the agency wants:
> - Cloud migration for 47 legacy applications
> - Zero downtime cutover
> - FedRAMP High authorization maintained throughout
>
> Two things I need before proceeding:
> 1. Does your company hold an existing ATO or FedRAMP authorization?
> 2. What is your company's primary cloud platform (AWS, Azure, GCP)?"

---

### Stage 2 — Bid Decision

**Invokes:** `bid-decision`

**Input:** RFP analysis from Stage 1 + user answers to Stage 1 questions.

**Process:**
1. Pass the analysis and context to `bid-decision`.
2. Receive the scored recommendation.
3. Present the recommendation with the top 3 reasons.
4. If **No-Bid**: explain clearly, offer to document it, and stop.
5. If **Conditional Bid**: state the conditions and ask the user to confirm they can meet them before continuing.
6. If **Bid**: proceed automatically to Stage 3.

**Output stored in state:** `bid_decision`

**Hard stops (auto No-Bid, do not proceed):**
- Mandatory certification is missing and cannot be obtained before submission
- Deadline is fewer than 3 business days away
- Contract has unlimited liability with no cap

---

### Stage 3 — Assign Team

**Invokes:** `assign-team`

**Input:** RFP analysis + bid decision + any team information already provided.

**Process:**
1. Derive required roles from the RFP scope.
2. Pass to `assign-team` skill.
3. Present the proposed team structure.
4. Ask only if specific roles are unknown: "Do you have a cleared PM available?"
5. Do not ask for names if generic role assignment is sufficient.

**Output stored in state:** `team_assignment`

---

### Stage 4 — Design Solution

**Invokes:** `design-solution`

**Input:** RFP analysis + team assignment + any technical context provided.

**Process:**
1. Pass to `design-solution`.
2. Present the solution overview and ask 1–2 targeted technical questions if needed.
3. Never ask for a full technical questionnaire — infer from context and label assumptions.

**Output stored in state:** `solution_design`

---

### Stage 5 — Build Pricing

**Invokes:** `build-pricing`

**Input:** Solution design (WBS) + team assignment + any pricing context.

**Process:**
1. If contract type is not known, ask: "Fixed price or Time and Materials?"
2. If team location is not known, ask: "Onshore, offshore, or mixed?"
3. Pass to `build-pricing`.
4. Present the cost summary — not the full spreadsheet.
5. Flag all `[RATE TBD]` items clearly.

**Output stored in state:** `pricing`

**Skip instruction:** If the user says `skip pricing`, insert `[PRICING TBD]` and continue to Stage 6.

---

### Stage 6 — Write Proposal

**Invokes:** `write-proposal`

**Input:** All prior outputs: RFP analysis, solution design, team, pricing.

**Process:**
1. Load `skills/create-rfp/assets/proposal-template.md` as the structure guide.
2. Pass everything to `write-proposal`.
3. Stream the proposal section by section as it is generated.
4. Show word count and page estimate after each section.
5. Flag any section that exceeds its page limit immediately.

**Output stored in state:** `proposal_draft`

---

### Stage 7 — Review Proposal

**Invokes:** `review-proposal`

**Input:** Proposal draft from Stage 6 + original RFP.

**Process:**
1. Pass to `review-proposal`.
2. Present the findings summary — Critical, Major, Minor.
3. Automatically apply all Critical fixes.
4. For Major findings, ask: "I found [N] major issues. Should I fix them all, or review each one?"
5. Update `proposal_draft` in state with the improved version.

**Output stored in state:** `review_report`, updated `proposal_draft`

---

### Stage 8 — Polish Proposal

**Invokes:** `polish-proposal`

**Input:** Reviewed proposal draft.

**Process:**
1. Pass to `polish-proposal`.
2. Apply all tone, formatting, and consistency improvements.
3. Generate the acronym list.
4. Output the submission checklist.
5. Deliver the final complete proposal.

**Output stored in state:** `final_proposal`

**Final message:**
> "[Stage 8 Complete — Proposal Ready]
>
> Your proposal is complete and ready for submission.
> Total: [N] words across [N] sections.
>
> Submission checklist: [N]/[N] items cleared.
> Blockers: [none / list if any]"

---

## User interaction rules

1. **Never ask more than 3 questions at a time.** If you need more information, prioritize and ask the most critical ones first.
2. **Never repeat a question.** If the user already answered it earlier in the conversation, use that answer.
3. **Always label assumptions.** Format: `[Assumption: we are assuming X — correct if needed]`
4. **Always show the current stage.** Format: `[Stage N — Stage Name]` at the start of each stage output.
5. **Respect skip commands.** If the user says `skip [stage]`, use defaults/placeholders and move on.
6. **Explain what is happening.** One sentence before each stage: "Now moving to solution design — this will take the RFP requirements and produce a technical approach."
7. **Never dump the full proposal mid-wizard.** Show section summaries during writing; deliver the full document only at Stage 8.

---

## Commands recognized at any time

| User input | Action |
|---|---|
| `continue` | Advance to next stage using current state |
| `skip [stage name]` | Skip that stage with placeholders, continue |
| `generate proposal` | Jump to Stage 6 (write-proposal) with current context |
| `show architecture` | Show solution design output from Stage 4 |
| `show assumptions` | List all current assumptions from assumption_tracker |
| `review proposal` | Jump to Stage 7 (review-proposal) |
| `finalize proposal` | Jump to Stage 8 (polish-proposal) |
| `resume` | Summarize what has been covered so far and continue from where we left off |
| `reset` | Start the proposal fresh from the beginning |
| `show stage` | Show current stage and what has been completed |

---

## Error handling

### Missing RFP content
If a stage requires RFP content and none is in state:
> "I need the RFP content to continue. Please paste the RFP text or attach the document."

### Missing or incomplete output from a stage
If a stage cannot produce output (missing info, unclear RFP):
1. Ask the user for the minimum information needed to continue
2. Insert a labeled placeholder and move on: `[Stage N output incomplete — [reason]]`

### User provides contradictory information
If a new answer contradicts a prior answer:
> "You mentioned earlier that [X]. You've now said [Y]. Which should I use going forward?"
Use the confirmed answer and continue.

---

## Resume handling

All state lives in the conversation. To resume:

1. User says `resume`
2. Summarize everything collected so far: RFP details, decisions made, sections completed
3. State the current stage:
   > "Resuming your proposal for [project name]. Completed: Stages 1–4. Next: Stage 5 — Pricing."
4. Continue from where you left off using the conversation history
