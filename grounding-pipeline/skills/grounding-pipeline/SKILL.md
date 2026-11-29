---
name: grounding-pipeline
description: >-
  Run the full project pipeline from a [subject]: (1) a detailed "[subject]-grounding.md"
  technical grounding artifact, (2) an execute-verified "[subject].py" reference implementation,
  (3) a build-free "[subject].jsx" React component written for TypeScript adaptation,
  (4) a standalone "[subject]-demo.html" interactive showcase, (5) a house-format README.md
  for the GitHub repo, (6) a "[subject]-TINS.md" plan forming the Claude Code handoff contract
  (Vite/React/TS; web, Tauri desktop, or Cloudflare+Firebase targets), (7) for bigger projects,
  automatically unfolding the plan into docs/Phase0..N stage documents — with verification
  gates and a cross-consistency check. Use whenever the user says "grounding pipeline",
  "pipeline this", "the usual deliverables", "the LASED treatment", or supplies a subject
  plus a github-repo-url with numbered stages asking for the grounding, python, jsx, demo,
  readme, tins sequence. Also use for partial runs framed as pipeline stages ("just stages
  1 and 2", "only the TINS handoff").
---

# Grounding Pipeline

A subject in, six cross-consistent deliverables out — seven when the project is big enough to unfold into phase documents. This skill codifies a project template the user runs constantly, so the value is *consistency*: every run should produce the same shape, the same naming, the same quality gates, without the user having to restate them.

**The deliverables are a starter kit, not a finished product.** What happens next: the repo is git-cloned into a local dev environment where Claude Code continues the work — the grounding becomes context, the `.py` a working oracle, the `.jsx` the source for TypeScript adaptation, the demo the seed for a Vite/React/Tauri scaffold, and the TINS.md the human–machine contract Claude Code executes from a terminal (typically inside VS Code, used as a monitor and folder viewer). Every stage should be written with that handoff in mind.

The canonical invocation looks like this (the user may use exactly this template, a paraphrase, or a subset):

```
[subject] = <Project Name (ACRONYM)>
[github-repo-url] = <https://github.com/MushroomFleet/...>
(1) write "[subject]-grounding.md" — rich technical grounding of the technique and how to achieve it in python
(2) use the grounding to create "[subject].py" which performs the operation
(3) use the grounding (and the .py) to write "[subject].jsx", used directly in "[subject]-demo.html" for interactive use
(4) write README.md for the repo, referencing the grounding, the .py, the JSX component, and the demo
```

## Before anything else

- If the subject has an acronym (e.g. "Learning Ant Swarm Edge Detection (LASED)"), the acronym is the `[subject]` token used in every filename. Otherwise derive a short PascalCase or kebab-case token and confirm it implicitly by using it from stage 1.
- Work in `/home/claude/[subject]/`; copy finished deliverables to `/mnt/user-data/outputs/` and present them together at the end.
- Read `/mnt/skills/public/frontend-design/SKILL.md` before stage 3 — the demo is usually the hero artifact and its visual quality matters to the user.
- If a stage's premise needs current facts (a model name, a library's WebGPU status, an API), verify by web search *before* committing the architecture, and tell the user what was verified versus assumed. The user values "what I actually verified rather than assumed" reporting.
- Partial runs are normal. Map whatever the user asked for onto the stage numbers and run only those, but still run the cross-consistency check across whatever exists.

## Stage 1 — `[subject]-grounding.md`

The grounding artifact is the source of truth everything else derives from. It is a *design document for the technique*, not marketing. Include, as relevant to the subject:

- Why the technique works — the underlying mechanism or theory, explained from first principles.
- The core models: world/agent/data models, decision rules, update equations, key invariants.
- A Python implementation blueprint (data structures, main loop, the non-obvious parts called out).
- A tuning guide: the parameters that matter, their effects, sensible ranges.
- An integration plan for downstream targets the user commonly ships to (ComfyUI node pack plan, component embedding notes) when the subject suits them.
- Where numbers are estimates rather than measurements, tag them explicitly as parametric defaults pending measurement — the artifact must not let the project lie to itself.

Order sections by conceptual dependency (mechanism → models → blueprint → tuning → integration), not alphabetically.

## Stage 2 — `[subject].py`

A self-contained reference implementation: one file, a primary class plus a CLI entry point, minimal dependencies (prefer Pillow/NumPy-tier; degrade gracefully when optional deps are missing).

**Gate: the script must be executed, not just written.** Run it on a synthetic or generated test input and check a meaningful property of the output (coverage, accuracy, round-trip fidelity — whatever the technique's success criterion is). Report the measured result to the user. If the environment lacks a dependency that can't be installed, say so plainly and state exactly what was and wasn't verified — never imply a test ran when it didn't.

## Stage 3 — `[subject].jsx`

A build-free React component re-implementing the algorithm for interactive use. This file has a second life as the source for TypeScript adaptation during the local handoff, so write it to convert cleanly:

- Plain JSX transpilable by in-browser Babel — no imports that require a bundler. Icons inlined as small SVG components rather than icon-package imports.
- Default-export the component for editor integration; the demo will strip this when mounting.
- Keep prop contracts explicit and stable: document each prop's type and default in a comment block at the top, avoid dynamic prop spreading and shape-shifting state objects, and keep the algorithm core (pure functions over typed-shaped data) separable from the rendering layer — that boundary is where the `.ts`/`.tsx` split will fall.
- Where feasible, verify the JS core agrees with the Python core on the same test scene (port the stage-2 check). At minimum, mount-test it (see stage 4's gate, which covers both).

## Stage 4 — `[subject]-demo.html`

A standalone page that double-clicks open (with the known caveat). It doubles as the starting point for the Vite/React/Tauri scaffold, so keep page chrome (layout, header, guide text) cleanly separated from the component mount — the chrome becomes `App.tsx`, the mount becomes `main.tsx`.

- Loads React, ReactDOM, and Babel-standalone from CDN; the component sits in a `<script type="text/babel">` block, mounted via `ReactDOM.createRoot` onto a dedicated root div with a "LOADING…" placeholder until React mounts.
- If the demo fetches `[subject].jsx` as a separate file, browsers block that over `file://` — include a self-clearing boot note in the page explaining to serve via `python -m http.server`, and tell the user this caveat in the final summary. Inlining the component into the HTML avoids the caveat entirely and is preferred when the user didn't ask for the separate-file arrangement.
- Style it properly per the frontend-design skill — dark, considered, with controls and readouts — not default-HTML grey.

**Gate: prove the mount path end-to-end.** Run a jsdom + React + Babel test (or equivalent) showing the component, canvas/controls, and root actually render. Report what rendered.

## Stage 5 — `README.md`

House format, in this order:

1. Title + one-paragraph what-it-is and what-it's-for.
2. Brief mechanism explanation (a few sentences — the grounding carries the depth).
3. Contents table mapping every file in the repo to its role.
4. What it does / how it works / how to use it, per interface (Python CLI, browser demo, ComfyUI or other integrations) — each with copy-paste commands.
5. Unified parameter table when the interfaces share vocabulary.
6. Requirements per interface.
7. License section pointing at `LICENSE` — do not assert a license the user hasn't chosen; flag it for them to fill.
8. Citation section with a bibtex block:

```bibtex
@software{<subjectkey>,
  title = {<Subject>: <one-line description>},
  author = {Drift Johnson},
  year = {<current year>},
  url = {<github-repo-url>},
  version = {1.0.0}
}
```

9. Donate badge, kept verbatim:

```markdown
[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
```

These attribution defaults (author Drift Johnson, that Ko-Fi link, repos under `github.com/MushroomFleet/`) come from the user's standing practice — use them without asking, but if the user supplies different attribution in the request, theirs wins.

Add a short "Continuing development" section noting that the repo is designed to be cloned and developed onward with Claude Code using `[subject]-TINS.md` as the implementation plan.

## Stage 6 — `[subject]-TINS.md`

The handoff contract: a TINS-compliant implementation plan that Claude Code executes in the local clone. If the user's `tins` skill is installed, read its SKILL.md and follow its conventions (the four required sections — Title, Description, Functionality, Technical Implementation — plus metadata tags, explicit data models with typed fields, UI layout diagrams, edge cases). Honor the TINS rule of specifying without overconstraining, with one deliberate exception: the scaffold spine *is* the constraint here, because the whole point of the handoff is continuity with the stage 3/4 artifacts.

The plan must cover:

- **Scaffold**: Vite + React + TypeScript, structured so the stage-3 component adapts into `src/components/[Subject].tsx` (algorithm core split into a typed module per the boundary stage 3 established) and the demo chrome becomes `App.tsx`. Tauri-ready layout unless the user names cloud as the sole target.
- **Verification carry-over**: the stage-2 `.py` is the behavioral oracle — specify the test (same scene, same success criterion) the TS port must pass to be considered a faithful adaptation, so correctness survives the language change.
- **Distribution profile**: state the chosen target and what it implies —
  - *web* — `vite build`, static hosting;
  - *tauri-windows* / *tauri-macos* — Tauri desktop build (MSI/EXE or dmg/app), noting the standing concern that shipped JS is source-disclosing if sensitive logic is present;
  - *cloud* — refactor for a Cloudflare Workers backend with a Firebase frontend, specifying what moves server-side.
  If the user hasn't named one, default the spine to tauri-windows (their common path) and list the others as declared variants with their refactor deltas, so the contract doesn't block on a decision that can be made in the terminal.
- **Definition of done**: concrete, checkable completion criteria per profile (builds succeed, oracle test passes, the demo's interactions all work in the scaffolded app).

Use consistent terminology with the grounding artifact — the TINS data models should be the grounding's models, typed, not a parallel vocabulary. Tag with the TINS metadata comments (`ZS:PLATFORM`, `ZS:LANGUAGE:TYPESCRIPT`, complexity).

## Stage 7 — `docs/Phase0.md` … `docs/Phase[N].md` (automatic for bigger projects)

When the TINS contract describes a bigger project, unfold it into phase documents without being asked. If the user's `unfold` skill is installed, read its SKILL.md and follow its conventions exactly (Phase0 overview + numbered phase documents, each under 45,000 characters, with step-by-step instructions, complete runnable code examples, verification checklists, troubleshooting, and next-steps handoffs, living under `docs/`).

**Auto-trigger heuristic** — run this stage when any of these hold; skip it silently otherwise:

- The contract spans more than one architectural surface (the cloud profile's Cloudflare-backend + Firebase-frontend split always qualifies; desktop *and* web both in scope qualifies).
- The definition of done implies three or more major milestones that can't reasonably land in a single Claude Code sitting.
- The TINS plan is approaching its own 45k-character document budget — the signal that one handoff document is no longer enough.
- The user signals size ("big", "phases", "unfold", a multi-week scope).

For a small single-component port, the TINS alone is the contract and a phase structure is pure overhead — skipping is the correct outcome, and worth one line in the final summary so the user knows the threshold was evaluated rather than forgotten.

**Tiling rules:**

- The phases are the TINS contract's *execution tiling*, not a rival plan — every phase traces to TINS sections, using the same `[subject]` vocabulary and data models. Where they'd disagree, the TINS is authoritative and gets amended first.
- **Phase 1 is always scaffold + oracle carry-over**: stand up the Vite/React/TS (Tauri-ready) scaffold, adapt the stage-3 component, and pass the stage-2 oracle test. That gate lands first because every later phase builds on a port proven faithful.
- Distribution-profile work gets its own phase(s) at the end (build/sign/package for Tauri targets; the backend/frontend refactor phases for cloud), marked per unfold's optional/parallel patterns where genuinely independent.
- Do **not** generate substage documents (`docs/instruct/Substage[N].[M].md`) speculatively. Per unfold's own workflow, substages are created for the *active* phase at execution time — that's Claude Code's job in the terminal, and pre-generating them wastes the budget on phases whose shape may change.

## Final gate — cross-consistency check

Before presenting, verify mechanically (a small script beats eyeballing):

- The demo references the actual component filename/root id/fonts it ships with.
- The `.py` parses; the demo's CDN script tags are intact.
- The README's contents table names exactly the files that exist, and its commands match the real CLI flags.
- The TINS data models match the grounding's models and the `.jsx` prop contract; its oracle test references the real stage-2 success criterion; its file plan names the real `[subject]` token.
- If phase documents exist: every phase traces to a TINS section, Phase0's breakdown lists exactly the phase files that exist, each is under 45k characters, and Phase 1 contains the oracle carry-over gate.
- Naming is uniform: every artifact uses the same `[subject]` token.

## Presenting

Present all deliverables in one `present_files` call, grounding artifact or README first. The summary should be organised per-deliverable, state *what was verified* for each (the measured Python result, the mount test, the consistency check), and flag the standing caveats: the `file://` issue if applicable, the unnamed LICENSE, and anything assumed rather than verified. Offer the natural next steps the user often takes — a GitHub Pages workflow, a second batch, or feeding the grounding into another of their skills — without pushing.

## What this skill is not

It is not a creative-writing or analysis-only grounding tool: if the user wants *only* a grounding artifact from a discussion with no implementation intent, that's a single-document job, not this pipeline (run stage 1 alone only when they frame it as pipeline stage 1). And it never fabricates verification — a gate that couldn't run is reported as not-run, with the reason.
