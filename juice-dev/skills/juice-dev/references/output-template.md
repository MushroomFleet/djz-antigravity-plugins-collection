# Output Template: README_JUICE.md

The final deliverable for any Juice-Dev skill assessment and enhancement.

---

## Template Structure

```markdown
# [PROJECT NAME] - Juice Enhancement Analysis

> Enhanced using Juice-Dev Skill
> Source: [codebase/GDD/plan description]
> Target: [Engine/Framework]
> Analysis Date: [date]

---

## Executive Summary

[2-3 sentences: What is this project? What are the key juice opportunities? What is the overall game feel score?]

**Overall Juice Score:** [X]/5
**Priority Focus:** [Tier 1/2/3 area needing most attention]

---

## Part I: Assessment

### Tier 1: Foundation

#### 1. Screenshake
**Current State:** [Describe current implementation or absence]
**Score:** [X]/5
**Analysis:** [Specific observations about trauma system, decay, direction, accessibility]

#### 2. Hitstop
**Current State:** [Describe current implementation or absence]
**Score:** [X]/5
**Analysis:** [Specific observations about duration scaling, selective freezing, visual activity]

#### 3. Impact Audio
**Current State:** [Describe current implementation or absence]
**Score:** [X]/5
**Analysis:** [Specific observations about layering, variation, sync]

**Tier 1 Average:** [X]/5
**Priority Flag:** [None/Critical]

---

### Full Dimension Assessment

| Tier | # | Dimension | Score | Priority | Notes |
|------|---|-----------|-------|----------|-------|
| 1 | 1 | Screenshake | /5 | | |
| 1 | 2 | Hitstop | /5 | | |
| 1 | 3 | Impact Audio | /5 | | |
| 2 | 4 | Particles/VFX | /5 | | |
| 2 | 5 | Squash-Stretch | /5 | | |
| 2 | 6 | Color Effects | /5 | | |
| 3 | 7 | Camera Systems | /5 | | |
| 3 | 8 | UI Juice | /5 | | |
| 3 | 9 | Animation Timing | /5 | | |
| 4 | 10 | Input Buffering | /5 | | |
| 4 | 11 | Sound Variation | /5 | | |
| 4 | 12 | Haptic Feedback | /5 | | |

**Accessibility:** [Present/Partial/Missing]
**Performance:** [Optimized/Acceptable/Concerning]
**Overall Juice Score:** [X]/5

---

## Part II: Enhancement Summary

### Critical Enhancements (Tier 1 - Implement First)
- [ ] [Enhancement 1]
- [ ] [Enhancement 2]

### High Priority Enhancements (Tier 2)
- [ ] [Enhancement 3]
- [ ] [Enhancement 4]

### Polish Enhancements (Tier 3)
- [ ] [Enhancement 5]

### Completeness Enhancements (Tier 4)
- [ ] [Enhancement 6]

---

## Part III: Detailed Implementation

### Enhancement 1: [Name]

**Dimension:** [Which dimension this improves]
**Current:** [What exists now]
**Target:** [What it should become]
**Impact:** [High/Medium/Low]
**Effort:** [High/Medium/Low]

**Implementation Steps:**

1. [Step 1 description]
```[language]
// Code example
```

2. [Step 2 description]
```[language]
// Code example
```

**Parameters:**
| Parameter | Value | Notes |
|-----------|-------|-------|
| [param1] | [value] | [why this value] |
| [param2] | [value] | [why this value] |

**Testing:**
- [ ] Verify [condition 1]
- [ ] Verify [condition 2]

---

### Enhancement 2: [Name]

[Same structure as Enhancement 1]

---

## Part IV: Implementation Roadmap

### Priority Matrix

| Enhancement | Dimension | Impact | Effort | Priority | Dependencies |
|-------------|-----------|--------|--------|----------|--------------|
| [Name] | [Dim] | High | Low | 0 | None |
| [Name] | [Dim] | High | Medium | 1 | [Dep] |
| [Name] | [Dim] | Medium | Low | 2 | [Dep] |

### Suggested Order

**Phase 1: Foundation (Days 1-2)**
1. [Enhancement] - [Brief reason]
2. [Enhancement] - [Brief reason]

**Phase 2: Core Feel (Days 3-5)**
3. [Enhancement]
4. [Enhancement]

**Phase 3: Polish (Days 6-7)**
5. [Enhancement]
6. [Enhancement]

**Phase 4: Completeness (Week 2)**
7. [Enhancement]

---

## Part V: Accessibility Requirements

### Required Options

- [ ] Screenshake: Off / Low / Medium / High (or 0-100% slider)
- [ ] Flash Effects: Off / Reduced / Full
- [ ] Haptic Feedback: Off / Light / Normal / Strong
- [ ] Particle Density: Low / Medium / High

### Flash Safety Compliance

- [ ] No more than 3 flashes per second
- [ ] Large flashes (>20% screen) limited
- [ ] Critical info not flash-dependent

### Implementation

```[language]
// Accessibility settings structure
[Code for settings storage and application]
```

---

## Part VI: Performance Considerations

### Current Concerns
- [Concern 1]
- [Concern 2]

### Optimization Recommendations

**Object Pooling:**
```[language]
// Pool implementation for [effect type]
```

**Budget System:**
```[language]
// Effect budget to prevent overdraw
```

### Target Metrics

| Metric | Current | Target | Platform |
|--------|---------|--------|----------|
| Particle count | [X] | [Y] | [Platform] |
| Draw calls | [X] | [Y] | [Platform] |

---

## Part VII: Complete Code Examples

### [System 1]: Full Implementation

```[language]
// Complete, production-ready code for [system]
// Include all necessary components

[Full code block]
```

### [System 2]: Full Implementation

```[language]
[Full code block]
```

---

## Appendix A: Parameter Quick Reference

### Screenshake
| Context | Trauma | Duration | Notes |
|---------|--------|----------|-------|
| Light hit | 0.2 | 0.1s | |
| Heavy hit | 0.5 | 0.2s | |
| Explosion | 0.7 | 0.3s | |

### Hitstop
| Context | Duration | Notes |
|---------|----------|-------|
| Light attack | 30-50ms | |
| Heavy attack | 80-120ms | |

### [Additional tables as needed]

---

## Appendix B: The Juice Test

Final validation checklist:

- [ ] Every action receives immediate feedback
- [ ] Feedback intensity matches action significance
- [ ] Repeated sounds don't cause fatigue
- [ ] Camera movement enhances without nauseating
- [ ] UI feels responsive and alive
- [ ] All effects can be disabled/reduced
- [ ] Performance stable under maximum effect load
- [ ] Fresh players say "this feels good"
- [ ] Effects serve the game's tone

---

*Enhanced using Juice-Dev Skill*
*"Juice is layered, immediate, proportional feedback."*
```

---

## Usage Notes

### Adapting the Template

- Not every section required for every project
- Skip dimensions that don't apply (e.g., no combat = skip hitstop)
- Expand sections where project has particular depth
- Code examples should be in the target engine's language
- Detailed Implementation (Part III) is the primary actionable content

### Tone Guidelines

- Practical and actionable, not academic
- Confident recommendations with clear parameters
- Never condescending about current implementation
- Frame everything as improvement opportunities
- Include specific numbers, not vague suggestions

### Code Example Requirements

- Must be copy-pasteable (or near copy-pasteable)
- Include all necessary imports/dependencies
- Use consistent naming with project conventions
- Comment non-obvious values
- Provide both minimal and production-ready versions where helpful

### Length Guidance

- Executive Summary: 2-4 sentences
- Assessment: Concise tables + brief notes
- Enhancement details: As detailed as needed for implementation
- Code examples: Complete and functional
- Appendices: Reference material, not critical reading

### When Assessing Codebases

Include implementation-specific recommendations:
- Exact file paths for new code
- Integration points with existing systems
- Refactoring suggestions if architecture doesn't support juice
- Engine-specific patterns and APIs
- Asset requirements (sounds, particles, shaders)

### When Assessing Plans/GDDs

Include design-level recommendations:
- Which systems need juice consideration during design
- Juice budget allocations by feature
- Dependencies between juice systems
- Milestone suggestions for juice implementation
- Risk areas where juice might be forgotten
