---
name: production-chain
description: Record and replay a project's proven end-to-end production pipeline as a per-project PRODUCTION.md — the ordered skill chain, or chains, that turn an idea into a finished deliverable, written for machines and readable by humans. Use UPDATE mode when the user says "update the production.md chain", asks to record, document, revise or confirm the skill chain, or has just proven a pipeline end to end and wants it captured. Use COMPLETE mode when the user says "complete the production.md chain", "run the production chain", or asks to advance the current production. Trigger whenever a PRODUCTION.md exists, whenever the user refers to the production chain, the skill chain, the pipeline order, what runs next, or how this project makes one of these — and whenever a project has many skills that operate in a sequence nobody has written down. Records only what has actually run; never invents a plausible pipeline.
---

# Production Chain

A per-project skill for capturing **how this project makes the thing it makes**, once, and replaying
it faithfully. The procedure lives in a single `PRODUCTION.md` at the project root.

Where `deploy-chain` records how a project *ships*, this records how it *produces* — the ordered
run of skills, commands, external tools and human judgement that takes an idea to a deliverable.

## Why this exists

A mature project accumulates a dozen skills that only work in one order, and that order ends up
written down in a dozen places — a little in each skill's own "Chaining" section, some in a
checkpoint, most of it in the operator's head.

**Those copies drift, and they drift silently, because nothing executes a diagram.** In the project
this skill was written from, six skills each carried their own statement of "the full chain" and
**all six disagreed**: three omitted the art-production arm, two omitted the prose stage, and only
one of them mentioned the two stages that every single rendered clip passed through. Every copy was
written accurately, on the day, by someone who knew the pipeline.

`PRODUCTION.md` is the one record that is allowed to be authoritative. A skill's own chaining note
becomes what it should always have been: a hint about its neighbours, not a map.

---

## Two modes

Decide from what the user said:

- **UPDATE** — write or revise `PRODUCTION.md`. Covers **create** (no file yet) and **amend** (the
  chain changed). You write the file; you run nothing.
- **COMPLETE** — advance the production by following the recorded chain, stopping at the first
  human gate, paid step, or error.

If `PRODUCTION.md` is missing and the user asks to *complete*, say so and offer to UPDATE. If it
exists and the user asks to *update*, **show what would change and confirm before writing** — this
file is a contract and overwriting it silently is how it stops being trusted.

---

## The shape of a chain

A project has **one primary chain** and, optionally, **named side-chains that fan in**.

```
PRIMARY   idea → … → … → … → ┐
                              ├→ convergence step → … → deliverable
SIDE  a   … → … ──────────────┤
SIDE  b   … → … ──────────────┘
```

A side-chain declares the step it **rejoins** at. That is the whole of the relationship, and it is
worth being explicit about because **the convergence is the part that actually breaks**: a
side-chain that is one step behind produces a deliverable that assembles cleanly and is quietly
missing something.

Side-chains are for work that is genuinely independent — furniture, titles, incidental assets,
anything produced by its own loop and consumed by the same assembly step. If a "side-chain" can only
run after the primary reaches a certain point, it is not a side-chain; it is a branch of the primary
and belongs inline.

---

## UPDATE mode

Goal: a faithful, replayable `PRODUCTION.md` describing **what actually ran**.

1. **Reconstruct from evidence, in this order of authority.**

   | Source | Supplies | Trust |
   |---|---|---|
   | **artifacts on disk** | what ran, in what order, and what it produced | **highest** — a file is a fact |
   | **this session / git** | the concrete commands, and why | high |
   | the existing `PRODUCTION.md` | what is still true | the record of intent |
   | `CONTINUANCE.md` if present | where the project stands | context only |
   | **each skill's own "Chaining" note** | the *intended* order | **lowest — these drift, see above** |

   Walk the output directories and let them tell you the order. A skill whose outputs nothing
   consumes is either a side-chain or not in the chain at all — find out which before recording it.

2. **Write one step per unit of work**, using `references/step-kinds.md`. Give every step a
   `done-when` probe. See below — this is the load-bearing field.

3. **Record human judgement as steps, not as footnotes.** A production is mostly people looking at
   things. A chain that hides that is a chain that will be replayed wrong.

4. **Never invent a step.** If the session did not run it and no artifact shows it ran, it does not
   go in — record what worked, the way the project's own proven skills were written. Where something
   is genuinely unknown, write it as an open question in `## Notes` rather than as a step.

5. **Write `PRODUCTION.md` at the project root** per `references/production-template.md`, then
   **show the user the chain and confirm.**

---

## COMPLETE mode

Goal: work out where the production stands, advance it, stop where a person is needed.

1. **Read `PRODUCTION.md`.** It is the source of truth. If it and your memory disagree, **the file
   wins**. Missing → stop and offer UPDATE.

2. **Preflight before touching anything.** Check every tool the file declares — CLI present,
   authenticated, host reachable. Failing here is free; failing at step nine is not.

3. **Probe every step's `done-when`, across all chains** — not just up to the first gap. Side-chains
   run at their own pace and a side-chain lagging behind the convergence step is the single most
   useful thing this pass can tell anyone.

4. **Report the position before changing anything.** Which steps are done, which is next on each
   chain, what is blocked and on what.

5. **Flag stale, don't just report done.** If a step's `done-when` passes but one of its inputs is
   newer than its outputs, report it **stale** rather than done. Advisory, never blocking —
   timestamps lie across clones — but a downstream artifact older than its source is worth a sentence.

6. **Advance in order, fail fast.** Run each automatic step; confirm its `done-when` now passes
   before moving on. Stop immediately on error and report the step, the command and the output.

7. **Stop at every human step.** Say what a person must judge and what they should produce.

8. **Stop before every step with a `cost:`, always** — even mid-run, even when nothing else would
   stop. State the unit cost, the count and the total, and wait for an explicit go. A paid step that
   runs because the chain reached it is the one failure this skill must never cause.

9. **Report** what advanced, what is next, and what is waiting on a person.

---

## `done-when` is the load-bearing field

Position is read **from artifacts**, because the artifact on disk is the only thing that is actually
true. A log says a thing was attempted; a file says it exists.

```
done-when: exists broadcasts/NSNN-{slug}-LOREBOOK.md
done-when: count keygrip/{slug}/*-keygrip.md == 21
done-when: command python tools/verify-production.py --slug {slug}  (exit 0)
done-when: json NSNN-keyart-assets.json  no asset has status "pending"
```

**A human step needs an artifact too.** A person approving something leaves no trace unless the
project gives them one — a status flipped to `locked-final`, a reject list, a sign-off line. Where a
gate has no artifact, record `done-when: ask` and the skill will ask every single run.

That is not a workaround, it is a finding worth surfacing: **a gate you have to ask about every time
is a gate whose result nobody recorded.** Say so when writing the file. The fix is usually one field
in a manifest, and it is worth more than anything else this skill can offer.

---

## Step kinds (quick reference)

Full detail in `references/step-kinds.md`.

| Kind | Performed by | Example |
|---|---|---|
| `skill` | an agent invoking a named skill | `nonstopnews-keygrip` |
| `command` | a literal command | `python scripts/build-tier-jobs.py --tier MEDIUM` |
| `external` | a tool or agent outside this repo | an NSI4 slash command, a Resolve MCP session |
| `human` | a person | watching 64 clips for the deadpan |

Two attributes, on any kind:

- **`cost:`** — this step spends money. Always stops for an explicit go, and states the total first.
- **`rejoins:`** — terminal step of a side-chain; names the primary step it feeds.

---

## Things to get right

- **The file is the contract.** Faithful replay beats clever improvisation.
- **Record what ran, not what should have.** A plausible pipeline nobody executed is worse than no
  file, because it reads exactly like a proven one.
- **One writer per file.** This skill may *read* `CONTINUANCE.md` for context; it never writes it.
  Procedure lives here, state lives there, and a second writer is how both start lying.
- **Never reorder a chain to look tidier.** The order is a finding about what the tools require.
- **A toolbox is not a station.** A container of scripts several steps use is not one step in the
  sequence. Record where each of its scripts is actually invoked.
- **PRODUCTION.md is per project, not per production.** It describes how a thing is made, and it
  changes when the method changes — not when a new one is started.

## Files

| Path | Role |
|---|---|
| `references/production-template.md` | the canonical `PRODUCTION.md` structure |
| `references/step-kinds.md` | the four kinds, the two attributes, and how `done-when` probes work |
| `references/examples.md` | two complete worked chains — an eleven-stage render pipeline with four side-chains, and a small two-stage one |
