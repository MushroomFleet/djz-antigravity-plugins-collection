# The Carmack-Romero FPS Design Principles: Research Report

This document synthesizes the documented principles, quotes, and practices of John Carmack and John Romero from their id Software partnership (1990-1996) that established the foundational design methodology for first-person shooter games.

## The Partnership

**John Carmack:** Technical visionary focusing on engine development, performance optimization, and systems programming. Started each generation with a blank slate, researched academic papers, prioritized 60fps above all else.

**John Romero:** Design architect focusing on gameplay feel, level design, tool development, and player experience. Created editors (TED5, DoomEd, QuakeEd), established level design methodology, championed "if it's not fun, it's not done."

**Complementary Philosophy:** Technical excellence serves gameplay. Neither subordinates the other—both are essential.

---

## Core Design Principles

### 1. If It's Not Fun, It's Not Done (Romero)

The action itself must be enjoyable, not just the outcome or progression.

**Test:** Can you play the core 30-second loop 100 times and still enjoy it?

**Application:** If shooting/moving/combat isn't inherently fun, fix it before adding features. Don't rely on story, graphics, or progression to "make it fun later."

### 2. Technical Excellence Serves Gameplay (Carmack)

Build engines that enable great gameplay, not impressive technology demos.

**Quote:** "Make sure the core play is consistent and strong, then let that idea play out against different environments and challenges."

**Priority Order:**
1. Gameplay feel (responsiveness, speed, control)
2. Performance (locked 60fps)
3. Features (only what serves the core)
4. Graphics (sacrificed for performance)

### 3. Know Your Game's Soul

**Wolfenstein 3D Example:** Designed stealth, body dragging, quiet looting, chest searching. All cut despite being functional.

**Reason:** "When we got to actions that were not just run and gun, we knew that is not what this game's strength is. Slowing you down was anti the focus of the game."

**Framework:**
1. What is the soul of this game?
2. Does this feature serve that soul?
3. If not, cut it—even if functional and time-invested

### 4. Speed Is Gameplay (Romero)

"Speed of movement and smoothness of the engine were critical—the acceleration, friction to stop, strafing speed, mouse movement being rock solid."

- Doomguy: ~57 mph
- One speed: FAST
- Instant response to input
- Movement as offensive capability
- Combat as spatial dance

### 5. Player Empowerment Over Challenge (Romero)

"A really cool shooter comes down to shooting, and having the ability to use skill to do that. I'm not a fan of artificial limitations."

**Elements:**
- Fast movement (defense through mobility)
- Devastating weapons (offense through choice)
- Abundant ammo (enables choice)
- No reload mechanics (continuous action)
- Aggressive AI (challenges skill, not patience)

### 6. Every Weapon Must Stay Useful (Romero)

"Every weapon in Doom is always useful. You do not wipe out the previous gun because you got a better one."

**Implementation:**
- Weapons differentiated by situation, not power
- Pistol viable for precise shots
- Shotgun for close combat
- Rocket launcher for crowds (with risk)
- Each weapon has enduring niche

**Modern Critique:** "The more weapons you throw in there, the more you're playing an inventory game. I would rather have fewer things with more meaning."

---

## Carmack's Technical Principles

### 60fps Locked Frame Rate

**Quote:** "I fought the crusade for 60fps locked frame-rate... there are significant sacrifices that get made along the way."

**Rules:**
- Worst-case performance matters more than average-case
- Sacrifice graphics for performance always
- Variable performance (90fps average, 30fps dips) worse than locked 60fps

### Latency Obsession

**Thresholds:**
- < 20ms: Imperceptible
- 20-50ms: Subtle but responsive
- 50-100ms: Noticeable lag
- 100ms+: Unacceptable

**Quote:** "I can send an IP packet to Europe faster than I can send a pixel to the screen. How f'd up is that?"

**Techniques:**
- Late frame scheduling (sample input just before render)
- View bypass (rendering uses newer input than simulation)
- Time warping (post-process to adjust)

### Simplicity Over Cleverness

**Quote:** "Keep your code absolutely simple. Keep looking at your functions and figure out how to simplify further."

**Guidelines:**
- Functions < 50 lines
- Indentation depth < 3 levels
- Junior developers can read it
- Code that "flows down the brain with little resistance"

### YAGNI (You Aren't Gonna Need It)

**Quote:** "It is hard for less experienced developers to appreciate how rarely architecting for future requirements/applications turns out net-positive."

**Rule:** Write code for THIS game only. You'll be smarter for the next one.

### Start Each Generation Fresh

"I start fresh with a blank edit window for each generation... This is the right way—a cohesive whole designed to offer a well-balanced experience."

**Why:**
- You'll be smarter
- No technical debt
- Cohesive design
- New platforms enable new approaches

### Modding Philosophy

**Quote:** "Sharing the code just seems like The Right Thing to Do... Free software that people value adds wealth to the world."

**Implementation:**
- WAD file format (separated content from engine)
- Tool release to community
- Open source engine releases
- Data-driven design

---

## Romero's Level Design Principles

### The Eight Rules

1. **Always change floor height when changing floor textures**
   - Creates visual interest
   - Avoids flat monotony
   - Enables vertical gameplay

2. **Use border textures between wall segments and doorways**
   - "Texturing as placing materials, not wallpaper"
   - Professional vs amateur distinction
   - Visual hierarchy

3. **Be strict about texture alignment**
   - Professional craftsmanship
   - Exception: Intentional misalignment hints secrets

4. **Use contrast everywhere**
   - Light/dark, cramped/open, different heights
   - Creates rhythm and pacing
   - Memorable moments

5. **If players can see outside, they should be able to get there**
   - Visual promises fulfilled
   - Often through secret discovery
   - Breaks trust if violated

6. **Be strict about having several secret areas on every level**
   - "If you build a map without secrets, is it even a level?"
   - Rewards exploration
   - Easy/medium/hard difficulty tiers

7. **Make levels flow so players revisit areas**
   - "Reuse areas... reinforces understanding of space"
   - Creates familiarity
   - Hub-and-spoke patterns

8. **Create easily recognizable landmarks for navigation**
   - No waypoints needed
   - Distinctive architecture
   - Empowers player navigation skill

### The Horseshoe Layout

**Pattern:** Start → (A ↔ B ↔ C) → End

**Result:**
- Forces exploration of 75% naturally
- Illusion of non-linearity
- Designer control maintained
- Used in Doom E1M1, Hexen, Quake
- Became Valve's "Loop" pattern

### Build the First Level Last

**Quote:** "Finish the first level last. Because then you've learned everything about the game's level design."

**E1M1 Proof:**
- Started early for engine testing
- Completed last incorporating all lessons
- Perfect teaching level without tutorial
- Still studied 30+ years later

### Enemy Design as Vocabulary

**Teaching Progression:**
- **Zombies:** Cover, prioritization
- **Imps:** Projectile dodging, distance
- **Pinky:** Circle-strafing, movement
- **Cacodemon:** Vertical awareness
- **Cyberdemon:** Final exam combining all lessons

**Orthogonal Differentiation:** Each enemy serves distinct tactical purpose.

**Doom 2 Counters to Circle-Strafing:**
- Chaingunner: Chips health, forces movement
- Revenant: Homing missiles require attention
- Pain Elemental: Time pressure (danger grows)

---

## id Software Programming Principles

From Romero's GDC 2016 talk "The Early Days of id Software":

1. **No prototypes. Just make the game. Polish as you go.**
2. **Always maintain constantly shippable code.**
3. **Bulletproof your engine by providing defaults upon load failure.**
4. **Keep your code absolutely simple.**
5. **Great tools help make great games.**
6. **We are our own best testing team.**
7. **Don't waste others' time.** (Test before committing)
8. **As soon as you see a bug, you fix it. Do not continue on.**
9. **Write your code for this game only—not for a future game.**
10. **Encapsulate functionality** to ensure design consistency.
11. **Programming is a creative art form based in logic.** Every programmer is different.

### The Always-Shippable Methodology

**Quote:** "It's incredibly important that your game can always be run by your team. We are our own best testing team and should never allow anyone else to experience bugs or see the game crash."

**Practice:**
- Everyone plays daily
- Bugs fixed immediately
- No "known issues" list
- No broken builds

---

## Evolution of Philosophy

### Wolfenstein 3D (1992)

**Lesson:** Speed + simplicity = fun

**Cuts:** Stealth, body dragging, looting—anything slowing the player

**Technical:** Pseudo-3D, 90-degree walls, no height variation

### Doom (1993)

**Breakthrough:** Non-linear design + weapon variety

**Innovations:**
- Horseshoe layouts
- Every weapon stays useful
- Secrets reward exploration
- Multiplayer "deathmatch" (term invented here)
- WAD format modding

**Technical:** Variable heights, non-orthogonal walls, BSP rendering

### Quake (1996)

**Technical leap:** True 3D, polygonal models, hardware acceleration

**Philosophical split:**
- Carmack: Engine-first development
- Romero: Design-driven features
- Led to Romero's departure

**Emergent:** Strafe-jumping from physics "bug" preserved by community

---

## The "id Feel"

Identifiable characteristics across all id FPS:

- Instant response to input
- Movement faster than contemporary games
- No interruptions to action flow
- Weapon switching without animation delay
- Health/ammo pickups, no regeneration
- Fast doors opening on approach
- Clear visual feedback for damage
- Aggressive enemy AI that closes distance

---

## Key Quotes for Reference

### On Fun
**Romero:** "If it's not fun, it's not done."

**Carmack:** "It's looking at a game in its fundamental sense of what you're doing has to be fun."

### On Technology
**Carmack:** "Story in a game is like story in a porn movie. It's expected to be there, but it's not that important."

**Carmack:** "Make sure the core play is consistent and strong, then let that idea play out against different environments and challenges."

### On Speed
**Romero:** "You're always moving forward. Speed of the acceleration, friction to stop, strafing speed, mouse movement being rock solid."

**Romero:** "We boiled the essence down to the speed of the player and got rid of everything that stopped the player from doing that."

### On Performance
**Carmack:** "I fought the crusade for 60fps locked frame-rate."

**Carmack:** "Worst case performance is more important than average case performance."

**Carmack:** "Dropping a frame in VR is like a kick in the head."

### On Latency
**Carmack:** "I can send an IP packet to Europe faster than I can send a pixel to the screen. How f'd up is that?"

### On Simplicity
**Carmack:** "Keep your code absolutely simple. Keep looking at your functions and figure out how to simplify further."

**Carmack:** "Bad programmers worry about the code. Good programmers worry about data structures and their relationships."

### On Balance
**Romero:** "Every weapon in Doom is always useful."

**Romero:** "You should be able to play and finish every single level if you start with the pistol."

### On Level Design
**Romero:** "Always change floor height when changing floor textures. Use contrast everywhere."

**Romero:** "If you build a map without at least one secret area, is it even a level?"

**Romero:** "Finish the first level last. Because then you've learned everything about the game's level design."

### On Process
**Romero:** "As soon as you see a bug, you fix it. Do not continue on."

**Romero:** "Make the code polished and working. If you don't fix your bugs your new code will be built on a buggy codebase."

**Romero:** "Great tools help make great games. Spend as much time on tools as possible."

### On Cutting Features
**Romero:** "When we got to actions that were not just run and gun, we knew that is not what this game's strength is. Slowing you down was anti the focus of the game."

### On Team Size
**Carmack:** "I believe that three programmers, three artists, and three level designers can still create the best games in the world."

**Carmack:** "For any given project, there is some team size beyond which adding more people will actually cause things to take LONGER."

---

## Sources

### Primary Sources
- Carmack's .plan files (1996-2010) archived at GitHub and fabiensanglard.net
- GDC Vault presentations: "The Early Days of id Software" (Romero 2016), Doom Postmortem (2011), Quake Postmortem (2021)
- QuakeCon keynotes (1996-2013)

### Secondary Sources
- "Masters of Doom" by David Kushner (2003)
- "Doom Guy: Life in First Person" by John Romero (2023)
- "Game Engine Black Book" series by Fabien Sanglard

### Technical References
- danluu.com/latency-mitigation/ (Carmack's latency research)
- soulsphere.org/apocrypha/e1m1/ (E1M1 design analysis)
- tomlutzenberger.github.io/id-software-programming-principles/

---

## Application to Modern Development

### What Still Applies
- Core action loop must be fun independently
- Responsiveness and frame rate are non-negotiable
- Every mechanic should serve the game's soul
- Speed can be gameplay, not just traversal
- Cut features that fight the core identity
- Bugs should be fixed immediately
- Small focused teams can create excellence

### What May Need Adaptation
- Team size (4-8 people → larger modern teams)
- No prototyping (requires extensive experience)
- Minimal story (market expectations shifted)
- Mouse + keyboard only (controller support critical)
- Self-publishing (platform requirements)

### The Enduring Wisdom

The Carmack-Romero methodology remains relevant because it focuses on fundamentals: **gameplay feel, technical excellence, and creative focus**. These principles transcend technology generations and apply to any action game development.

**The test remains:** Is it fun? Is it fast? Does every element serve the core? If yes, ship it. If no, fix it or cut it.
