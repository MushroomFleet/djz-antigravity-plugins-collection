<!-- Methodology grounding artifact. Case study: the Huckleberry planning cycle (2026-07-23/24), $2,000,000 → $500 (→ ~$100 marginal on owned hardware). -->
<!-- Status: v1.0. This document describes a planning METHOD, not a project; it is designed to be dropped into any program that already uses grounding artifacts + TINS sequences. -->

# TINS-CENA — Looping Challenge Grounding

**TINS-CENA** = TINS sequential planning + **C**hallenge loops of **E**vidence-anchored **N**egotiation against **A**ssumptions — the "Are you sure about that?" method. It extends the standard two-movement workflow (grounding → TINS phase plans) with a third and fourth movement: adversarial cost/assumption challenge loops, and mechanical fold-in passes that reshape the entire artifact set after each challenge. The Huckleberry case took a technically sound $2 M plan to a $500 first deliverable (≲$100 marginal on owned hardware) in seven passes **without deleting the original ambition** — it was archived as a gated follow-on profile, funded by the cheap version's success.

The core claim of the method: **the first honest plan is a measurement, not a commitment.** Its budget is data *about your assumptions*, and each challenge loop interrogates one class of assumption until top-down and bottom-up estimates converge.

---

## 1. The Four Movements

**M1 — Grounding.** One semantically named source-of-truth artifact: mechanism from first principles, core models, invariants, program outline, budget tiers. Two disciplines make later loops possible: every unmeasured number is tagged `[PARAMETRIC]` (estimates never masquerade as measurements), and current-state facts (licenses, SOTA techniques, prices) are **search-verified at writing time**, never recalled from memory — knowledge decays and the loops depend on fresh anchors.

**M2 — TINS unfold.** The grounding unfolds into sequential phase plans, one TINS artifact per gate span, each inheriting the grounding's vocabulary with a consistency-notes section declaring what it consumes and feeds. Where a TINS disagrees with the grounding, the grounding is amended first. An index artifact holds the dependency table, gate flow, and standing rules.

**M3 — CENA challenge loops.** The new movement. Repeated adversarial passes against the finished plan, each with a named target (taxonomy in §2). A loop is: *challenge → evidence gathering (search, first-principles math) → verdict → decision of record → fold-in*. The challenge is real, not theater: the answer to "are you sure about that?" must be **yes, with stated margin, traceable to evidence** — or the plan changes. Both outcomes are wins; only an unexamined number is a loss.

**M4 — Fold-in and reshape.** Every verdict is mechanically folded into the whole artifact set the same day (mechanics in §3). Documents whose *shape* changed are regenerated; documents whose *wording* changed are surgically edited with assertion-checked replacements; superseded plan versions are archived, never mutated in place.

The loop runs M3→M4 repeatedly until the termination criteria (§4) hold.

## 2. The Challenge Taxonomy (each pass targets one assumption class)

| # | Challenge | Question asked | Evidence sought | Huckleberry instance |
|---|---|---|---|---|
| L1 | **Baseline measurement** | "What does this cost / take?" | Honest decomposed estimate with ±2× uncertainty stated | $1–2 M, ~$1.5 M planning number |
| L2 | **SOTA refresh** | "Are we using the latest techniques?" | Web search for post-cutoff efficiency results; adopt with ablation guards | REPA/masking/FP8/growth → ~$650 k |
| L3 | **Existence-proof anchoring** | "What is the cheapest published comparable?" | The floor demonstration in the literature, matched on the binding constraint | MicroDiT: 37 M images (= our corpus scale) for $1,890 → ~$70–170 k |
| L4 | **Ambition-tier decomposition** | "Which costs are *product* goals wearing *proof* clothing?" | Separate the provable claim from the competitive claim; archive the latter as a gated profile | 8 B "contest the open-weight class" → 1.2 B PoC; Profile S archived, warm-started by P |
| L5 | **Padding audit** | "Why is X listed at N× the anchor? We seem to have bloated." | Decompose every multiplier into {real cost, scope choice, conservatism}; conservatism moves to contingency lines, scope choices become gated tiers | 3–10× run multiplier → $0.6–2 k committed + gated extensions |
| L6 | **Deliverable-minimum probe** | "What is the smallest shippable unit?" | Staged-schedule insight: checkpoint-as-product; each stage boundary is a release | 512² → 256² v1.0 → 128² nano; "256 now, 512 when funded" is one model with a paused schedule |
| L7 | **Bottom-up re-derivation** ("Are you sure about that?") | "Does first-principles math on named hardware reproduce the top-down number?" | FLOPs × device throughput × market $/hr, computed independently of the plan | 4×10¹⁸ FLOPs → 18–30 h on one 4090 → $15–70 compute; **converged with the top-down $500 claim, with margin** |
| L8 | **Plan/hardware gap check** | "Can the plan *as specified* run on the hardware the number assumes?" | Read the stack spec against the target machine | FSDP/FP8-cluster spec couldn't run on the 4090 → `bootstrap` profile (which *became* the reproduction recipe) |
| L9 | **Actionability audit** | "Could an implementer start tomorrow without a question the plans can't answer?" | Walk the dependency chain; every deferred decision the critical path can't defer is a gap | 5 gaps: counsel sequencing, snapshot ordering, unpinned defaults, hash-list access, missing WBS |
| L10 | **Finer-points probes** | "Disk? Wall-clock? Any resource nobody priced?" | Component-level arithmetic from the plan's own numbers | 2.5–5 TB disk budget; captioning (not training) as the wall-clock driver |

Ordering matters loosely: L1 before everything (you need a baseline to challenge); L3 before L4 (the existence proof is what licenses the ambition cut); L7–L8 last among cost passes (they verify the end state); L9–L10 close the cycle. Passes may recur — Huckleberry ran padding audits twice.

## 3. Fold-In Mechanics (what makes looping safe)

1. **Decision ledger.** Every verdict becomes a dated decision of record (D1…Dn) in one table. Decisions are appended, never edited; superseded decisions stay visible as the record of the earlier pass.
2. **Assertion-checked editing.** Surgical amendments apply as exact-match string replacements that *assert exactly one occurrence* and write nothing on failure — a mismatch aborts the whole file's batch. This converts "edit twelve documents consistently" from a hope into a mechanical operation; a failed assertion is the system catching drift, not an error to route around.
3. **Regenerate vs. edit rule.** If a document's *shape* changed (Proxy Science → Recipe Confirmation; Long Run → The Run), regenerate it fresh from the new grounding. If only *wording* changed, edit surgically. Never incrementally mutate a document into a different document.
4. **Consistency sweeps.** After every fold-in: grep-sweep for stale tokens/references (old experiment IDs, old checkpoint tags, old budget figures), verify required section structure per artifact, verify the index matches disk exactly. Zero stale references is a gate, not a goal.
5. **Archive, don't overwrite.** Each major re-scope archives the prior set. The ambition being cut is *filed* (as a gated profile in NEXT-CYCLE), which is psychologically and organizationally what makes deep cuts acceptable — nothing is lost, everything is gated on evidence.
6. **Assumption capture.** Any assumption that makes a challenged number true is written into the plan as *enforcement*, not memory: the caption-scoping that kept nano ≤$500 became a demand-driven pipeline rule; the hardware claim became a CI job. **A cost claim not enforced by the plan will silently un-happen.**

## 4. Termination Criteria (when the loop is done)

- **Convergence:** top-down budgets and bottom-up first-principles derivations agree within stated margin (two methods, one answer).
- **Gate completeness:** every escalation of spend sits behind a verification event — no point in the program where money moves before evidence.
- **Cheapest-line inversion:** the deliverable itself is among the cheapest lines on its own budget (Huckleberry's model costs less than its lawyer); remaining cost mass sits where the value genuinely is (data, legality, measurement).
- **Actionability:** L9 passes clean — remaining unknowns live *inside* tasks (discoverable by doing), not *between* them (blocking before starting).

## 5. Case Study Ledger — Huckleberry

| Pass | Challenge | Before → After |
|---|---|---|
| L1 | baseline | — → **$1.5 M** planning number |
| L2 | SOTA refresh | $1.5 M → **~$650 k** (efficiency stack, ablation-guarded) |
| L3+L4 | existence proof + ambition cut | $650 k → **$70–170 k** program, run $5–25 k (MicroDiT anchor; 8 B archived as Profile S) |
| L5 | padding audit | run $5–25 k → **$0.6–2 k committed** + gated extensions |
| L6 | deliverable minimum | 256² v1.0 (D9); **nano $150–400** as community-reproducible receipt |
| L7+L8 | bottom-up + hardware gap | $500 claim **confirmed with margin**; bootstrap profile created (D10) |
| L9+L10 | actionability + finer points | 5 gaps closed (D11 sequencing); disk 2.5–5 TB; Track A **5–8 weeks**, ≲$100 marginal |

Net: **$2,000,000 → $500** (→ ~$100 marginal on owned hardware), with the original ambition preserved as a funded-by-success follow-on and every claim traceable to an existence proof or a FLOPs calculation.

## 6. Anti-Patterns (how the method fails when faked)

1. **Challenge theater** — asking "are you sure?" and accepting the original number back with more adjectives. The tell: no evidence artifact (search result, derivation) attached to the verdict.
2. **Padding relocation** — moving conservatism from one line to another instead of into explicit, gated contingency. Total unchanged = audit failed.
3. **Scope deletion disguised as savings** — cutting the deliverable rather than the assumption. The method's cuts must preserve the provable claim (L4's test: what does the *proof* require?) and file the ambition, not delete it.
4. **Un-enforced assumptions** — a number that depends on discipline not written into the plan (see §3.6). This is the slowest failure: the budget re-inflates one un-captured assumption at a time.
5. **Loop without fold-in** — verdicts recorded in conversation but not mechanically propagated; the artifact set decoheres and the next challenge audits a document nobody is following.
6. **Challenging measurements as if they were estimates** — `[PARAMETRIC]` tagging exists precisely so loops attack assumptions, not data. Re-litigating a measured result without new evidence is noise.

## 7. Reusable Challenge Prompts

- *"Estimated cost / time to completion? Not precise."* → L1 (demand decomposition + stated uncertainty).
- *"Are we using the latest <date> techniques to reduce costs to the absolute minimum?"* → L2 (mandatory fresh search).
- *"Ensure all efforts have been taken at this stage — what is the cheapest published comparable?"* → L3.
- *"Which of these costs serve the product and which serve the proof?"* → L4.
- *"Why is X listed at N× the anchor? We seem to have bloated somehow."* → L5.
- *"What is the smallest unit we could actually ship?"* → L6.
- *"**Are you sure about that?** Show the number from first principles on named hardware."* → L7+L8.
- *"Check the plans are actionable up to <first deliverable> — what question can't they answer?"* → L9.
- *"Finer points: disk? wall-clock? what did nobody price?"* → L10.

**Summary:** ground with fresh evidence and tagged assumptions; unfold with TINS; then loop — anchor to existence proofs, split proof from product, audit the padding, shrink the deliverable, re-derive from first principles on real hardware, and audit actionability — folding every verdict into the whole set mechanically, with a decision ledger and consistency sweeps, until two independent estimates converge and no dollar moves before evidence. The plan you end with is smaller, cheaper, *and harder*, because every number in it has already survived the question.
