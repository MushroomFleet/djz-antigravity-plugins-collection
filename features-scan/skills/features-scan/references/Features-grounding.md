---
artifact: Features-grounding.md
role: standard-definition
defines: Features.md
standard_version: 1.0
status: current
portable: true
applies_to: any project, language, or stack
---

# Features.md — Grounding

This document defines the **`Features.md`** artifact: what it is, what it must contain, what it must never contain, and how it is authored and refreshed. It is the standard itself — the rulebook — and is intended to be portable across every project without modification. Drop it next to any codebase and a `Features.md` produced from it should come out the same shape every time, regardless of stack. Eliminating that drift is the entire point.

`Features-grounding.md` is *not* shipped inside a project. It lives with the engineer's tooling. `Features.md` is the artifact that ships, in the project root.

---

## 1. Definition

`Features.md` is a **Master Manifest of all current features in a system**, written so that an agent with **no access to the source code** can safely understand the system well enough to assist with planning, documentation, diagrams, tutorials, and third-party integration design.

It is a single, monolithic, standalone Markdown file kept in the project root. It describes **what the system does and what it is built on**, in prose and capability lists, deliberately **excluding implementation code**. Where an external party must match an exact data shape to integrate, and only there, it carries a minimal schema.

The governing image is a **cereal-box ingredients list**: a faithful, complete enumeration of what is inside, expressed at the level a reader needs to reason about the contents — not the recipe, not the factory process, not the supplier contracts.

### The DNA-signature framing, and its honest limits

`Features.md` is sometimes described as a system's "DNA signature." Treat this as metaphor, not specification. A GATTACA string tells you what it tells you — it is not epigenetics, not the full protein profile, not even the complete code. `Features.md` is the same: a compact, faithful *signature* of the system's feature surface and stack, sufficient to identify and reason about the system, and deliberately silent on everything below that line. Anyone stretching the metaphor toward "complete reconstruction" has misread the artifact.

### Faithful but redacted — absence is not non-existence

`Features.md` is **complete at its chosen level of abstraction and deliberately incomplete below it.** A reader must never infer that something does not exist merely because the manifest does not describe its internals. The manifest states *that* a capability exists and *what* it does; it withholds *how*. Authors should make this contract visible in the artifact itself (see §5, the standing header note) so no downstream reader mistakes redaction for a feature gap.

---

## 2. Primary consumers

The artifact is written for these readers, in priority order. When detail levels conflict, the **earlier** reader wins.

1. **An AI assistant blind to the codebase.** This is the primary, model-facing use case. The manifest is the assistant's entire picture of the system. It must be self-sufficient: an assistant should be able to plan extensions, draft integration designs, and answer questions using only this file.
2. **A human onboarding to a complex codebase for the first time.** The manifest is the primer that orients them before they ever open a folder — the map handed over before the territory.
3. **Downstream materials authors** (marketing, education, tutorials, diagrams) who need a complete, trustworthy feature list **without** code access. The canonical downstream artifact is *a public, exhaustive bullet list of every feature in the system, derived entirely from `Features.md`* — promotional or educational copy produced by a team that never touches the repository.
4. **Third-party integrators** — including the originating team itself, working through a blind assistant on a future integration — who need exact shapes for the seams where external code must interoperate.

Think of it as a **marketing-handoff plan carrying more developer-facing information** — everything an external team needs to represent and build *around* the system — stopping short of any secure value or internal mechanism.

---

## 3. The security contract

This is the load-bearing rule of the standard. Apply it mechanically.

### The boundary

> **No code.** Features are described in prose and capability lists. **Schemas appear only where a third party must match an exact shape to integrate** — and nowhere else.

Anyone with source access can adapt a described feature into a real implementation; that is the safe path and the intended one. Anyone *without* source access sees only the ingredients list. The asymmetry is the safety mechanism.

### Include / exclude

| Include (the public contract & capability surface) | Exclude (everything internal or sensitive) |
| --- | --- |
| What each feature does, in plain prose | Source code, pseudocode detailed enough to reconstruct logic, algorithms |
| Capability lists and feature groupings | Internal control flow, business-logic rules, decision thresholds |
| Stack at an abstracted tier (see §4) | Pinned versions of languages, frameworks, libraries, OS |
| Integration-critical schemas, minimally (see §6) | Full/internal data models, table layouts, ORM definitions |
| Named public surfaces *that are already externally observable* (e.g. a documented event name an integrator must emit) | Secrets, keys, tokens, credentials, connection strings, internal URLs, file paths |
| Capacities, limits, and supported formats relevant to integration | Security mechanisms, auth internals, rate-limit logic, anti-abuse measures |
| Feature status (stable / beta / planned) where it aids planning | Infrastructure topology, host names, ports, internal service maps |

### Self-check before commit

For every line, the author asks: *Could a reader use this to attack, clone the secured internals of, or fingerprint a vulnerable version of the system?* If yes, abstract it until the answer is no, or remove it. When uncertain, **omit and note the omission** rather than expose.

---

## 4. The stack-abstraction rule

State the stack at a **capability tier, never a version-pinned identity.** The goal is to inform planning while denying an attacker a CVE-matching fingerprint.

- Say **"a Postgres-class relational store,"** not "PostgreSQL 14.2."
- Say **"a component-based reactive web frontend,"** not "React 18.3.1."
- Say **"a managed object store,"** not a specific provider bucket configuration.
- Say **"a typed compiled backend language,"** or name the language family only where it materially aids integration planning and carries no version exposure.

The test: a reader should learn enough to reason about *compatibility and shape* (can my integration speak to a relational store? does it expect a reactive frontend's data contracts?) without learning enough to *target a known vulnerability in a specific release.*

---

## 5. What a `Features.md` contains — canonical structure

Every `Features.md` follows this section order. Uniform shape across projects is what makes the standard portable and prevents drift. Sections that do not apply to a given system are kept with an explicit "Not applicable" rather than silently dropped, so a reader can distinguish *absent* from *omitted*.

**Front-matter** (machine-readable header — see schema in §5.1).

**0. Standing header note.** One short, fixed paragraph stating that this file is the public source of truth, is deliberately code-free and redacted, and that absence of internal detail does not imply absence of capability. This makes the redaction contract visible to every reader, human or model.

**1. System Summary.** One paragraph: what the system is and what it is for. The elevator description an assistant would lead with.

**2. Stack Profile.** The abstracted stack per §4 — frontend tier, backend tier, datastore class, notable runtime or platform characteristics. No versions.

**3. Feature Manifest.** The core. Every current feature, grouped into logical domains, each as a capability entry: a name, a one-or-two-sentence description of what it does for the user or system, and a status tag (`stable` / `beta` / `planned`) where useful. This section is what the downstream public feature list is derived from, so it must be **exhaustive at the feature level** even while silent on implementation.

**4. Capabilities & Limits.** Supported formats, capacities, throughput characteristics, and constraints that a planner or integrator needs — expressed as observable behaviour, not internal enforcement logic.

**5. Integration Surfaces.** The seams where external code can connect: named public surfaces, the shapes that cross them, and the conditions for use. Schemas live here, under the §6 rule.

**6. Extension Notes.** Forward-looking context an assistant needs to plan extensions or third-party apps safely — known extension points and design intentions, stated as capability, not code.

**7. Glossary / Acronyms** (optional). Project-specific terms an outside reader would otherwise have to guess at.

### 5.1 Front-matter schema

Machine-readable, kept lean. The artifact is monolithic and unversioned in its content history — commit history is the audit trail — so the header records *current state* only, not a changelog.

```yaml
---
artifact: Features.md
standard_version: 1.0          # which Features-grounding standard this follows
project: <Name (ACRONYM)>
project_version: <semver of the system this manifest currently describes>
last_curated: <ISO-8601 date>
curation_trigger: <milestone | scan | context | stage-plan>
source_of_truth: true
contains_code: false
---
```

`standard_version` tracks the *format* (this grounding), independent of the project's own version — the one lightweight version field the standard keeps, precisely to detect drift if the format itself evolves. No other versioning is added; do not over-engineer this.

---

## 6. The schema-inclusion rule

Schemas are the single permitted exception to "no code," and they exist for one reason: **a third party (including the originating team, later, via a blind assistant) cannot integrate without knowing the exact shape that crosses a seam.**

A schema is included **only when all of these hold:**

1. It describes data that **crosses an integration boundary** — leaves or enters the system at a public seam.
2. An integrator **cannot proceed without it** — the shape is not guessable from the prose.
3. It exposes **no secret, no internal-only field, and no logic.** It is a contract shape, not a data model dump.

When included, a schema is **minimal**: the fields an integrator must produce or consume, their types, and which are required — nothing more. Internal fields, storage representations, and anything the integrator never sends or receives are excluded even if they share the same underlying structure. Prefer a stripped contract shape over a real internal model every time.

If a feature has no external seam, it has no schema. Most features will not.

---

## 7. Authoring & refresh lifecycle

### Trigger

**Manual, always.** The artifact is curated by the engineer with hands on the source. **Milestone versions** (`v1.0.0`, `v2.0.0`, …) are the *recommended* refresh points, but no cadence is imposed — frequency is the maintaining engineer's call.

### Inputs

A refresh reconciles the current state from whichever of these the engineer has to hand:

- **Recent changes in context** — what the latest work session or conversation established.
- **A codebase scan** — reading the source to enumerate features directly. This is the most authoritative input and the fallback when context is thin.
- **Stage-plan assessment** — reconciling against planning documents to capture intended and completed features.

Where inputs disagree, **observed reality in the codebase wins** over plans or recalled context; `Features.md` describes what *is*, not what was intended.

### Reconciliation

Each refresh **rewrites the file to current state.** The artifact is monolithic: there is one version, the present one. No history, no sub-versioning, no per-section changelog — the project's commit history already preserves every change to this file, which is sufficient. A refresh updates `project_version`, `last_curated`, and `curation_trigger` in the front-matter and brings every section into agreement with the system as it now stands.

---

## 8. Quality gates

Before committing a refreshed `Features.md`, verify:

- **Code-free.** No source, no reconstructable logic. Schemas, if any, pass all three §6 conditions.
- **Stack abstracted.** No pinned versions anywhere (front-matter `project_version` excepted — that is the system's own version, not a dependency's).
- **Feature-exhaustive.** Every current feature appears in the Manifest; the file could generate a complete public feature list with no gaps.
- **Self-sufficient for the blind reader.** An assistant with only this file could plan an extension and answer "what does this system do?" without guessing.
- **Redaction visible.** The standing header note is present; non-applicable sections say so explicitly.
- **Front-matter valid.** Parses, and `contains_code: false` is honest.

---

## 9. Illustrative excerpt

Generic, to show the target register — not a real system.

```markdown
---
artifact: Features.md
standard_version: 1.0
project: Example Sync Service (ESS)
project_version: 1.0.0
last_curated: 2026-06-14
curation_trigger: milestone
source_of_truth: true
contains_code: false
---

> This file is the public source of truth for ESS. It is deliberately code-free
> and redacted: it states what the system does, not how. The absence of internal
> detail here does not imply the absence of a capability.

## 1. System Summary
ESS keeps records consistent across multiple client devices, resolving conflicts
automatically and exposing changes to authorised external listeners.

## 2. Stack Profile
- Frontend: component-based reactive web client.
- Backend: typed compiled service runtime.
- Datastore: a Postgres-class relational store with an object-store tier for blobs.

## 3. Feature Manifest
### Synchronisation
- **Multi-device sync** — keeps records identical across a user's devices. `stable`
- **Conflict resolution** — reconciles competing edits without data loss. `stable`
- **Selective sync** — lets a client subscribe to a subset of records. `beta`
### Notifications
- **Change webhooks** — emits an event when a watched record changes. `stable`

## 4. Capabilities & Limits
- Supported payload formats: JSON, CSV import/export.
- A single client may subscribe to up to N record sets (current limit).

## 5. Integration Surfaces
### Change webhook payload
An external listener must accept this shape:

\`\`\`json
{
  "event": "record.changed",   // string, required
  "record_id": "string",        // required
  "changed_at": "ISO-8601",     // required
  "version": 0                   // integer, required
}
\`\`\`

## 6. Extension Notes
Selective sync is the intended extension point for per-team data partitioning.

## 7. Glossary
- **Record set** — a named group of records a client can subscribe to as a unit.
```

---

## 10. What `Features.md` is not

- **Not an architecture document.** It says *what*, never *how it is built*.
- **Not an API reference.** It carries integration shapes only at real seams, minimally — not an exhaustive, signed, authenticated endpoint catalogue.
- **Not a changelog.** It is current-state only; the commit history is the record of change.
- **Not marketing copy.** It is factual and neutral; persuasive material is *derived from* it downstream, not written into it.
- **Not this grounding.** `Features-grounding.md` defines the standard and stays with tooling; `Features.md` is the per-project artifact and ships in the repo.
