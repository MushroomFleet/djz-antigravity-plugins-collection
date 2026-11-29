# Maier Design — Motion Design Layer
## The Compositional Questions That Precede Technical Choice

---

## WHERE THIS FITS IN THE PIPELINE

The animation pipeline document handles the **technical hierarchy** well: CSS native first, Motion second, GPU only when justified. This layer sits **before that hierarchy** and answers the questions the technical layer cannot ask.

Before the system asks *which rendering layer* — it must ask *what formal character this motion should have*. An animation that has the wrong formal character will feel wrong regardless of how well it is implemented.

> *"The constant differentiation process exhibited in questioning and comparing examples, defining criteria of the manual-visual working process, recognising relationships, and coordinating and referring to all factors within comprehensive elementary prerequisites sensitises the creative imagination."*
> — Manfred Maier, Basic Principles of Design, Volume 4

The technical decision tree tells the AI what to build. This layer tells it what the motion **is**.

---

## PHASE 0 — COMPOSITIONAL AUDIT (Insert Before Stage 1)

Before classifying animation intent, run these four questions. The answers constrain every subsequent technical and implementation decision.

---

### Question 1: What Contrast Axis Does This Motion Serve?

Every motion in a UI serves one of the contrast axes Maier identified in his graphic exercises. The axis is not the implementation — it is the **purpose**. An animation that serves no contrast axis is decoration.

| Axis | Motion serves this when... | Examples |
|------|---------------------------|---------|
| **Value** (light/dark) | The element is appearing or disappearing — entering or leaving the compositional field | Fade-in on load, exit fade, modal overlay |
| **Scale** (large/small) | The element is claiming or releasing dominance — growing in importance or receding | Card hover lift, focus expand, minimise |
| **Position** (near/far, static/moving) | The element is relocating in the spatial hierarchy — arriving from outside, departing to outside | Slide-in drawer, page transition, toast notification |
| **Formal** (simple/complex, open/closed) | The element is changing its structural state — opening, collapsing, morphing | Accordion expand, hamburger-to-close, progress fill |
| **Density** (dense/sparse) | The set of elements is concentrating or dispersing — items gathering or spreading | Staggered list entry, filter reflow, card grid scatter |

**The rule:** Identify the single primary axis before choosing any implementation. An animation serving the value axis should primarily animate opacity. One serving the position axis should primarily animate translate. Mixing axes without a dominant one produces noise, not communication.

If you cannot name the axis, the animation does not yet have a reason to exist.

---

### Question 2: What Is the Interval?

Maier's graphic exercises demonstrated that rhythm emerges from systematic interval — not from variety. The interval is the base unit from which all timing relationships derive. An animation system with arbitrary durations (`127ms`, `340ms`, `0.8s`) has no interval and therefore no rhythm.

**Establish a base duration before generating any timing values.**

```
base: 160ms  (fast, modern UI feel)
base: 200ms  (standard)
base: 240ms  (considered, slightly editorial)
base: 300ms  (slow, cinematic)
```

All durations in the system are then multiples or fractions of this base:

```
×0.5  = micro (hover, press feedback)
×1    = standard (state changes, reveals)
×1.5  = deliberate (modals, drawers)
×2.5  = structural (page transitions, hero sequences)
×0.33 = instant (cursor response, no perceptible delay)
```

All stagger intervals are fractions of the standard duration:

```
tight stagger:  base × 0.2
normal stagger: base × 0.3
loose stagger:  base × 0.5
```

**The rule:** If the AI generates timing values that do not derive from a declared base, reject them. The interval is the design. Arbitrary timing is not a system.

---

### Question 3: What Is the Material Character of the Element?

Maier's material studies established that surfaces have inherent physical character — and that the correct manipulation of a surface must respect that character. Paper folds; metal does not. Tracing paper layers; burlap does not. The error is applying a material treatment that contradicts the element's character.

In motion, the analogous principle: an element's easing curve should reflect its material nature.

| Material Character | Physical Analog | Easing Behavior | CSS |
|-------------------|-----------------|-----------------|-----|
| **Rigid / structural** | Metal, glass, hard plastic | Snaps to position, no overshoot, fast | `cubic-bezier(0.2, 0, 0, 1)` |
| **Considered / mechanical** | Precision instrument, fine paper | Smooth arc, symmetric | `cubic-bezier(0.65, 0, 0.35, 1)` |
| **Organic / alive** | Fabric, water surface | Slight overshoot, spring-like settle | `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| **Heavy / weighted** | Dense material, slow mechanism | Long deceleration, no overshoot | `cubic-bezier(0.22, 1, 0.36, 1)` with longer duration |
| **Disappearing** | Something being pulled away | Accelerates out, no linger | `cubic-bezier(0.64, 0, 0.78, 0)` |

**The rule:** The easing curve is not an aesthetic preference — it is a statement about what the element is made of. A navigation drawer that springs into place has a different material character than one that slides. Both may be correct; neither is neutral. Choose deliberately.

Additionally: **entries and exits are always asymmetric.** An element that arrives with `ease-out` (decelerates into place) must exit with `ease-in` (accelerates away). The asymmetry is physical truth — objects arrive and settle, then depart under their own momentum. Symmetric easing on both entry and exit reads as unphysical and inert.

---

### Question 4: What Is the Negative Space Doing?

In Maier's composition exercises, negative space was not absence — it was active form. The empty areas were designed as deliberately as the filled ones.

In motion, the negative space is **stillness**. The elements that do not move during an animation are as compositionally active as the ones that do. An animation where everything moves simultaneously has no negative space — it is noise. An animation where one element moves while everything else holds still has maximum figure/ground clarity.

**Questions to ask before generating any multi-element animation:**

- Which elements are still? Are their positions interesting relative to the moving element?
- Does the stillness create contrast, or does it simply indicate that the element has no animation yet?
- Is the motion isolated enough that the eye knows exactly where to go?
- In a stagger sequence: is the first element's movement complete before the last begins, or is the overlap so tight that the sequence reads as simultaneous?

**The rule:** For every element you animate, name at least one element that should remain still during that animation. If everything is moving, nothing is moving — the composition has collapsed to undifferentiated noise.

---

## PHASE 0 OUTPUT — MOTION BRIEF

Before Stage 1 of the pipeline (animation intent classification), the AI should produce a Motion Brief for each animated section. This brief is a one-paragraph statement that locks the formal character of the motion before any implementation begins.

**Template:**

```
Motion Brief — [Section Name]

Primary contrast axis: [Value / Scale / Position / Formal / Density]
Primary axis property: [opacity / transform:scale / transform:translate / etc.]
Secondary axis (if any): [one only — and it should be quiet]
Base duration: [Xms]
Material character: [rigid / considered / organic / heavy / disappearing]
Easing curve: [named curve]
Negative space: [which elements stay still and why]
Stagger logic (if multi-element): [interval derived from base, direction]
Reduced motion version: [static state or minimal fade only]
```

**Example — Hero Section Entry:**

```
Motion Brief — Hero Section

Primary contrast axis: Position (the headline is arriving)
Primary axis property: transform:translateY (24px → 0)
Secondary axis: Value (opacity 0 → 1, quiet support only)
Base duration: 200ms
Material character: Heavy / weighted (the headline is the largest element 
                   on the page; it should feel substantial arriving)
Easing curve: cubic-bezier(0.22, 1, 0.36, 1) — long deceleration, no overshoot
Negative space: Background image holds completely still during headline entry.
                Sub-headline enters on its own beat, 200ms after headline lands.
Stagger logic: Headline → Sub-headline → CTA. Each waits for prior element 
               to complete (not overlap). Interval = base × 1.
Reduced motion: Instant appearance, no translate, no opacity ramp.
```

**Example — Filter/Sort Reflow:**

```
Motion Brief — Product Grid Reflow

Primary contrast axis: Density (cards are redistributing — dispersing and regathering)
Primary axis property: transform:translate (each card moves to its new position)
Secondary axis: Value (exiting cards fade; entering cards fade in — quiet)
Base duration: 200ms
Material character: Considered / mechanical (a grid is a precise system; 
                   it should move with precision, not playfulness)
Easing curve: cubic-bezier(0.65, 0, 0.35, 1) — symmetric arc, mechanical
Negative space: Grid container and all non-card elements hold completely still.
Stagger logic: None — all cards reposition simultaneously. Stagger on a 
               reflow creates the impression that cards are confused about 
               where to go. Simultaneous repositioning reads as a system decision.
Reduced motion: Instant reposition, no transition.
```

---

## THE MAIER ANTI-PATTERNS FOR MOTION

These extend the pipeline's general anti-patterns with the specific compositional failures Maier's framework identifies.

| Maier Category | Motion Anti-Pattern | Why It Fails |
|---------------|---------------------|--------------|
| **No dominant axis** | Animating opacity + scale + translate + rotation simultaneously | No contrast axis carries the motion; the eye has no figure/ground; noise |
| **No interval** | Timing values derived from feel rather than a declared base | No rhythm; the system has no structural logic beneath the surface |
| **Wrong material character** | A rigid navigation bar that springs and bounces | Contradicts the element's structural role; easing should match material nature |
| **No negative space** | Every element on the page animates on scroll entry | Nothing is still; the moving elements have no ground to move against; exhausting |
| **Equal subdivision** | Stagger intervals all the same; durations all the same | No progression; the system has no directionality; reads as automated, not designed |
| **Decoration without axis** | Ambient floating particles on a SaaS dashboard | Serves no contrast axis; adds motion without communicating anything; pure noise |
| **Progressive without regressive** | Elements enter with elaborate stagger but exit instantly | Entry and exit have different rhythmic logic; the system is incoherent |

---

## INTEGRATION WITH THE TECHNICAL PIPELINE

This layer does not replace any stage in the animation pipeline. It inserts before Stage 1 and produces the Motion Brief that all subsequent stages consume.

```
PHASE 0 (Maier)     → Compositional audit → Motion Brief per section
Stage 1 (Technical) → Animation intent classification (uses Motion Brief axis)
Stage 2 (Technical) → Rendering layer assignment (Motion Brief informs complexity)
Stage 3 (Technical) → Constraint pass (Motion Brief supplies reduced-motion spec)
Stage 4 (Technical) → Code generation (Motion Brief supplies all timing/easing values)
Stage 5 (Technical) → QA (Motion Brief is the spec the QA checks against)
```

The Motion Brief makes Stage 4 (code generation) significantly more constrained and therefore more precise. Instead of generating timing values from convention or aesthetic preference, the AI generates them from declared intervals. Instead of choosing easing curves from a library default, it chooses them from the stated material character.

**The test:** If the code generated in Stage 4 cannot be traced back to a value declared in the Motion Brief, that value is arbitrary and should be replaced by one that can.

---

## WHEN THE MOTION BRIEF REVEALS THE ANIMATION IS UNNECESSARY

This is the most valuable output of Phase 0. In Maier's critique, the question was always: does this element earn its place in the composition? The same question applies to motion.

If the Motion Brief for a section produces:

- No articulable contrast axis
- No reason for the element to be moving rather than still
- A negative space answer of "nothing stays still"
- A material character that contradicts the element's role

Then the correct output is not a better animation. It is no animation.

The pipeline should be capable of returning: **"This section does not require motion. The compositional work is done by the static layout."**

This is not a failure state. It is the most disciplined possible output — the equivalent of Maier's students discovering that a composition was complete without the additional formal element they were about to add.

> *"Imperfections may not be reduced by adding pieces (quantity): quality must be achieved by relating the existing pieces to each other and to the whole."*
> — Maier
