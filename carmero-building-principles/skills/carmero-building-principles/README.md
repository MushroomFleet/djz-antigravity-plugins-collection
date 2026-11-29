# Car-Mero Building Principles (Carmack-Romero FPS Design)

A comprehensive Claude skill for evaluating and enhancing first-person shooter game designs using the foundational principles established by John Carmack and John Romero at id Software (1990-1996).

**Repository:** [https://github.com/MushroomFleet/Carmack-Romero-BuildingPrinciples-skill](https://github.com/MushroomFleet/Carmack-Romero-BuildingPrinciples-skill)

## Overview

This skill embodies the design philosophy behind Wolfenstein 3D, Doom, and Quake—games that defined the FPS genre. It assesses game designs across 10 dimensions organized into 4 tiers, providing scored evaluations and specific enhancement recommendations.

### What This Component Does

The Car-Mero Building Principles skill is a dual-advisor system that:

1. **Analyzes FPS game designs** against proven id Software methodology
2. **Scores 10 dimensions** (1-5) across 4 weighted tiers
3. **Identifies critical gaps** requiring immediate attention (scores < 3)
4. **Generates comprehensive assessments** with specific, actionable recommendations
5. **Produces README_CR.md reports** with implementation roadmaps

This skill allows you to evaluate whether your FPS game design embodies the legendary "id feel"—the combination of speed, responsiveness, weapon balance, and level design that made Doom and Quake timeless classics.

## 📚 Grounding Document

The skill is built on comprehensive research documented in:

**[references/carmack-romero-research-report.md](references/carmack-romero-research-report.md)**

This 600+ line research document is the authoritative foundation for all assessment criteria. It synthesizes:

- **Carmack's .plan files** (1996-2010) - Technical philosophy and development logs
- **GDC postmortems and talks** - Doom, Quake, and Wolfenstein retrospectives
- **"Masters of Doom"** by David Kushner - The definitive id Software history
- **"Doom Guy: Life in First Person"** by John Romero - First-hand design philosophy
- **id Software's 11 programming principles** - Core development methodology
- **Documented quotes and design decisions** - Primary source material

All dimension scoring rubrics, assessment protocols, and enhancement recommendations derive from this grounded research corpus. The grounding document ensures the skill provides assessments based on documented id Software practices, not speculation.

## Activation

Trigger this skill with any of these phrases:
- "using Car-Mero Building Principles"
- "using Carmack-Romero principles"  
- "CarmeroBuildingPrinciples"
- "using CarmeroBuildingPrinciples.skill"

## The 10 Dimensions

### Tier 1: Core Gameplay (3x weight)
1. **Speed-And-Flow** - Fast, responsive movement (50+ mph, instant response)
2. **Fun-First** - Core 30-second loop is intrinsically enjoyable
3. **Weapon-Balance** - Every weapon stays useful throughout the game

### Tier 2: Technical Excellence (2x weight)
4. **60fps-Locked** - Minimum 60fps, worst-case performance matters
5. **Latency-First** - Input-to-action < 50ms
6. **Simplicity-Over-Cleverness** - Readable code, functions < 50 lines

### Tier 3: Level Design (2x weight)
7. **Level-Horseshoe** - Non-linear layouts with natural guidance
8. **Contrast-Everywhere** - Height, lighting, space, intensity variation
9. **Secrets-Integral** - Multiple secrets per level, reward exploration

### Tier 4: Process (1x weight)
10. **Polish-As-You-Go** - Always shippable, bugs fixed immediately

## Core Philosophy

**"If it's not fun, it's not done."** - John Romero

**"Make sure the core play is consistent and strong."** - John Carmack

Technical excellence serves gameplay. Speed and responsiveness are non-negotiable. Every weapon must remain useful. Level design guides without hand-holding. The action itself must be enjoyable—not just the outcome.

## What This Skill Does

1. **Evaluates** your FPS design against proven id Software principles
2. **Scores** each dimension from 1-5 with weighted tier analysis
3. **Identifies** critical gaps requiring attention
4. **Recommends** specific, actionable improvements
5. **Produces** README_CR.md with comprehensive assessment

## Document Types Supported

- Game Design Documents (GDDs)
- Level Design specifications
- Mechanics specifications
- Combat system designs
- Technical specifications
- Complete game plans

## Output

A comprehensive README_CR.md containing:
- Executive summary with overall score
- Dimension scores table
- Tier analysis with weighted averages
- Critical gaps with detailed enhancement recommendations
- Enhanced plan incorporating improvements
- Implementation roadmap (quick wins → long-term)

## Key Principles

### Speed Is Gameplay
Doomguy ran at ~57 mph. Movement is an offensive capability, not just traversal. Combat becomes a spatial dance.

### Every Weapon Stays Useful
No linear power progression. Weapons differentiated by situation, not power. The pistol remains viable in the final level.

### 60fps Is Non-Negotiable
Worst-case performance matters more than average-case. Sacrifice graphics for frame rate. Always.

### Horseshoe Layouts
Non-linear feel with designer control. Players naturally explore 75% of content. Converging paths maintain pacing.

### Know Your Game's Soul
Cut any feature that fights the core identity—even if functional and time-invested. Speed was Wolfenstein's soul, so stealth was cut.

## Research Foundation

Based on comprehensive research of:
- Carmack's .plan files (1996-2010)
- GDC postmortems and talks
- "Masters of Doom" by David Kushner
- "Doom Guy" by John Romero
- Documented design documents and interviews
- id Software's 11 programming principles

## Usage Example

```
User: "I have an FPS game design document. Can you assess it using Car-Mero Building Principles?"

Claude: [Reads SKILL.md, then references/design-philosophy.md, evaluates dimensions, 
         generates comprehensive README_CR.md with scores and recommendations]
```

## Critical Warning System

**If Tier 1 (Core Gameplay) scores < 3.0 average:**
- Assessment flags FOUNDATION FAILURE
- All other improvements are secondary
- Core gameplay must be fixed first
- Movement speed, fun-first loop, and weapon balance are paramount

## File Structure

```
carmero-building-principles/
├── SKILL.md                          # Main skill definition
├── README.md                         # This file
├── assets/
│   └── README_CR_template.md         # Output template
└── references/
    ├── design-philosophy.md          # Core Carmack-Romero methodology
    ├── technical-principles.md       # Carmack's technical philosophy
    ├── level-design-principles.md    # Romero's level design rules
    ├── implementation-principles.md  # id Software process
    ├── assessment-protocol.md        # How to score dimensions
    ├── output-template.md            # README_CR.md format
    └── carmack-romero-research-report.md  # Full research corpus
```

## The "id Feel"

What makes id Software FPS games distinctive:
- Instant response to input
- Movement faster than contemporary games
- No action flow interruptions
- Instant weapon switching
- Health/ammo pickups (no regeneration)
- Fast doors that open on approach
- Clear visual feedback
- Aggressive AI that closes distance

## Version

**v1.0** - Initial release based on comprehensive research of id Software's 1990-1996 FPS development methodology.

---

*"The action itself must be fun. If the core loop isn't enjoyable in 30 seconds, the 30-hour campaign won't save it."*

## 📚 Citation

### Academic Citation
If you use this codebase in your research or project, please cite:
```bibtex
@software{carmero_building_principles,
  title = {Car-Mero Building Principles: FPS Game Design Assessment Framework},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/Carmack-Romero-BuildingPrinciples-skill},
  version = {1.0.0}
}
```

### Donate:
[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
