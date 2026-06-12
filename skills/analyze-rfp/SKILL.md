---
name: analyze-rfp
description: Parse an RFP document and produce a structured analysis — requirements, deadlines, evaluation criteria, mandatory qualifications, and risks. Always run this first before any other RFP skill.
---

# Analyze RFP

## When to use
Invoke this skill when the user provides an RFP document, paste, file path, or URL and wants to understand what is being asked before deciding whether to bid.

## What you need from the user
- The RFP content (paste, file path, or attachment)
- Optionally: company name and primary capability area (so you can flag fit gaps)

If the RFP content is not yet provided, ask for it before proceeding.

## Steps

### 1. Ingest the document
Use the RFP content directly from what the user provided in this conversation — uploaded document, pasted text, or description. Do not read files from the filesystem or fetch URLs.

### 2. Extract the following sections (use exact headers below)

**Issuing Organization**
- Agency / company name
- Contact person and email
- Issuing date

**Submission Requirements**
- Due date and time (include timezone)
- Submission method (email / portal / mail)
- Page limits and formatting rules
- Required attachments and certifications

**Scope of Work**
- Primary objective in one sentence
- Detailed list of deliverables (numbered)
- Contract type (fixed price / T&M / IDIQ / other)
- Period of performance (start date, end date, option periods)

**Evaluation Criteria**
- List each criterion with its stated weight or priority
- Note whether past performance, price, or technical approach is highest-weighted

**Mandatory Qualifications**
- Certifications required (ISO, CMMI, small business set-aside, etc.)
- Minimum years of experience
- Security clearance requirements
- Geographic or teaming restrictions

**Key Dates**
- Q&A deadline
- Draft response deadline (if any)
- Final submission deadline
- Award date (if stated)

**Risks and Red Flags**
- Unrealistic timeline
- Vague or contradictory requirements
- Incumbent advantage signals
- Unusual IP or data ownership clauses
- Onerous terms (unlimited liability, audit rights, etc.)

### 3. Produce the analysis
Output the extracted information in clean markdown using the headers above. Be precise — copy exact language from the RFP for requirements and criteria rather than paraphrasing.

### 4. Summary scorecard
End with a one-page **Quick Scorecard**:

| Dimension | Finding | Flag |
|---|---|---|
| Deadline feasibility | X days to respond | 🟢 / 🟡 / 🔴 |
| Requirement clarity | Clear / Ambiguous / Contradictory | |
| Qualification fit | Met / Partial / Gap | |
| Competition signals | Open / Likely wired / Unknown | |
| Contract risk | Low / Medium / High | |

Use 🟢 (good), 🟡 (caution), 🔴 (stop) for each flag.

### 5. Recommended next step
State clearly:
- "Recommend proceeding to `/bid-decision`" — or —
- "Recommend declining — [specific reason]"

## Output format
Structured markdown. No prose preamble. Start directly with **Issuing Organization**.
