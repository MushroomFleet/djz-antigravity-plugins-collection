# Level Design Principles

John Romero's level design methodology from Doom, Quake, and Hexen development.

## Romero's Eight Rules

### Rule 1: Always Change Floor Height When Changing Floor Textures

**Principle:** Varying heights creates visual interest and avoids flat, boring spaces.

**Why It Matters:**
- Flat levels feel like Wolfenstein 3D's primitive mazes
- Height variation creates natural landmarks
- Vertical gameplay opportunities emerge
- Visual depth improves spatial understanding

**Implementation:**
```
Wrong: Different textures on same flat plane
Right: Different textures at different heights
```

**Assessment:**
- Do texture changes correspond to height changes?
- Are there flat stretches that feel monotonous?
- Does height variation serve gameplay or just aesthetics?

---

### Rule 2: Use Border Textures Between Different Wall Segments and Doorways

**Principle:** "Texturing shouldn't be treated as applying wallpaper but rather as placing different materials on a scene."

**Why It Matters:**
- Distinguishes professional maps from amateur ones
- Creates visual hierarchy
- Helps players understand space boundaries
- Makes transitions clear

**Implementation:**
- Door frames distinct from walls
- Trim around windows
- Borders between material types (metal/stone/wood)

**Assessment:**
- Are transitions between areas visually clear?
- Do borders help or hurt readability?
- Is texture application consistent?

---

### Rule 3: Be Strict About Texture Alignment

**Principle:** Obsessive alignment makes maps look professional.

**Why It Matters:**
- Misalignment screams "amateur"
- Intentional misalignment can hint at secrets
- Consistency shows craftsmanship

**Exception:** Reserve intentional misalignment as a technique to hint at secret areas.

**Assessment:**
- Are textures aligned throughout the level?
- Are intentional misalignments serving a purpose?
- Would a player notice alignment issues?

---

### Rule 4: Use Contrast Everywhere

**Principle:** Between light and dark areas, cramped and open spaces, different heights.

**Why It Matters:**
- Creates rhythm and pacing
- Prevents visual monotony
- Makes memorable moments stand out
- Guides player attention

**Types of Contrast:**

**Spatial Contrast:**
- Tight corridors → Open arenas
- Low ceilings → Cathedral-height spaces
- Single rooms → Interconnected complexes

**Lighting Contrast:**
- Bright outdoor → Dark dungeon
- Flickering emergency lights → Steady illumination
- Sudden darkness after brightness

**Intensity Contrast:**
- Quiet exploration → Intense combat → Relief
- Safe areas → Danger zones
- Puzzle moments → Action moments

**Assessment:**
- Does the level have rhythmic variation?
- Are there memorable high-contrast moments?
- Does contrast serve gameplay or just aesthetics?

---

### Rule 5: If Players Can See Outside, They Should Be able to Get There

**Principle:** Visual promises must be fulfilled with actual accessibility.

**Why It Matters:**
- Breaks player trust if violated
- Creates satisfying exploration loops
- Often fulfilled through secret discovery

**Implementation:**
- Windows show reachable areas
- Distant landmarks become destinations
- Elevated positions show accessible lower areas
- Secret paths connect visible-but-unreachable spaces

**Assessment:**
- Can players reach everything they can see?
- Are visual promises fulfilled?
- Do secrets often reward attempts to reach visible areas?

---

### Rule 6: Be Strict About Having Several Secret Areas on Every Level

**Principle:** "If you build a map without at least one secret area, is it even a level?"

**Why It Matters:**
- Rewards exploration and curiosity
- Increases replayability
- Creates "aha!" moments
- Respects attentive players

**Secret Design Guidelines:**

**Difficulty Tiers:**
- Easy secrets: 50% of players should find
- Medium secrets: 25% of players find
- Hard secrets: < 10% find (rewards dedication)

**Placement:**
- Visible but not obvious (texture misalignment, odd geometry)
- Audio cues (different wall sounds)
- Environmental hints (items pointing direction)
- Never mandatory for progression

**E1M1 Example:**
- Secret 1: Blue armor in courtyard (visible, requires finding entrance)
- Secret 2: Shotgun early (requires looking around)
- Secret 3: Requires thought and observation

**Assessment:**
- Does every level have multiple secrets?
- Are secrets rewarding but not mandatory?
- Do secrets vary in difficulty?

---

### Rule 7: Make Levels Flow So Players Revisit Areas

**Principle:** "Reuse areas in the level as much as possible, as it reinforces the understanding of the space every time the player goes through an area again."

**Why It Matters:**
- Players learn the space deeply
- Creates "home base" feeling
- Makes navigation intuitive
- Reduces asset requirements

**Implementation Patterns:**

**Hub-and-Spoke:**
- Central area with radiating paths
- Return to hub after each objective
- Hub changes over time (new enemies, opened paths)

**Loop-Back:**
- Unlock shortcuts back to start
- Create satisfying circular paths
- Players recognize transformed spaces

**Valve's "Loop" Pattern:**
- Directly inspired by Romero's horseshoe
- Players circle back through altered spaces
- New perspective on familiar areas

**Assessment:**
- Do players revisit areas naturally?
- Does the space feel more familiar over time?
- Are return visits meaningful (not just backtracking)?

---

### Rule 8: Create Easily Recognizable Landmarks for Navigation

**Principle:** Multiple distinct landmarks help players orient themselves without hand-holding.

**Why It Matters:**
- Reduces need for maps or waypoints
- Empowers player navigation skill
- Creates memorable spaces
- Enables mental map building

**Landmark Types:**

**Visual Landmarks:**
- Distinctive architecture (courtyard, cathedral, tech room)
- Unique textures or colors
- Memorable geometry
- Skybox features

**Spatial Landmarks:**
- Central hub
- Vertical shafts
- Long sightlines
- Key intersections

**Gameplay Landmarks:**
- First combat arena
- Major item locations
- Boss fight arena
- Hazardous areas

**Assessment:**
- Can players describe the level using landmarks?
- Are landmarks distinctive and memorable?
- Do landmarks aid navigation without explicit markers?

---

## The Horseshoe Layout Philosophy

### The Pattern

**Core Principle:** "Make sure the player is likely to look at every wall of a room."

**Shape:** Start → (A ↔ B ↔ C) → End

**Result:**
- Forces exploration of 75% of room naturally
- Creates illusion of non-linearity
- Maintains designer control over pacing
- Players feel like they're making choices

### Implementation

**Start:** Single entrance
**Middle:** Horseshoe-shaped exploration with multiple paths
**Convergence:** Paths rejoin before exit
**Exit:** Proceeds to next area

**Examples:**
- Doom E1M1
- Hexen first level
- Quake first level
- Became Valve's "Loop" design pattern

### Why It Works

1. **Player Psychology:** Feels open but has clear goals
2. **Designer Control:** Pacing maintained
3. **Exploration:** Encourages thoroughness
4. **Learning:** Players naturally see most content

**Assessment:**
- Do levels use horseshoe patterns?
- Does exploration feel guided but not linear?
- Do players naturally see most content?

---

## Non-Handholding Player Guidance

### The Philosophy

**Reject:** Waypoints, objective markers, explicit instructions
**Embrace:** Environmental cues, item placement, architecture

### Guidance Techniques

**Item Breadcrumbs:**
- Health/ammo creates natural paths
- Leads new players along intended routes
- Experienced players can skip for speed

**Lighting:**
- Brighter areas draw attention
- Darkness hides optional content
- Flickering lights indicate activity

**Architecture:**
- Funneling corridors → Open choices
- Elevated positions show next objectives
- Doorways frame destinations

**Audio:**
- Monster sounds indicate danger direction
- Mechanical sounds hint at switches/doors
- Silence after combat indicates safety

**Color Coding:**
- Key cards match locked doors
- Red = danger/boss
- Green = safe/health
- Blue = secrets/optional

### Assessment Criteria

**Score 5:** Pure environmental guidance, no explicit markers
**Score 3:** Mostly environmental with some explicit help
**Score 1:** Heavy waypoint/marker reliance

---

## Build the First Level Last

### The Philosophy

**Romero's Rule:** "Finish the first level last. Because then you've learned everything about the game's level design, and you're going to put it all in the first level where you want people to get excited anyway."

### Why It Works

**Early in Development:**
- Don't know what works yet
- Mechanics still being discovered
- Pacing not established

**Late in Development:**
- All lessons learned
- Best practices established
- Teaching methods proven

### E1M1 as Proof

**Timeline:**
- Started early for engine testing
- Revised throughout development
- Completed last incorporating all lessons

**Result:**
- Perfect teaching level
- No explicit tutorial
- Every principle demonstrated
- Still studied 30+ years later

### Assessment Criteria

**Score 5:** First level completed after rest of game
**Score 3:** First level iterated based on learnings
**Score 1:** First level designed first, never revised

---

## Enemy Placement and Combat Flow

### The Vocabulary

**Enemies as Teachers:**

**Zombiemen/Shotgunners:**
- Teach: Cover, prioritization
- Hitscan = immediate threat

**Imps:**
- Teach: Projectile dodging, distance management
- First "real" demon

**Pinky Demons:**
- Teach: Circle-strafing, constant movement
- Pure melee, fast charge

**Cacodemons:**
- Teach: Vertical awareness
- Flying, requires looking up

**Mancubus:**
- Teach: Spread patterns, splash damage
- Area denial

**Cyberdemon:**
- Final exam: All lessons combined
- Rocket dodging + sustained evasion

### Orthogonal Differentiation

**Principle:** Each enemy serves a distinct tactical purpose.

**Doom 2 Additions:**
- **Chaingunner:** Chips health, forces movement
- **Revenant:** Homing missiles require attention
- **Pain Elemental:** Time pressure (danger grows with time)

**Purpose:** Counter simple circle-strafing, force adaptation

### Assessment Criteria

**Score 5:** Enemies orthogonally differentiated, teaching progression clear
**Score 3:** Some enemy variety, partial differentiation
**Score 1:** Similar enemies, unclear purpose

---

## The E1M1 Masterclass

### Breakdown of Perfect Level Design

**Starting Area (Sandpit):**
- Safe on lower difficulties
- Barrels for target practice
- Teaches basic movement

**First Stairs:**
- Demonstrates variable floor heights
- Pulsing lights show engine capabilities
- No enemies = safe learning

**First Door:**
- Teaches "use" key
- Must learn before leaving safety

**First Combat:**
- Distant zombies
- Slow, non-threatening
- Safe introduction

**Nukage Room:**
- Teaches damaging floors
- Imps at elevated distance
- Safe to observe before engaging

**Exit Room Imp:**
- First face-to-face encounter
- "Mini-boss" moment
- Barrel nearby teaches strategic usage

### Why It Works

**No Tutorial Text:**
- Everything taught through environment
- Player learns by doing
- Failure is safe and immediate

**Progressive Challenge:**
- Safe → Observed threat → Distant threat → Close threat
- Each step builds confidence

**Secrets Teach Exploration:**
- Easy secrets reward curiosity
- Hard secrets reward dedication
- Visual promises fulfilled

### Assessment Criteria

**Score 5:** Teaching through environment, progressive challenge, no handholding
**Score 3:** Some environmental teaching, some explicit instruction
**Score 1:** Heavy tutorial, text instructions, slow teaching

---

## Summary: Level Design Checklist

**Romero's Eight Rules:**
- [ ] Floor height changes with texture changes
- [ ] Border textures between wall segments
- [ ] Strict texture alignment (intentional breaks only)
- [ ] Contrast everywhere (light, space, height, intensity)
- [ ] Visible areas are reachable (often through secrets)
- [ ] Multiple secrets on every level
- [ ] Levels flow with area revisiting
- [ ] Recognizable landmarks for navigation

**Advanced Patterns:**
- [ ] Horseshoe layouts for guided exploration
- [ ] Non-handholding guidance (items, lighting, architecture)
- [ ] First level completed last
- [ ] Enemies orthogonally differentiated
- [ ] Progressive teaching through environment
- [ ] Secrets reward but never mandatory
- [ ] Combat arenas with space for movement
- [ ] Return paths unlock shortcuts
