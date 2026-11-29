# 🧃 Juice-Dev Skill

**Game Feel & Juice Implementation Advisor for Claude AI**

A Claude skill that analyzes codebases, GDDs, and implementation plans against twelve juice dimensions—returning scored assessments, prioritized enhancement suggestions, and complete actionable task lists with specific parameter values and production-ready code.

---

## What is Juice?

"Juice" refers to the layered, immediate, proportional feedback that makes games *feel* satisfying. It's the screenshake on impact, the brief pause when attacks connect, the particles that burst from collisions, the sound variation that prevents listener fatigue. Games with good juice feel alive and responsive; games without it feel mechanical and flat.

This skill encapsulates expert-level knowledge of game feel implementation, distilled from GDC talks, technical postmortems, and practitioner wisdom into an actionable assessment framework.

---

## Features

- **12-Dimension Assessment Framework** — Evaluates visual, temporal, audio, and haptic feedback systems
- **Tiered Priority System** — Identifies which improvements will have the highest impact
- **Engine-Agnostic Patterns** — Principles and pseudocode that translate to Unity, Unreal, Godot, or custom engines
- **Production-Ready Code** — Specific parameter values, not vague suggestions
- **Genre-Specific Guidance** — Tailored patterns for shooters, platformers, action RPGs, puzzle games, and mobile
- **Accessibility-First** — Every recommendation includes required player options
- **Performance-Aware** — Includes budgeting, pooling, and optimization patterns

---

## Skill Structure

```
juice-dev-skill/
├── SKILL.md                              # Main skill file (triggers + workflow)
├── README.md                             # This file
├── JUICE-BRAIN.md                        # Grounding document (deep research)
└── references/
    ├── juice-dimensions.md               # 12-dimension scoring rubrics
    ├── visual-techniques.md              # Screenshake, particles, squash-stretch, color
    ├── temporal-audio-techniques.md      # Hitstop, buffering, sound design
    ├── implementation-patterns.md        # Architecture, pooling, data config
    ├── genre-patterns.md                 # Shooter/platformer/RPG/puzzle/mobile
    └── output-template.md                # README_JUICE.md structure
```

---

## The JUICE-BRAIN Grounding Document

This skill is built on **[JUICE-BRAIN.md](JUICE-BRAIN.md)**—a comprehensive research document covering:

- **Psychology of game feel** — Why juice works (dopamine, perception, flow states)
- **Visual techniques** — Screenshake systems, particle design, squash-stretch, color effects, camera work, UI animation
- **Temporal manipulation** — Hitstop, slow motion, animation timing, input buffering (coyote time, jump buffer)
- **Audio design** — Layered impacts, pitch/volume variation, synchronization
- **Haptic feedback** — Controller rumble patterns, mobile haptics
- **Accessibility requirements** — Flash safety, motion reduction, toggle options
- **Implementation architecture** — Event-driven systems, data configuration, object pooling
- **Case studies** — Doom, Celeste, Hades, Tetris Effect, Peggle
- **Anti-patterns** — Common mistakes and how to avoid them

The JUICE-BRAIN serves as the theoretical and practical foundation that informs all skill assessments.

---

## The 12 Juice Dimensions

| Tier | # | Dimension | Channel | Key Question |
|------|---|-----------|---------|--------------|
| 1 | 1 | Screenshake | Visual | Does camera movement communicate force? |
| 1 | 2 | Hitstop | Temporal | Do impacts pause to register hits? |
| 1 | 3 | Impact Audio | Audio | Do sounds layer with variation? |
| 2 | 4 | Particles/VFX | Visual | Do impacts spawn proportional feedback? |
| 2 | 5 | Squash-Stretch | Visual | Do objects deform to show weight? |
| 2 | 6 | Color Effects | Visual | Do flashes confirm hits and damage? |
| 3 | 7 | Camera Systems | Visual | Does camera lead, zoom, and frame? |
| 3 | 8 | UI Juice | Visual | Do interface elements animate smoothly? |
| 3 | 9 | Animation Timing | Temporal | Do actions have proper arcs? |
| 4 | 10 | Input Buffering | Temporal | Are inputs stored when invalid? |
| 4 | 11 | Sound Variation | Audio | Do repeated sounds vary? |
| 4 | 12 | Haptic Feedback | Haptic | Does vibration reinforce impacts? |

**Tier 1 (Foundation):** Without these, the game feels unresponsive  
**Tier 2 (Core Feel):** Creates satisfying moment-to-moment play  
**Tier 3 (Polish):** Elevates good to great  
**Tier 4 (Completeness):** Professional finish

---

## Usage

### Trigger Phrases

- `"using Juice-Dev skill"`
- `"juice assessment"`
- `"game feel analysis"`

### What to Submit

- **Codebases** — Full project or specific feedback/VFX systems
- **GDDs** — Game design documents with combat, movement, or UI specs
- **Implementation Plans** — Technical designs for feedback systems
- **Existing Games** — Describe mechanics for assessment

### Output

The skill generates **README_JUICE.md** containing:

1. **Executive Summary** — Overall score and priority focus
2. **Dimension Assessment** — Score table with per-dimension analysis
3. **Enhancement Summary** — Prioritized checklist
4. **Detailed Implementation** — Step-by-step tasks with code
5. **Accessibility Requirements** — Required player options
6. **Performance Considerations** — Optimization guidance
7. **Complete Code Examples** — Production-ready implementations

---

## Parameter Quick Reference

| Technique | Light | Medium | Heavy |
|-----------|-------|--------|-------|
| Screenshake offset | 5-15px | 15-50px | 50-100px |
| Screenshake duration | 0.05-0.1s | 0.1-0.2s | 0.2-0.4s |
| Hitstop duration | 30-50ms | 50-100ms | 100-150ms |
| Squash-stretch scale | ±10-15% | ±20-30% | ±40-50% |
| Hit flash duration | 0.03-0.05s | 0.05-0.1s | 0.1-0.15s |
| Pitch variation | ±5% | ±10-15% | ±15-20% |
| Particle count | 3-5 | 5-10 | 10-20 |

---

## Installation

1. Download `juice-dev.skill`
2. In Claude.ai, go to **Settings** → **Skills**
3. Upload the `.skill` file
4. The skill is now available in all conversations

---

## Example Assessment Output

```
## Part I: Assessment

### Tier 1: Foundation

#### 1. Screenshake
**Current State:** Basic random offset on damage, no decay system
**Score:** 2/5
**Analysis:** Missing trauma accumulation, no Perlin noise smoothing, 
no directional component, no accessibility toggle

#### 2. Hitstop  
**Current State:** None implemented
**Score:** 1/5
**Analysis:** Attacks feel weightless without freeze frames

...

## Part III: Detailed Implementation

### Enhancement 1: Trauma-Decay Screenshake System

**Implementation Steps:**

1. Create ScreenshakeManager singleton
```gdscript
extends Node

var trauma: float = 0.0
var decay_rate: float = 1.0
@onready var noise := FastNoiseLite.new()

func add_trauma(amount: float) -> void:
    trauma = min(trauma + amount, 1.0)
```
...
```

---

## Contributing

Contributions welcome. Areas of interest:

- Additional genre-specific patterns
- Engine-specific code examples (Unity C#, Unreal C++, Godot GDScript)
- New case studies from shipped games
- Accessibility research and requirements
- Performance optimization techniques

---

## License

MIT License — See [LICENSE](LICENSE) for details.

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{juice_dev_skill,
  title = {Juice-Dev Skill: Game Feel & Juice Implementation Advisor for Claude AI},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/JUICE-dev-skill},
  version = {1.0.0}
}
```

### Donate

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
