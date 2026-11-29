---
name: gpt-image-basel-diagram
description: Generate a markdown file of ready-to-paste GPT Image 2 prompts for technical architecture, pipeline, and infographic diagrams from any project spec, README, TINS, GDD, mermaid diagram, or freeform system description — every output set built on a bespoke aesthetic commitment using Basel School rigor (interval, three-quality colour analysis, weight-driven hierarchy, named figure/ground) rather than a generic preset. Use when the user asks for "diagram prompts", "architecture illustrations", "pipeline diagrams", "infographic prompts", "system diagrams", "illustration prompts", "GPT Image 2 prompts", "design-quality diagrams", "Basel diagrams", or "non-generic diagrams" alongside source material. Also trigger on "illustrate this pipeline", "turn this spec into diagram prompts", or any mention of GPT Image 2 / gpt-image-2 with a system description. Prefer over gpt-image-2-diagram when diagrams should feel deliberately designed, or when the user mentions Basel, Maier, Swiss design, or generic AI-default aesthetics.
---

# GPT Image 2 × Basel Diagram Prompt Generator

Turn any technical spec — a README, TINS, GDD, pipeline document, codebase walkthrough, mermaid diagram, or freeform system description — into a sequence of ready-to-paste GPT Image 2 prompts for architecture, pipeline, and infographic illustrations. The output is a single markdown file the user can copy prompts out of directly into the GPT Image 2 API or any frontend that uses it (Higgsfield, PixelDojo, fal.ai, Felo, ImagineArt, or the OpenAI API directly).

This skill is for **prompt generation**, not image generation. The output is always a markdown file of prompts.

## Core principle

Two failures produce bad diagram sets. **Convergence** — slate-and-cyan dark mode by reflex, Inter typography by reflex, every subsystem in a different unrelated colour, even spacing throughout, the visual language indistinguishable from any other AI-generated tech illustration. **Bold style without structural logic** — striking palette and aggressive type draped over a layout where colour roles are arbitrary, intervals are inconsistent, and figure/ground is accidental.

This skill prevents both: **commit deliberately to an aesthetic direction for the project at hand** (Phase 0 contract), then **build the style anchor with Basel rigor** (interval, three-quality colour analysis, weight-driven hierarchy, named figure/ground). Every output set is bespoke. There are no style presets to pick from — the absence of a menu is the point.

The skill bakes in the prompt patterns OpenAI's official cookbook recommends for infographics, slides, and diagrams (verbatim-quoted labels, explicit canvas hierarchy, role-coloured palettes, `quality: "high"` for text-dense layouts) so the output is production-ready, while wrapping those patterns in a structural design discipline so the result actually looks designed rather than defaulted.

## When to use this skill

Trigger whenever the user provides source material describing a technical system and wants to produce a coordinated set of diagram illustrations. The source material can be any of:

- A README, TINS, or GDD
- A pipeline document or architecture spec
- A codebase walkthrough or file tree
- A mermaid diagram (to be re-rendered as illustrated prompts)
- Freeform prose describing a system
- A conversation in which the system was discussed

This skill is the right choice **whenever the diagrams need to feel deliberately designed**. If the user just wants quick generic diagrams and doesn't care about visual character, the lighter `gpt-image-2-diagram` skill is fine — but in practice users almost always benefit from the Basel-aware version, because the AI-default look is the most common complaint about generated diagrams.

## Workflow

Follow these phases in order. Phase 0 is non-negotiable — it is the design commitment that everything else is judged against.

### Step 1: Read the source material

If the user has attached files, read them. If they have pasted a spec inline, work from that. If they have pointed at a prior conversation, read what you need. Quality of prompts depends entirely on understanding the system.

Specifically identify:

- The system's core components and how they interact
- The main data flows through the system
- Any subsystems, modules, or tiers worth isolating
- Named entities (models, services, functions, tables, tools) that should appear verbatim in diagrams
- Any mermaid diagrams in the source — these are strong hints about what the author already considers diagrammable
- **Any aesthetic cues in the source material** — brand palette, existing screenshots, references to design influences, mood words ("playful", "industrial", "editorial", "brutalist"). Surface these explicitly; they feed Phase 0.

### Step 2: Ask three setup questions

Use `ask_user_input_v0` to gather the parameters that define the output set. Ask all three in a single tool call, but only ask the ones that aren't already settled by the conversation.

1. **How many prompts?** Options: `6-8 (key pipelines only)`, `10-12 (broad coverage)`, `15+ (one per subsystem + flows)`, `You decide what fits`
2. **Aspect ratio?** Options: `Landscape 1536x1024 (slide-friendly)`, `Portrait 1024x1536 (docs/vertical scroll)`, `Square 1024x1024 (social/thumbnails)`, `Mix based on content`
3. **Aesthetic direction (free-text or pick a starting point)?** Provide several deliberately *non-default* directions as starting points the user can refine: `Editorial / spec-document (serif headers, restrained palette, generous margins)`, `Industrial schematic (monospace, technical-drawing rules, hairline grid)`, `Constructivist / Swiss (weight-driven, single accent, geometric)`, `Maximalist developer (saturated, dense, layered information, tension)`, `Describe your own direction`. Note in the question text: "We will refine this in Phase 0 — the goal here is just to set the starting point."

If the user has already expressed a clear aesthetic direction, skip question 3 and confirm what you read.

### Step 3: Phase 0 — write the aesthetic contract

Before generating any form models or prompts, write **one contract sentence** following this shape:

> *"This diagram set is [direction] — characterized by [formal principle] — distinguished from AI-default tech-diagram aesthetic by [specific counter-move]."*

The third clause is the most important. It must name a specific concrete thing the prompt set will *not* do. Common AI-default tech-diagram tells to refuse:

| AI-default convergent tell | Anti-convergence counter-move |
|---|---|
| Inter / Roboto everywhere | Pick a typeface whose formal basis you can name (e.g. "JetBrains Mono for labels, Söhne for headers" or "IBM Plex Mono throughout") |
| Slate-and-cyan dark mode by reflex | Derive palette from three-quality contrast analysis, not the dark-tech default |
| Every subsystem in an unrelated colour | One value-contrast scaffold + one accent earned by the system's most important node |
| Soft glassmorphic node fills | Question whether nodes need fill at all; outlines + weight contrast may carry it |
| Even spacing throughout | Asymmetric proportions; one zone deliberately denser, one deliberately sparser |
| Centered hub + radiating spokes for everything | Match the layout to the actual structure of the data (lanes, timeline, split, swimlanes, hub-and-spoke is one option among many) |

Show the user the contract sentence. Then continue. The contract is referenced in every subsequent decision.

### Step 4: Phase 1 — generate 3–5 form models, pick one

Before writing any prompts, propose 3–5 *structural* approaches (not visual sketches) for the diagram set. Each form model is a one-line description of the formal character + interval logic + dominant contrast axis. Examples:

- *"Editorial — serif display titles + monospace labels, value contrast carries hierarchy, single warm accent reserved for the system's spine, generous left margin throughout the set."*
- *"Industrial schematic — monospace throughout at two weights, hairline 0.5px rule structure, no fills, hue-only contrast (warm/cool) distinguishes runtime from data subsystems, all diagrams sit on a fixed grid module."*
- *"Constructivist — single sans display at 700/400, two-colour scaffold (deep red + black on bone white) with brightness-only secondary differentiation, asymmetric proportions (golden-ratio splits) across all diagrams."*

Pick one with the user (or pick yourself if they say "you decide"). This is the **form model**. It is the structural commitment that the style anchor will encode.

### Step 5: Choose the diagram slices

Now list the diagrams you plan to produce. A good set covers:

- **A hero/overview diagram** — the whole system at a glance (always include this; it is also the diagram that declares the colour-contrast logic explicitly)
- **The main data flow or pipeline** — the spine of the system as a numbered sequence
- **Each major subsystem that has distinct internal structure** — one diagram each
- **An end-to-end trace** — if the system has a characteristic "single request" or "single turn" flow, close with this

Skip candidates that would be mostly tabular, that are fully covered by another diagram, or that would have fewer than ~5 nodes. A good diagram has between 6 and 25 nodes — fewer is too thin, more overwhelms GPT Image 2's label-rendering capacity.

For each diagram, decide whether it is "spine" (the overview + main flow + end-to-end — these will declare the full colour scaffold) or "leaf" (subsystem internals — these inherit the scaffold and only need to specify the colour roles in play within them).

### Step 6: Phase 2/3 — build the bespoke style anchor

This is where the form model becomes a paragraph of style direction that gets pasted into every prompt. The anchor must encode all five Basel instruments. Build it with explicit decisions in this order:

**6a. Interval (rhythm).** Pick a base unit (8px is the safe default; 4px for dense, 12–16px for editorial). Specify node padding, gap between nodes, and grid spacing as multiples of the base unit. State this in the anchor.

**6b. Typography.** Pick exactly one or two typefaces whose formal difference (or chosen-singular character) you can name. Default fallbacks if the user has no preference:
- Editorial direction → Charter or Source Serif for display, IBM Plex Mono for labels
- Industrial direction → JetBrains Mono throughout at two weights
- Constructivist direction → Söhne or Neue Haas Unica at 700/400
- Maximalist direction → mix monospace body with display sans (e.g. IBM Plex Mono + Söhne Breit) — declare the contrast
- Avoid Inter/Roboto unless the user explicitly asks for them

State weight contrast explicitly: "display at 700, body at 400" reads with more authority than the same sizes both at 600. **Weight contrast is the primary hierarchy lever for diagram labels.**

**6c. Colour — three-quality analysis (hybrid rigor).** Decide which **one or two** of {hue, value, brightness} carry the contrast scaffold, and write the logic into the anchor. Subsystems get colour roles assigned from this scaffold. Examples:

- *"Value-only contrast scaffold: subsystems share a single hue (deep blue 220°), differentiated by lightness — frontend at L=72%, backend at L=42%, data at L=22%. Single hue accent (warm orange, 28°) reserved for the system's primary spine."*
- *"Hue-only contrast scaffold: every subsystem uses the same lightness (L=58%) and saturation (S=55%), differentiated only by hue position — browser at 200° (cool blue), backend at 280° (violet), external at 30° (warm orange), data at 150° (green)."*
- *"Hue + Value contrast: backend lanes are darker and cooler (220°, L=35%), client lanes are lighter and warmer (40°, L=70%). Single saturated accent (red, 0°, S=80%) for the most critical path."*

The hero diagram declares this logic explicitly in its prompt (`"Color logic: value-only contrast scaffold across subsystems; single hue accent reserved for the spine pipeline"`). Subsystem diagrams inherit it implicitly — they just specify which colour roles are in play within that subsystem.

If the project has its own brand palette in the source material, derive the contrast logic from it rather than ignoring it. State the mapping at the top of the output file.

**6d. Figure/ground.** Decide whether nodes have fills, outlines, or both. State this explicitly. State the negative-space rule: "the largest continuous empty region of the canvas is adjacent to/framing [the most important element]". Do not let negative space be residue.

**6e. Linear differentiation.** Specify stroke weights — node strokes (1.5px is GPT Image 2's reliable default; 0.5px hairline for industrial; 2px for whiteboard), arrow weights, grid weights. Use weight differences as a hierarchy signal between primary flow arrows (heavier) and secondary references (lighter).

**6f. Material surface.** Pick one position on each axis: matt vs glossy, dense vs open, rigid vs flexible (corner radius), layered vs flat (shadows or no). Avoid glassmorphism by default — reserve it for genuine "floating overlay" semantics.

**Write all of the above into a single anchor paragraph.** This paragraph is what gets pasted into every prompt as `[Apply shared style anchor.]` (with the full text quoted once at the top of the output file).

The anchor is **load-bearing**. Without it, prompts drift across the set; colours are picked at random; typography varies. The whole skill exists to produce one rigorous anchor and a set of prompts that all reference it.

### Step 7: Write the prompts

For each diagram, follow the **8-part prompt structure** below. The structure is not negotiable — every prompt must include all 8 parts, in this order.

#### The 8-part structure

**1. Deliverable label.** Open with what the image *is*, using language GPT Image 2 recognises:
- `Create a technical architecture diagram titled "..."` — for structural system maps
- `Create a technical flowchart infographic titled "..."` — for numbered sequence flows
- `Create a technical diagram titled "..."` — generic fallback for subsystem diagrams
- `Create a system infographic titled "..."` — for concept explainers with less emphasis on flow

Do NOT open with "a beautiful illustration of..." or "an image showing...". GPT Image 2 trained on the artifact-spec framing; artistic framing degrades label rendering.

**2. Canvas directive.** State the overall layout immediately after the title. Examples:
- `Canvas: landscape, six vertical lanes grouped into three columns.`
- `Canvas: landscape, one horizontal timeline running left to right across the full width, with ten numbered stages as rounded rectangle nodes.`
- `Canvas: landscape, split asymmetrically 38/62 left-to-right (golden ratio).`
- `Canvas: landscape, four horizontal swimlanes, top to bottom.`

The canvas directive carries the **proportion** instrument from Basel. Avoid equal subdivision unless the data is genuinely peer (3-equal-columns is the most common timid choice). State asymmetric splits explicitly.

**3. Node content, verbatim.** Every label that must appear in the rendered image goes in **double quotes**. Group by zone. For sub-captions, use the pattern `"Node label"   caption: "smaller secondary text"`.

**4. Arrow directives.** Spell out what connects to what, with labels where they matter. For numbered flows, tell the model to number the arrows. State arrow weight if it differs from the anchor default (e.g. "primary spine arrows at 2.5px, secondary references at 1px").

**5. Colour roles (with Basel logic for spine diagrams).** Spine diagrams (hero, main flow, end-to-end) declare the contrast logic in addition to the role mapping:
```
Color logic: value-only contrast scaffold; single warm accent (orange 28°) 
reserved for the spine. Color roles: deep slate (L=22%) for DATA, 
mid slate (L=42%) for BACKEND, light slate (L=72%) for BROWSER, 
warm orange accent on the spine arrows only.
```
Leaf diagrams (subsystem internals) just inherit and specify which roles are present.

**6. Style anchor reference.** Every prompt ends with `[Apply shared style anchor.]`. The full anchor sits once at the top of the output file as a blockquote.

**7. Quality directive.** `Quality: high.` for any diagram with more than ~10 labels, dense text, or small typography. `Quality: medium.` is acceptable for sparse diagrams. Default to `high`.

**8. Hard constraints.** Close with explicit exclusions:
```
No watermarks, no extra labels, no decorative elements.
```
For diagrams with strict label lists, add `All names render verbatim. No extra entries.`

### Step 8: Assemble the markdown file

Write the final file to `/mnt/user-data/outputs/[project-slug]-illustration-prompts.md` and call `present_files` on it.

The file must include, in order:

1. **Title + meta block** — model (`gpt-image-2`), default size, default quality, one-line style description
2. **The Phase 0 contract sentence** — quoted as a blockquote so the user can see the design commitment
3. **The form model summary** — one line stating which structural approach was chosen
4. **The shared style anchor** — quoted as a blockquote, the full paragraph that goes into every prompt
5. **The colour scaffold** — a small table mapping subsystem → colour role → value/hue/brightness reasoning
6. **One numbered H2 section per prompt**, prompt in a fenced code block, ending with `[Apply shared style anchor.]`
7. **Generation notes** — iteration tips (use `images.edit` with `input_fidelity: "high"` rather than re-rolling; bump to `2560x1440` for label-density issues; flag any diagram >20 labels as at the ceiling)

Filename slug rule: lowercase, hyphens for spaces, keep acronyms uppercase if the project uses them, target under 40 chars. Examples: `SYNTH-illustration-prompts.md`, `photo-sharing-app-illustration-prompts.md`.

#### Output file skeleton

````markdown
# [Project Name] — GPT Image 2 Illustration Prompts

**Model:** `gpt-image-2`
**Size:** `1536x1024` (landscape)
**Quality:** `high`
**Style:** [one-line summary, e.g. "editorial spec-document with monospace labels and value-only colour scaffold"]

---

## Design commitment

> *[Phase 0 contract sentence here, quoted verbatim.]*

**Form model:** [one-line summary of the chosen structural approach.]

---

## Shared style anchor (paste into every prompt)

> [Full anchor paragraph — interval, typography, colour logic, figure/ground, stroke weights, material surface — all in one continuous paragraph.]

---

## Colour scaffold

| Subsystem | Role colour | Three-quality reasoning |
|---|---|---|
| BROWSER | [hex / named] | [e.g. "L=72%, lightest in value scaffold"] |
| BACKEND | [hex / named] | [e.g. "L=42%, mid-value"] |
| DATA | [hex / named] | [e.g. "L=22%, darkest"] |
| SPINE accent | [hex / named] | [e.g. "single hue contrast (warm orange 28°), reserved for primary flow"] |

---

## 1. [First diagram title]

```
[Full GPT Image 2 prompt following the 8-part structure.]
[Ends with `[Apply shared style anchor.]` and quality + constraints lines.]
```

---

## 2. [Second diagram title]

```
[Full prompt.]
```

---

[... repeat for each diagram ...]

---

## Generation notes

- Text-dense diagrams want `quality: "high"`. `medium` risks garbled labels above ~10.
- All literal in-image text is quoted. GPT Image 2 locks spelling and spacing on quoted copy.
- Palette is by role and follows the contrast scaffold above. Don't drift between subsystems.
- Paste the shared style anchor into every prompt. Without it, colours and type drift across the set.
- If a diagram comes back with wrong labels or missing nodes, don't rewrite — use `images.edit` with `input_fidelity: "high"` and a single-change instruction. Iteration beats re-rolling.
- For label-density issues, try `2560x1440` (still in the reliable zone).
- [Project-specific notes — e.g. "Diagram 8 has ~24 labels and is at the ceiling; consider splitting if labels drop."]
````

### Step 9: Summarise and hand off

After presenting the file, give the user a short (5–10 line) summary covering:

- How many prompts; what slices of the system they cover
- The Phase 0 contract sentence in one line
- The colour scaffold logic in one line (which contrast axis carries it)
- Any deliberate omissions and why
- Warnings about specific diagrams at the edge of the label-density limit (>20 labels — recommend `2560x1440` or splitting)
- A reminder that the shared style anchor is load-bearing — it must be pasted into every prompt or colours and type will drift across the set

## Anti-convergence rule (specific to diagrams)

Before shipping each prompt, ask: *"Is this what an AI default would produce?"* If the answer is yes, there is a more specific choice that better serves the system being diagrammed. Common diagram-specific defaults to refuse:

| Default tell | Counter-move |
|---|---|
| All nodes the same shape and size | Vary node format by role (hub = larger, leaf = smaller; data store = different shape from compute node) |
| Every arrow the same weight | Spine arrows heavier, reference arrows lighter |
| Even-spaced 3-column layout | Asymmetric proportions; let importance dictate area |
| Floating particles, glow effects | Reject ambient decoration; geometry only |
| All text in one weight | Headers at 700, labels at 500, captions at 400 |
| Drop shadows on every node | Shadows only when elevation has spatial meaning |
| Every diagram identical layout | Match layout to data shape — timeline for sequence, lanes for parallel work, hub-and-spoke for orchestrator+tools, swimlanes for cross-team |

## Critical patterns

These come from OpenAI's official GPT Image 2 prompting guide (April 2026) and from field-tested behaviour. Deviating from them produces visibly worse diagrams.

**Verbatim labels in double quotes.** GPT Image 2 locks spelling and spacing when copy is in quotes. Unquoted labels get paraphrased or dropped. Every label, node title, section header, tool name, and field name that must appear in the rendered image goes in double quotes.

**Palette by role + Basel contrast logic.** Assigning one colour per subsystem from a deliberate three-quality contrast scaffold (rather than reaching for "amber/violet/cyan/emerald/red" because they look techy) produces diagrams with structural meaning. The hero declares the logic; leaves inherit it.

**`Quality: high` for text-dense diagrams.** Any diagram with more than ~10 labels should specify `Quality: high.` `Medium` produces garbled or dropped labels.

**The shared style anchor is load-bearing.** Every prompt must reference the anchor. If prompts are run in separate sessions without it, the colour roles drift and the set stops being visually consistent.

**Iteration beats re-rolling.** Tell the user: if a diagram comes back with wrong labels or missing nodes, don't rewrite the prompt — use the OpenAI `images.edit` endpoint with `input_fidelity: "high"` and a single-change instruction (`"keep everything; fix only the third node to read exactly 'buildSystemPrompt'"`). Include this in the generation notes section of every output.

**Label-density ceiling.** GPT Image 2 handles up to ~25 labels reliably at 1536x1024. Above that, either bump to `2560x1440` or split the diagram into two halves. Flag any diagram in the set that exceeds this threshold in the handoff summary.

**Negative space is positive form.** This is the Basel rule made operational for diagrams: name what *isn't* covered by nodes. The empty region of the canvas should be adjacent to the most important element, not residue between nodes. State this in the canvas directive: `"Reserve the upper-left third as negative space framing the hero label."`

## Worked example (condensed)

Below is a condensed pair of prompts from a real diagram set generated for the SYNTH framework — a voice-to-voice personal assistant architecture. It uses the **older preset-based approach** (dark-mode developer aesthetic, picked from a menu rather than derived from a Phase 0 contract). Use it to calibrate the *shape* of good output — verbatim labels, explicit canvas directive, role-coloured palette, every prompt referencing the shared anchor.

A Basel-aware run of the same project would replace the preset-style anchor below with a Phase 0 contract sentence and a bespoke anchor declaring its three-quality colour logic explicitly. Otherwise the structure is identical.

### Shared style anchor (this is what gets pasted into every prompt)

> Dark-mode technical diagram. Near-black background (#0B0F14), subtle 1px grid at 8% opacity. Nodes are rounded rectangles with 1.5px neon strokes on dark fill (#111821). Neon accent palette by role — cyan (#22D3EE) for browser/frontend, amber (#F59E0B) for Google GAPI surfaces, violet (#A78BFA) for Cloudflare Worker logic, magenta (#F472B6) for tools, emerald (#34D399) for data stores, red-orange (#F87171) for OpenRouter. Typography: Inter or IBM Plex Sans, white primary text, muted slate secondary text. Arrows: 1.5px neon with small arrowheads, gently curved for parallel routes. No drop shadows, no gradients inside nodes, no decorative icons, no stock illustrations. Clear legible labels, generous 24px padding, crisp hierarchy. No watermarks, no logos, no extra text beyond what is specified verbatim.

### Example prompt 1 — Hero overview (column-grouped lanes)

```
Create a technical architecture diagram titled "SYNTH — voice-to-voice personal assistant architecture".

Canvas: landscape, six vertical lanes grouped into three columns.

Left column, one lane labeled "BROWSER (React + Vite)":
stack three rounded nodes vertically, top to bottom —
  "MicButton · MediaRecorder"
  "ChatTranscript · PersonaHeader"
  "KokoroTTS · ONNX / WASM (on-device)"

Middle column, one wide lane labeled "CLOUDFLARE WORKER":
stack five nodes vertically —
  "requireAdmin · Firebase JWT"
  "assistant.ts · SSE chat orchestrator"
  "ZeroPersona · buildSystemPrompt + mood accumulator"
  "composeMemoryForPrompt · 3-block assembler"
  "buildToolRegistry · permission-gated"

Right column split into three stacked lanes:
  Top lane "GOOGLE GAPI" with five small nodes side-by-side:
    "gemini-3.1-flash-lite-preview"
    "gemini-3.1-flash-tts-preview"
    "gemini-3.1-flash-live-preview"
    "gemini-3.1-flash-image-preview"
    "gemini-embedding-001"
  Middle lane "OPENROUTER (async video)" with one node:
    "kwaivgi/kling-video-o1"
  Bottom lane "DATA" with four nodes side-by-side:
    "D1 · SQLite"
    "R2 · blob storage"
    "KV · flags"
    "Vectorize · embeddings"

Arrows: Browser lane → Worker lane (labeled "POST /api/assistant/chat · SSE"), Worker lane → GAPI lane (labeled "streamGenerateContent"), Worker lane → OpenRouter lane (labeled "submit · poll"), Worker lane ↔ Data lane (bidirectional, labeled "read / write").

Color roles: cyan for BROWSER, violet for WORKER, amber for GAPI, red-orange for OPENROUTER, emerald for DATA.

[Apply shared style anchor.]

Quality: high. No watermarks, no extra labels, no decorative elements.
```

### Example prompt 2 — Spine pipeline (numbered horizontal timeline)

```
Create a technical flowchart infographic titled "SYNTH chat turn — single-message lifecycle".

Canvas: landscape, one horizontal timeline running left to right across the full width, with ten numbered stages as rounded rectangle nodes connected by thick arrows. Each node shows a step number in a neon badge, a short title, and one line of secondary text underneath.

Steps verbatim, in order:
  1. "Resolve active persona"     — "personas table · active pointer"
  2. "Resolve mood state"         — "dynamic flag · alpha · prior (v, a)"
  3. "Compose memory block"       — "user-authored + recalled + residue"
  4. "buildSystemPrompt"          — "deterministic · same inputs → same prompt"
  5. "buildToolRegistry"          — "permission-gated declarations"
  6. "streamGeminiChat"           — "models/{model}:streamGenerateContent"
  7. "Tool dispatch loop"         — "functionCall → execute → functionResponse"
  8. "Speech summary"             — "<speech>…</speech> → TTS backend"
  9. "Persist turn"               — "mood accumulator · turns row · R2 md log"
  10. "SSE close"                 — "done event · token usage"

Below the timeline, draw a thin sidebar labeled "MOOD ACCUMULATOR" containing the formula rendered as math: "state_t = α · state_{t-1} + (1 − α) · signal_t" with a small note "α ≈ 0.7".

Color the sequence with a subtle violet-to-cyan neon gradient across the ten numbered badges so progression reads visually. Arrows between nodes are 2px neon with small arrowheads.

[Apply shared style anchor.]

Quality: high. Text must render verbatim as specified. No extra steps, no decorative icons.
```

### What to notice

- **Two different layouts for two different data shapes** — the hero uses column-grouped lanes (structural map); the spine uses a numbered horizontal timeline (sequence). Layout matches data shape; one layout for everything is the AI-default tell.
- **Every label that must appear in the image is in double quotes** — model names, function names, table names, file paths. Unquoted text gets paraphrased or dropped.
- **Colour roles are stated explicitly per subsystem** — `cyan for BROWSER, violet for WORKER, amber for GAPI`. The hero declares; subsystem diagrams would inherit.
- **Each prompt ends with `[Apply shared style anchor.]`** — load-bearing. Without it, prompts run in separate sessions drift in colour and typography.
- **Hard constraints close every prompt** — `Quality: high. No watermarks, no extra labels, no decorative elements.` This is what keeps GPT Image 2 from adding ambient decoration.
