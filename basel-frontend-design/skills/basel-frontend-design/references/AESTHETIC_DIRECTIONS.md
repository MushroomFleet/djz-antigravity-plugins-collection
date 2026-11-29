# Basel Frontend Design — Aesthetic Directions Reference
## Phase 0 vocabulary: committing boldly, executing with Basel rigor

---

## THE PURPOSE OF THIS FILE

Basel methodology gives you *how* to build a composition. It does not give you *what character* the composition should have. That is the work of Phase 0 — aesthetic commitment.

This file is the vocabulary for that commitment. It exists to prevent two failures:

1. **Defaulting to Swiss minimalism** because the method is Swiss. Basel principles apply to *any* aesthetic — maximalism, brutalism, retrofuturism, deco, toy/playful, luxury. The method disciplines the composition; it does not dictate the flavor.
2. **Defaulting to generic AI aesthetics** — Inter, purple gradients, pastel cards, rounded pill buttons, predictable shadow stacks. These are not aesthetic directions. They are the absence of a direction.

Commit to a tone *first*. Apply Basel rigor to execute it.

---

## THE ANTI-CONVERGENCE RULE

Across multiple generations, AI-generated interfaces converge on a narrow set of defaults. This is the single largest cause of AI-UI feeling generic. The defaults:

| Category | Convergent default | Correction |
|----------|-------------------|------------|
| Display font | Inter, Space Grotesk, Roboto | Choose type whose formal basis you can name — and vary across generations |
| Body font | System font stack | Pick a body face with articulable character (humanist, rational, geometric) |
| Primary accent | Indigo 500 / purple 600 | Start from the three-quality analysis and derive accent from content, not trend |
| Gradient | Purple → pink diagonal | If using gradient, justify its material character (glossy surface, light source, atmospheric layer) |
| Card | Soft shadow, 12px radius, white surface, medium padding | Question whether cards are needed; if yes, use weight/format to differentiate, not shadow-by-default |
| Button | Pill-rounded, primary = accent color, subtle shadow | Hierarchy by weight and scale; shape carries character (pill = soft, rectangle = rigid, sharp = industrial) |
| Hero | Centered headline, gradient text, glass card, floating shapes | Asymmetric layout, typographic weight hierarchy, material character specific to content |
| Dark mode | Slate/zinc background, cyan accent | Invert value poles; reduce saturation at extremes; design as a *different* material, not inverted colors |

**The test:** before shipping a choice, ask "is this what an AI would default to?" If yes, there is a better choice that serves the content more specifically.

**Vary across generations.** Light theme one, dark theme another. Serif display one time, grotesque the next. Amber accent once, teal the next. The discipline is not in picking *favorites*; it is in *re-deciding* for each context.

---

## DIRECTION: SWISS / CONSTRUCTIVIST

**Formal character:** Grid-locked. Orthogonal. Typographic hierarchy doing the heavy lifting. Flat surfaces. Functional color. Generous whitespace.

**Basel rigor:** This is the native territory of Maier's method. Apply it fully.

- Interval: 8px base, strict multiples.
- Contrast axis: typically weight (hairline / bold) combined with scale.
- Color: value-based palette with a single accent. Often black + white + one chromatic color.
- Typography: rational sans (Akzidenz-Grotesk, Univers, Neue Haas Grotesk, Söhne, Inter Display — used *deliberately*, not by default). Optional slab or humanist secondary.
- Negative space: primary compositional element. Draw it first.

**Anti-convergence note:** avoid the "Swiss design starter pack" — red accent on white, Helvetica at three sizes, perfect bilateral symmetry. Real Swiss work has asymmetry, weight tension, and a specific chromatic logic. If you find yourself reaching for Helvetica, try Neue Haas Unica, Söhne Breit, or Gräbenbach instead.

---

## DIRECTION: BRUTALIST / RAW

**Formal character:** Exposed structure. Unfinished surfaces. Off-grid elements. System font or monospace. Aggressive typography. Hard edges. No shadows. Visible borders. Yellow-on-black or high-contrast color pairs.

**Basel rigor:** brutalism *looks* lawless but succeeds only when the underlying composition is disciplined.

- Interval: still derives from a base unit — brutalism breaks the grid *deliberately*, not randomly.
- Contrast axis: extreme scale (enormous headlines against tiny body), extreme weight (ultra-black against hairline), extreme density (walls of text against voids).
- Color: often monochrome or two colors at maximum value contrast. Chromatic accents are rare and strong.
- Typography: system monospace, Times New Roman used ironically, Druk, Monument Extended, PP Neue Machina, Space Mono. Weight contrast is the hero.
- Material character: matt, raw, no glass, no gradient. Borders are visible and structural.

**Anti-convergence note:** "brutalist with a twist" rarely works. Commit fully: yellow-and-black, borders everywhere, monospace everything, or the aesthetic collapses into "edgy corporate." The formal principle must be *structural honesty*, not surface rebellion.

---

## DIRECTION: EDITORIAL / MAGAZINE

**Formal character:** Long-form reading comfort. Serif display. Articulated article hierarchy. Generous margins around body text. Pull quotes. Drop caps. Horizontal rules with meaning. Image captions that carry weight.

**Basel rigor:** editorial design is where typographic discipline matters most.

- Interval: body text sets the vertical rhythm; all other spacing derives from it.
- Contrast axis: formal (serif display vs sans body, or vice versa), plus scale progression across headline hierarchy.
- Color: restrained. Often ink-black on cream, with one accent for pull quotes or article markers.
- Typography: serif display (Canela, Tiempos, Untitled Serif, Ogg, GT Sectra) paired with either a rational sans body or a humanist serif body.
- Line length: strictly 60–75 characters. Inviolable.
- Leading: relaxed (1.5–1.7). The reading rhythm matters more than compression.

**Anti-convergence note:** do not default to "NYT-style." Editorial design has many voices — Real Review's brutal editorial, Apartamento's warm-domestic editorial, The Gentlewoman's considered-minimal editorial. Each is a specific formal position.

---

## DIRECTION: MAXIMALIST CHAOS

**Formal character:** Layered. Overlapping. Diagonal. Multiple typefaces in tension. Saturated color against saturated color. Decorative borders. Custom cursors. Grain overlays. Noise textures. Rotating elements. Dense information architecture.

**Basel rigor:** maximalism is the hardest direction to execute well because the base layer of composition must be *more disciplined*, not less. Without structural rigor, maximalism becomes noise.

- Interval: critical. The base unit is what keeps the chaos legible.
- Contrast axis: all of them. But one must still dominate — usually density or complexity.
- Color: the three-quality analysis becomes essential. Ten colors with no relational logic = mush. Ten colors with clear contrast logic (shared value, varied hue) = a symphony.
- Typography: three or four faces acceptable, each with a distinct formal basis and a clear role (display / accent / body / data).
- Figure/ground: the negative space carved out of density is what makes maximalism work. Without quiet zones, there is nowhere for the eye to rest.

**Anti-convergence note:** AI-default maximalism is usually "dark theme + neon accents + glass cards + particle effects." Real maximalism is David Carson, The Face magazine, Cari Vander Yacht, Mat Dolphin — visual density with structural intelligence.

---

## DIRECTION: LUXURY / REFINED

**Formal character:** Extreme restraint. Single-weight display. Hairline rules. Generous negative space. Desaturated or ink-rich color. Precise typography. No ornament. The opposite of maximalism but requires equal discipline.

**Basel rigor:** luxury is refinement — the quality-of-interval principle applied until nothing can be removed without collapse.

- Interval: wide. Base unit may be 12px or 16px rather than 8px.
- Contrast axis: minimal. Often a single axis — scale or weight — carries everything.
- Color: often monochromatic. Ink/cream, charcoal/bone, black/champagne. Single-hue palettes with wide value spread.
- Typography: serif display (Canela, Ogg, Optima) or a refined geometric sans (Söhne Mono, GT America, Futura PT). Small scale range. Hairline weights.
- Negative space: dominant. The emptiness is the content.

**Anti-convergence note:** avoid "Apple-product-page-default" — centered everything, thin sans serif, gradient hero image. Real luxury interfaces often break convention (off-center layouts, unusual proportions, archaic type) to feel distinctive.

---

## DIRECTION: RETRO-FUTURISTIC

**Formal character:** CRT scanlines. Monospace. Cyan/magenta/amber color pairs. Vector-graphic illustrations. Terminal aesthetics. Dot matrix. Synthwave gradients. 80s-90s computing references.

**Basel rigor:** this direction often leans on borrowed iconography; Basel rigor grounds it in actual composition.

- Interval: often tight (monospace unit grid).
- Contrast axis: typically hue contrast (cyan against magenta, amber against void black) combined with simulated screen artifacts.
- Color: limited palette, deliberate. Phosphor green, CGA cyan/magenta, amber terminal, vaporwave pink/purple.
- Typography: monospace (IBM Plex Mono, Berkeley Mono, JetBrains Mono, Geist Mono) or display faces with dot-matrix or pixel origins.
- Material character: emissive (glow, scan, flicker) rather than reflective.

**Anti-convergence note:** avoid synthwave-grid-in-3D-space — it is the single most overused retrofuturist cliché. Ground the direction in specific historical references (Teletext UK, MS-DOS 6.22, Apple IIe, early SGI Irix) rather than generic "80s aesthetic."

---

## DIRECTION: ORGANIC / NATURAL

**Formal character:** Curves. Soft edges. Warm palette. Natural textures (grain, paper, fabric). Asymmetric organic shapes. Flowing type. Hand-drawn or humanist typography.

**Basel rigor:** organic aesthetics still require compositional structure; "natural" is not permission for randomness.

- Interval: may be looser, but still systematic.
- Contrast axis: often texture (smooth vs grained) or density (dense vs open).
- Color: earth tones, botanicals, warm whites. Avoid saturated pure hues.
- Typography: humanist serif (Charter, Source Serif, Bely) or calligraphic display with a clean humanist body.
- Material character: grained, matt, papery. No glass, no glossy gradients.

**Anti-convergence note:** avoid wellness-brand-default — sage green, cream, a thin serif, one photograph of a plant. Real organic design has specific regional or historical reference (Scandi, Japanese minimalism, shaker, Californian craft).

---

## DIRECTION: ART DECO / GEOMETRIC

**Formal character:** Symmetric geometric ornament. Gold-on-black or brass-on-cream. Strong vertical emphasis. Stepped or chevron decoration. Capitalized display. Strict grid with ornamental flourish.

**Basel rigor:** deco is decorative *by principle* — but the ornament must derive from the underlying geometric system.

- Interval: tight, geometric, often anchored to golden ratio or √2 proportions.
- Contrast axis: scale and formal (ornament vs plain).
- Color: two-color palette often, with a metallic or strongly-chromatic third.
- Typography: geometric display (Futura PT, Eloquent JF, Trajan, Broadway, Peignot) with a quiet serif or sans body.
- Ornament: derives from the compositional grid — not applied as decoration.

**Anti-convergence note:** avoid "wedding-invitation default" — thin gold script on cream with a palm frond. Real deco is Saarinen's GM Tech Center signage, the Chrysler Building, Cassandre posters, A.M. Cassandre's Dubonnet campaign.

---

## DIRECTION: PLAYFUL / TOY-LIKE

**Formal character:** Oversized radius. Saturated primary colors. Chunky shadows. Wobbly borders. Oversized buttons. Comic-book type. Emoji-adjacent. Bouncy motion.

**Basel rigor:** playfulness requires precision. "Looks casual, built rigorously" is the aim.

- Interval: often based on a large unit (12, 16, or 24px) to feel chunky.
- Contrast axis: scale (big) and density (open).
- Color: saturated primaries with high value contrast. Often includes an unexpected color pair (teal + coral, lemon + plum).
- Typography: rounded geometric (Obviously, Generica, DM Sans) or hand-drawn display. Body stays readable and structured.
- Motion: organic material character (slight overshoot), but still derived from a base interval.

**Anti-convergence note:** avoid "Duolingo default" — rounded everything, saturated green, cartoon mascot. Real playful design is Anchor's podcast UI, old Mailchimp, Are.na's type choices.

---

## MULTI-DIRECTION: HYBRID COMPOSITIONS

Some projects require two directions in dialogue — e.g. brutalist data dashboard inside an editorial marketing site, or playful onboarding within a luxury product page.

**Basel rigor for hybrids:**
- One direction must dominate *per composition*. The other is a quoted voice, not a peer.
- The interval system bridges them — shared base unit, shared type scale ratio.
- The contrast axes may differ, but they must be *named* differently in each region.

**The test:** if you cannot name which direction is *dominant* in a given view, the hybrid has failed and you have two aesthetics fighting each other.

---

## CHOOSING A DIRECTION — THE ELICITATION

When the brief is ambiguous, do not silently default. The options are distinct enough that the wrong choice produces the wrong product. Elicit.

Likely useful prompts:

- "This content could read as editorial (serif display, long-form hierarchy) or brutalist (monospace, aggressive contrast). Which voice fits the audience?"
- "Is the dominant feeling quiet luxury (hairlines, negative space) or refined warmth (organic texture, humanist type)?"
- "Should this feel like a product of the present (rational sans, glass, motion) or a specific historical moment (deco, retrofuturist, mid-century Swiss)?"

The elicitation is part of the design — not a detour from it.

---

## THE COMMITMENT MOMENT

Once a direction is chosen, commit. Maier:

> *"Expected solutions designed through spontaneous experiments form the foundation for a general definition of criteria."*

Phase 0 ends with a single sentence, written before any code:

> *This interface is [direction] — characterized by [formal principle] — distinguished from AI-default by [specific counter-move].*

Examples:

- *This interface is refined-minimalist — characterized by a single-axis value progression in monochromatic ink — distinguished from AI-default by using a slab serif (not Inter) and rejecting the centered-hero convention.*
- *This interface is maximalist-editorial — characterized by four type voices in tension against a rigid 8px grid — distinguished from AI-default by using custom cursor states and a grain overlay derived from the base unit.*
- *This interface is brutalist — characterized by exposed monospace hierarchy and yellow-on-black contrast — distinguished from AI-default by rejecting all shadow, all radius, and all gradient.*

That sentence is the contract for Phases 1–4. Every subsequent decision is evaluated against it.
