# Maier Design — Composition Reference
## Based on Maier's Object Drawing, Graphic Exercises, and Dimensional Design (Volumes 1, 4)

---

## THE COMPOSITIONAL PREMISE

> *"The composition of objects on the page makes increasingly creative demands. The representation should be interestingly placed within the format, and inessential elements omitted."*

Composition is not arrangement — it is **relational decision-making**. Where something is, how large it is, and how it relates to everything else ARE the design. There is no neutral placement.

---

## THE FORMAT

The first compositional decision is the format (the bounding rectangle). In UI:
- **Viewport** is your primary format
- **Container** is your content format
- **Component** is a subformat within the larger system

**The proportion of the format determines what compositions are natural within it.** A tall format invites vertical rhythm and stacked structures. A wide format invites horizontal sequences and landscape-scale hierarchies.

### Working with the format actively:
```css
/* 16:9 — cinematic, horizontal emphasis */
/* 4:3 — documentary, comfortable, screen-native */
/* Square — graphic, icon-like, assertive */
/* Golden ratio (1:1.618) — classical, harmonious tension */
/* A-series (1:√2) — technical, functional, Swiss design native */

/* For card components, the proportion IS the character */
.card-cinema { aspect-ratio: 16/9; }
.card-portrait { aspect-ratio: 3/4; }
.card-square { aspect-ratio: 1; }
.card-golden { aspect-ratio: 1.618; }
```

---

## ASYMMETRY AS ACTIVE COMPOSITION

> *"Both unseen and visible parts of an object are drawn in order to obtain a clear construction and to control the angles and proportions."*

Maier's students drew objects in asymmetric positions — "placed diagonally so that one corner is forward." The diagonal creates dynamic tension that symmetry cannot.

In layouts:
- **Symmetric**: Two equal columns, centered content, perfect grid alignment. Creates stasis and formality.
- **Asymmetric**: Unequal columns, content offset from center, broken grid. Creates dynamism and movement.

Neither is correct. Choose based on the emotional character of the content.

```css
/* Asymmetric layout — primary content column wider */
.layout-asymmetric {
  display: grid;
  grid-template-columns: minmax(0, 3fr) minmax(0, 7fr); /* 30/70 */
  gap: var(--unit-5);
}

/* Asymmetric with sidebar weight reversal on mobile */
@media (max-width: 768px) {
  .layout-asymmetric {
    grid-template-columns: 1fr;
    /* Column that was 3fr becomes full width but appears first */
  }
}
```

---

## INTERVAL SYSTEMS

> *"The starting point is a square format and ten lines of the same thickness separated by predetermined regular intervals."*

The Graphic Exercises (Volume 4) built entire systems from variations on a single interval structure. The same principle applies to UI grids.

### Building an interval system:
1. Choose a base unit (8px is industry standard for good reason — it divides into whole numbers at most common screen sizes)
2. Establish multiples: 1×, 2×, 3×, 5×, 8×, 13× (Fibonacci) OR 1×, 2×, 4×, 8×, 16× (exponential)
3. Use ONLY these values for spacing, margin, padding, and gap
4. Never use values outside the system

```css
/* Fibonacci interval system */
:root {
  --unit: 8px;
  --sp-1: var(--unit);          /* 8 */
  --sp-2: calc(var(--unit) * 2); /* 16 */
  --sp-3: calc(var(--unit) * 3); /* 24 */
  --sp-5: calc(var(--unit) * 5); /* 40 */
  --sp-8: calc(var(--unit) * 8); /* 64 */
  --sp-13: calc(var(--unit) * 13); /* 104 */
  --sp-21: calc(var(--unit) * 21); /* 168 */
}

/* No arbitrary values. Period. */
.card { padding: var(--sp-3); gap: var(--sp-2); }
.section { padding-block: var(--sp-13); }
.container { max-width: calc(var(--unit) * 164); } /* 1312px */
```

---

## NEGATIVE SPACE AS ACTIVE FORM

> *"Negative spaces are drawn as shapes. They clarify the structure of the object and the spatial effect of the representation. Dependency on such helping forms can be avoided with experience."*

**The test:** Draw only the empty spaces in your layout. Are they interesting shapes? Do they have clear proportional relationships to the content shapes?

If the negative space is shapeless residue — irregular, unconsidered, determined by default browser margins — the composition is incomplete.

### The negative space audit method:
1. Screenshot the layout
2. Invert it (or mentally trace the white areas)
3. Ask: what proportion are the empty areas? Do they relate to each other? Do the largest empty areas frame the most important content?

The largest continuous negative space in a composition should be **adjacent to** or **framing** the most important element.

---

## CONTRAST PROGRESSIONS (Graphic Exercises Applied)

The Graphic Exercises in Volume 4 built systems from the progression of contrasting qualities:
- `light → dark`
- `static → dynamic`
- `few → many`
- `simple → complex`
- `flat → oblique`

In UI, these map to:

| Maier quality | UI equivalent |
|---------------|--------------|
| light/dark | Color value scale |
| static/dynamic | Geometric vs animated/transformed |
| few/many | Sparse vs dense content areas |
| simple/complex | Single element vs compound component |
| flat/oblique | Horizontal/vertical layout vs diagonal, layered, rotated |

**Designing a progression:** Any sequence of elements (steps, process indicators, navigation items, data rows) can apply one of these progressions as the organizing logic. The sequence has coherence when one axis drives the change.

```css
/* A progression on the density axis */
.grid-item:nth-child(1) { --density: 0.2; }  /* open */
.grid-item:nth-child(2) { --density: 0.4; }
.grid-item:nth-child(3) { --density: 0.6; }
.grid-item:nth-child(4) { --density: 0.8; }
.grid-item:nth-child(5) { --density: 1.0; }  /* dense */
/* Now apply --density to the content within each */
```

---

## OVERLAPPING AND LAYERING

> *"Overlapping forms and objects are distinguished with careful accents; elements remain that reinforce the structure of the drawing. Overlapping objects are easily recognized and controlled through their transparency."*

Maier's transparency principle: overlapping shapes should be visible THROUGH each other in the compositional imagination. In UI:

- **Z-axis hierarchy must be explicit.** What is in front belongs in front for a reason.
- **Overlapping shadows** (multiple shadow layers) clarify z-depth.
- **Translucent overlays** should use the transparency to show the relationship, not hide it.
- **Card stacks, modals, popovers**: each layer needs a clear spatial address.

```css
/* Z-hierarchy as a system */
:root {
  --z-base: 0;
  --z-raised: 10;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-overlay: 300;
  --z-modal: 400;
  --z-toast: 500;
}
/* These are not arbitrary. Each layer has exactly one role. */
```

---

## THE DIAGONAL AND ORGANIC LINE

> *"The blade and shoe supports of the ice skate are composed of two planes that intersect at right angles. The object is lying on its side, creating a foreshortened diagonal plane that requires careful spatial observation."*

Maier's students avoided completely flat frontal views. The diagonal introduces spatial depth. In UI:

- **Literal diagonals**: Diagonal dividers, slanted backgrounds, parallelogram shapes
- **Diagonal reading paths**: Content arranged so the eye travels diagonally across the format
- **Skewed grids**: Column offsets, intentional asymmetric baselines

Use diagonals deliberately, not decoratively. A diagonal that doesn't serve the content hierarchy is noise.

```css
/* Diagonal section divider */
.section-diagonal {
  clip-path: polygon(0 0, 100% 0, 100% 90%, 0 100%);
  /* or */
  clip-path: polygon(0 5%, 100% 0, 100% 95%, 0 100%);
}

/* Diagonal layout accent */
.accent-diagonal {
  transform: skewX(-8deg);
  /* content inside counter-rotates */
}
.accent-diagonal > * {
  transform: skewX(8deg);
}
```

---

## COMPOSITION ERRORS (Maier's Critique)

> *"Awkward and trivial interpretation, disorganized composition, confusion of scale, incorrect angles and proportions."*

| Error | Description | Solution |
|-------|-------------|----------|
| **Confusion of scale** | Elements at similar sizes that should be different | Extend scale; force hierarchy |
| **Disorganized composition** | No clear dominant element or reading path | Identify the primary element; mute everything else |
| **Trivial interpretation** | Default card-grid, predictable padding, conventional layout | Question whether convention serves content; propose a formal alternative |
| **Flat outline** | Everything same weight, same depth, no spatial differentiation | Introduce weight contrast; use shadow scale |
| **Stiff linear quality** | Perfect grid, every element snapped, no tension | Introduce one deliberate asymmetry or break |
| **Inessential elements not omitted** | Decorative elements that don't serve structure | Remove. If it doesn't serve contrast or hierarchy, it goes. |
| **Negative space as residue** | Margin and padding as leftover space rather than shaped space | Draw the empty areas; give them proportional identity |
