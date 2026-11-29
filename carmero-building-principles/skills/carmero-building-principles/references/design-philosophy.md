# Design Philosophy

The foundational design philosophy of John Carmack and John Romero from their id Software partnership (1990-1996).

## The Partnership

**John Carmack:** Technical visionary focused on engines, performance, and systems programming
**John Romero:** Design architect focused on gameplay, tools, and player experience

Their complementary philosophies: **Technical excellence serves gameplay**.

## Core Philosophy

### 1. If It's Not Fun, It's Not Done

**Romero's Prime Directive:** The action itself must be enjoyable, not just the outcome.

```
Wrong: Fun emerges after 10 hours of progression
Right: Fun exists in the first 30 seconds
```

**Test:** Can you play the core loop for 100 repetitions and still enjoy it?

**Application:**
- Prototype the core action first
- If shooting/moving/fighting isn't fun, fix it before adding features
- Don't rely on story, graphics, or progression to "make it fun later"

### 2. Technical Excellence Serves Gameplay

**Carmack's Technical Philosophy:** Build engines that enable great gameplay, not impressive technology demos.

From Carmack: "Make sure the core play is consistent and strong, then let that idea play out against different environments and challenges."

**Priority Order:**
1. Gameplay feel (responsiveness, speed, control)
2. Performance (locked 60fps)
3. Features (only what serves the core)
4. Graphics (sacrificed for performance)

**Example:** Doom's pseudo-3D engine wasn't the most advanced technology in 1993, but it was the smoothest, fastest, and most responsive—which made the gameplay feel incredible.

### 3. Know Your Game's Soul

**Romero on Wolfenstein 3D cuts:** "When we got to actions that were not just run and gun, we knew that is not what this game's strength is. Slowing you down was anti the focus of the game."

**Decision Framework:**
- What is the "soul" of this game?
- Does this feature serve that soul?
- If not, cut it—even if it's functional and took time to build

**Wolfenstein Example:**
- Designed: Stealth, body dragging, quiet looting, searching corpses
- Cut: All of it
- Reason: The soul was "high-speed never-before-seen rendering and movement"

### 4. Speed Is Gameplay

**From Romero:** "Speed of movement and smoothness of the engine were critical—the acceleration, friction to stop, strafing speed, mouse movement being rock solid."

**id Software Movement Philosophy:**
- **One speed: FAST** (Doomguy at ~57 mph)
- Instant response to input (no acceleration curves in early id games)
- Movement is offensive capability, not just traversal
- Combat becomes spatial dance requiring constant motion

**Compare to contemporaries:**
- Duke Nukem 3D: More realistic, weighted movement
- Doom: Slippery, momentum-based, faster
- Result: Doom's combat felt more dynamic

### 5. Player Empowerment Over Challenge

**Romero's Philosophy:** "A really cool shooter comes down to shooting, and having the ability to use skill to do that. I'm not a fan of artificial limitations."

**Design Principles:**
- Give players powerful tools
- Enable skill expression through mechanics (not just aim)
- Abundant ammo allows weapon choice freedom
- Fast movement enables positional skill
- No reload mechanics—continuous action

**Power Fantasy Elements:**
- Fast movement (defense through mobility)
- Devastating weapons (offense through choice)
- Aggressive enemy AI (challenges skill, not patience)

### 6. Every Weapon Must Stay Useful

**Romero's Balance Philosophy:** "Every weapon in Doom is always useful. You do not wipe out the previous gun because you got a better one."

**Implementation:**
- Weapons differentiated by situation, not power
- Pistol remains viable for precise shots
- Shotgun for close combat
- Rocket launcher for crowds (with splash damage risk)
- Each weapon has a niche that stays relevant

**Modern Critique from Romero:** "The more weapons you throw in there, the more you're playing an inventory game. I would rather have fewer things with more meaning."

### 7. Simplicity Over Complexity

**Carmack's Code Philosophy:** "Keep your code absolutely simple. Keep looking at your functions and figure out how to simplify further."

**Design Application:**
- Few mechanics, deep mastery
- Emergent complexity from simple systems
- No feature bloat
- Mechanics you can explain in one sentence

**Example:** Doom's core mechanics fit on one screen:
- Movement (8 directions + mouse look)
- Shooting (click)
- Weapon switching (number keys)
- Use (spacebar)

### 8. Build First Level Last

**Romero's Teaching Method:** "Finish the first level last. Because then you've learned everything about the game's level design, and you're going to put it all in the first level."

**E1M1 as Masterclass:**
- Started early but completed last
- Teaches movement, shooting, doors, hazards, secrets
- No tutorial—environmental teaching
- Demonstrates every principle learned during development

### 9. No Prototypes—Polish As You Go

**id Software Process:** "There's no testing. It's like, here's the game that we're going to make... There's no way to do any prototyping if you're going to get done in two months with four people."

**Requirements:**
- Team has extensive prior experience
- Can visualize outcomes mentally
- Fixes bugs immediately
- Maintains shippable code always

**From Romero:** "Make the code polished and working, in order to maintain production code. As soon as you see a bug, you fix it. Do not continue on."

### 10. Contrast Creates Rhythm

**Romero's Design Principle:** "Use contrast everywhere—between light and dark areas, cramped and open spaces, different heights."

**Application:**
- Vary intensity: quiet exploration → intense combat → reward
- Vary space: tight corridors → open arenas
- Vary verticality: flat rooms → multi-level spaces
- Vary lighting: bright outdoor → dark dungeon

**Purpose:** Creates natural rhythm without artificial pacing mechanics

## The Evolution

### Wolfenstein 3D (1992)
**Lesson:** Speed + simplicity = fun
- Cut stealth to focus on action
- One mechanic executed perfectly
- Technical limitations forced focus

### Doom (1993)
**Breakthrough:** Non-linear design + weapon variety
- Horseshoe layouts
- Every weapon stays useful
- Secrets reward exploration
- Multiplayer "deathmatch" invented

### Quake (1996)
**Technical leap, philosophical split:**
- True 3D required different design approaches
- Carmack: Engine-first development
- Romero: Design-driven features
- Led to Romero's departure—philosophical differences on what "fun-first" meant in 3D space

## Key Philosophical Differences from Peers

| Aspect | id Software | Industry Standard |
|--------|-------------|-------------------|
| **Priority** | Gameplay feel first | Graphics first |
| **Movement** | Extremely fast | "Realistic" speed |
| **Weapons** | All stay useful | Linear power progression |
| **Levels** | Non-linear guidance | Linear corridors or open worlds |
| **Story** | Minimal, environmental | Cutscenes and exposition |
| **Difficulty** | Skill-based, fair | Artificial gates |

## The "id Feel"

Identifiable across all id FPS titles:
- Instant response to input
- Movement faster than contemporary games
- No interruptions to action flow
- Weapon switching without animation delay
- Health/ammo pickups, no regeneration
- Fast doors that open on approach
- Clear visual feedback for damage
- Aggressive enemy AI that closes distance

## Modern Applications

**What Still Applies:**
- Core action loop must be fun independently
- Responsiveness and frame rate are non-negotiable
- Every mechanic should serve the game's soul
- Speed can be gameplay, not just traversal
- Cut features that fight the core identity

**What May Need Adaptation:**
- Team size (id did it with 4-8 people)
- No prototyping (only works with extensive experience)
- Minimal story (market expectations have shifted)
- Mouse + keyboard only (controller support matters)

## Summary Quotes

**On Fun (Romero):** "If it's not fun, it's not done."

**On Technology (Carmack):** "Story in a game is like story in a porn movie. It's expected to be there, but it's not that important."

**On Focus (Carmack):** "Make sure the core play is consistent and strong, then let that idea play out."

**On Speed (Romero):** "You're always moving forward. Speed of the acceleration, friction to stop, strafing speed, mouse movement being rock solid."

**On Cutting Features (Romero):** "We knew that slowing you down was anti the focus of the game."

**On Balance (Romero):** "Every weapon in Doom is always useful."

**On Level Design (Romero):** "Always change floor height when changing floor textures. Use contrast everywhere."

**On Process (Romero):** "As soon as you see a bug, you fix it. Do not continue on."

**On Simplicity (Carmack):** "Keep your code absolutely simple."

**On Performance (Carmack):** "I fought the crusade for 60fps locked frame-rate."
