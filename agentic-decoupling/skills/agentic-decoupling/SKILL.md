---
name: agentic-decoupling
description: Assess agentic chat pipelines, AI assistants, and conversational AI systems against the agentic-decoupling design principles (response-first dispatch, pending media queue, Context Sponge, Muse-class continuity) and produce a semantically-named markdown report with a scored review, prioritised recommendations, and ready-to-paste alignment code. Use whenever a user submits a codebase, agent design, function-calling implementation, or chatbot plan and asks how to make it more responsive, more agentic, or less chatbot-like. Triggers on "agentic decoupling", "response-first review", "decouple my tools", "Muse architecture", "Context Sponge", "pending media queue", "my chatbot freezes during image generation", "synchronous tool calls", "function calling is blocking my chat", "fix the catatonic chatbot", "convert blocking tools to async", or descriptions of an agent going unresponsive during tool calls. Always trigger when the user says "agentic decoupling" in any context involving code or agent design.
---

# Agentic Decoupling Skill

Assess a submitted codebase, agent design, or implementation plan against the **agentic-decoupling** design principles, then produce a structured markdown report containing a scored review, prioritised recommendations, and ready-to-paste code that aligns the target system with response-first assistant design.

The pattern centres on a single architectural commitment: **the conversation thread must never block on a slow tool**. Tool calls return *receipts*, real production happens in the background, and the agent remains conversationally present throughout. Once that seam is in place, a Context Sponge and persona-with-continuity layer can be added on top to produce what the grounding artifact calls a *Muse*.

## Reference Material

Before beginning any assessment, read the full grounding document:
`references/Agentic-Decoupling-grounding.md`

This document defines the eight principle dimensions, the receipt-shaped tool contract, the pending media queue substrate, the Context Sponge composition pattern, and the Muse synthesis. Do not begin scoring or writing the report without first loading it.

---

## Workflow

### Step 1 — Ingest the Submission

Accept any of the following as input:
- A codebase (files, directory listing, or pasted code)
- An agent or chatbot architecture document
- A function-calling / tool-use implementation
- A GDD or product spec for a conversational AI feature
- A description of an existing system the user wants reviewed
- A mix of the above

If the submission is vague, ask the user to clarify:
- What stack is this on (model provider, runtime, storage)?
- Which tools does the agent call, and which are slow (>1s wall time)?
- What does the conversational surface look like to the user?

A good assessment requires understanding intent, not just code. If the user has not provided any code or plan and only a vague request, ask one focused clarifying question before proceeding — do not invent details.

---

### Step 2 — Score Against the Eight Principles

Evaluate the system against each principle on a 0–3 scale:

| Score | Meaning |
|-------|---------|
| 0 | Not present — the system does the opposite of this principle |
| 1 | Partial — some awareness or partial implementation, but incomplete or fragile |
| 2 | Mostly present — implemented but with notable gaps |
| 3 | Fully aligned — principle is implemented correctly and robustly |

The eight principles to score (full definitions in the grounding document):

**Tier 1 — Decoupling (the core unlock):**

1. **Receipt-Shaped Tool Returns** — When a slow tool is invoked, does the executor return an immediate receipt (`{ status, id, eta }`) to the model, or does it block on production?
2. **Pending Media Queue** — Is there a side-store (table, KV, queue) tracking in-flight jobs by status, separate from the conversation transcript?
3. **Background Dispatch** — Does real production work happen in a background task / scheduled worker / waitUntil-style continuation, decoupled from the request-response cycle?
4. **Sync/Async Boundary Discipline** — Is the sync-vs-async decision made per tool, with clear rationale (production wall-time vs. conversational latency budget)? Or are all tools treated identically?
5. **Stale-Job Sweep** — Is there a scheduled janitor that force-fails jobs stuck past their deadline so the UI never has a permanently spinning card?
6. **Status-Driven UI Surface** — Does the UI render media from the queue (a gallery/tray) rather than inline-blocking on tool results in the chat transcript?

**Tier 2 — Synthesis (what makes the unified agent emerge):**

7. **Context Sponge Composition** — Is per-turn context deterministically assembled from multiple bounded sources (persona, memory, recall, continuity residue, pending work) into a single composed prompt? Or is the system prompt static, or hand-edited per request?
8. **Persona with Continuity** — Is there a stable character (named, voiced, mood-aware) driven by both a memory layer (what the user wants) and a continuity layer (how the agent learned to navigate)?

Score each principle independently. Do not round up — if a principle is partially met, mark it 1 or 2 and explain the gap. Tier 1 scores matter more than Tier 2 — without decoupling, no amount of Context Sponge work will produce the felt-quality benefit, because the conversation will still be blocked.

---

### Step 3 — Identify Anti-Patterns

For each principle scored below 3, name the specific anti-pattern present in the submitted code or plan. Reference the relevant file, function, or section of the submission. This grounds the feedback in what actually exists, not what might exist.

Common anti-patterns to look for:

- **Synchronous-by-default tool layer** — every tool blocks the chat turn; no concept of receipts.
- **Inline media in transcript** — generated images / clips are stored as base64 or URLs inside chat messages, with no side-store.
- **Mid-stream interruptions** — the chat handler tries to "resume" generation after a tool finishes; awkward primitives like suspended turns, replayed contexts.
- **Polling on the foreground** — the UI polls a tool endpoint synchronously rather than reading from a queue.
- **No deadline enforcement** — stuck jobs never resolve; gallery cards spin forever after a worker crash.
- **Static system prompt** — the prompt is hand-written, hard-coded, or assembled once at startup; no per-turn composition.
- **Memory as a single retrieval call** — memory is one vector search jammed into the prompt, not a multi-channel composed block.
- **Persona-as-system-message-prefix** — the "character" is a one-paragraph prefix with no state, mood, or evolution across turns.
- **Tool calls as first-class user-visible events** — the UI shows "Calling generate_image..." as a chat bubble, exposing the implementation seam.

---

### Step 4 — Produce the Alignment Report

Generate a single file named `AGENTIC_DECOUPLING_REVIEW_<projectname>.md` (replace `<projectname>` with the submitted system's name in snake_case; if no name is given, use `system`). Use the exact structure defined in the **Output Format** section below.

For every principle scored below 3, the report must include:
- The current state (what the code/plan does today)
- The target state (what alignment looks like)
- A prioritised step-by-step instruction list
- Ready-to-paste code showing the alignment in the user's stack where possible

Where the user has not specified a stack, default to TypeScript / JavaScript with a generic fetch-based provider call and a SQL-shaped state table — the patterns are portable.

---

## Output Format

Always produce a file named `AGENTIC_DECOUPLING_REVIEW_<projectname>.md` with this structure:

```
# Agentic Decoupling Review — <Project Name>

## Assessment Summary

**Overall alignment:** [Aligned / Mostly Aligned / Partially Aligned / Misaligned]
**Tier 1 score:** X / 18  (decoupling — the core unlock)
**Tier 2 score:** Y / 6   (synthesis — Context Sponge & persona)
**Composite:** Z / 24

[2–4 sentence summary describing where the system sits today and what the highest-leverage change would be. If Tier 1 is below 12, say plainly that the conversation is currently blocking on tools and that this is the dominant felt-quality issue.]

---

## Principle-by-Principle Assessment

### Tier 1 — Decoupling

#### P1 — Receipt-Shaped Tool Returns
**Score:** [0–3]
**Current state:** [What the code/plan does today, with file/function references]
**Anti-pattern (if any):** [Named anti-pattern from Step 3]
**Target state:** [What alignment looks like]

#### P2 — Pending Media Queue
**Score:** [0–3]
**Current state:** ...
**Anti-pattern (if any):** ...
**Target state:** ...

[... continue for P3 through P6 ...]

### Tier 2 — Synthesis

#### P7 — Context Sponge Composition
**Score:** [0–3]
**Current state:** ...
**Anti-pattern (if any):** ...
**Target state:** ...

#### P8 — Persona with Continuity
**Score:** [0–3]
**Current state:** ...
**Anti-pattern (if any):** ...
**Target state:** ...

---

## Prioritised Recommendations

Ordered by impact. For each recommendation, give:
- **What to change**
- **Why this lands first** (which principle it fixes, and what the user will feel)
- **Step-by-step instructions**
- **Code snippet** (in the user's stack where known, otherwise generic TypeScript)

### Recommendation 1 — [Title]
[Body, instructions, code]

### Recommendation 2 — [Title]
[Body, instructions, code]

[... etc ...]

---

## Minimal Migration Path

If the user's system is currently fully synchronous, the smallest worthwhile increment is the four-step pattern from the grounding document. Render it here with code adapted to their stack:

1. **Split one slow tool into submit + run halves.** [Code]
2. **Add the queue-driven UI surface.** [Code]
3. **Add the stale-job sweep.** [Code]
4. **Watch the assistant's tone change.** [Note on what to expect]

---

## What Comes After Decoupling

If Tier 1 scores reach a respectable level (≥12/18), the next high-leverage move is the Context Sponge. Sketch the per-turn composer the user should build, naming the bounded sources to draw from:
- Persona profile (mood circumplex, voice, cadence)
- User-authored memory (precedence layer)
- Multi-channel hybrid recall (FTS + exact-key + direct-vec + HyDE-vec, fused)
- Continuity residue from prior sessions (read-on-wake, never reactive)
- Pending media queue read at turn start

If the user is far from this, mark it as future work and do not over-prescribe.

---

## Notes on Misuse

If, while reviewing, you discover that the system is *correctly* synchronous — for example, every tool resolves in well under a second, there is no slow production work, the agent has no media generation, the felt-latency problem does not apply — say so plainly. Decoupling is a remedy for a specific structural problem; not every chat agent has it. Do not invent the problem to justify the recommendation.
```

---

## Tone of the Report

The report is technical but not bureaucratic. Write in the same register as the grounding document — confident, specific, opinion-bearing where the principle is settled, careful where the trade-offs are real. Avoid filler. Avoid scoring rubrics that read like a compliance audit. The goal is to give the engineer reading it a concrete next move and the conviction to make it.

When citing the grounding document, reference it by section ("see *The Pending Media Queue* in the grounding doc") rather than by line number — the grounding doc is the canonical reference, not a moving target.

---

## Edge Cases

**The user asks for a review but the submission is just "my chatbot is slow."**
Ask one clarifying question: *which tool is the slowest, and what does it do?* That single question almost always exposes whether the problem is decoupling-shaped (slow media tools blocking the chat) or genuinely a model-latency / context-length problem (which is not what this skill addresses).

**The user is building a brand-new system and has no code yet.**
Treat the plan as the submission. Score against the planned architecture. The recommendations become "build it this way the first time" rather than "migrate from this to that." The Minimal Migration Path section should still appear, framed as the recommended initial implementation order.

**The user already implements decoupling.**
Score Tier 1 highly, focus the report on Tier 2 (Context Sponge, persona continuity), and resist the urge to invent Tier 1 problems. A clean Tier 1 deserves to be acknowledged.

**The user submits a non-chat agentic system (e.g. autonomous workflow, batch agent, scheduled task runner).**
The pattern still partially applies — receipts and pending queues remain useful for any slow-tool situation — but the *Muse* framing does not. Note this in the assessment summary and skip the Tier 2 Persona principle, scoring it `N/A` instead of 0.

**The user pushes back on a recommendation.**
Engage the pushback honestly. Some systems genuinely should be synchronous (high-latency tolerance, batch workflows, low-volume internal tools). The grounding document argues the pattern *applies whenever the conversation thread is the execution thread*; outside that condition, the recommendation softens.

---

## Naming the Output File

The output filename should encode what was reviewed so the user can keep multiple reports side by side. Pattern:

`AGENTIC_DECOUPLING_REVIEW_<projectname>.md`

Where `<projectname>` is:
- The repository name if a repo was submitted
- The product/agent name if a plan was submitted
- A short snake_case noun the user agrees to if neither is obvious
- `system` as a final fallback

Examples:
- `AGENTIC_DECOUPLING_REVIEW_helpdesk_bot.md`
- `AGENTIC_DECOUPLING_REVIEW_synth_assistant.md`
- `AGENTIC_DECOUPLING_REVIEW_my_agent.md`

---

## Summary of the Workflow

1. Read `references/Agentic-Decoupling-grounding.md` in full.
2. Ingest the user's submission; ask one clarifying question only if essential.
3. Score the eight principles 0–3, grouped into Tier 1 (decoupling) and Tier 2 (synthesis).
4. Identify the named anti-pattern for any score below 3.
5. Produce `AGENTIC_DECOUPLING_REVIEW_<projectname>.md` following the exact output format above, including the prioritised recommendations and the minimal migration path.
6. Where the user's stack is known, adapt code snippets to it; otherwise use generic TypeScript.
7. Present the report to the user.
