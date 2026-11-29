# Assessment Protocol

How to evaluate FPS game designs against Carmack-Romero Building Principles.

## Assessment Workflow

```
1. Receive game design document/GDD/level design/mechanics spec
2. Identify document type and scope
3. Read appropriate reference materials
4. Score each dimension 1-5
5. Calculate tier averages
6. Identify critical gaps (< 3)
7. Generate enhancement recommendations
8. Produce README_CR.md output
```

## Dimension Scoring

### Score Definitions

**5 - Exemplary:** Fully embodies the principle, could be used as teaching example
**4 - Strong:** Implements principle well with minor improvements possible
**3 - Adequate:** Meets basic requirements, notable gaps to address
**2 - Weak:** Significant issues, needs substantial work
**1 - Critical:** Fundamental misalignment, complete redesign needed

### Tier 1: Core Gameplay

#### 1. Speed-And-Flow

**Evaluating:**
- Movement speed (target: 40+ mph for player)
- Input responsiveness
- Momentum mechanics
- Flow interruptions

**Scoring Rubric:**

**5 - Exemplary:**
- Movement speed 50+ mph
- Instant input response (no acceleration curves)
- Momentum-based physics enables skill
- Zero flow interruptions (doors open instantly, no animations blocking movement)
- Fast strafing enables combat dance

**3 - Adequate:**
- Movement speed 25-35 mph
- Some input response delay
- Basic momentum
- Few flow interruptions

**1 - Critical:**
- Movement speed < 20 mph
- Sluggish input response
- Heavy/realistic movement feel
- Frequent flow interruptions (slow doors, mandatory animations)

**Red Flags:**
- "Realistic" movement speeds
- Acceleration/deceleration curves
- Movement penalties (crouching, aiming)
- Forced walking sections

---

#### 2. Fun-First

**Evaluating:**
- Core action loop (spot → move → shoot → kill → satisfaction)
- Intrinsic enjoyment vs extrinsic rewards
- 30-second loop test

**Scoring Rubric:**

**5 - Exemplary:**
- 30-second loop pure joy independent of progression
- Action is the reward
- High skill ceiling
- "One more round" compulsion

**3 - Adequate:**
- Fun emerges with progression/unlocks
- Mix of intrinsic/extrinsic motivation
- Adequate core loop

**1 - Critical:**
- Core loop is boring/tedious
- Fun only from progression systems
- Action feels like work
- Grinding mentality

**Red Flags:**
- Heavy focus on unlocks/progression as "fun"
- Core combat described as "serviceable"
- Emphasizes story over gameplay
- "Gets fun after 5 hours"

---

#### 3. Weapon-Balance

**Evaluating:**
- Weapon obsolescence
- Situational utility
- End-game viability
- Starting weapon utility

**Scoring Rubric:**

**5 - Exemplary:**
- Every weapon useful in end-game
- Clear situational niches
- Starting weapon (pistol) remains viable
- No linear power progression
- Player choice driven by situation, not "best weapon"

**3 - Adequate:**
- Most weapons stay useful
- Some obsolescence
- Starting weapon has limited end-game use

**1 - Critical:**
- Clear linear power progression
- Later weapons obsolete earlier ones
- Starting weapon useless after first upgrade
- "Best weapon" meta

**Red Flags:**
- Tiered weapon system (Tier 1, 2, 3 weapons)
- DPS as primary differentiator
- Ammo scarcity forces meta
- "Upgrade" system replacing weapons

---

### Tier 2: Technical Excellence

#### 4. 60fps-Locked

**Evaluating:**
- Frame rate targets
- Worst-case performance planning
- Performance budget
- Platform-specific targets

**Scoring Rubric:**

**5 - Exemplary:**
- Locked 60fps minimum (worst-case)
- Worst-case scenarios identified and tested
- Graphics sacrificed for performance
- Performance budgets enforced

**3 - Adequate:**
- 60fps target with occasional drops
- Average-case optimized
- Performance important but not paramount

**1 - Critical:**
- 30fps target
- Highly variable performance
- Graphics prioritized over frame rate
- Worst-case untested

**Red Flags:**
- "Targeting 30fps for cinematic feel"
- "60fps on high-end PCs only"
- "Performance will be optimized later"
- No performance budget defined

---

#### 5. Latency-First

**Evaluating:**
- Input-to-action latency budget
- Latency measurement plan
- Mitigation strategies
- Buffering decisions

**Scoring Rubric:**

**5 - Exemplary:**
- Latency budget < 30ms
- Measured and profiled
- Late frame scheduling
- Minimal buffering
- View bypass implemented

**3 - Adequate:**
- Latency target < 50ms
- Some measurement
- Standard buffering

**1 - Critical:**
- Latency unmeasured
- Heavy buffering
- No latency plan
- > 100ms acceptable

**Red Flags:**
- "Latency not a concern"
- "Standard double buffering"
- No latency budget
- Unmeasured input lag

---

#### 6. Simplicity-Over-Cleverness

**Evaluating:**
- Code complexity
- Function sizes
- Indentation depth
- Junior readability

**Scoring Rubric:**

**5 - Exemplary:**
- Functions < 50 lines
- Indentation < 3 levels
- Junior developers can read it
- No clever tricks

**3 - Adequate:**
- Mostly readable
- Some complex sections
- Requires intermediate developer

**1 - Critical:**
- Complex throughout
- Deep nesting (> 3 levels)
- Requires expert + debugger
- Clever over clear

**Red Flags:**
- "Heavily optimized code"
- "Advanced C++ patterns"
- "Requires understanding of [complex pattern]"
- No code simplicity guidelines

---

### Tier 3: Level Design

#### 7. Level-Horseshoe

**Evaluating:**
- Layout patterns
- Non-linearity vs guidance
- Player choice architecture
- Flow design

**Scoring Rubric:**

**5 - Exemplary:**
- Clear horseshoe patterns
- Feels non-linear but remains directed
- Players see 75% of content naturally
- Multiple paths converge meaningfully

**3 - Adequate:**
- Some branching paths
- Mix of linear and open
- Partial horseshoe elements

**1 - Critical:**
- Purely linear corridors
- No player choice
- Single path progression
- Or: Completely open with no guidance

**Red Flags:**
- "Linear mission structure"
- "Open world" with no guidance
- "Follow the waypoint"
- No level flow diagrams

---

#### 8. Contrast-Everywhere

**Evaluating:**
- Spatial contrast (tight/open, low/high)
- Lighting contrast (bright/dark)
- Intensity contrast (quiet/intense)
- Height variation with texture changes

**Scoring Rubric:**

**5 - Exemplary:**
- Floor height changes with texture changes
- Strong light/dark variation
- Rhythmic intensity pacing
- Cramped → open transitions
- Memorable high-contrast moments

**3 - Adequate:**
- Some variation
- Basic light/dark
- Acceptable pacing

**1 - Critical:**
- Flat, monotonous spaces
- Uniform lighting
- Constant intensity
- No height variation

**Red Flags:**
- "Consistent visual style throughout"
- Same ceiling height everywhere
- Uniform lighting mood
- No pacing variation described

---

#### 9. Secrets-Integral

**Evaluating:**
- Secret placement
- Difficulty tiers
- Reward structure
- Mandatory vs optional

**Scoring Rubric:**

**5 - Exemplary:**
- Multiple secrets per level (3+)
- Varied difficulty (easy/medium/hard)
- Rewarding but never mandatory
- Visual promises fulfilled through secrets
- Hints through texture misalignment, audio

**3 - Adequate:**
- Some secrets
- Basic variety
- Mostly optional

**1 - Critical:**
- No secrets
- Or: Secrets mandatory for progression
- Or: Poorly hidden (obvious or impossible)
- No reward for exploration

**Red Flags:**
- No mention of secrets
- "Hidden collectibles" (not secrets)
- "Required for 100% completion"
- Waypoints to all content

---

### Tier 4: Process

#### 10. Polish-As-You-Go

**Evaluating:**
- Development process
- Bug fix policy
- Shippable code requirement
- Technical debt approach

**Scoring Rubric:**

**5 - Exemplary:**
- Always shippable code
- Bugs fixed immediately
- No "fix later" culture
- Team plays daily
- No TODO list

**3 - Adequate:**
- Mostly playable
- Bug tracking with scheduled fixes
- Some technical debt

**1 - Critical:**
- Frequent broken builds
- "Known issues" list
- Heavy technical debt
- "Will fix in polish phase"

**Red Flags:**
- "Alpha/Beta phases for bug fixing"
- "Known issues list"
- "Technical debt to address later"
- "Polish phase at the end"

---

## Tier Weighting

### Weighted Score Calculation

**Tier 1 (Core Gameplay): 3x weight**
- Speed-And-Flow × 3
- Fun-First × 3
- Weapon-Balance × 3

**Tier 2 (Technical Excellence): 2x weight**
- 60fps-Locked × 2
- Latency-First × 2
- Simplicity-Over-Cleverness × 2

**Tier 3 (Level Design): 2x weight**
- Level-Horseshoe × 2
- Contrast-Everywhere × 2
- Secrets-Integral × 2

**Tier 4 (Process): 1x weight**
- Polish-As-You-Go × 1

**Total Weighted Score:**
```
(Tier1_Sum × 3 + Tier2_Sum × 2 + Tier3_Sum × 2 + Tier4_Score × 1) / 20 = Final Score
```

### Priority Rules

**CRITICAL: If Tier 1 average < 3:**
- Stop assessment
- Flag as "FOUNDATION FAILURE"
- Core gameplay must be fixed first
- All other improvements are secondary

**If Tier 1 average ≥ 3:**
- Continue full assessment
- Prioritize by tier weight
- Address critical gaps (< 3) first

---

## Gap Analysis Framework

### For Each Dimension < 3

**Structure:**

1. **Current State:** What exists now
2. **Gap Analysis:** What's missing vs Carmack-Romero principles
3. **Principle Quote:** Relevant quote from Carmack or Romero
4. **Recommended Enhancement:** Specific, actionable improvement
5. **Example:** Code or design showing improvement
6. **Impact Estimate:** Effort (Low/Medium/High) and Benefit

---

## Document Type Specific Guidance

### For Game Design Documents (GDDs)

**Focus On:**
- Core gameplay loop description
- Movement mechanics
- Weapon design
- Level structure
- Performance targets

**Red Flags:**
- Heavy story focus, light gameplay
- Complex progression systems, simple combat
- No performance targets
- Linear level descriptions

---

### For Level Design Documents

**Focus On:**
- Layout diagrams (horseshoe patterns?)
- Height variation plans
- Contrast elements
- Secret locations
- Landmark identification

**Red Flags:**
- Flat layouts
- No height variation mentioned
- Linear progression
- No secrets planned

---

### For Mechanics Specifications

**Focus On:**
- Movement speed and feel
- Weapon balance philosophy
- Enemy design
- Combat flow

**Red Flags:**
- Realistic movement speeds
- Linear weapon progression
- Cover-based combat focus
- Regenerating health

---

### For Technical Specifications

**Focus On:**
- Frame rate targets
- Latency budgets
- Code complexity guidelines
- Performance optimization plans

**Red Flags:**
- 30fps targets
- No latency plan
- Complex architectures
- "Optimize later" approach

---

## Output Requirements

### README_CR.md Structure

1. **Executive Summary:** 1-2 paragraphs
2. **Dimension Scores:** Table with scores and status
3. **Tier Analysis:** Weighted averages and analysis
4. **Overall Alignment:** Final weighted score
5. **Critical Gaps:** Detailed analysis of < 3 scores
6. **Enhancement Recommendations:** Prioritized improvements
7. **Enhanced Plan:** Rewritten plan incorporating recommendations
8. **Implementation Notes:** Quick wins, medium-term, long-term
9. **Conclusion:** Path forward summary

### Tone and Style

**Direct and Technical:**
- Use Carmack/Romero quotes
- Reference specific principles
- Concrete examples
- Actionable recommendations

**Constructive:**
- Focus on improvements, not criticism
- Explain "why" behind each principle
- Show how changes improve gameplay

**Concise:**
- No fluff or repetition
- Clear structure
- Scannable sections

---

## Example Assessments

### Example 1: Strong Core, Weak Technical

**Scores:**
- Tier 1: 4.3/5 (Strong)
- Tier 2: 2.0/5 (Weak)
- Tier 3: 3.7/5 (Adequate)
- Tier 4: 3.0/5 (Adequate)

**Assessment:** Excellent core gameplay undermined by technical debt. Prioritize 60fps target and latency measurement before feature work.

---

### Example 2: Tier 1 Foundation Failure

**Scores:**
- Tier 1: 2.3/5 (CRITICAL)
- Other tiers: Unscored

**Assessment:** STOP. Core gameplay doesn't embody Carmack-Romero philosophy. Movement too slow, weapons have linear progression, core loop not fun. Must address foundation before proceeding.

---

## Final Checklist

Before generating README_CR.md:

- [ ] All 10 dimensions scored
- [ ] Tier averages calculated
- [ ] Weighted final score computed
- [ ] Critical gaps (< 3) identified
- [ ] Relevant quotes selected
- [ ] Specific examples prepared
- [ ] Prioritized recommendations ready
- [ ] Enhanced plan outlined (if requested)
- [ ] Tone is constructive and technical
- [ ] Output follows template structure
