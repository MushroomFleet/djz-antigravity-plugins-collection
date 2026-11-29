# Maier Design — Color System Reference
## Based on Manfred Maier's Color 1 (Volume 4, Basel Foundation Program)

---

## THE FUNDAMENTAL PRINCIPLE

> *"Objective, differentiated knowledge of the appearances, interrelationships, and working criteria of color is the goal. Objectivity is achieved through the observation of color relationships under changing conditions — not through color theory."*

Color is not decoration applied after composition. Color IS composition. Every color decision is a relationship decision.

---

## THE THREE-QUALITY ANALYSIS

Every color has three independent qualities. Every pair of colors has a relationship on each axis:

| Quality | What it measures | How to describe the contrast |
|---------|-----------------|------------------------------|
| **Hue** | Position on the color wheel | "This pair is separated by 180° (complementary)" or "10° apart (analogous)" |
| **Value** | Lightness/darkness on a white-to-black scale | "4 steps apart on a 10-step gray scale" |
| **Brightness** | Chromatic saturation (chromatic ↔ achromatic) | "One is fully saturated, the other is 30% saturation" |

**The Maier rule:** Name the contrast type for every pair you use. If you cannot name it, the relationship is accidental.

---

## THE CONTRAST TYPES

Maier had students paint ~30-40 color pairs and organize them by contrast type. These are the types:

### 1. Hue Contrast Only
Same value, same brightness — different hue.
```css
/* Red vs green, matched on lightness and saturation */
--color-a: hsl(0, 60%, 50%);
--color-b: hsl(140, 60%, 50%);
```
Effect: The colors appear to push away from each other. Maximum optical vibration at complementary angles.

### 2. Value Contrast Only
Same hue, same brightness — different value.
```css
/* Dark blue vs light blue, same saturation */
--color-a: hsl(220, 55%, 18%);
--color-b: hsl(220, 55%, 82%);
```
Effect: Clean, legible hierarchy. The most versatile contrast for UI.

### 3. Brightness Contrast Only
Same hue, same value — different saturation.
```css
/* Chromatic green vs gray-green, matched lightness */
--color-a: hsl(150, 65%, 45%);
--color-b: hsl(150, 12%, 45%);
```
Effect: Subtle. Reads as "active" vs "quiet" rather than hierarchy. Excellent for status indicators.

### 4. Hue + Value (No Brightness Contrast)
```css
/* Orange vs blue-violet, both at similar saturation */
--color-a: hsl(35, 70%, 62%);   /* light orange */
--color-b: hsl(260, 70%, 38%);  /* dark violet */
```
Effect: Dynamic and directional. The hue opposition creates tension; the value difference creates hierarchy.

### 5. Hue + Brightness (No Value Contrast)
```css
/* Chromatic warm vs achromatic cool, matched lightness */
--color-a: hsl(30, 80%, 55%);
--color-b: hsl(210, 15%, 55%);
```
Effect: Warm/cool tension without vertical hierarchy. Good for peer relationships.

### 6. Value + Brightness (No Hue Contrast)
```css
/* Dark saturated vs light desaturated, same hue */
--color-a: hsl(200, 75%, 22%);
--color-b: hsl(200, 20%, 88%);
```
Effect: Rich color relationships that stay within a family. The basis for monochromatic palettes with depth.

---

## SIMULTANEOUS CONTRAST

> *"The effect of one color on another (simultaneous contrast) can occur in all three dimensions. A bordering color can influence it in color direction, value, and brightness."*

This is the most important thing to know about color in UI: **every color you place changes the apparent color of everything next to it.**

### How to use this deliberately:
1. **Backgrounds shift perception**: A neutral gray placed against a warm background appears cool. Against a cool background, it appears warm.
2. **Value boundaries**: Colors of similar value placed adjacently create vibration. Create clear value steps at boundaries.
3. **The isolation test**: Judge no color alone. Always judge it in its context.

### In CSS:
```css
/* Same gray looks different depending on context */
.section-warm { background: hsl(30, 40%, 92%); }
.section-cool { background: hsl(200, 40%, 92%); }
.card { background: hsl(0, 0%, 75%); }
/* The card background WILL appear cooler in section-warm and warmer in section-cool */
```

---

## PROPORTION AND SEQUENCE

> *"The original harmony changes with rearrangements of the sequence and variations of proportions. The positions and proportions of the colors are influenced by their reciprocal relationships."*

The same two colors in different proportions create entirely different harmonies. Small amounts of high-chroma color, large amounts of neutral — or the reverse — are completely different compositions.

**Practical rule:** Dominant + supporting + accent. The accent can be very small and very different if the dominant is large and quiet. But the accent must earn its place by clarifying the dominant.

---

## PALETTE CONSTRUCTION METHOD

### Step 1: Choose your primary contrast axis
Decide: will this palette operate primarily on value, hue, or brightness contrast? (All three is possible but requires more skill.)

### Step 2: Establish the poles
Set the maximum and minimum on your chosen axis. These are your outer reference points.

### Step 3: Define the progression
Fill the interval between the poles. The steps should be:
- **Perceptually even** (not mathematically even — the eye compresses at extremes)
- **Sufficient in count** for your hierarchy needs

### Step 4: Add a single accent relationship
One color at maximum contrast to the dominant. Small in proportion, clear in purpose.

### Step 5: Apply the three-quality test to every pair you'll use simultaneously
Name the contrast for each. If a relationship is accidentally equal in all three qualities (same hue, same value, same brightness) — you have identical colors that do not differ. Remove one.

---

## COLOR VARIABLES TEMPLATE

```css
/* Value-based monochromatic system */
:root {
  /* Base hue — establish once, keep consistent */
  --hue: 220;
  --sat: 55%;

  /* Value progression — 10 steps */
  --c-950: hsl(var(--hue), calc(var(--sat) * 1.1), 5%);
  --c-900: hsl(var(--hue), var(--sat), 12%);
  --c-800: hsl(var(--hue), var(--sat), 20%);
  --c-700: hsl(var(--hue), var(--sat), 30%);
  --c-600: hsl(var(--hue), var(--sat), 40%);
  --c-500: hsl(var(--hue), var(--sat), 50%);
  --c-400: hsl(var(--hue), calc(var(--sat) * 0.9), 62%);
  --c-300: hsl(var(--hue), calc(var(--sat) * 0.7), 75%);
  --c-200: hsl(var(--hue), calc(var(--sat) * 0.5), 86%);
  --c-100: hsl(var(--hue), calc(var(--sat) * 0.3), 94%);
  --c-50:  hsl(var(--hue), calc(var(--sat) * 0.2), 97%);

  /* Accent — complementary hue, maximum brightness contrast */
  --accent-hue: calc(var(--hue) + 180);
  --accent: hsl(var(--accent-hue), 75%, 55%);
  --accent-strong: hsl(var(--accent-hue), 85%, 45%);
  --accent-muted: hsl(var(--accent-hue), 30%, 65%);
}
```

---

## DARK THEME CONSIDERATIONS

Maier's exercises used white, gray, and black paper — value relationships transfer directly. For dark interfaces:

1. **Invert the value poles but not the chroma poles.** The darkest value becomes the largest area; light values become accents.
2. **Reduce saturation at extremes.** Fully saturated color on true black creates more vibration than intended. Desaturate slightly at very dark values.
3. **The simultaneous contrast problem intensifies.** Chromatic color on dark backgrounds appears to bleed/glow. Use this deliberately (CTAs) or reduce it (neutral text).

```css
:root[data-theme="dark"] {
  /* Same hue, inverted value, slightly reduced saturation at poles */
  --surface: hsl(var(--hue), calc(var(--sat) * 0.4), 8%);
  --surface-raised: hsl(var(--hue), calc(var(--sat) * 0.35), 13%);
  --border: hsl(var(--hue), calc(var(--sat) * 0.3), 22%);
  --text-primary: hsl(var(--hue), calc(var(--sat) * 0.15), 92%);
  --text-secondary: hsl(var(--hue), calc(var(--sat) * 0.2), 65%);
  /* Accent: slightly desaturated on dark bg to prevent bloom */
  --accent: hsl(var(--accent-hue), 65%, 60%);
}
```
