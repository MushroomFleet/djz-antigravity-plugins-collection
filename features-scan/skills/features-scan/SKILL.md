---
name: features-scan
description: >-
  Scan a codebase and produce or refresh `Features.md` — a code-free, portable "Master Manifest"
  of every feature plus the abstracted stack, written so an assistant or person with NO source
  access can understand, plan around, document, and integrate with the system. Creates `Features.md`
  in the project root on the first run; reads, re-scans, and updates it in place on later runs.
  Use this skill whenever the user says "create the Features.md", "update the Features.md",
  "use the features-scan skill", "write/refresh the feature manifest", "generate the features doc",
  or asks for a public feature list, a portable system summary, a marketing/onboarding handoff,
  or a source-free description of what a project does — even if they don't name the file exactly.
  ALWAYS use this skill to produce or maintain a Features.md rather than writing one freehand,
  because it enforces a security redaction contract (no code, schemas only at integration seams,
  no version-pinned stack) that a freehand write will violate.
---

# Features Scan

This skill produces and maintains **`Features.md`**: a single, monolithic, code-free Markdown manifest that lives in a project's root and serves as the system's public source of truth. Its purpose is to let a reader with **no access to the source** — primarily an AI assistant blind to the codebase, secondarily a first-time human onboarder or a downstream docs/marketing/integration team — understand what the system does and what it is built on, safely.

The SKILL.md you are reading governs **how to derive the manifest from a live codebase** and the **create-vs-update mechanics**. The bundled standard governs **what goes into the manifest** and the **security contract**. Read the standard before writing anything.

## Step 0 — Read the standard (required)

Before scanning or writing, read `references/Features-grounding.md` in full. It defines the artifact's structure, the include/exclude security boundary, the stack-abstraction rule, the schema-inclusion rule, the front-matter schema, and the quality gates. It is authoritative for all content decisions; if anything here appears to conflict with it on *what to include*, the grounding wins.

Do **not** copy the grounding into the target codebase. Only `Features.md` is written to the project. The grounding stays inside this skill.

## Step 1 — Locate the root and choose the mode

The "project root" is the directory holding the primary manifest (`package.json`, `pyproject.toml`/`requirements.txt`, `Cargo.toml`, `go.mod`, `pom.xml`, `*.csproj`, etc.) and/or `.git`. When run inside a checked-out repo, this is normally the working directory.

Check for `Features.md` at that root:

- **Absent → Create mode.** First scan. Compose a fresh manifest and write it.
- **Present → Update mode.** Read the existing file, re-scan, reconcile to current reality, and rewrite it in place.

Map the request to the mode, but always verify against what's actually on disk (the file's presence decides, not the wording):

| User says | Mode |
| --- | --- |
| "create the Features.md", "write the Features.md", "use features-scan to write…" | Create (expect no file; if one exists, switch to Update and say so) |
| "update the Features.md", "refresh the manifest", "use features-scan to update…" | Update (expect a file; if none exists, switch to Create and say so) |

## Step 2 — Scan the codebase

Walk the source to enumerate features and the stack, then **translate every finding into prose and capability lists** — never carry code, logic, or version pins across into the manifest. Use this mapping:

| Look at | Extract | Abstract to |
| --- | --- | --- |
| Dependency/build manifests | Languages, frameworks, datastores, runtimes in use | A **capability tier** — "Postgres-class relational store", "component-based reactive frontend", "typed compiled backend". **Strip all version numbers.** |
| Directory layout, modules, feature folders, route/command/view registries | The set of user- and system-facing capabilities | **Feature Manifest** entries: name + one–two-sentence "what it does" + status tag. Be exhaustive at the feature level. |
| Public API definitions, webhook/event emitters, exported interfaces, plugin/extension points | The seams where external code connects | **Integration Surfaces**: named public surfaces and the shapes that cross them. Include a minimal schema **only** where an integrator cannot proceed without the exact shape (grounding §6). |
| Config keys, validators, supported-format lists, documented limits | Observable capacities, formats, and limits | **Capabilities & Limits** as observed behaviour — never the enforcement logic behind them. |
| READMEs, docs, comments, stage/plan files | Stated intent, planned features, terminology | **Extension Notes**, `planned` status tags, and the **Glossary**. |

Where inputs disagree, **the codebase as it actually is wins** over plans, comments, or recalled context. The manifest describes what *is*, not what was intended.

**Never extract into the manifest:** source or reconstructable logic, business rules and decision thresholds, internal data models or table layouts, secrets/keys/tokens/connection strings/internal URLs/paths, auth and anti-abuse internals, infrastructure topology, or pinned versions. When a finding is borderline, abstract it until it's safe, or omit it and note the omission rather than expose it.

## Step 3 — Compose (Create) or reconcile (Update)

Produce the file in the canonical section order from the grounding (front-matter, then standing header note, System Summary, Stack Profile, Feature Manifest, Capabilities & Limits, Integration Surfaces, Extension Notes, Glossary). Keep non-applicable sections present with an explicit "Not applicable" so a reader can tell *absent* from *omitted*.

**Create mode:** write all sections from the scan.

**Update mode:**
- Treat the existing `Features.md` as the prior curation. Preserve its wording and groupings where the scan confirms they are still accurate — keep the curated voice; don't needlessly rewrite stable prose.
- Add newly found features; revise changed ones.
- **Remove features that no longer exist.** The manifest is current-state only — there is no changelog and no "removed in this version" note. The commit history is the record of change.
- Re-derive the Stack Profile and Integration Surfaces against current reality.

## Step 4 — Set the front-matter

Use the grounding's front-matter schema. On every run, set:

```yaml
artifact: Features.md
standard_version: 1.0
project: <Name (ACRONYM if any)>
project_version: <the system's current version>
last_curated: <today's date, ISO-8601>
curation_trigger: scan
source_of_truth: true
contains_code: false
```

Determine `project_version` from the project itself (manifest `version` field, latest git tag, or a VERSION file). If it cannot be determined confidently, use a clearly marked placeholder and tell the user to set it — do not invent one. `curation_trigger` is `scan` because that is what this skill does.

## Step 5 — Apply the gates, write, and report

Before writing, run the grounding's quality gates (§8): code-free; stack abstracted (no version pins except `project_version`); feature-exhaustive; self-sufficient for a blind reader; redaction note present; front-matter valid and `contains_code: false` honest.

Write `Features.md` to the **project root**, overwriting in Update mode. Then give the user a short report:

- Which mode ran and why (file absent/present).
- A count of feature domains and features captured.
- Any integration schemas included and the seam each serves.
- Anything deliberately omitted for security, and any value (like `project_version`) you couldn't determine and need from them.

## What not to do

- Do not include code, pseudocode detailed enough to reconstruct logic, or pinned versions (other than the project's own `project_version`).
- Do not include a schema for a feature that has no external integration seam — most features get none.
- Do not keep a changelog, history, or per-section "added/removed" notes inside the file; it is current-state only.
- Do not write the manifest anywhere but the project root, and do not copy the grounding into the target project.
- Do not infer the project version; if unsure, flag it.

## Reference

- `references/Features-grounding.md` — the full standard this skill executes: structure, security contract, stack-abstraction rule, schema-inclusion rule, front-matter schema, and quality gates. Authoritative for all content decisions.
