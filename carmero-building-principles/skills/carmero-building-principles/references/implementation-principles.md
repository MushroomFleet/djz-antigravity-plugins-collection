# Implementation Principles

id Software's development methodology and process principles from the 1990-1996 era.

## The Eleven Programming Principles

From John Romero's GDC Europe 2016 talk: "The Early Days of id Software: Programming Principles"

### 1. No Prototypes. Just Make the Game. Polish As You Go.

**The id Approach:**
- No testing phase separate from development
- No prototype → production transition
- Start building the actual game immediately
- Polish every system as it's implemented

**Romero's Explanation:** "There's no testing. It's like, here's the game that we're going to make, here are all the characters... There's no way to do any prototyping if you're going to get done in two months with four people."

**Requirements for Success:**
- Team has extensive prior experience (10+ years each)
- Can visualize outcomes mentally
- Trust each other's judgment
- Small team (4-8 people)

**When This Works:**
- Experienced developers
- Clear vision
- Small scope
- Tight timeline

**When This Fails:**
- Inexperienced team
- Unclear vision
- Large scope
- Exploratory development

**Assessment Criteria:**
**Score 5:** Building final game from day one, experienced team
**Score 3:** Some prototyping, clear transition to production
**Score 1:** Extensive prototyping phase, unclear transition

---

### 2. Always Maintain Constantly Shippable Code

**The Principle:**
"It's incredibly important that your game can always be run by your team. We are our own best testing team and should never allow anyone else to experience bugs or see the game crash."

**Why It Matters:**
- Everyone plays the game daily
- Bugs caught immediately
- No "broken build" days
- Continuous feedback on feel

**Implementation:**
- Builds automatically every commit
- Everyone tests before committing
- "If team members can't run the game, you're paying people to sit around"

**The Cost of Broken Builds:**
```
1 broken build = 1 hour × 10 people = 10 hours wasted
5 broken builds per week = 50 hours = 1.25 person-weeks
Annual cost: ~60 person-weeks wasted
```

**Assessment Criteria:**
**Score 5:** Always playable, auto-build, pre-commit testing
**Score 3:** Mostly playable, occasional broken builds
**Score 1:** Frequent broken builds, long fix times

---

### 3. Bulletproof Your Engine by Providing Defaults Upon Load Failure

**The Principle:**
When assets fail to load, provide sensible defaults rather than crashing.

**Implementation Examples:**
- Missing texture → Checkerboard pattern
- Missing model → Placeholder box
- Missing sound → Silence (log warning)
- Missing level → Default test map

**Why It Matters:**
- Development continues despite missing assets
- Easy identification of problems (checkerboard obvious)
- Artists/designers can work independently
- Crashes only on truly critical failures

**Assessment Criteria:**
**Score 5:** Comprehensive default system, never crashes on missing assets
**Score 3:** Some defaults, occasional crashes
**Score 1:** Frequent crashes on missing assets

---

### 4. Keep Your Code Absolutely Simple

**The Principle:**
"Keep looking at your functions and figure out how to simplify further."

**Carmack's Code Philosophy:**
- Functions should fit on one screen
- Indentation depth < 3 levels
- Junior developers should understand it
- No clever tricks—just clear code

**Simplicity Metrics:**
- Function length: < 50 lines ideal
- Cyclomatic complexity: Low
- Nesting depth: < 3 levels
- Variable scope: Minimal

**The Refactoring Cycle:**
1. Write working code
2. Look for complexity
3. Simplify through better abstraction
4. Repeat until code "flows"

**Assessment Criteria:**
**Score 5:** Functions < 50 lines, < 3 indentation, clear to juniors
**Score 3:** Mostly simple, some complex sections
**Score 1:** Complex throughout, requires expert to read

---

### 5. Great Tools Help Make Great Games

**The Principle:**
"Spend as much time on tools as possible."

**id Software Tools:**
- **TED5** (Wolfenstein 3D editor) - Romero
- **DoomEd** (Doom level editor) - Romero  
- **QuakeEd** (Quake level editor) - Romero
- **Engine debug tools** - Carmack

**Tool Investment:**
- Romero spent 30-40% of time on tools
- Fast iteration enables experimentation
- Designer independence from programmers
- Community modding through tool release

**Tool Requirements:**
- WYSIWYG whenever possible
- Fast iteration (save → test < 30 seconds)
- Clear error messages
- Undo/redo support
- Export directly to game format

**Assessment Criteria:**
**Score 5:** Dedicated tools, fast iteration, designer independence
**Score 3:** Some tools, acceptable iteration time
**Score 1:** Manual processes, slow iteration, programmer dependency

---

### 6. We Are Our Own Best Testing Team

**The Principle:**
"We should never allow anyone else to experience bugs or see the game crash."

**Daily Practice:**
- Everyone plays the game daily
- Developers find bugs while playing
- Immediate feedback on changes
- No QA-developer communication lag

**Why It Works:**
- Developers understand context
- Bugs fixed immediately (see Principle 8)
- Feel problems caught early
- Team alignment on quality

**When External QA Needed:**
- Console certification requirements
- Compatibility testing (hardware/OS)
- Localization testing
- Accessibility testing

**Assessment Criteria:**
**Score 5:** Team plays daily, finds bugs before QA
**Score 3:** Some internal testing, relies partly on QA
**Score 1:** Heavy QA reliance, developers don't play

---

### 7. Don't Waste Others' Time

**The Principle:**
"Test thoroughly before checking in code."

**Implementation:**
- Full playtest before commit
- Code review for critical systems
- No "commit and pray"
- Take ownership of changes

**The Multiplier Effect:**
```
1 bad commit breaks 5 people for 1 hour = 5 hours wasted
If committer tested 10 minutes → 5 hours saved
ROI: 30:1 on testing time
```

**Testing Checklist Before Commit:**
- [ ] Compiles without warnings
- [ ] Game runs without crashes
- [ ] Affected systems work as expected
- [ ] No obvious regressions
- [ ] Performance acceptable

**Assessment Criteria:**
**Score 5:** Comprehensive pre-commit testing, rare breaks
**Score 3:** Basic testing, occasional breaks
**Score 1:** Minimal testing, frequent breaks

---

### 8. As Soon as You See a Bug, You Fix It

**The Principle:**
"Do not continue on. If you don't fix your bugs your new code will be built on a buggy codebase."

**The Compounding Problem:**
```
Day 1: 1 bug
Day 7: 5 bugs (built on the first)
Day 30: 50 bugs (cascading from early issues)
```

**No Exceptions:**
- No TODO comments
- No "known issues" list
- No "we'll fix it in polish"
- No bug tracker (bugs don't live long enough)

**When to Defer:**
- Feature requests (not bugs)
- Performance optimizations (if above threshold)
- Platform-specific issues (if not target platform)

**Assessment Criteria:**
**Score 5:** Bugs fixed immediately, always shippable
**Score 3:** Bug tracking, scheduled fixes
**Score 1:** Accumulating known issues, "fix later" culture

---

### 9. Write Your Code for This Game Only

**The Principle:**
"Not for a future game. You're going to be writing new code later because you'll be smarter."

**Why This Works:**
- Simpler code (no hypotheticals)
- Faster development (no abstraction overhead)
- Better fit for actual requirements
- Learn lessons for next project

**The YAGNI Rule:**
"You Aren't Gonna Need It"

**Example Violations:**
- "What if we want to support 16 players?" (Game is 4-player)
- "What if we port to mobile?" (PC-only currently)
- "What if we add vehicles?" (FPS with no vehicle design)

**When to Abstract:**
- Current requirement is clear
- Multiple current uses exist
- Abstraction simplifies existing code

**Assessment Criteria:**
**Score 5:** Code serves current game only, no speculation
**Score 3:** Some future-proofing, mostly current-focused
**Score 1:** Heavy abstraction for hypothetical features

---

### 10. Encapsulate Functionality

**The Principle:**
"Ensure design consistency. This minimizes mistakes and saves design time."

**Implementation:**
- Consistent interfaces
- Standard patterns
- Clear ownership boundaries
- Minimal cross-dependencies

**Examples:**
- All entities use same update interface
- All weapons follow same firing pattern
- All pickups use same collection logic
- All enemies use same AI framework

**Benefits:**
- Bugs fixed once fix everywhere
- New content follows patterns
- Onboarding easier
- Maintenance simpler

**Assessment Criteria:**
**Score 5:** Clear encapsulation, consistent interfaces
**Score 3:** Some encapsulation, occasional inconsistency
**Score 1:** Ad-hoc implementations, no patterns

---

### 11. Programming Is a Creative Art Form Based in Logic

**The Principle:**
"Every programmer is different. It's the output that matters."

**Respecting Individual Style:**
- No coding style mandates (within reason)
- Trust experienced developers
- Focus on results, not process
- Allow creative solutions

**What Matters:**
- Code works correctly
- Code is maintainable
- Code meets performance requirements
- Code fits the architecture

**What Doesn't Matter:**
- Brace style (within team)
- Naming conventions (if consistent within file)
- Comment verbosity (if code is clear)
- Individual workflow

**Assessment Criteria:**
**Score 5:** Output-focused, respects individual styles
**Score 3:** Some style guidelines, reasonable flexibility
**Score 1:** Rigid style enforcement, process over output

---

## The "Always Shippable" Methodology

### Daily Practice

**Morning:**
1. Pull latest code
2. Compile and test
3. Play for 15-30 minutes
4. Note any issues

**Development:**
1. Implement feature/fix
2. Test thoroughly
3. Play game with change
4. Commit if stable

**Evening:**
1. Final build test
2. Quick playthrough
3. Verify stability
4. Leave shippable build

### Build Infrastructure

**Automated:**
- Compile on every commit
- Run automated tests
- Package builds
- Distribute to team

**Manual:**
- Full playthrough weekly
- Feature complete testing
- Performance profiling
- Stability verification

---

## When Features Get Cut

### The Wolfenstein 3D Example

**Designed and Implemented:**
- Stealth mechanics
- Body dragging
- Quiet looting
- Chest searching

**All Cut Despite Being Functional**

**Reasoning:** "When we got to actions that were not just run and gun, we knew that is not what this game's strength is. Slowing you down was anti the focus of the game."

### Decision Framework

**Ask:**
1. What is the "soul" of this game?
2. Does this feature serve that soul?
3. Does this feature fight against the core?
4. Would the game be better without it?

**If Yes to #3 or #4:** Cut it, regardless of:
- Time invested
- How cool it is
- How hard it was
- How much you like it

### Assessment Criteria

**Score 5:** Clear soul, features aligned, cuts made when needed
**Score 3:** Mostly focused, some scope creep
**Score 1:** Feature bloat, unclear identity

---

## The id Software Work Culture

### Intensity

**Hours:** Long but sustainable
**Focus:** Deep work, minimal meetings
**Environment:** Shared office, immediate communication
**Breaks:** Playing games together

### Collaboration

**Carmack:** Engine and technical systems
**Romero:** Tools, levels, design direction
**Adrian Carmack:** Art direction and assets
**Tom Hall (early):** Design documentation and ideas

**No Formal Roles:**
- Everyone contributes where needed
- Natural expertise-based division
- Rapid decision-making
- Trust in individual judgment

### Learning

**Constant Research:**
- Carmack studied academic papers
- Team analyzed competitor games
- Experimentation encouraged
- Share learnings immediately

---

## Summary: Implementation Checklist

**Core Principles:**
- [ ] No prototypes—build final game
- [ ] Always shippable code
- [ ] Defaults on asset load failure
- [ ] Simple, readable code
- [ ] Great tools for fast iteration
- [ ] Team is best QA
- [ ] Test before committing
- [ ] Fix bugs immediately
- [ ] Write for this game only
- [ ] Encapsulate consistently
- [ ] Respect creative individuality

**Process:**
- [ ] Daily playthroughs
- [ ] Immediate bug fixes
- [ ] Fast iteration cycles
- [ ] Clear feature focus
- [ ] Ruthless cutting of off-soul features
- [ ] Small, focused team
- [ ] Expertise-based collaboration
