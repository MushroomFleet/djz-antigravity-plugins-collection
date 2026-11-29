# Maier Design — Material & Surface Reference
## Based on Maier's Material Studies (Volume 3) and Dimensional Design (Volume 4)

---

## THE MATERIAL PRINCIPLE

> *"Unbiased experimentation, spontaneous perception of chance occurrences and their consequent development produce new, surprising possibilities that are unpredictable intellectually."*

> *"The primary feeling for material, for its beauty and possibilities of expression, is largely lost with technological and industrial specialization."*

Maier's material studies were about **direct engagement with surface** — not as decoration but as substance. Tearing, scoring, folding, burning, layering, scratching. Each technique reveals a different material logic. The aesthetic comes from the material's inherent character, not from applied ornament.

In UI, "material" is the visual surface of elements: their texture, depth, reflectivity, transparency, density. The material *is* the message about what an element is and what it does.

---

## THE CONTRAST PAIRS (From Material Studies)

Maier's students structured material compositions around these oppositions. Each maps to CSS:

| Material Opposition | CSS Translation |
|--------------------|-----------------|
| **Matt / Glossy** | Flat surface vs. gradient or backdrop-blur glass |
| **Coarse / Fine** | Visible grain texture vs. smooth |
| **Dense / Open** | Solid fill vs. outlined, or high opacity vs. transparent |
| **Rigid / Flexible** | Sharp corners, no animation vs. rounded, springs |
| **Transparent / Opaque** | backdrop-filter glass vs. solid background |
| **Layered / Flat** | Z-depth shadows vs. no elevation |
| **Worked / Raw** | Textured treatment vs. default browser rendering |

**The Maier rule:** Any surface composition should be legible along at least one of these axes. If a component reads as neither matt nor glossy, neither dense nor open, it has no material character — it is visually inert.

---

## TEXTURE SYSTEMS

### 1. Grain (from paper/material scoring techniques)
CSS grain adds noise texture that gives surfaces physical presence. Used correctly, it reduces the "plastic" flatness of pure digital color.

```css
/* SVG noise filter — most flexible */
.grain-overlay::after {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23noise)' opacity='0.08'/%3E%3C/svg%3E");
  pointer-events: none;
  border-radius: inherit;
}

/* Lighter grain for dark surfaces */
.dark-surface.grain-overlay::after { opacity: 0.12; }

/* Heavier grain for textural emphasis */
.textured.grain-overlay::after { opacity: 0.2; }
```

### 2. Transparency / Glass (from tracing paper exercises)
> *"Many different materials are suited to this theme. In these exercises transparent paper is used in flat layers or in movable three-dimensional reliefs."*

```css
/* Glass surface */
.glass {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px) saturate(180%);
  -webkit-backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.12);
}

/* Frosted glass — less clear, more diffuse */
.glass-frosted {
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(40px) saturate(150%);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* Dark glass */
.glass-dark {
  background: rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(24px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.06);
}
```

**The Maier transparency principle:** Layers of transparent material create depth through differential opacity. In UI: background slightly visible through card → card surface → foreground element. Each layer is clearly distinguishable.

### 3. Matt / Glossy Surfaces
> *"Here and on the following two pages is shown work based on the contrast matt-glossy. Changed optical appearances, based on the reflective properties of light, predominate."*

```css
/* Matt surface: flat color, no reflectivity */
.surface-matt {
  background: var(--surface);
  /* No gradient, no border glint, no background shimmer */
}

/* Glossy: suggests light reflection */
.surface-glossy {
  background: linear-gradient(
    160deg,
    hsl(var(--hue), var(--sat), calc(var(--lightness) + 8%)) 0%,
    hsl(var(--hue), var(--sat), var(--lightness)) 40%,
    hsl(var(--hue), var(--sat), calc(var(--lightness) - 4%)) 100%
  );
}

/* Subtle top-edge glint (physical light from above) */
.surface-glint {
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.15);
}
```

### 4. Scored / Incised Texture (from paper scoring exercises)
> *"A textural relief is produced by lightly tapping on a wood chisel... Finely scored surfaces are achieved with the point of the nail."*

CSS borders as scored lines:

```css
/* Scored horizontal rule */
.rule-scored {
  border: none;
  height: 1px;
  background: linear-gradient(
    to right,
    transparent,
    var(--border) 20%,
    var(--border) 80%,
    transparent
  );
}

/* Dotted texture grid (nail-punch analog) */
.texture-dots {
  background-image: radial-gradient(
    circle,
    var(--border) 1px,
    transparent 1px
  );
  background-size: 16px 16px;
}

/* Fine line grid (scoring analog) */
.texture-grid {
  background-image: 
    linear-gradient(var(--border) 1px, transparent 1px),
    linear-gradient(90deg, var(--border) 1px, transparent 1px);
  background-size: var(--unit-3) var(--unit-3);
  opacity: 0.4;
}
```

---

## SURFACE HIERARCHY

From Volume 3's Textile Design and Material Studies: surfaces layer. The background establishes the ground. Components float above it. Interactive elements sit above that. Each layer has a clear material identity.

```css
:root {
  /* Surface stack — each level has distinct character */
  --surface-base:   hsl(var(--hue), 20%, 96%);   /* ground: flat, wide, recessive */
  --surface-card:   hsl(var(--hue), 15%, 100%);  /* raised: clean, slightly more vivid */
  --surface-float:  hsl(var(--hue), 12%, 100%);  /* floating: glass or solid, with shadow */
  --surface-modal:  hsl(var(--hue), 10%, 100%);  /* modal: maximum contrast with backdrop */
  
  /* Elevation as shadow — each shadow references base unit */
  --elev-0: none;
  --elev-1: 0 1px 2px rgba(0,0,0,0.06), 0 1px 3px rgba(0,0,0,0.1);
  --elev-2: 0 4px 6px rgba(0,0,0,0.05), 0 10px 15px rgba(0,0,0,0.08);
  --elev-3: 0 10px 20px rgba(0,0,0,0.07), 0 20px 40px rgba(0,0,0,0.1);
  --elev-4: 0 20px 40px rgba(0,0,0,0.08), 0 40px 80px rgba(0,0,0,0.12);
}
```

---

## THE MAT-GLOSSY COMPOSITION PRINCIPLE

> *"Both examples show the same complex, horizontal-vertical composition under different lighting conditions. The dark-light effect of this reduced composition is reversed through different light reflections."*

The same composition reads differently under different "lighting conditions" (dark/light theme). The material character must be designed to work in both.

**Design principle:** A surface's material quality should be visible in both light and dark themes. In light mode: shadows indicate elevation. In dark mode: lighter backgrounds indicate elevation (inverse of light mode).

```css
/* Light mode: shadow-based elevation */
.card {
  background: white;
  box-shadow: var(--elev-1);
}

/* Dark mode: brightness-based elevation (no dark shadows on dark) */
@media (prefers-color-scheme: dark) {
  .card {
    background: hsl(var(--hue), 15%, 16%); /* lighter than base dark */
    box-shadow: none; /* shadows are invisible on dark backgrounds */
    border: 1px solid hsl(var(--hue), 15%, 22%);
  }
}
```

---

## ORGANIC VS. GEOMETRIC COMPOSITION

Maier's students made both kinds: the **horizontal-vertical architectural** composition and the **free organic** composition. In UI:

- **Geometric**: Grid-locked, orthogonal, precise. Use for data, navigation, structural elements.
- **Organic**: Flowing, asymmetric breaks, diagonal or curved divisions. Use for hero sections, backgrounds, decorative regions.

```css
/* Geometric: grid-based, hard edges */
.section-geometric {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--sp-3);
}

/* Organic: flowing shapes as background */
.section-organic {
  position: relative;
  overflow: hidden;
}
.section-organic::before {
  content: '';
  position: absolute;
  inset: -20%;
  background: radial-gradient(
    ellipse 60% 50% at 30% 40%,
    hsl(var(--accent-hue), 60%, 65%) 0%,
    transparent 70%
  );
  opacity: 0.15;
  filter: blur(60px);
}
```

---

## MATERIAL COMBINATIONS

> *"Numerous unforeseeable optical and tactile combinations and compositions are produced through the free selection of materials and techniques."*

Just as Maier combined corrugated cardboard + burlap + plywood, surfaces in UI can combine:

**Glass + grain**: Maximum modern material tension
```css
.glass-grained {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  /* Add grain overlay via ::after */
}
```

**Flat + scored grid**: Functional, technical
```css
.flat-gridded {
  background: var(--surface-base);
  background-image: linear-gradient(var(--border) 1px, transparent 1px),
                    linear-gradient(90deg, var(--border) 1px, transparent 1px);
  background-size: 40px 40px;
}
```

**Dense fill + open border**: Classical print reference
```css
.filled-outlined {
  background: var(--c-900);
  border: 2px solid var(--c-900);
  /* Outer space contrasts hard against the fill */
}
```

---

## MATERIAL ANTI-PATTERNS

| Pattern | Problem | Correction |
|---------|---------|------------|
| Glassmorphism everywhere | Glass is a special material — used universally it loses its "floating above" meaning | Reserve glass for floating/overlay elements only |
| Gradient on every card | Gradients suggest sheen/gloss — on flat content cards they create noise | Use gradients only when surface character needs to be "alive" |
| Shadow on shadows | Nested shadows create contradictory light sources | One shadow system, one implied light source |
| Grain applied at same opacity everywhere | Grain should be lighter on light surfaces, heavier on dark | Scale grain opacity with surface darkness |
| Texture without purpose | Decoration masquerading as material | Every texture should answer: what is this surface made of, and why? |
