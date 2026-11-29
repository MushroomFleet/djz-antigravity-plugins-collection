# DJZ Antigravity Plugins Collection

A curated collection of **35 agent plugins** for [Google Antigravity](https://antigravity.google/) and other agent-skill–compatible coding assistants. Each plugin packages one focused skill — a methodology, a planning framework, a creative prompt generator, or a workflow tool — that an AI agent loads on demand when your request matches what the skill is for.

These are the working tools behind the DJZ / MushroomFleet projects: procedural generation methodologies, structured planning systems, project-continuity helpers, design and narrative assessment frameworks, and prompt-craft generators for image and music models.

---

## 🎯 What it's for

AI coding agents are capable generalists, but they drift: they improvise a different deploy procedure each time, forget where a project stood last session, or reach for generic patterns when a project needs a specific discipline. Skills fix that by giving the agent a **written, repeatable method** it follows whenever the task calls for it.

Use this collection to:

- **Give your agent proven methodologies** — deterministic procedural generation (the ZeroBytes family), staged planning (TINS, Unfold), and assessment frameworks (CALF, Juice-Dev, ZeroAI).
- **Keep projects on rails across sessions** — record and replay deploy chains, production chains, and project checkpoints so every session picks up exactly where the last left off.
- **Raise the quality bar on creative and design work** — frontend design with Basel School rigor, ready-to-paste diagram prompts, and phantom-catalogue music prompt generators.
- **Sharpen the agent's own reasoning** — catch misread instructions, handle uncertainty honestly, and analyse rhetoric.

---

## 📦 Plugin structure

Every plugin follows the same layout:

```
<plugin-name>/
├── plugin.json              # name, version, description (the trigger text)
└── skills/
    └── <plugin-name>/
        ├── SKILL.md         # the skill: frontmatter + instructions
        └── references/      # optional deep-dive docs the skill loads as needed
```

The `description` in `plugin.json` (mirrored in the `SKILL.md` frontmatter) tells the agent *when* to use the skill. The body of `SKILL.md` tells it *how*. Reference files hold longer material — frameworks, templates, case studies — that the agent reads only when it needs them, keeping context lean.

---

## 🧰 The collection

### 🌍 Procedural generation — the ZeroBytes family

Position-is-seed deterministic generation: infinite, parallel, zero-storage content where the same coordinate always produces the same result.

| Plugin | What it does |
|---|---|
| `zerobytes` | Core position-is-seed methodology: infinite terrain, chunks, dungeons, star systems with O(1) access. |
| `zero-quadratic` | Pair-is-seed: deterministic relationships — factions, social graphs, trade routes. |
| `zero-cubic` | Triple-is-seed: emergent properties of three-entity configurations — coalitions, triangulation. |
| `zero-graph` | Topology-is-seed: complete node-edge graphs generated from a region coordinate. |
| `zero-field` | Space-is-seed: continuous scalar and vector influence fields independent of entities. |
| `zero-temporal` | Coordinate+epoch-is-seed: deterministic world-time — weather, seasons, cycles. |
| `zero-causal` | Chain-is-seed: deterministic causal histories and futures — procedural civilisation history. |
| `zero-spectral` | Frequency-domain-is-seed: region-level spectral fingerprints for adaptive LOD and biomes. |
| `zero-grammar` | Coordinate-hashed L-systems, shape grammars, and graph grammars. |
| `zero-wfc` | ZeroBytes-seeded Wave Function Collapse: infinite scale with local structural validity. |

### 📐 Planning & specification

| Plugin | What it does |
|---|---|
| `tins` | Create, validate, and implement from TINS ("There Is No Source") READMEs — software described so an AI can build it. |
| `tins-cena` | Extends TINS with CENA challenge loops ("Are you sure about that?") to cut plans down to a shippable first deliverable. |
| `tins-video` | Turn a video into a TINS implementation plan, or compare a video to an existing build and plan the next stage. |
| `unfold` | Break complex development plans into phase and substage documents with step-by-step instructions. |
| `grounding-pipeline` | From a subject, produce a technical grounding doc, a verified Python reference implementation, and a React component. |

### 🔁 Project continuity & workflow

| Plugin | What it does |
|---|---|
| `continuance-update` | Maintain `CONTINUANCE.md`, a Past/Present/Future checkpoint answering "where does this project stand?" |
| `deploy-chain` | Record a successful release as `Deployment.md`, then replay it faithfully — bump, commit, build, deploy, cut release. |
| `production-chain` | Record and replay a project's end-to-end skill pipeline as `PRODUCTION.md`. |
| `features-scan` | Generate a code-free, portable `Features.md` manifest of every feature and the abstracted stack. |
| `github-credentials` | Route a repo or directory tree to the right GitHub identity using `gh` as the credential helper. |
| `tailtee-logfile` | Live-debugging method: run dev processes through `tee` to numbered log files the agent can read. |

### 🔍 Assessment & design frameworks

| Plugin | What it does |
|---|---|
| `zeroai-principles` | Assess a codebase or plan against the ZeroAI methodology and write a `README_ZAI.md` report. |
| `agentic-decoupling` | Assess conversational AI pipelines against agentic-decoupling principles (response-first dispatch, media queues, continuity). |
| `juice-dev` | Game feel and "juice" assessment for codebases, GDDs, and implementation plans. |
| `carmero-building-principles` | FPS planning enhancement using the Carmack-Romero design philosophy. |
| `calf` | Character Authenticity Language Framework — assess and strengthen characters, arcs, and narrative briefs. |
| `johnsons-vibe-check` | Assess a narrative or media subject by reconstructing its encoded audience. |

### 🎨 Creative & prompt generation

| Plugin | What it does |
|---|---|
| `basel-frontend-design` | Distinctive, production-grade frontend interfaces with Basel School structural rigor. |
| `gpt-image-basel-diagram` | Ready-to-paste GPT Image 2 prompts for architecture, pipeline, and infographic diagrams. |
| `endless-overtures` | Gemini Lyria music prompts for an "endless" phantom catalogue of works by a chosen classical composer. |
| `endless-hybrid` | Merge two prompt-generation skills into one batch by deliberately reconciling their rulebooks. |
| `bivalent-comments` | Comment candidates that read as sincere to supporters and sarcastic to detractors. |

### 🧠 Reasoning & analysis

| Plugin | What it does |
|---|---|
| `gnosis4d` | Four-dimensional epistemic framework for precise knowledge categorisation and honest uncertainty. |
| `reread-pushback` | Scan a conversation for "reread misses" — swapped words, dropped hedges, widened scope, inserted premises. |
| `rhetorical-reframe` | Detect suppressed-relatum reframe rhetoric: one unchanged fact restated from rotating reference points. |

---

## 🚀 Getting started

1. **Clone the repository**

   ```bash
   git clone https://github.com/MushroomFleet/djz-antigravity-plugins-collection.git
   ```

2. **Pick the plugins you want.** Each folder is self-contained — copy only the ones you need into your agent's plugins or skills location.

3. **Ask naturally.** You don't need to call a skill by name. Each skill's description lists the phrases and situations that trigger it — for example, *"complete the deploy-chain"*, *"where does this project stand?"*, or *"generate an infinite procedural dungeon"*.

> **Tip:** Skills work best when you install only what you use. A smaller, relevant set keeps trigger matching sharp.

---

## 🤝 Contributing

Issues and suggestions are welcome. If you adapt a skill for your own workflow, keep the `plugin.json` description and the `SKILL.md` frontmatter in sync — the description is what decides when the skill fires.

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{djz_antigravity_plugins_collection,
  title = {DJZ Antigravity Plugins Collection: a curated set of agent skill plugins for Google Antigravity},
  author = {[Drift Johnson]},
  year = {2026},
  url = {https://github.com/MushroomFleet/djz-antigravity-plugins-collection},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
