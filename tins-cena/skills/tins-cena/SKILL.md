---
name: tins-cena
description: Extends TINS planning with CENA challenge loops ("Are you sure about that?") — the four-movement method that took a real $2M training-program plan to a $500 first deliverable without deleting the ambition. Use whenever a user wants to challenge, stress-test, de-bloat, or cost-collapse a plan; asks "are you sure about that", "are we using the latest techniques", "reduce costs to the absolute minimum", "we seem to have bloated", "check the plans are actionable", or "what's the cheapest published comparable"; wants an existence-proof anchor, bottom-up cost re-derivation, padding audit, or actionability audit of any grounding + TINS plan sequence; or says "TINS-CENA", "challenge loop", "loop the plans", or "fold it in". Also use when a budget feels assumed rather than derived, when top-down and bottom-up estimates were never compared, or when plan amendments must propagate mechanically across a whole artifact set. Trigger even for a single challenge pass — the loops are individually valuable.
---

# TINS-CENA — Looping Challenge Planning

**TINS-CENA** = TINS sequential planning + **C**hallenge loops of **E**vidence-anchored **N**egotiation against **A**ssumptions. It wraps the standard grounding→TINS workflow (base: the `tins` skill) in adversarial challenge loops and mechanical fold-in passes. The founding case collapsed a $2,000,000 program plan to a $500 first deliverable in seven passes, preserving the original ambition as a gated follow-on.

**Core stance: the first honest plan is a measurement, not a commitment.** Its budget is data about assumptions. Each loop interrogates one assumption class until top-down and bottom-up estimates converge. "Are you sure about that?" must be answerable with *yes, with stated margin, traceable to evidence* — or the plan changes. Both outcomes win; only an unexamined number loses.

Read `references/tins-cena-grounding.md` for the full methodology with the complete case-study ledger before running a full cycle; the summary below is sufficient for single passes.

---

## The Four Movements

**M1 — Grounding.** One semantically named source-of-truth artifact (`[subject]-grounding.md`): mechanism from first principles, core models, invariants, program outline, budget tiers. Two non-negotiable disciplines: tag every unmeasured number `[PARAMETRIC]` (loops attack assumptions, never measurements), and **web-search-verify all current-state facts** (licenses, SOTA, prices) at writing time — never recall them from memory.

**M2 — TINS unfold.** Phase plans, one TINS artifact per gate span (follow the `tins` skill for structure: Description / Functionality / Technical Implementation, edge cases, definition-of-done tests). Each declares what it consumes and feeds. Grounding wins conflicts and is amended first. An index artifact holds the dependency table, gate flow, and standing rules.

**M3 — CENA loops.** Repeated adversarial passes, each with a named target from the taxonomy below. A loop = *challenge → evidence (search and/or first-principles math) → verdict → decision of record → fold-in*.

**M4 — Fold-in.** Every verdict propagates mechanically through the whole artifact set the same session (mechanics below). Superseded plan versions are archived, never mutated.

## The Challenge Taxonomy

Run these as the user prompts them, or proactively in roughly this order for a full cycle. Each targets one assumption class:

| # | Challenge | Question | Evidence sought |
|---|---|---|---|
| L1 | Baseline | "What does this cost/take?" | Decomposed estimate with ±2× uncertainty stated |
| L2 | SOTA refresh | "Latest techniques to cut cost?" | **Mandatory fresh web search** past knowledge cutoff; adopt with ablation guards |
| L3 | Existence proof | "Cheapest published comparable?" | The floor demonstration, matched on the *binding constraint* (dataset size, task class) |
| L4 | Ambition split | "Which costs serve the product vs the proof?" | Separate the provable claim from the competitive claim; **archive** the latter as a gated profile |
| L5 | Padding audit | "Why N× the anchor? We've bloated." | Decompose each multiplier into {real cost, scope choice, conservatism}; conservatism → explicit contingency; scope → gated tiers |
| L6 | Deliverable minimum | "Smallest shippable unit?" | Checkpoint-as-product: every stage boundary a release; "cheap now, full later" as one paused schedule, not two plans |
| L7 | Bottom-up ("Are you sure about that?") | "Re-derive the number from first principles on named hardware." | FLOPs/units × device throughput × market $/hr, independent of the plan; must converge with top-down |
| L8 | Plan/hardware gap | "Can the plan *as specified* run on the machine the number assumes?" | Read the stack spec against the target device; fix = a profile, often doubling as the reproduction recipe |
| L9 | Actionability audit | "Could an implementer start tomorrow?" | Walk the dependency chain to the first deliverable; every un-deferrable deferred decision is a gap; pin defaults; add the ordered work breakdown |
| L10 | Finer points | "Disk? Wall-clock? What did nobody price?" | Component arithmetic from the plan's own numbers |

L3 licenses L4 (the existence proof makes the ambition cut a re-scope, not a retreat). L7–L8 verify the end state. L9–L10 close a cycle.

## Fold-In Mechanics (what makes looping safe)

1. **Decision ledger.** Every verdict = a dated decision of record (D1…Dn) in one table, append-only; superseded decisions stay visible.
2. **Assertion-checked edits.** Apply amendments as exact-match replacements asserting exactly one occurrence, writing nothing on failure (e.g. a small Python `apply(path, pairs)` with `assert count==1` that writes only after all pairs pass). A failed assertion is drift being *caught* — fix the string, never force it.
3. **Regenerate vs. edit.** Shape changed → regenerate the document from the new grounding. Wording changed → surgical edits. Never mutate a document into a different document.
4. **Consistency sweeps.** After each fold-in: grep for stale tokens/IDs/figures across the set, verify required sections, verify index matches disk. Zero stale references is a gate.
5. **Assumption capture.** Any assumption that makes a challenged number true gets written into the plan as *enforcement* (a pipeline rule, a CI job, a gate) — an un-enforced cost claim will silently un-happen.
6. **Gate completeness.** After cuts, re-check: every escalation of spend sits behind a verification event. No money moves before evidence.

## Termination Criteria

Stop looping when all hold: top-down and bottom-up **converge** within stated margin; every spend escalation is **gated**; the deliverable is among the **cheapest lines on its own budget** (residual cost mass sits where value genuinely is); and L9 passes clean — remaining unknowns live *inside* tasks, not between them.

## Anti-Patterns (refuse these)

- **Challenge theater**: accepting the original number back with more adjectives; the tell is a verdict with no attached evidence artifact.
- **Padding relocation**: total unchanged = audit failed.
- **Scope deletion disguised as savings**: cuts must preserve the provable claim and *file* the ambition, not delete it.
- **Un-enforced assumptions** (see mechanics #5) — the slow re-inflation failure.
- **Loop without fold-in**: verdicts in conversation only; the artifact set decoheres.
- **Attacking measurements**: `[PARAMETRIC]` marks the legitimate targets; re-litigating measured results without new evidence is noise.

## Output Conventions

Semantic file naming throughout (`[subject]-grounding.md`, `[subject]-phaseN-TINS.md`, `[subject]-plan-index.md`, plus dedicated `[subject]-<topic>-strategy.md` artifacts when an engineer asks for a component deep-dive). Decisions live only in the ledger. Budgets stated with the conservative figure *and* the efficiency-adjusted figure, labeled. When a pass finishes, report: what changed, the before→after number, which assumptions became enforcement, and the updated case-study ledger row.

## Worked Reference

`references/tins-cena-grounding.md` contains the full method write-up and the Huckleberry pass-by-pass ledger ($1.5M → $650k → $70–170k → $0.6–2k committed → $500 nano → ~$100 marginal), including the reusable challenge prompts verbatim. Consult it when running a full multi-pass cycle, when the user asks how the method works, or when judging whether a proposed cut is a re-scope or a retreat.
