---
name: juice-dev
description: Game feel and juice implementation advisor for codebases and development plans. Triggered by "using Juice-Dev skill" or "juice assessment" or "game feel analysis". Analyzes submitted codebases, GDDs, or implementation plans against twelve juice dimensions covering visual feedback (screenshake, particles, squash-stretch, color effects), temporal manipulation (hitstop, slow-motion, input buffering), audio design (layered impacts, variation, synchronization), and haptic feedback. Outputs README_JUICE.md with scored assessment across all dimensions, enhancement suggestions prioritized by impact, and complete actionable task lists with specific parameter values, code patterns, and implementation steps tailored to the target engine/framework. Use when user submits any game code, feedback system, VFX implementation, combat system, UI animation, or game design document and requests juice enhancement or game feel improvement.
---

# Juice-Dev: Game Feel Implementation Advisor

Assess and enhance game feel by applying juice principles—where every action receives layered, proportional feedback that makes players feel powerful and in control.

## Activation

Trigger: **"using Juice-Dev skill"** or **"juice assessment"** or **"game feel analysis"** with a codebase, implementation plan, or GDD.

## Workflow

```
1. RECEIVE codebase, GDD, feedback system spec, or implementation plan
2. IDENTIFY target engine/framework (Unity, Unreal, Godot, custom, or engine-agnostic)
3. READ references/juice-dimensions.md (assessment framework)
4. ASSESS Tier 1 Foundations (Screenshake, Hitstop, Impact Audio) - score 1-5 each
5. READ references/visual-techniques.md
6. ASSESS Visual dimensions (Particles, Squash-Stretch, Color Effects, Camera, UI) - score 1-5 each
7. READ references/temporal-audio-techniques.md
8. ASSESS Temporal/Audio dimensions (Animation Timing, Input Buffering, Sound Layering) - score 1-5 each
9. READ references/implementation-patterns.md
10. ASSESS Architecture dimensions (Event System, Data Config, Performance) - score 1-5 each
11. READ references/genre-patterns.md (if genre identified)
12. IDENTIFY enhancements for any dimension < 3
13. READ references/output-template.md
14. GENERATE README_JUICE.md with analysis + actionable task list + code examples
```

## Core Insight

Juice is **layered, immediate, proportional feedback** across every sensory channel. It exploits human perception: multiple simultaneous confirmations (visual + audio + haptic) trigger dopamine release during anticipation, not just receipt. Juice amplifies good mechanics but cannot rescue weak ones.

**The Test:** Remove all effects and play in basic form. If core gameplay isn't fun without juice, fix mechanics first. Juice is amplification, not substitution.

## Dimension Overview

| # | Dimension | Key Question | Channel |
|---|-----------|--------------|---------|
| 1 | Screenshake | Does camera movement communicate force proportionally? | Visual |
| 2 | Hitstop | Do impacts pause briefly to register hits? | Temporal |
| 3 | Impact Audio | Do sounds layer attack-body-tail with variation? | Audio |
| 4 | Particles/VFX | Do impacts spawn proportional visual feedback? | Visual |
| 5 | Squash-Stretch | Do objects deform to show physics and weight? | Visual |
| 6 | Color Effects | Do flashes/tints confirm hits and damage? | Visual |
| 7 | Camera Systems | Does camera lead, zoom, and frame action? | Visual |
| 8 | UI Juice | Do interface elements animate with easing and feedback? | Visual |
| 9 | Animation Timing | Do actions have anticipation-action-recovery arcs? | Temporal |
| 10 | Input Buffering | Are inputs stored and executed when valid? | Temporal |
| 11 | Sound Variation | Do repeated sounds vary pitch/volume to avoid fatigue? | Audio |
| 12 | Haptic Feedback | Does controller/device vibration reinforce impacts? | Haptic |

## Priority Tiers

**Tier 1 (Foundation):** Without these, game feels unresponsive
- Screenshake (trauma-decay system)
- Hitstop (50-100ms freeze on impact)
- Impact Audio (layered sounds with variation)

**Tier 2 (Core Feel):** Creates satisfying moment-to-moment play
- Particles/VFX at contact points
- Squash-Stretch on movement/impact
- Color Effects (hit flash, damage tint)

**Tier 3 (Polish):** Elevates good to great
- Camera Systems (lead, zoom pulses)
- UI Juice (eased transitions, number popups)
- Animation Timing (anticipation frames)

**Tier 4 (Completeness):** Professional finish
- Input Buffering (coyote time, jump buffer)
- Sound Variation (pitch/volume randomization)
- Haptic Feedback (context-driven rumble)

## Quick Assessment

**Tier 1 Foundations (assess first):**
- **Screenshake:** 5=trauma-decay+directional; 3=basic random offset; 1=none or constant
- **Hitstop:** 5=scaled by damage+selective; 3=fixed duration; 1=none
- **Impact Audio:** 5=layered+varied+synced; 3=single sounds; 1=missing or delayed

**If Tier 1 average < 3:** Critical priority. All other juice gains coherence when foundational feedback exists.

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
| Easing duration (UI) | 0.1-0.15s | 0.15-0.25s | 0.25-0.4s |

## References

- **Assessment dimensions:** See [references/juice-dimensions.md](references/juice-dimensions.md)
- **Visual techniques:** See [references/visual-techniques.md](references/visual-techniques.md)
- **Temporal & audio:** See [references/temporal-audio-techniques.md](references/temporal-audio-techniques.md)
- **Implementation patterns:** See [references/implementation-patterns.md](references/implementation-patterns.md)
- **Genre-specific patterns:** See [references/genre-patterns.md](references/genre-patterns.md)
- **Output format:** See [references/output-template.md](references/output-template.md)

## Constraints

- **Accessibility first:** All juice must be optional (screenshake toggle, flash reduction, haptic disable)
- **Clarity over chaos:** Never obscure player position, enemy attacks, or critical UI
- **Performance budget:** Profile particle counts and post-processing on target hardware
- **Proportionality:** Feedback intensity matches action significance
- **Consistency:** Establish juice language with uniform intensity scales across the game
- **Preserve vision:** Amplify creator intent, don't impose generic "juicy" aesthetic

## The Ultimate Test

Implementation achieves juice integration when:
1. Every action receives immediate, proportional feedback
2. Repeated sounds don't cause listener fatigue
3. Camera movement enhances without nauseating
4. UI feels responsive and alive
5. Players can disable effects without losing gameplay information
6. Performance remains stable under maximum effect load
7. Fresh players say "this feels good" without identifying why
8. Effects serve the game's tone (not generic "juice")
