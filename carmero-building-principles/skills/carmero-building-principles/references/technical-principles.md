# Technical Principles

John Carmack's technical philosophy that enabled id Software's revolutionary FPS games.

## 1. 60fps Locked Frame Rate (Non-Negotiable)

### The Crusade

**Carmack's Position:** "I fought the crusade for 60fps locked frame-rate on the last generation and there are significant sacrifices that get made along the way."

### Why 60fps Matters

**Responsiveness:** Lower frame time = lower input latency
**Visual smoothness:** 16.67ms per frame vs 33.33ms at 30fps
**Competitive fairness:** Consistent timing for all players
**VR requirement:** "Dropping a frame in VR is like a kick in the head"

### Implementation Rules

1. **Worst-case performance matters more than average-case**
   - From Carmack's 2007 email: "Now that we are firmly decided on a 60hz game, worst case performance is more important than average case performance."
   - A game at 90fps average with 30fps dips feels worse than locked 60fps

2. **Sacrifice graphics for performance always**
   - Lower resolution before frame rate
   - Simpler lighting before frame rate
   - Fewer particles before frame rate

3. **Profile the worst cases**
   - Intense combat with max enemies
   - Complex geometry with many lights
   - Particle effects + explosions

### Assessment Criteria

**Score 5:** Locked 60fps minimum, worst-case tested extensively
**Score 3:** Targets 60fps, occasional drops under 50fps
**Score 1:** 30fps target or highly variable performance

---

## 2. Latency Obsession (Input to Action)

### Latency Thresholds

From Carmack's latency research:

| Latency | Perceptibility | FPS Viability |
|---------|---------------|---------------|
| < 20ms | Generally imperceptible | Ideal |
| 20-50ms | Subtle but responsive | Acceptable |
| 50-100ms | Noticeable lag | Poor |
| 100ms+ | Unacceptable | Broken |

### Sources of Latency

1. **Input sampling:** When does the game read the mouse/controller?
2. **Simulation:** How long does game logic take?
3. **Rendering:** How long from submit to display?
4. **Display:** Panel response time + buffering

**Carmack's observation:** "I can send an IP packet to Europe faster than I can send a pixel to the screen. How f'd up is that?"

### Mitigation Techniques

**Late Frame Scheduling:**
- Sample input just before rendering, not at frame start
- Reduces latency by up to one frame time

**View Bypass:**
- Allow rendering to use newer input than simulation
- View updates immediately, world updates next frame

**Time Warping:**
- Post-process to adjust for latency
- Can reduce perceived latency to 2-3ms

### The Doom 3 BFG Lesson

From Carmack: "After all of my harping about latency and responsiveness, I almost shipped a title with a completely unnecessary frame of latency."

**Lesson:** Vigilant profiling is essential—latency bugs are insidious.

### Assessment Criteria

**Score 5:** Measured latency < 30ms, late scheduling implemented
**Score 3:** Estimated latency < 50ms, input sampling at frame start
**Score 1:** Latency unmeasured or > 100ms

---

## 3. Code Simplicity Over Cleverness

### The Philosophy

**Carmack's Principle:** "Keep your code absolutely simple. Keep looking at your functions and figure out how to simplify further."

### Doom 3 Codebase Guidelines

**"C with Classes" approach:**
- No exceptions (clarity over convenience)
- Pointers over references (explicit ownership)
- Minimal templates (understandability)
- Code that "flows down the brain with little resistance"

### YAGNI (You Aren't Gonna Need It)

From Carmack: "It is hard for less experienced developers to appreciate how rarely architecting for future requirements/applications turns out net-positive."

**Rule:** Write code for THIS game only. You'll be smarter for the next one.

### The Inline Code Debate

**Carmack's Evolution:**
- Early: Heavily used inline code for performance
- Later: "I had been harboring some suspicions that our big codebases might benefit from the application of some more of the various 'modern' C++ design patterns... I have since recanted that suspicion."

**Current Position:** Simplicity and readability matter more than clever abstractions.

### Assessment Criteria

**Score 5:** Functions under 50 lines, < 3 indentation levels, junior developers can read it
**Score 3:** Mostly readable, some complex sections
**Score 1:** Requires senior developer + debugger to understand

---

## 4. Start Each Generation Fresh

### The Clean Slate Principle

**Carmack's Approach:** "I start fresh with a blank edit window for each generation... This is the right way—a cohesive whole designed to offer a well-balanced experience."

### Why No Code Reuse?

1. **You'll be smarter:** Lessons learned improve the next implementation
2. **No technical debt:** Old assumptions don't constrain new design
3. **Cohesive design:** Everything designed together, not bolted on
4. **Technology advances:** New platforms enable new approaches

### Examples

- **Wolfenstein 3D → Doom:** Complete engine rewrite for pseudo-3D
- **Doom → Quake:** Complete rewrite for true 3D
- **Quake → Quake II:** New renderer, new tools, new approach

### When to Reuse

**Reusable:** Tools, editors, asset pipelines
**Not reusable:** Core engine, rendering, game logic

### Assessment Criteria

**Score 5:** Clean architecture designed for this game's requirements
**Score 3:** Some legacy code adapted with modifications
**Score 1:** Frankensteined from previous projects with conflicting assumptions

---

## 5. Binary Space Partitioning (Technical Innovation from Constraints)

### The Innovation

**Context:** Porting Wolfenstein 3D to Super Nintendo (less powerful than PC)
**Research:** Carmack studied BSP trees from academic research
**Result:** Made Doom possible—fast rendering with variable geometry

### The Principle: Constraints Drive Innovation

**Limited hardware → Creative solutions → Breakthrough technology**

**Application:** Don't view technical limitations as roadblocks. View them as design constraints that force innovative solutions.

### Assessment Criteria

**Score 5:** Technical constraints inspired innovative solutions
**Score 3:** Standard solutions adapted to constraints
**Score 1:** Fighting against constraints rather than working with them

---

## 6. Modding as Design Philosophy

### Open Source and Community

**Carmack's Position:** "Sharing the code just seems like The Right Thing to Do, it costs us rather little, but it benefits a lot of people in sometimes very significant ways. Free software that people value adds wealth to the world."

### WAD File Format

**Design:** Separated content from engine
**Result:** 
- Players could create levels without patching executable
- Massive modding community emerged
- Extended game lifespan indefinitely

### Technical Requirements for Moddability

1. **Data-driven design:** Content separate from code
2. **Clean interfaces:** Well-defined data formats
3. **Tool accessibility:** Editors available to community
4. **Documentation:** File formats documented

### Assessment Criteria

**Score 5:** Content-code separation, mod support designed in
**Score 3:** Some data-driven design, modding possible with effort
**Score 1:** Hard-coded content, modding requires reverse engineering

---

## 7. Worst-Case Performance Optimization

### The Priority

**Carmack's 2007 Email:** "Worst case performance is more important than average case performance, so highly variable performance should be looked down on even more."

### Testing Methodology

1. **Max enemy count:** Spawn maximum enemies in view
2. **Complex geometry:** Stress-test most detailed areas
3. **Particle spam:** Max effects simultaneously
4. **All at once:** Enemies + effects + geometry

### The 90th Percentile Rule

Don't optimize for average-case or best-case. Optimize for the 90th percentile—when things get chaotic, the game must maintain frame rate.

### Assessment Criteria

**Score 5:** Worst-case scenarios identified and optimized
**Score 3:** Average-case optimized, worst-case acceptable
**Score 1:** Highly variable performance, bad worst-case

---

## 8. Performance as Feature, Not Optimization

### The Mindset Shift

**Wrong approach:** Build features, then optimize
**Right approach:** Design for performance from day one

**Carmack's Philosophy:** Performance is a core feature that enables gameplay, not a post-production polish task.

### Design Decisions Driven by Performance

- Doom's pseudo-3D enabled 60fps on 486 processors
- Quake's BSP + VIS enabled true 3D at playable speeds
- Aggressive culling designed into level tools

### Assessment Criteria

**Score 5:** Performance budgets defined before implementation
**Score 3:** Performance considered during design
**Score 1:** Performance addressed after features complete

---

## 9. Technical Debt Is Real Debt

### The Cost of "Fix It Later"

**From id Software principles:** "As soon as you see a bug, you fix it. Do not continue on. If you don't fix your bugs your new code will be built on a buggy codebase."

### Compound Interest on Technical Debt

```
Day 1: 1 bug
Day 7: 5 bugs built on the first bug
Day 30: 50 bugs cascading from early issues
```

### The Solution: Fix Immediately

- No TODO comments
- No "known issues" list
- No "we'll fix it in polish"
- Every commit is shippable quality

### Assessment Criteria

**Score 5:** Bugs fixed immediately, always shippable
**Score 3:** Bug tracking, scheduled fixes
**Score 1:** Known issues accumulating, "fix later" attitude

---

## 10. Team Size Matters

### Carmack's Position on Team Size

**Quote:** "I believe that three programmers, three artists, and three level designers can still create the best games in the world."

**Warning:** "For any given project, there is some team size beyond which adding more people will actually cause things to take LONGER."

### id Software Success at Small Scale

**Wolfenstein 3D (1992):** 4 people
**Doom (1993):** 4-5 people
**Quake (1996):** ~8 people

### Why Small Teams Work

1. **Communication:** Everyone knows everything
2. **Coordination:** Minimal overhead
3. **Ownership:** Everyone owns the whole product
4. **Speed:** Fast decisions, fast iteration

### Assessment Criteria

**Score 5:** Small focused team (< 10 people)
**Score 3:** Medium team (10-20) with clear roles
**Score 1:** Large team (> 20) with coordination overhead

---

## Summary: Technical Principles Checklist

- [ ] **60fps locked** - Worst-case performance tested
- [ ] **Latency < 50ms** - Measured and optimized
- [ ] **Simple code** - Junior developers can read it
- [ ] **Fresh start** - No legacy technical debt
- [ ] **Constraints embraced** - Limitations inspire solutions
- [ ] **Mod support** - Content separate from code
- [ ] **Worst-case optimized** - 90th percentile matters
- [ ] **Performance as feature** - Built in, not added
- [ ] **No technical debt** - Bugs fixed immediately
- [ ] **Small team** - Clear communication and ownership
