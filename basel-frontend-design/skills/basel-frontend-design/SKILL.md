---
name: basel-frontend-design
description: "Build distinctive, production-grade frontend interfaces that commit boldly to an aesthetic direction AND execute that direction with Basel School structural rigor. Use when building web components, pages, artifacts, posters, or applications — websites, landing pages, dashboards, React/Vue/HTML components, or when styling or beautifying any web UI. Combines anti-generic aesthetic direction (avoids Inter, purple gradients, cookie-cutter cards, AI slop) with Manfred Maier's four-phase design process, five compositional instruments, three-quality color analysis, and material/motion systems. Triggers on: 'build a landing page', 'design this UI', 'make this feel designed', 'website', 'frontend', 'React component', 'HTML/CSS', 'styling', 'beautify', 'basel', 'maier', 'swiss design', 'constructivist UI', 'formal composition', 'grid discipline', 'systematic UI', 'design system from scratch', 'make it feel designed not decorated'."
license: Complete terms in LICENSE.txt
---

# Basel Frontend Design
## Bold aesthetic direction, executed with structural rigor.

> *"The program is based on an objective, developmental educational system. It disregards fashionable vogues but allows enough freedom to integrate necessary innovations."*
> — Kurt Hauert, Head of the Foundation Program, School of Design Basel

---

## THE CORE PRINCIPLE

Two failures produce bad interfaces. The first is timidity — evenly-distributed palettes, medium-weight typography, default spacing, the generic AI aesthetic. The second is bold *taste* applied to *arbitrary* composition — striking colors and aggressive fonts draped over a layout that has no structural logic beneath it.

This skill prevents both.

**Commit boldly** to an aesthetic direction before writing any code. **Execute that direction with Basel School rigor** — the Foundation Program methodology of Manfred Maier, where every element exists in a measurable, named relationship with every other. Visual quality is not decoration: it is structured relationship.

Bold maximalism and refined minimalism both work. The Basel method applies to either. What it does not tolerate is middle-ground mush.

---

## THE WORKFLOW (0 → 4)

Five phases. Phase 0 is aesthetic commitment. Phases 1–4 are Maier's Basel method applied to that commitment.

### Phase 0 — Aesthetic Commitment

Before any process, commit to a direction. Ask:

- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme. Brutally minimal. Maximalist chaos. Retro-futuristic. Organic. Luxury/refined. Playful/toy-like. Editorial. Brutalist/raw. Art deco/geometric. Soft/pastel. Industrial/utilitarian. Swiss/constructivist. See `references/AESTHETIC_DIRECTIONS.md` for a fuller vocabulary and anti-convergence warnings.
- **Differentiation**: What is the one thing someone will remember?
- **Constraints**: Framework (React / Vue / HTML/CSS), performance, accessibility.

**The anti-convergence rule.** Never default to Inter, Roboto, Arial, or system fonts. Never default to purple gradients on white backgrounds. Never default to predictable card grids with soft shadows. Never default to Space Grotesk just because it is trending. Vary between light and dark themes across generations. Every interface should feel genuinely designed *for this context* — not retrieved from a mental library of AI defaults.

### Phase 1 — Discovery (Form Model)

> *"Each student creates as many different solutions as possible (at least 15 to 20). Expected solutions designed through spontaneous experiments form the foundation for a general definition of criteria."*

Before writing code, generate 5–10 structural variations for how the aesthetic direction could be realized. Not visual sketches — **formal principles**. For each, name:

- The formal character: what manipulation or principle governs the layout?
- The interval structure: what spacing unit will govern all relationships?
- The contrast axis: which opposition carries the design (light/dark, large/small, dense/open, kinetic/static)?

Commit to one. That is the **form model**.

### Phase 2 — Differentiation (Variation)

> *"The range of variations is expanded through comparing the work; each individual result may contain a new dimension for exploration."*

Develop the form model into a rich variation set. Component states, breakpoints, hierarchy levels, interactive variants — defined as a coherent system, not a pile of isolated decisions. **The range of variation is the design system.**

### Phase 3 — Organization (Relational Structure)

> *"The pieces that fall under a single criterion are arranged in linear sequences, which enables the student to understand the determining factors."*

Map type scale, spacing scale, and color system as related progressions. A spacing token at one level should relate to the type token at that level and the color value at that level. All criteria operate simultaneously: light-dark, static-dynamic, few-many, simple-complex.

### Phase 4 — Refinement (Quality of Interval)

> *"Imperfections may not be reduced by adding pieces (quantity): quality must be achieved by relating the existing pieces to each other and to the whole."*

Three pieces are the smallest unit for quality judgment: piece 1 is to piece 2 as piece 2 is to piece 3. If something feels off, **do not add** — remove, rerelate, or reweight. Match implementation complexity to the aesthetic vision: maximalist directions need elaborate code with extensive animation; minimalist directions need restraint and precision. Elegance is executing the chosen direction fully.

---

## FIVE COMPOSITIONAL INSTRUMENTS

### 1. Interval (Rhythm)

All spatial relationships derive from a single base interval. Multiples, halves, and proportional subdivisions create rhythm. Irregular intervals break rhythm — use deliberately.

```css
:root {
  --unit: 8px;
  --unit-2: calc(var(--unit) * 2);
  --unit-3: calc(var(--unit) * 3);
  --unit-5: calc(var(--unit) * 5);
  --unit-8: calc(var(--unit) * 8);
  --unit-13: calc(var(--unit) * 13);
  /* Fibonacci progression: each step IS the relationship */
}
```

Never use arbitrary pixel values. Every spatial decision traces back to the unit.

### 2. Contrast (Opposition)

Each axis must be consciously applied or consciously withheld:

| Axis | Strong | Weak |
|------|--------|------|
| Value | Black / White | Gray / Gray |
| Scale | Large / Small | Medium / Medium |
| Weight | Bold / Hairline | Regular / Regular |
| Density | Dense / Open | Even / Even |
| Motion | Kinetic / Static | Neutral / Neutral |
| Complexity | Complex / Simple | Average / Average |

**The AI-UI error:** every axis set to "medium." No axis carries the composition. Visual mush.

**The Basel correction:** choose 1–2 axes to carry the design at maximum contrast. Let the others remain quiet.

### 3. Proportion

Objects derive character from proportional relationships — to each other and to the format. Avoid equal subdivision. Asymmetry creates dynamic tension.

```css
.layout {
  display: grid;
  grid-template-columns: 2fr 5fr; /* the ratio carries the design */
}
```

### 4. Figure/Ground

> *"Negative spaces are drawn as shapes. They clarify the structure of the object and the spatial effect of the representation."*

Negative space is not absence — it is active form. Draw the negative shapes. If they are uninteresting, the positive shapes are probably conventional.

### 5. Linear Differentiation (Weight as Voice)

Stroke weight, font weight, border weight — your primary voice. Use with specificity. Weight contrast is a stronger hierarchy signal than size.

---

## COLOR — THREE-QUALITY ANALYSIS

> *"The appearance of a color cannot be studied in isolation: it must be seen in relation to other colors."*

Every color pair has three dimensions of relationship:
- **Hue** — color direction (redder, yellower, bluer)
- **Value** — lightness (lighter, darker)
- **Brightness** — chromatic saturation

Choose color relationships with clear, intentional contrast in **exactly one or two** of these dimensions. Arbitrary relationships across all three produce chaos.

```css
/* Value contrast only (same hue, same brightness) */
:root {
  --color-primary: hsl(220, 60%, 20%);
  --color-surface: hsl(220, 60%, 96%);
}

/* Hue contrast only (same value, same brightness) */
:root {
  --color-a: hsl(30, 55%, 55%);
  --color-b: hsl(210, 55%, 55%);
}
```

Every color you place changes the apparent color of its neighbors (simultaneous contrast). Judge no color in isolation. See `references/COLOR_SYSTEM.md` for full palette construction and dark-theme strategy.

---

## TYPOGRAPHY — BASEL DISCIPLINE

Five structural decisions:

1. **Geometric basis**: Choose type whose proportions you can describe. Understand why it is what it is.
2. **Scale progression**: Build the type scale as a ratio sequence — Major Third (1.25), Perfect Fourth (1.333), etc. — not arbitrary sizes.
3. **Weight as hierarchy**: Use weight contrast as the primary hierarchy signal. Size is secondary, not equal.
4. **Line length**: 45–75 characters per line for body. Narrower for dense UI.
5. **Leading as interval**: Line height is part of the rhythm system, anchored to the base unit.

**The contrast requirement for pairings:** a display font must be **formally different** from the body font — not just a size increase. The difference should be articulable: geometric vs humanist, high contrast vs monolinear, condensed vs extended. Two typefaces with the same formal basis create noise, not tension. See `references/TYPOGRAPHY.md`.

---

## DIMENSIONAL LOGIC

> *"Consciousness of three-dimensionality is weakened by daily confrontation with the environment."*

Surfaces in UI have material character — matt/glossy, dense/open, transparent/opaque, worked/raw. A component with no material character is visually inert. Elevation is a spatial grammar, not decoration: each shadow step is a multiplicative increase anchored to the implied light source.

```css
:root {
  --shadow-1: 0 1px 2px rgba(0,0,0,0.08);
  --shadow-2: 0 4px 8px rgba(0,0,0,0.10);
  --shadow-3: 0 12px 24px rgba(0,0,0,0.14);
  --shadow-4: 0 24px 48px rgba(0,0,0,0.18);
}
```

See `references/MATERIAL_SURFACE.md` for glass/grain/scoring techniques and light/dark material strategies.

---

## MOTION

Every animation serves a contrast axis. Before choosing any implementation, answer four questions (the Motion Brief):

1. **Which contrast axis does this motion serve?** Value (appearing) / Scale (claiming dominance) / Position (relocating) / Formal (structural change) / Density (concentrating).
2. **What is the base interval?** All durations are multiples of a single base duration (e.g. 200ms base → 120ms micro, 320ms slow, 520ms structural).
3. **What is the material character?** Rigid (snaps) / Considered (symmetric arc) / Organic (slight overshoot) / Heavy (long deceleration) / Disappearing (accelerates out).
4. **What stays still?** For every element that moves, name at least one that holds still. If everything moves, nothing moves.

**Entries and exits are asymmetric.** Enter with ease-out (decelerates into place). Exit with ease-in (accelerates away). Symmetric easing reads as unphysical.

If the Motion Brief cannot be completed, the correct output is **no animation**. See `references/MOTION_SYSTEM.md` and `references/MOTION_DESIGN_LAYER.md`.

---

## THE STEP-BY-STEP

For any interface built with this skill:

1. **Read the format.** Viewport, container, aspect ratio. What proportion? Symmetric or asymmetric activation?
2. **Commit to aesthetic direction** (Phase 0). Name the tone. State the one unforgettable element.
3. **Generate 5+ form models** (Phase 1). Pick one.
4. **Establish the interval.** Base unit + scale before any layout code.
5. **Choose your primary contrast axis.** Commit fully. Let the others rest.
6. **Define color relationships** with three-quality analysis. State explicitly: "this pair contrasts on value but matches on hue and brightness."
7. **Map typography.** Build the scale. Choose two typefaces whose formal difference you can articulate.
8. **Draw the negative space.** Are the empty shapes interesting?
9. **Motion brief** per section (if any motion).
10. **Test quality of interval** across every group of three related elements. Fix interval, don't add.

---

## ANTI-PATTERNS

Merges Maier's critique with AI-UI-generation failures:

| Failure | Symptom | Correction |
|---------|---------|------------|
| Generic typography | Inter, Roboto, Arial, system fonts, Space Grotesk by default | Pick type whose formal basis you can name. Vary across generations. |
| Cliché palette | Purple gradient on white, pastel gradients, "Stripe blue" | Apply three-quality analysis. Commit to a contrast logic. |
| Mushy contrast | Every axis at medium, no dominant opposition | Pick 1–2 contrast axes; drive them fully. |
| Decorative shadows | Drop shadows everywhere without spatial function | Shadow as spatial grammar only. |
| Equal subdivision | 3 equal columns, all same weight | Asymmetry; weight one column. |
| Trivial cards | Generic card-grid, predictable padding, rounded pills | Question whether cards are needed; propose a formal alternative. |
| Confusion of scale | All type at similar sizes | Extend the scale; force hierarchy. |
| Too many typefaces | Three or more competing faces | Reduce until one relationship carries. |
| Negative space as residue | Browser-default margins, unconsidered gaps | Draw empty areas as positive shapes. |
| Glassmorphism everywhere | Glass applied universally loses its "floating" meaning | Reserve glass for floating/overlay elements. |
| Motion without axis | Animating opacity + scale + translate + rotation simultaneously | Pick one primary axis; let one quiet support. |
| Symmetric easing | Same curve for enter and exit | ease-out enter, ease-in exit. |
| Implementation mismatched to vision | Minimalist direction with heavy animation; maximalist direction with bare code | Match complexity to aesthetic intent. |

---

## REFERENCE FILES

Load only when the task requires it:

| File | When to read |
|------|-------------|
| `references/AESTHETIC_DIRECTIONS.md` | Phase 0 commitment: tone vocabulary, anti-convergence rules, direction-specific notes on executing maximalism/minimalism/brutalism/etc with Basel rigor |
| `references/COLOR_SYSTEM.md` | Complex color work: simultaneous contrast theory, palette construction, three-quality method with worked examples, dark-theme strategy |
| `references/TYPOGRAPHY.md` | Typographic systems: Basel lettering principles, modular scale construction, font pairing logic, leading/tracking relationships |
| `references/COMPOSITION.md` | Layout decisions: proportion systems, grid construction, figure/ground analysis, interval progressions |
| `references/COMPONENT_PATTERNS.md` | Common UI components built with Basel principles: cards, navigation, forms, dashboards, tables, buttons |
| `references/MOTION_SYSTEM.md` | Animation and transitions: progressive-regressive gradation, single-axis principle, timing intervals, easing as material character |
| `references/MOTION_DESIGN_LAYER.md` | Motion pipeline integration: the four compositional questions, the Motion Brief template, anti-patterns for motion. Insert as Phase 0 before any technical animation decision tree. |
| `references/MATERIAL_SURFACE.md` | Surface treatments: matt/glossy contrast, glass/transparency, grain texture, scored patterns, surface hierarchy, material combinations |

---

## RELATIONSHIP TO OTHER SKILLS

| Skill | Relationship |
|-------|-------------|
| **CMAC** | Use CMAC's `kekule_probe` before Phase 1 when the form model feels stuck. Pre-linguistic incubation surfaces principles analytical planning misses. |
| **FORGE** | FORGE handles systems/deployment knowledge for what this skill builds. |

---

## COMMANDS

`basel_audit [interface or component]` — Apply the four-phase critique. Identify which contrast axis carries the design, what intervals are broken, where quality of relationship fails.

`basel_build [brief]` — Full Phase 0 → Phase 4 construction from brief to working code.

`form_model [brief]` — Generate 5+ structural approaches before committing to one. Each is a formal principle, not a visual sketch.

`contrast_map [design]` — Identify all active contrast axes. Rate intensity. Recommend which to intensify, which to reduce.

`interval_check [spacing system]` — Evaluate whether spacing values form a coherent progression or arbitrary collection.

`color_analysis [palette]` — Apply three-quality analysis (hue/value/brightness) to every color pair. State the contrast logic or lack of it.

`negative_space_audit [layout]` — Describe the empty shapes. Are they active or residual?

`motion_audit [interface]` — Read `MOTION_SYSTEM.md`. Identify animated axes, verify asymmetric easing, confirm timing derives from a base interval.

`material_analysis [component or page]` — Read `MATERIAL_SURFACE.md`. Name each surface's matt/glossy, dense/open, transparent/opaque position. Diagnose absence of character.

`design_system [brief]` — Generate complete token set: spacing scale, type scale, color system, elevation scale, timing scale — all derived from a single base unit and a stated contrast logic. Output as CSS custom properties.

`aesthetic_direction [brief]` — Read `AESTHETIC_DIRECTIONS.md`. Propose 3–5 tone directions for the brief, each with a specific formal character and one anti-convergence note explaining what *not* to default to.
