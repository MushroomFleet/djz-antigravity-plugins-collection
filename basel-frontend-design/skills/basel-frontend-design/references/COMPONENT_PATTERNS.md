# Maier Design — Component Patterns Reference
## Basel Principles Applied to Common UI Components

---

## HOW TO USE THIS FILE

These are not templates to copy — they are **worked examples of Maier's four phases applied to specific component types.** For each component:
1. The formal model is stated
2. The contrast axis is identified
3. The interval logic is defined
4. The failure modes from Maier's critique are flagged

Read the relevant section before building the component.

---

## NAVIGATION

### Formal Model
Navigation is a **linear sequence** with a position indicator. Its formal character: few → many (items), clear → implied (current state), dominant → receding (active vs passive).

### Contrast Axis
Primary: **weight contrast** (active item vs. passive items)  
Secondary: **brightness contrast** (not color change — brightness shift in the same hue)

### Interval Logic
Navigation items are equally spaced (interval), but the active item breaks the interval with weight. The break is the signal.

```css
.nav {
  display: flex;
  gap: var(--sp-5);
  align-items: center;
}

.nav-item {
  font-size: var(--text-sm);
  font-weight: 400;
  color: var(--text-secondary);
  text-decoration: none;
  padding-block: var(--sp-1);
  border-bottom: 2px solid transparent;
  transition: color 0.15s, border-color 0.15s;
}

.nav-item[aria-current="page"] {
  font-weight: 600;
  color: var(--text-primary);
  border-bottom-color: var(--accent);
  /* Weight + bottom border = two signals. Never three. */
}

.nav-item:hover:not([aria-current]) {
  color: var(--text-primary);
  /* Hover changes value only. Not weight, not color, not position. */
}
```

### Maier Failure Modes for Navigation
- Using color alone for active state (not accessible; not strong enough contrast)
- Background pill for active state (breaks the linear rhythm of the bar)
- All items at same weight (no contrast axis)
- Icon + label + indicator all simultaneously different for active item (three signals too many)

---

## CARDS

### Formal Model
A card is a **contained unit** with a clear figure/ground relationship. Its format (aspect ratio) is its character.

### Contrast Axis
Choose ONE primary axis for the card's visual organization:
- **Top-to-bottom value progression**: Image (high complexity) → content (lower complexity) → action (single focus)
- **Horizontal weight progression**: Label (light) → heading (heavy) → body (light) → action (medium)

### Interval Logic
The padding inside a card must be consistent. The gap between cards must relate to the padding.

```css
.card {
  border-radius: var(--sp-1);
  overflow: hidden;
  background: var(--surface-raised);
  box-shadow: var(--shadow-1);
  
  /* Consistent internal interval */
  --card-pad: var(--sp-3);
  
  display: grid;
  grid-template-rows: auto 1fr auto;
}

.card-image {
  aspect-ratio: 16/9;
  object-fit: cover;
  width: 100%;
}

.card-content {
  padding: var(--card-pad);
  display: grid;
  gap: var(--sp-2);
}

.card-label {
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--accent);
}

.card-title {
  font-size: var(--text-lg);
  font-weight: 700;
  line-height: var(--leading-tight);
  color: var(--text-primary);
}

.card-body {
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  color: var(--text-secondary);
}

.card-action {
  padding: var(--card-pad);
  border-top: 1px solid var(--border);
}
```

### Maier Failure Modes for Cards
- Arbitrary aspect ratio (not from the format system)
- Padding that doesn't match the grid interval
- More than two type sizes (weight should carry hierarchy, not scale proliferation)
- Drop shadow for decoration rather than spatial function
- Image without aspect ratio constraint (layout collapse risk)

---

## BUTTONS

### Formal Model
A button is a **call-to-action unit**. Its formal qualities: contained form with clear figure/ground, readable at glance, hierarchically distinct from surrounding text.

### The Button Hierarchy (Three levels maximum)
1. **Primary**: Filled, high contrast. One per view or section.
2. **Secondary**: Outlined or ghost. Multiple per view.
3. **Tertiary/Text**: No container. For low-emphasis actions.

```css
/* Base button — all share these properties */
.btn {
  display: inline-flex;
  align-items: center;
  gap: var(--sp-1);
  font-size: var(--text-sm);
  font-weight: 600;
  line-height: 1;
  padding: var(--sp-2) var(--sp-3);
  border-radius: var(--sp-1);
  border: 2px solid transparent;
  cursor: pointer;
  transition: all 0.12s;
  letter-spacing: 0.02em;
}

/* Primary — maximum contrast */
.btn-primary {
  background: var(--accent);
  color: white;
  border-color: var(--accent);
}
.btn-primary:hover {
  background: var(--accent-strong);
  border-color: var(--accent-strong);
}

/* Secondary — outline only */
.btn-secondary {
  background: transparent;
  color: var(--text-primary);
  border-color: var(--border-strong);
}
.btn-secondary:hover {
  border-color: var(--text-primary);
}

/* Ghost/Tertiary — no container */
.btn-ghost {
  background: transparent;
  color: var(--accent);
  border-color: transparent;
  padding-inline: var(--sp-1);
}
.btn-ghost:hover {
  color: var(--accent-strong);
}
```

### Maier Failure Modes for Buttons
- Rounded-pill buttons everywhere (no formal character; just soft)
- Primary button not actually standing out from page (insufficient contrast)
- Three primary buttons competing on one screen
- Gradient backgrounds on buttons (too much visual noise for a functional element)

---

## DATA TABLES

### Formal Model
A table is a **rhythm structure** — alternating intervals of row and column. The formal character: regular intervals (rows) with occasional weight breaks (headers, subtotals).

### Contrast Axis
**Value contrast** between header and body. **Weight contrast** between label columns and data columns.

```css
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--text-sm);
}

.table thead th {
  padding: var(--sp-2) var(--sp-3);
  text-align: left;
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-secondary);
  border-bottom: 2px solid var(--border);
  /* Header: small caps with tracking = formal, distinct from body */
}

.table tbody td {
  padding: var(--sp-2) var(--sp-3);
  color: var(--text-primary);
  border-bottom: 1px solid var(--border);
  /* Body: regular weight, regular size */
}

/* Label column — slightly different weight to distinguish key from value */
.table td:first-child {
  font-weight: 500;
  color: var(--text-secondary);
}

/* Alternating rows: subtle value difference, not jarring */
.table tbody tr:nth-child(even) td {
  background: hsl(var(--hue), 30%, 97%);
  /* Same hue as surface, slightly different value */
}
```

### Maier Failure Modes for Tables
- All cells same weight (no hierarchy between label and value)
- Zebra stripe color too strong (breaks the rhythm instead of supporting it)
- Column widths not considered (data tables need columns sized to content type, not equal distribution)
- No visual separation between header and body

---

## DASHBOARD LAYOUTS

### Formal Model
A dashboard is an **organization** of multiple modules in a format. The formal model mirrors Maier's Graphic Exercises phase 3 — all pieces arranged in a horizontal-vertical structure where all criteria are equivalent.

### The Three-Tier Hierarchy
1. **Primary metric**: Largest, most contrast, most whitespace
2. **Secondary metrics**: Medium scale, grouped
3. **Supporting data**: Dense, tabular, minimum scale

### Layout Strategy
```css
.dashboard {
  display: grid;
  gap: var(--sp-3);
  
  /* Not equal columns — weighted toward the primary */
  grid-template-columns: 2fr 1fr 1fr;
  grid-template-rows: auto;
}

/* Primary metric takes full width at top */
.dashboard-primary {
  grid-column: 1 / -1;
}

/* Or: primary takes the weighted column */
.dashboard-primary {
  grid-column: 1;
  grid-row: 1 / 3;
}
```

### Maier Failure Modes for Dashboards
- All cards equal size (no hierarchy; everything competes)
- Random asymmetry (asymmetry must follow the data importance, not visual variety for its own sake)
- Excessive chart decoration (Maier: *"inessential elements should be omitted"*)
- Four different chart types of similar importance (use consistent chart type for comparable data)

---

## FORMS

### Formal Model
A form is a **sequential progression** from open (empty) to closed (complete). Each field is a station in the progression.

### The Form Interval
All field heights, all label spacing, all helper text spacing must derive from the base interval. A form with inconsistent field heights breaks the rhythm.

```css
.form-field {
  display: grid;
  gap: var(--sp-1);
}

.form-label {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
}

.form-input {
  width: 100%;
  padding: var(--sp-2) var(--sp-2);
  font-size: var(--text-base);
  border: 1.5px solid var(--border);
  border-radius: var(--sp-1);
  background: var(--surface);
  color: var(--text-primary);
  transition: border-color 0.12s;
  height: calc(var(--unit) * 5); /* 40px — anchored to unit */
}

.form-input:focus {
  outline: none;
  border-color: var(--accent);
  /* Focus: change border value (stronger), not border color (different hue) */
}

.form-helper {
  font-size: var(--text-xs);
  color: var(--text-secondary);
  /* Helper text: same font, smaller scale, lower value */
}

.form-error .form-input { border-color: hsl(0, 70%, 50%); }
.form-error .form-helper { color: hsl(0, 70%, 45%); }
```

### Maier Failure Modes for Forms
- Labels and inputs at same visual weight (no distinction between instruction and response)
- Inconsistent field heights (broken rhythm)
- Error state using only color (inaccessible; add icon or different wording)
- Excessive helper text (omit what the label communicates; add only what label cannot)
