# Output Template

Template for README_CR.md assessment output following Carmack-Romero Building Principles.

---

## Template Structure

```markdown
# Carmack-Romero FPS Building Principles Assessment

## Executive Summary

[1-2 paragraph overview of the assessment. Include:
- What was assessed (GDD, level design, mechanics spec)
- Overall alignment score
- Key strengths (what embodies id Software philosophy)
- Critical gaps requiring attention
- Primary recommendation]

---

## Dimension Scores

| # | Dimension | Score | Status |
|---|-----------|-------|--------|
| 1 | Speed-And-Flow | X/5 | [✓/⚠/✗] |
| 2 | Fun-First | X/5 | [✓/⚠/✗] |
| 3 | Weapon-Balance | X/5 | [✓/⚠/✗] |
| 4 | 60fps-Locked | X/5 | [✓/⚠/✗] |
| 5 | Latency-First | X/5 | [✓/⚠/✗] |
| 6 | Simplicity-Over-Cleverness | X/5 | [✓/⚠/✗] |
| 7 | Level-Horseshoe | X/5 | [✓/⚠/✗] |
| 8 | Contrast-Everywhere | X/5 | [✓/⚠/✗] |
| 9 | Secrets-Integral | X/5 | [✓/⚠/✗] |
| 10 | Polish-As-You-Go | X/5 | [✓/⚠/✗] |

**Status Key:** ✓ = Strong (4-5) | ⚠ = Adequate (3) | ✗ = Gap (1-2)

---

## Tier Analysis

### Tier 1: Core Gameplay (Weight: 3x)
**Average: X.X/5**

[Analysis of Speed-And-Flow, Fun-First, Weapon-Balance]

[If average < 3: ⚠️ CRITICAL WARNING - Core gameplay foundation must be addressed before proceeding. All other improvements are secondary to fixing the fundamental game feel.]

### Tier 2: Technical Excellence (Weight: 2x)
**Average: X.X/5**

[Analysis of 60fps-Locked, Latency-First, Simplicity-Over-Cleverness]

### Tier 3: Level Design (Weight: 2x)
**Average: X.X/5**

[Analysis of Level-Horseshoe, Contrast-Everywhere, Secrets-Integral]

### Tier 4: Process Excellence (Weight: 1x)
**Average: X.X/5**

[Analysis of Polish-As-You-Go]

---

## Overall Alignment

**Carmack-Romero Alignment Score: X.X/5**

| Range | Interpretation |
|-------|----------------|
| 4.5-5.0 | Exemplary - Embodies id Software principles |
| 4.0-4.4 | Strong - Minor improvements possible |
| 3.0-3.9 | Adequate - Notable gaps to address |
| 2.0-2.9 | Weak - Significant redesign needed |
| 1.0-1.9 | Critical - Fundamental misalignment with FPS best practices |

---

## Critical Gaps

[For each dimension scoring < 3:]

### [Dimension Name] (Score: X/5) - CRITICAL/HIGH

**Current State:**
[Description of what the design document specifies]

**Gap Analysis:**
[What's missing relative to Carmack-Romero principles]

**Carmack-Romero Principle:**
> "[Relevant quote from Carmack or Romero]"

**Why This Matters for FPS Design:**
[Explain the gameplay/technical impact]

**Recommended Enhancement:**
[Specific, actionable improvement with concrete metrics]

**Example:**
```
[Code, design, or level layout example showing the improvement]
```

**Estimated Impact:**
- Effort: [Low/Medium/High]
- Benefit: [Specific benefit to gameplay feel/performance/player experience]
- Priority: [Critical/High/Medium based on tier weight]

---

## Enhancement Recommendations

### Priority 1: [Most Critical Gap - Usually Tier 1]
**Current:** [Current state]
**Target:** [Specific measurable target]
**Implementation:** [Step-by-step approach]
**Success Criteria:** [How to verify improvement]

### Priority 2: [Second Gap]
[Same structure as Priority 1]

### Priority 3: [Third Gap]
[Same structure as Priority 1]

[Continue as needed, prioritized by tier weight and severity]

---

## Enhanced Plan

[If requested, provide complete rewrite incorporating all recommendations]

### Core Gameplay
[Speed-And-Flow, Fun-First, Weapon-Balance improvements]

#### Movement System
- **Speed:** [Specific mph target, e.g., 50 mph]
- **Responsiveness:** [Input lag target, e.g., < 30ms]
- **Momentum:** [Physics approach]
- **Flow:** [Elimination of interruptions]

#### Combat Loop
- **30-Second Test:** [Description of pure fun loop]
- **Skill Expression:** [How players demonstrate mastery]
- **Reward Structure:** [Intrinsic vs extrinsic]

#### Weapon Design
- **Starting Weapon:** [Pistol utility plan]
- **Situational Niches:** [Each weapon's role]
- **End-Game Viability:** [How all weapons stay useful]
- **No Obsolescence:** [Balance approach]

### Technical Foundation
[60fps-Locked, Latency-First, Simplicity-Over-Cleverness improvements]

#### Performance Targets
- **Frame Rate:** Locked 60fps minimum (worst-case)
- **Latency Budget:** < 30ms input-to-action
- **Optimization Strategy:** Graphics sacrificed for performance

#### Code Standards
- **Complexity Limits:** Functions < 50 lines, < 3 indentation
- **Readability:** Junior developer test
- **Simplicity:** YAGNI principle enforced

### Level Design
[Level-Horseshoe, Contrast-Everywhere, Secrets-Integral improvements]

#### Layout Philosophy
- **Horseshoe Patterns:** Non-linear feel, designer control
- **Romero's 8 Rules:** All applied consistently
- **First Level Last:** Build after learning all lessons

#### Environmental Design
- **Height Variation:** Floor height changes with textures
- **Contrast:** Light/dark, tight/open, quiet/intense
- **Landmarks:** Distinctive navigation points

#### Secret Design
- **Multiple Per Level:** 3+ secrets standard
- **Difficulty Tiers:** Easy/medium/hard distribution
- **Reward Structure:** Optional but valuable

### Development Process
[Polish-As-You-Go improvements]

#### id Software Methodology
- **Always Shippable:** Code never broken
- **Immediate Bug Fixes:** No "fix later" list
- **Daily Playtesting:** Team plays the game
- **Feature Cuts:** Ruthless removal of off-soul features

---

## Implementation Notes

### Quick Wins (Week 1)
[Improvements achievable immediately with current resources]

**Examples:**
- Increase movement speed to 45+ mph
- Remove acceleration curves
- Set 60fps performance target
- Establish bug-fix-immediately policy

### Medium-Term (Month 1-3)
[Improvements requiring some refactoring but not fundamental redesign]

**Examples:**
- Redesign weapon progression for no obsolescence
- Implement horseshoe level layouts
- Add secret areas to all levels
- Optimize worst-case performance scenarios

### Long-Term (Month 3-6)
[Improvements requiring significant rearchitecting]

**Examples:**
- Complete engine rewrite for locked 60fps
- Full level redesign following Romero's 8 rules
- Weapon system overhaul for situational balance

### Risks and Mitigations

**Risk:** Movement speed increase breaks level pacing
**Mitigation:** Redesign levels for faster movement (id always did this)

**Risk:** 60fps locked requires graphics sacrifices
**Mitigation:** Follow Carmack's philosophy—performance IS the graphics feature

**Risk:** Team pushback on "fix bugs immediately"
**Mitigation:** Show the compounding cost of technical debt

---

## Conclusion

[2-3 paragraph summary including:
- Overall assessment
- Critical path to improvement
- Expected outcomes if recommendations followed
- Final encouragement toward id Software philosophy]

**The id Software Way:**
> "If it's not fun, it's not done." - John Romero
> "Make sure the core play is consistent and strong." - John Carmack

[Specific conclusion for this project]

---

*Assessment generated using Carmack-Romero FPS Building Principles v1.0*
*Based on documented philosophy of John Carmack and John Romero (id Software 1990-1996)*
```

---

## Example Filled Template

```markdown
# Carmack-Romero FPS Building Principles Assessment

## Executive Summary

This assessment evaluates "Project Velocity" FPS game design document against Carmack-Romero Building Principles from id Software's Doom/Quake era. The overall alignment score is **3.2/5 (Adequate)**, indicating a solid foundation with notable gaps requiring attention.

Key strengths include commitment to fast-paced action and creative level design. However, critical gaps exist in movement speed (score: 2/5), weapon balance philosophy (score: 2/5), and frame rate targets (score: 2/5). The primary recommendation is to increase movement speed to 50+ mph, commit to locked 60fps, and redesign weapon progression to eliminate obsolescence—bringing the core gameplay into alignment with the "id feel."

---

## Dimension Scores

| # | Dimension | Score | Status |
|---|-----------|-------|--------|
| 1 | Speed-And-Flow | 2/5 | ✗ |
| 2 | Fun-First | 4/5 | ✓ |
| 3 | Weapon-Balance | 2/5 | ✗ |
| 4 | 60fps-Locked | 2/5 | ✗ |
| 5 | Latency-First | 3/5 | ⚠ |
| 6 | Simplicity-Over-Cleverness | 4/5 | ✓ |
| 7 | Level-Horseshoe | 4/5 | ✓ |
| 8 | Contrast-Everywhere | 4/5 | ✓ |
| 9 | Secrets-Integral | 3/5 | ⚠ |
| 10 | Polish-As-You-Go | 4/5 | ✓ |

---

## Tier Analysis

### Tier 1: Core Gameplay (Weight: 3x)
**Average: 2.7/5** ⚠️

The core gameplay shows mixed results. Fun-First scores well (4/5)—the 30-second combat loop description is genuinely engaging. However, Speed-And-Flow (2/5) and Weapon-Balance (2/5) represent critical gaps.

**Speed-And-Flow Issue:** Planned movement speed is 25 mph with "realistic" acceleration curves. This is half of Doomguy's speed and fundamentally misaligns with id Software philosophy.

**Weapon-Balance Issue:** Design specifies tiered weapons with linear power progression. Early weapons become obsolete, violating Romero's core principle.

⚠️ **WARNING:** While not a complete foundation failure (average ≥ 2.5), Tier 1 gaps must be addressed urgently. Core gameplay feel drives everything else.

### Tier 2: Technical Excellence (Weight: 2x)
**Average: 3.0/5**

Technical foundation meets minimum standards but lacks id Software excellence. 60fps-Locked (2/5) is the critical gap—current target is "30-60fps variable" which Carmack would reject immediately.

Simplicity-Over-Cleverness (4/5) is actually strong—code samples show clean, readable style. Latency-First (3/5) is adequate but unmeasured.

---

## Critical Gaps

### Speed-And-Flow (Score: 2/5) - CRITICAL

**Current State:**
GDD specifies 25 mph movement speed with acceleration curves and "realistic" momentum.

**Gap Analysis:**
This is half of Doom's speed (57 mph) and includes mechanics that slow responsiveness. Movement is treated as traversal, not gameplay.

**Carmack-Romero Principle:**
> "Speed of movement and smoothness of the engine were critical—the acceleration, friction to stop, strafing speed, mouse movement being rock solid." - John Romero

**Why This Matters:**
Fast movement enables skilled play through positioning. Slow movement makes FPS combat into aiming gallery rather than spatial dance. The "id feel" is inseparable from high speed.

**Recommended Enhancement:**
1. Increase movement speed to 50+ mph
2. Remove acceleration curves (instant full speed)
3. Implement momentum for strafe-jumping potential
4. Fast strafing (equal to forward speed)
5. Zero animation locks on movement

**Example:**
```
// Current (Slow)
maxSpeed = 25mph;
accelerationTime = 0.3s; // NO!

// id Software Style
maxSpeed = 55mph;
accelerationTime = 0s; // INSTANT
momentum = true; // Enable skill-based speed
```

**Estimated Impact:**
- Effort: Medium (movement system refactor)
- Benefit: Transforms core feel from generic to id-style
- Priority: CRITICAL (Tier 1 foundation)

### Weapon-Balance (Score: 2/5) - CRITICAL

[Similar detailed structure...]

### 60fps-Locked (Score: 2/5) - HIGH

[Similar detailed structure...]

---

## Enhancement Recommendations

### Priority 1: Speed-And-Flow (CRITICAL - Tier 1)
**Current:** 25 mph with acceleration
**Target:** 50+ mph instant response
**Implementation:**
1. Week 1: Remove acceleration curves
2. Week 2: Increase max speed to 50 mph
3. Week 3: Redesign first level for new speed
4. Week 4: Playtest and adjust level pacing
**Success Criteria:** Team says "this feels like Doom"

[Continue with other priorities...]

---

*Assessment generated using Carmack-Romero FPS Building Principles v1.0*
```

---

## Formatting Guidelines

### Scores and Tables
- Use X/5 format consistently
- Include status symbols (✓/⚠/✗) for quick scanning
- Bold critical scores and warnings

### Quotes
- Use blockquotes for all Carmack/Romero quotes
- Keep quotes relevant and concise
- Attribute clearly (- John Romero, - John Carmack)

### Code Examples
- Use proper syntax highlighting
- Keep examples minimal but complete
- Show before/after when possible
- Comment anti-patterns clearly (// NO!)

### Recommendations
- Make them specific and actionable
- Include effort estimates (Low/Medium/High)
- Prioritize by tier weight
- Provide measurable success criteria

### Tone
- Direct and technical (id Software style)
- Constructive—focus on improvement paths
- Use concrete examples, not abstractions
- Reference specific id Software games
- Maintain enthusiasm for the philosophy
