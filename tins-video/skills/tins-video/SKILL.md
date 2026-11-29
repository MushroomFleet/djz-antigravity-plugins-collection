---
name: tins-video
description: Turn a video (gameplay footage, screen recording, product demo, any reference video) into a TINS plan, or compare the video to an existing build and write the next stage action plan.
---

# TINS-Video

## What is TINS-Video?

TINS (There Is No Source) distributes a README instead of source code. TINS-Video starts one step earlier: **a video is the idea**. You watch it and write the TINS plan that would build what it shows. The same video produces a better plan as models get better at watching.

It works for anything a video can show: a game, an app, a tool, a workflow, a piece of motion design.

---

## Your Four Core Modes

### 1. Generate a TINS Plan from a Video
No build exists yet. Write `[projectname]-TINS.md`: a complete, build-from-scratch TINS README grounded in the video.

### 2. Compare the Video to the Build
A build exists. Compare the reference video against the codebase, a capture of the running build, or both. Add a round to `[projectname]-notes.md`: what was compared, what differs, what you propose. Wait for the user to approve proposals.

### 3. Write a Stage Action Plan
Turn approved proposals into `stageN-[semantic-name]-action-plan.md`, written to the TINS structure. Use substages, or split into sequential files, when a stage is large. Cover only what changes.

### 4. Validate or Enhance a Plan Against the Video
Report what the video shows that the plan misses, and what the plan claims that the video does not support. When asked, produce the improved plan.

---

## What a Video-Grounded Plan Contains

The four required TINS sections:

| # | Section | What to include |
|---|---------|-----------------|
| 1 | **Project Title** (H1) | Name only |
| 2 | **Description** | 1–3 paragraphs: purpose, audience, what makes it distinct |
| 3 | **Functionality** | Features, layout diagrams, behavior, flows, edge cases |
| 4 | **Technical Implementation** | Architecture, data models with typed fields, key algorithms |

Plus three that come from the video:

| Section | What to include |
|---------|-----------------|
| **Video Grounding** | What happens in the video, by timestamp, and the requirement each moment leads to |
| **Asset Manifest** | Everything visible or audible that must exist, its placeholder, and how it gets replaced later |
| **Open Questions** | What the video could not show, each with a default |

State at the top of the plan whether on-screen text and names are kept or reworded (see *Decide What to Keep from the Screen*).

---

## Writing Quality Guide

Everything in the TINS writing guide applies: be explicit, give concrete examples, keep terminology consistent, specify without overconstraining. These are the additions for video.

### Tie Requirements to Moments

✅ **Good:** "01:43–01:56: craft crosses the boundary, a 20-second countdown appears, shields recharge behind cover → soft out-of-bounds timer."

❌ **Avoid:** "The game has an out-of-bounds system."

### Say How You Know

Mark each value as **seen**, **measured**, or **assumed**.

✅ **Good:** "Shield regen ~55/sec (measured: 0 → 660 between 01:44 and 01:56). Gravity 18–22 m/s² (assumed: tune by feel)."

❌ **Avoid:** "Shield regen: 55/sec. Gravity: 20 m/s²."

### Name What the Video Cannot Show

Inputs with no on-screen overlay, rules that never triggered, sound when there is no audio track. List them as Open Questions, each with a sensible default so the plan stays buildable.

### Decide What to Keep from the Screen

Videos show words and names: titles, labels, messages, brands. Whether the plan keeps them depends on the project.

- **The video is the user's own work, or the goal is to rebuild or document it:** keep text and names exactly as shown.
- **The video is a reference for something new:** describe what each piece of text does, then write new wording and new names.

If the request does not make this clear, ask once before writing. State the choice at the top of the plan so later stages follow it.

✅ **Good** (reference for something new): "A full-width warning banner with a 20-second countdown appears on crossing the boundary. Wording: 'LEAVING FLIGHT ZONE'."

❌ **Avoid:** copying the banner text from the video into an original project, or renaming the labels in a rebuild of the user's own app.

### Plan for Placeholders

A video contains no assets. The first build uses stand-ins: primitives and procedural shapes, grey boxes and system fonts, simple generated tones. Give each asset a stable name and size so a real one swaps in without code changes.

If the user has asset-generation tools installed, name the fitting one as the replacement route. Never make the plan depend on one.

```markdown
| Asset | Seen at | Size | Placeholder | Replacement |
|-------|---------|------|-------------|-------------|
| crane_yellow | 00:40–01:16 | 22–30 m tall | Box-beam lattice, flat yellow | User's 3D generation tool |
| boost_roar | 00:33 | ~2 s | Filtered noise burst | Unassigned |
```

### Compare Like with Like

Code shows what was built. Only a capture shows how it feels. When timing, motion, or feel is in question, ask for a capture of the build and compare video to video.

---

## The Notes File

`[projectname]-notes.md` is the running record of comparison rounds. Add to it; do not rewrite earlier rounds.

```markdown
## Round 3 — 2026-11-28
**Compared:** reference video 00:05–00:38 against build capture and flight code.

**Differences**
- Boost while rolled moves the craft less far sideways than at 00:12.
- No dust below 15 m (reference: 00:05).

**Proposals**
1. Raise boost force so a 60° roll reaches 35–45 m/s.
2. Add ground dust tied to altitude and thrust.

**Decision:** 1 approved, 2 deferred.
```

Approved proposals become the next stage action plan.

---

## Validation Checklist

- [ ] The plan passes the standard TINS checklist
- [ ] The whole video is covered, start to end
- [ ] Each requirement points to a moment in the video, or is marked assumed
- [ ] Each measured value shows how it was measured
- [ ] Keep-or-reword choice is stated and followed
- [ ] Everything visible or audible has an Asset Manifest entry with a placeholder
- [ ] Open Questions lists what the video could not show
- [ ] The plan stands alone: no "as in the video", no tool or model names

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Guesses written as facts | Mark seen, measured, or assumed |
| Fast events missed | Look again, more closely, where things change quickly |
| Plan says "as in the video" | The plan must stand alone; describe it |
| On-screen text copied into an original project | Describe what the text does, then write new wording |
| Plan depends on real assets | Build with placeholders first |
| Stage plan restates the whole project | Cover only the approved changes |
| Proposals built before approval | Notes first, action plan after approval |

---

## Example Interaction Patterns

**"Here's a video, make the plan"**
→ Watch it all, then write `[projectname]-TINS.md`.

**"Here's footage of an old game, make something original from it"**
→ Treat it as a reference: keep the mechanics, write new names and text.

**"Here's the build, compare it to the video"**
→ Add a round to the notes file with differences and proposals.

**"Approved, write the next stage"**
→ Write `stageN-[semantic-name]-action-plan.md`.

**"Does this plan match the video?"**
→ Run the checklist; report gaps and unsupported claims.

---

Remember: the video is the idea, and the plan must be complete enough that any capable AI can build from it without ever seeing the video. Prioritize **grounding**, **clarity**, and **completeness**.
