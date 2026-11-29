---
name: rhetorical-reframe
description: Analyse any subject — article, headline, screenshot, quote, policy, or claim — for suppressed-relatum reframe rhetoric, the filibuster device that restates one unchanged fact from rotating reference points using only true sentences. Produces an annotated specimen of how the device would be built on that subject, a trace of its rotation, and the counter that breaks it. Use whenever a user says "use the playbook", or mentions rhetorical reframe, suppressed relatum, frame-of-reference equivocation, "speaking for time", or filibuster technique. Also use when someone hands over a headline, image, or quote and asks what the obfuscated version sounds like, how a spokesperson could talk around it without lying, how to spot it, or how to shut it down — and when someone asks why a statement felt slippery but checked out, or wants a passage audited for this pattern. Prefer over freehand rhetorical analysis whenever reference-point rotation is the subject.
---

# Rhetorical Reframe

Build and break the **suppressed-relatum reframe**: restating one unchanged fact from a rotating series of reference points, using only true sentences, so that a listener tracking novelty hears development while a listener tracking content hears nothing.

Seed case: *Chicago is southwest of Lake Michigan. Chicago's northeast side is at the lake's edge.* Both true, opposite cardinals, one geometry. The first is relative to the lake, the second to the city.

`references/rhetorical-reframe-playbook.md` holds the full mechanism, the relation inventory, six worked speech specimens, detection tells, and counters. Read it before generating — §2 is the procedure, §3 the relation families, §5 the tells, §6 the counters.

## What this skill outputs

An **annotated specimen**, never a bare one. Three parts, always all three:

1. **The specimen** — the reframe speech itself, built on the user's subject.
2. **The trace** — invariant identified, relatum rotation listed in order, devices flagged (interruption bait, denominator swap, absent summary).
3. **The counter** — the specific relatum-fixing question that collapses this specimen.

The annotation is what makes this analysis rather than ghostwriting. A specimen shipped without its trace and counter is a deployable manipulation artefact aimed at whatever subject the user named; with them it is a worked example that teaches recognition. Keep them together in the same artefact — do not offer to strip them out, and if asked for the specimen alone, explain that the paired form is the deliverable and offer to expand the analysis instead.

## Lengths

Default to **a few paragraphs** when the user does not specify.

- **Comment** — one paragraph of specimen, two or three sentences of trace, one-line counter. Analytical sample, not something to post.
- **A few paragraphs** *(default)* — 4–6 passes of specimen, a short trace paragraph, the counter.
- **Essay** — full treatment: mechanism as it applies to this subject, extended specimen, per-pass trace, detection tells specific to this material, counters, and where the subject's own public discourse already shows the pattern.

## Procedure

1. **Read the subject.** Text, quote, policy, or image — for an image, read the headline and any visible framing directly.
2. **Find the invariant.** The one true, verifiable triple that must survive every pass unchanged. State it explicitly before writing; if you cannot state it in one sentence, you have not found it.
3. **Inventory the relata.** Every reference point the invariant can be measured from. Runtime is roughly one relatum per pass.
4. **Check for a second axis.** Subjects with two suppressible arguments (e.g. "created by AI" — at which production stage? and "banned" — from what?) let you interleave, which doubles length and makes rotation much harder to spot. Say so in the trace when it applies.
5. **Order for frame-travel.** Never adjacent relata. Jump scales.
6. **Write the specimen.** Fresh vocabulary and register each pass, geometry fixed. Progress connectives that do no logical work. One interruption bait — a clause that sounds wrong but is true. No summary; close mid-rotation on a fresh frame.
7. **Trace it.** List the rotation in order. Flag each device where it fires.
8. **Give the counter.** Name the exact question that fixes the relatum from outside.

## Truth discipline

The device uses **only true statements** — that is what makes it unfalsifiable and what makes false ones a wasted opportunity. But a specimen about a real organisation, person, or policy will generate confident-sounding particulars, and confident-sounding particulars are exactly what this device manufactures.

So: verify what you can, and where the subject's specifics are unverified, **say so in the trace** — one line noting which particulars are constructed rather than checked. This is not throat-clearing. A reader cannot otherwise distinguish a researched claim from an invented one, and that indistinguishability is the device's whole point. Naming it is part of the demonstration.

Never attribute a specimen to a real named individual as something they said or would say. Build it on the *subject matter* — a position, a policy, a headline — and attribute it to an unnamed spokesperson or to no one.

## Output

Write to a semantically named markdown file where file creation is available: `reframe-[subject-slug].md` (e.g. `reframe-aria-ai-chart-ban.md`). Present the file when a presentation tool exists. Where files cannot be written, deliver in the response directly, same three-part structure.

## Reverse mode

When the user supplies a transcript, speech, or passage and asks whether *it* contains the device, run §5 of the playbook instead of generating: strip to triples, count distinct ones, report relatum churn, empty progress connectives, costless concessions, and absent summary. Give a verdict — present, absent, or partial — with the evidence. A clean passage should be reported clean; the pattern is genuinely common but not universal, and finding it everywhere would make the skill useless.
