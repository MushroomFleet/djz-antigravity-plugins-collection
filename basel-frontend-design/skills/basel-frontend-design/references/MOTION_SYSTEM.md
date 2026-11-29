# Maier Design — Motion System Reference
## Based on Maier's Progressive-Regressive Gradation, Dimensional Design & Graphic Exercises (Volumes 3, 4)

---

## THE FOUNDATIONAL PRINCIPLE

> *"One of the deformation elements is intensified dimensionally into a composition with clear progressive-regressive gradations."*

Maier's dimensional and graphic exercises were not static — they generated **progressions**: sequences where each element relates to the next by a consistent, named logic. This is the basis of the Maier motion system. Every animation is a progression through a contrast axis.

The Basel insight applied to motion: **an animation that changes multiple properties simultaneously without one axis dominating creates visual noise, not communication.** Pick one axis. Drive it fully. Let everything else be still.

---

## THE FOUR MOTION PRINCIPLES

### Principle 1: Single Axis per Transition
Every transition changes **one primary property**. Secondary properties can shift, but minimally.

| Axis | Properties | Use |
|------|-----------|-----|
| Value | opacity, brightness | Entry/exit, state changes |
| Scale | transform: scale, size | Emphasis, appearance |
| Position | transform: translate | Navigation, reveal |
| Spatial | perspective, z | Depth transitions, modals |
| Formal | shape, border-radius | Morphing between states |

**Wrong:** `opacity 0→1 + scale 0.8→1 + translateY 20px→0` simultaneously (three axes, unclear hierarchy)  
**Right:** `translateY 24px→0` (position axis; opacity stays quiet at 0.6→1 as secondary support only)

### Principle 2: The Progressive-Regressive Gradation
Maier used this in both 3D and graphic work: sequences build up (progressive) then resolve (regressive). In UI:

- **Progressive**: Elements enter in sequence, each adding to what's there. Stagger.
- **Regressive**: Elements exit in reverse sequence, or compress back toward origin.
- **The ratio must hold**: If items stagger in at 60ms intervals, they should stagger out at 40ms intervals (exit is faster — it confirms, not introduces).

```css
/* Stagger: progressive entry */
.item { animation: slide-up 0.4s var(--ease-out) both; }
.item:nth-child(1) { animation-delay: 0ms; }
.item:nth-child(2) { animation-delay: 60ms; }
.item:nth-child(3) { animation-delay: 120ms; }
.item:nth-child(4) { animation-delay: 180ms; }
/* Each delay = 60ms. The interval IS the rhythm. */
```

### Principle 3: Interval Governs Timing
Just as spatial intervals all derive from the base unit, timing intervals all derive from a base duration. Multiples and fractions only.

```css
:root {
  --dur-base: 200ms;     /* base timing unit */
  --dur-fast: 120ms;     /* × 0.6 — micro interactions */
  --dur-normal: 200ms;   /* × 1 — standard transitions */
  --dur-slow: 320ms;     /* × 1.6 — entering, complex */
  --dur-xslow: 520ms;    /* × 2.6 — page-level */
  
  /* Stagger intervals derived from the base */
  --stagger-tight: 40ms;   /* base × 0.2 */
  --stagger-normal: 60ms;  /* base × 0.3 */
  --stagger-loose: 100ms;  /* base × 0.5 */
}
```

### Principle 4: Easing as Character
Easing is not decoration — it is the **physical character** of the element. An easing curve states what the element is made of.

| Curve | Character | Use |
|-------|-----------|-----|
| `ease-out` (decelerate) | Arrives, settles — like a physical object landing | All **entering** content |
| `ease-in` (accelerate) | Leaves, disappears — like something being pulled away | All **exiting** content |
| `ease-in-out` | Smooth arc — mechanical, considered | Reordering, repositioning within view |
| `linear` | Constant — mechanical, relentless | Loaders, spinners, progress bars |
| Custom spring | Overshoots slightly, corrects — alive | Primary CTAs, emphatic interactions |

**The Maier rule:** Use `ease-out` for entries and `ease-in` for exits. Using `ease-out` for both creates asymmetric physics that reads as soft/mushy. The asymmetry matters.

```css
:root {
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);        /* standard arrive */
  --ease-in: cubic-bezier(0.64, 0, 0.78, 0);          /* standard leave */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);      /* reposition */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);   /* emphatic, overshoots */
  --ease-snappy: cubic-bezier(0.2, 0, 0, 1);          /* quick settle, modern */
}
```

---

## THE THREE TIERS OF MOTION

### Tier 1: Micro (0–150ms)
Feedback. Confirmation. State acknowledgment. The user took an action; the interface confirms.

```css
/* Hover: value axis only */
.btn { transition: background-color var(--dur-fast) var(--ease-out); }

/* Focus ring: simultaneous is fine at micro scale */
.input:focus { 
  outline: 2px solid var(--accent);
  transition: outline var(--dur-fast) var(--ease-out);
}

/* Toggle: position axis */
.toggle-thumb {
  transition: transform var(--dur-normal) var(--ease-spring);
}
```

### Tier 2: Standard (150–350ms)
Content changes. State transitions. Reveals and exits.

```css
/* Dropdown open — position axis */
@keyframes dropdown-enter {
  from { opacity: 0; transform: translateY(-8px); }
  to   { opacity: 1; transform: translateY(0); }
}
.dropdown { animation: dropdown-enter var(--dur-normal) var(--ease-out) both; }

/* Tab content swap — value axis as primary, scale as secondary */
@keyframes tab-enter {
  from { opacity: 0; transform: translateX(12px); }
  to   { opacity: 1; transform: translateX(0); }
}
```

### Tier 3: Structural (350–600ms)
Page transitions. Modal overlays. Onboarding reveals. Elements that restructure the spatial understanding.

```css
/* Modal — spatial axis (scale from slightly small) */
@keyframes modal-enter {
  from { 
    opacity: 0; 
    transform: scale(0.96) translateY(8px); 
  }
  to   { 
    opacity: 1; 
    transform: scale(1) translateY(0); 
  }
}
.modal {
  animation: modal-enter var(--dur-slow) var(--ease-out) both;
}

/* Overlay backdrop — value axis only */
@keyframes backdrop-enter {
  from { opacity: 0; }
  to   { opacity: 0.5; }
}
```

---

## PROGRESSIVE-REGRESSIVE SEQUENCES IN PRACTICE

From Maier's 3D exercises: a gradated structure is built where each element's relationship to the previous IS the system. In UI, this is the stagger.

### Entry sequence: progressive (fast → slow stagger)
```css
/* Each item enters; the sequence builds anticipation */
.list-item {
  animation: item-enter var(--dur-normal) var(--ease-out) both;
  animation-delay: calc(var(--index) * var(--stagger-normal));
}
/* Fast first item, each subsequent slightly after.
   The sequence has directionality — it builds. */
```

### Exit sequence: regressive (last → first, faster)
When a list exits, the last item goes first. The sequence collapses back to origin.

```css
.list-item.exiting {
  animation: item-exit var(--dur-fast) var(--ease-in) both;
  /* Last child has delay 0; first child has longest delay */
  animation-delay: calc((var(--total) - var(--index) - 1) * 40ms);
}
```

### The rhythm ratio
Progressive entry interval ÷ regressive exit interval ≈ 1.5  
(Exit is 1.5× faster than entry — confirming rather than introducing)

---

## MATERIAL CHARACTERS IN MOTION

Volume 3's Material Studies introduced how different physical materials have different tactile and optical characters. Motion has material character too.

| Material Analog | Motion Character | CSS Approximation |
|----------------|-----------------|-------------------|
| Glass / tracing paper | Transparent, fades into place | Opacity primary, gentle ease-out |
| Metal / rigid | Snaps, no elasticity | `ease-snappy`, very short duration |
| Fabric / textile | Drapes, slight overshoot | Spring curve, slightly longer |
| Clay / soft material | Slow, plastic deformation | Long duration, ease-in-out |
| Paper / crisp | Precise movement, no drift | Linear or ease-out, tight duration |

Assign motion material character to match the element's role. Navigation (structural, rigid) uses snappy. Modal overlays (layered, attention-claiming) use spring. Content text (background, quiet) uses gentle fade.

---

## THE TRANSPARENCY PRINCIPLE IN MOTION

> *"Light is incorporated in different transparent effects... The contrast between diffuse and clear forms must often be playfully discovered and consciously formulated."*

Maier's transparency exercises (tracing paper in layers) translate directly to layered motion:

1. **Diffuse elements enter before sharp ones**: Background context establishes before foreground content snaps into clarity
2. **Transparency axis as depth signal**: Elements that fade in are understood as arriving from behind; elements that scale up arrive from in front
3. **Multiple transparent layers can animate at different rates** — the depth of the layer determines its speed

```css
/* Three-layer progressive reveal */
.layer-bg   { animation-delay: 0ms;   animation-duration: var(--dur-xslow); }
.layer-mid  { animation-delay: 80ms;  animation-duration: var(--dur-slow); }
.layer-fore { animation-delay: 160ms; animation-duration: var(--dur-normal); }
/* Background: slow, context-setting. Foreground: fast, definitive. */
```

---

## MOTION ANTI-PATTERNS (Maier's Critique Applied)

| Pattern | Problem | Correction |
|---------|---------|------------|
| Every element animates independently | No system — visual noise masquerading as dynamism | Establish one stagger system for similar elements |
| Bounce on everything | Spring is a character, not a default — applied everywhere it reads as toy-like | Reserve spring for primary interactive elements only |
| All durations arbitrary | No rhythm system — elements feel disconnected in time | Derive all durations from the base unit |
| Entrance and exit same curve | Physics-less — real objects decelerate on arrival, accelerate on departure | Asymmetric easing: ease-out enter, ease-in exit |
| Motion on scroll triggers firing at 0% visibility | Content jumps in already past the viewer | Trigger at 15-20% viewport intersection only |
| Simultaneous multi-axis transitions | Three things changing = no axis carries = visual noise | Maximum two axes; one dominant, one quiet support |

---

## THE REDUCED SYSTEM (For Most Work)

If in doubt, use this minimal motion grammar:

```css
:root {
  /* Two durations, two curves. That's all. */
  --motion-quick: 150ms cubic-bezier(0.22, 1, 0.36, 1);
  --motion-enter: 280ms cubic-bezier(0.22, 1, 0.36, 1);
  --motion-exit:  180ms cubic-bezier(0.64, 0, 0.78, 0);
}

/* Entry — position axis */
@keyframes enter { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: none; } }

/* Exit — position axis, reverse direction */
@keyframes exit  { from { opacity: 1; transform: none; } to { opacity: 0; transform: translateY(-8px); } }

/* Everything either enters, exits, or responds to hover/focus. */
/* Hover: background/color only. No movement. */
/* Focus: outline/shadow only. No movement. */
/* State change: opacity + one spatial property. */
```
