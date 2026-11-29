# Maier Design — Typography Reference
## Based on Maier's Lettering (Volume 2) and Graphic Exercises (Volume 4)

---

## BASEL LETTERING PRINCIPLES

> *"Each letter form is structured from geometric forms. The clarity of the visual form is paramount."*

The Basel approach to lettering was not about stylistic choice — it was about understanding the **geometric logic** embedded in every typeface. A designer who understands why a typeface is shaped as it is can use it with precision. One who only recognizes typefaces visually works blind.

---

## THE FIVE STRUCTURAL DECISIONS

### Decision 1: The Formal Basis
Every typeface has a dominant formal character. Before choosing, identify:
- **Geometric**: Based on circle/square/triangle construction (Futura, Euclid, Circular)
- **Humanist**: Based on broad-nib calligraphic forms (Gill Sans, Jenson, Garamond)  
- **Rational**: Based on perpendicular and measured construction (Univers, Akzidenz-Grotesk, Helvetica)
- **Expressive**: Based on calligraphic or hand-drawn origins (Caslon, Trajan)

**The pairing rule:** Pair types whose formal bases are **clearly different and articulable.** Geometric headline with Humanist body = clear tension. Two rationalists at different sizes = no tension, just scale.

### Decision 2: The Scale Progression
Type scale must be a **ratio sequence** — not arbitrary sizes. The ratio determines the character of the hierarchy:

| Ratio | Name | Character | Use |
|-------|------|-----------|-----|
| 1.067 | Minor Second | Very gentle steps | Dense data UI |
| 1.125 | Major Second | Subtle differentiation | Text-heavy apps |
| 1.200 | Minor Third | Moderate contrast | Most UI applications |
| 1.250 | Major Third | Clear contrast | Editorial / marketing |
| 1.333 | Perfect Fourth | Strong contrast | Display-heavy design |
| 1.414 | Augmented Fourth | Dramatic steps | Minimal, impactful |
| 1.500 | Perfect Fifth | Very dramatic | Poster-level hierarchy |

```css
/* Major Third (1.25) scale */
:root {
  --text-2xs: 0.512rem;   /* × 0.8 × 0.8 × 0.8 */
  --text-xs:  0.64rem;    /* × 0.8 × 0.8 */
  --text-sm:  0.8rem;     /* × 0.8 */
  --text-base: 1rem;
  --text-md:  1.25rem;
  --text-lg:  1.563rem;
  --text-xl:  1.953rem;
  --text-2xl: 2.441rem;
  --text-3xl: 3.052rem;
  --text-4xl: 3.815rem;
}
```

### Decision 3: Weight as Primary Hierarchy Signal
Scale difference is weak. Weight difference is strong. Use weight as your primary hierarchy mechanism, scale as secondary.

```css
/* Wrong: hierarchy by size alone */
h1 { font-size: 2.5rem; font-weight: 400; }
h2 { font-size: 2rem; font-weight: 400; }
h3 { font-size: 1.5rem; font-weight: 400; }

/* Right: hierarchy by weight + scale */  
h1 { font-size: 2.5rem; font-weight: 800; }
h2 { font-size: 1.5rem; font-weight: 700; }
h3 { font-size: 1.1rem; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase; }
body { font-size: 1rem; font-weight: 400; }
.caption { font-size: 0.8rem; font-weight: 400; opacity: 0.65; }
```

### Decision 4: Measure (Line Length)
Line length directly affects reading rhythm. This is structural, not aesthetic.

- **Body copy**: 60–75 characters per line (45–50 for comfortable reading)
- **UI labels**: 20–40 characters
- **Display text**: Not constrained by reading ergonomics — can break earlier for visual rhythm

```css
/* Constrain measure for body text */
.prose { max-width: 65ch; }
.prose-narrow { max-width: 50ch; }
.prose-wide { max-width: 80ch; }
```

### Decision 5: Leading as Part of the Rhythm System
Line height is not a typographic afterthought — it IS the vertical rhythm. It should relate to the base interval unit.

```css
:root {
  --unit: 8px;  /* base interval */
  
  /* Leading in multiples of the unit */
  --leading-tight: 1.2;   /* headings — less space needed */
  --leading-snug: 1.4;    /* UI labels, captions */
  --leading-normal: 1.6;  /* body text */
  --leading-relaxed: 1.8; /* longer reading passages */
  --leading-loose: 2.0;   /* minimal text, maximum breathing room */
}
```

The test: body text at 16px × 1.6 = 25.6px line height ≈ 3 × 8px unit. The text sits in the rhythm grid.

---

## TRACKING AND OPTICAL ADJUSTMENTS

> *"The formulation of the lines and the style in which they are drawn make a statement about the material character of the object."*

Tracking is not for aesthetics. It compensates for optical effects at different scales:

- **Large display text** (3rem+): Reduce tracking. Fonts are designed at body size; at large sizes, letter spacing opens too much. `-0.02em` to `-0.04em`.
- **Body text** (0.9rem–1.2rem): Default tracking (0). Do not add positive tracking to body.
- **Small caps and uppercase labels**: Increase tracking. Uppercase letters in sequence without tracking are illegibly tight. `0.06em` to `0.12em`.
- **Caption/micro text** (<0.8rem): Increase tracking slightly. Helps readability at small sizes. `0.02em` to `0.04em`.

```css
.display { font-size: var(--text-4xl); letter-spacing: -0.03em; }
.heading-1 { font-size: var(--text-3xl); letter-spacing: -0.02em; }
.label-caps {
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  font-weight: 600;
}
```

---

## FONT PAIRING FRAMEWORK

### The Contrast Test
For any proposed pairing, state:
1. The formal basis of each (geometric / humanist / rational / expressive)
2. The stroke contrast of each (monoline / low / medium / high)
3. The optical size of each (feels large on screen / feels small)
4. One thing they have in common that ties them together

If you cannot state these four things, do not commit to the pairing.

### Pairing Examples with Analysis

**Geometric + Humanist (classic Basel approach):**
- Display: Euclid Square (geometric, monoline, optically large)
- Body: Charter (humanist, moderate stroke contrast, optically generous)
- Analysis: Maximum formal contrast. The geometric structure of the display creates tension with the organic warmth of the body. They share formal discipline (both derive from construction) without sharing character.

**Rational + Expressive:**
- Display: Akzidenz-Grotesk (rational, nearly monoline, Swiss origin)
- Body: Garamond Premier Pro (expressive, high stroke contrast, calligraphic)
- Analysis: Historical and formal tension. The rationalism of the headline challenges the humanism of the body. They share structural clarity; they differ on every formal axis.

**Two Weights of One Typeface (when in doubt):**
- Display: Variable font at weight 800, tight tracking, large scale
- Body: Same variable font at weight 400, normal tracking, body scale
- Analysis: Zero formal contrast but maximum weight contrast. Safe choice that works when the single typeface has sufficient weight range. Use when the design hierarchy should dominate, not the typography.

---

## RESPONSIVE TYPOGRAPHY

Scale contracts at smaller viewports. Do not just reduce all sizes proportionally — that destroys the hierarchy ratios. Instead:

```css
/* Fluid scale using clamp() */
:root {
  --text-base: clamp(0.875rem, 0.8rem + 0.375vw, 1rem);
  --text-lg: clamp(1.125rem, 1rem + 0.5vw, 1.25rem);
  --text-xl: clamp(1.375rem, 1.1rem + 1.1vw, 1.953rem);
  --text-2xl: clamp(1.6rem, 1.2rem + 2vw, 2.441rem);
  --text-3xl: clamp(1.8rem, 1.2rem + 3vw, 3.052rem);
}
/* The ratio compresses at mobile — but the hierarchy remains visible */
```

---

## WHAT MAIER WOULD MARK AS FAILURES

| Pattern | Problem |
|---------|---------|
| All text the same weight | No contrast axis. Hierarchy is invisible. |
| Scale jumps of less than 1.1× | Insufficient differentiation. The eye cannot register the relationship. |
| Tracking not adjusted at display sizes | Optically loose letters at 4rem+. Unprofessional. |
| Two typefaces with the same formal basis | No tension. Just noise. Use one typeface with weight variation instead. |
| Justified text without proper hyphenation | Broken interval. The rivers of white space destroy the rhythm. |
| Color used for primary hierarchy instead of weight | Color is not reliable for hierarchy (accessibility, context). Weight is. |
