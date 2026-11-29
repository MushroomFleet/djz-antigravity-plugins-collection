---
name: zeroai-principles
description: Assess a codebase or implementation plan against the ZeroAI methodology and produce a README_ZAI.md report. Use this skill when a user submits code, a design document, a GDD, an architecture plan, or any implementation artefact and wants to evaluate or align it with ZeroAI principles. Triggers on phrases like "using ZeroAI principles", "ZeroAI assessment", "assess against ZeroAI", "check ZeroAI compliance", "align with ZeroAI", "ZeroAI audit", "zero data compliance check", "human-in-loop review", or when a user provides a codebase or plan and mentions zero data, no user data, no login, AI-as-infrastructure, or AI-with-human-in-loop development methodology. Always trigger when the user says "ZeroAI" in any context involving code or plans.
---

# ZeroAI Principles Skill

Assess a submitted codebase or implementation plan against the five ZeroAI governing principles, then produce a structured `README_ZAI.md` report containing an assessment, recommendations, and actionable implementation steps with code.

## Reference Material

Before beginning any assessment, read the full grounding document:
`references/ZeroAI-Principles-grounding.md`

This document defines the five principles, compliance checklist, and the philosophy behind each rule. Do not begin scoring or writing the report without first loading it.

---

## Workflow

### Step 1 — Ingest the Submission

Accept one or more of the following as input:
- A codebase (files, directory listing, or pasted code)
- An implementation plan or architecture document
- A GDD or feature specification
- A mix of the above

If the submission is vague or incomplete, ask the user to clarify what they're building and what tech stack is involved before proceeding. A good assessment requires understanding intent, not just code.

---

### Step 2 — Score Against the Five Principles

For each principle, assign a score of **Compliant / Partial / Non-Compliant** and write a brief finding (2–4 sentences). Use the compliance checklist from the grounding document as your scoring rubric.

| Principle | What to look for |
|---|---|
| P1 — AI is infrastructure | Are AI surfaces visible to end users? Chat boxes, "Ask AI" buttons, generative UI? |
| P2 — Fallback-first | Does every AI-dependent feature have a non-AI path? Are failures handled gracefully? |
| P3 — Operator governs AI | Can public users influence AI prompts or behaviour? Is there prompt injection surface? |
| P4 — Zero Data | Is there a login system? Server-side sessions? Is client-side data transmitted externally? Are analytics or trackers present? |
| P5 — Human in the loop | Was the implementation produced by AI under human direction, or does it mix manual patches and AI-generated code inconsistently? |

Score each principle independently. Do not round up — if a principle is partially met, mark it Partial and explain the gap.

---

### Step 3 — Write README_ZAI.md

Output a single file named `README_ZAI.md` structured exactly as follows:

```
# ZeroAI Compliance Report

## Assessment Summary
[Overall compliance rating: Compliant / Mostly Compliant / Partially Compliant / Non-Compliant]
[2–3 sentence summary of the submission's overall alignment]

---

## Principle-by-Principle Assessment

### P1 — AI is infrastructure
**Status:** [Compliant / Partial / Non-Compliant]
[Finding]

### P2 — Fallback-first
**Status:** [Compliant / Partial / Non-Compliant]
[Finding]

### P3 — Operator governs AI
**Status:** [Compliant / Partial / Non-Compliant]
[Finding]

### P4 — Zero Data
**Status:** [Compliant / Partial / Non-Compliant]
[Finding]

### P5 — Human in the loop
**Status:** [Compliant / Partial / Non-Compliant]
[Finding]

---

## Compliance Checklist

- [ ] Does every feature work if all AI calls return an error?
- [ ] Is there no AI interaction surface visible to a public user?
- [ ] Does the system require zero user account or login state?
- [ ] Does no client-side data flow to an AI or external endpoint?
- [ ] Was the implementation produced entirely by AI under human direction?
- [ ] If an AI dependency is unavoidable, is it isolated and documented?

[Tick boxes that pass. Leave open boxes that fail or are unverifiable from the submission.]

---

## Recommendations

[List each gap identified in the assessment. Order by severity: Non-Compliant issues first, then Partial.]

For each recommendation:
- State what the problem is
- State what ZeroAI-compliant behaviour looks like
- Reference the relevant principle

---

## Implementation Steps

[For each recommendation, provide concrete steps and code required to bring the submission into compliance.]

### Fix: [Short name of issue]
**Principle:** P[N]
**Effort:** [Low / Medium / High]

**Steps:**
1. [Step description]
2. ...

**Code:**
```[language]
[Concrete, working code example]
```

[Repeat for each fix]

---

## Notes

[Any caveats, assumptions made during assessment, or areas where the submission was ambiguous and human clarification is needed.]
```

---

## Output Rules

- Always produce the full `README_ZAI.md` — never truncate the report
- Code examples must be concrete and runnable, not pseudocode placeholders
- If a principle cannot be assessed from the submission alone, mark it as `Unverifiable` and explain what information would be needed
- The Implementation Steps section is the most important deliverable — it must give the user everything they need to act immediately without further research
- For Zero Data (P4) fixes, always show how to replace server-side storage or auth with `localStorage` / `IndexedDB` equivalents
- For Fallback-first (P2) fixes, always show the try/catch wrapper pattern with graceful degradation

---

## Quick Reference: ZeroAI Principle Summaries

| # | Name | Core rule |
|---|---|---|
| P1 | AI is infrastructure | AI is invisible to end users |
| P2 | Fallback-first | System works without AI |
| P3 | Operator governs AI | No public AI controls |
| P4 | Zero Data | No user data collected or transmitted |
| P5 | Human in the loop | Humans direct, AI implements |

For full principle definitions, see `references/ZeroAI-Principles-grounding.md`.
