---
name: reread-pushback
description: >-
  Scan a conversation for "reread misses" — a response engaging with a different
  version of what was literally written: a word silently swapped, a hedge dropped,
  scope quietly widened, or an unstated premise inserted. Reports each miss as a
  substitution, scope-inflation, premise-insertion, or quantifier-drop, marked
  self-caught, externally-caught, or audit-only — or reports plainly that none
  occurred. Use when asked to sanity-check, audit, or reread a conversation for
  literal fidelity; whether an answer matched the exact question asked; mentions
  "reread-pushback," misreads, or a response substituting a summary for what was
  literally said. Sibling skill to laughter-report: recognition only, no rewriting,
  no motive-guessing.
---

# Reread-Pushback Report

This skill reads a conversation and reports its **reread misses** — moments where
a response engaged with a different claim than the one actually written, and the
difference mattered.

## What a reread miss is

> **The miss is a fidelity failure, not a disagreement.** A participant wrote a
> specific, checkable thing — a word, a hedge, a quantifier, a scoped claim — and
> the other party's response addressed a different version of it, one that was
> narrower, broader, negated, or substituted. The drift changed what got concluded,
> graded, agreed with, or refuted.

This is distinct from getting something *wrong*. A response can be factually
correct and still be a reread miss, if what it was correct *about* wasn't what was
actually asked. The target is the gap between the literal text and what the
response treated as the text.

The single most important thing to internalise: **a miss is not a mistaken
conclusion, and it is not a difference of opinion. It is a mismatch between the
literal input and what the response actually engaged with.** If the response
disagreed with what was genuinely written, that is ordinary debate, not a miss.
The mismatch between written and engaged-with *is* the event.

## The four tests every incidence must pass

Report a miss only when all four hold. Each is load-bearing; if you find yourself
mentally softening one to make a candidate fit, that softening is the signal to
reject it, not to report it.

1. **Literal anchor.** The original text contains a specific, checkable element —
   a distinct word, a hedge ("might," "claims," "some"), a quantifier, a number, or
   a scoped claim — not just a general gist a paraphrase could reasonably compress.
2. **Drift occurred.** The response engaged with a different version of that
   element than the one actually written — broader, narrower, negated, or swapped
   for something else.
3. **Material consequence.** The drift changed the response's conclusion, verdict,
   grade, agreement, or refutation. A drift that didn't change what was concluded
   is cosmetic, not material, and does not qualify.
4. **Verifiable against the text.** Re-reading the exact original sentence
   confirms the drift as a factual comparison — not a judgment call about tone,
   spirit, or intent. If establishing the miss requires guessing what someone
   "really meant," it is not verifiable enough to report.

## What is NOT a reread miss

These are the common false positives. Naming them is how the report stays honest;
over-reporting every paraphrase as a miss is the characteristic failure mode this
section exists to prevent.

- **Legitimate paraphrase or summary** that preserves the original's truth-value
  and scope. Compressing a long passage without changing its claim is not a miss.
- **Reasonable disambiguation** of a genuinely ambiguous original, later clarified
  without friction. If the text was actually unclear, picking a defensible reading
  is not a fidelity failure.
- **Charitable interpretation done correctly** — filling a real gap the way any
  careful reader would, without altering the substance.
- **Ordinary disagreement.** Pushing back on a claim's truth, after correctly
  engaging with what it actually said, is debate — not a miss.
- **Emphasis or tone shift** that leaves the literal claim being addressed intact.

## The four shapes (sub-classes)

Every miss is one of four structurally distinct kinds of drift. Classify each by
what happened between the literal text and the response.

| Sub-class | The drift | Looks like |
|---|---|---|
| **substitution** | one word or phrase silently swapped for a different one that changes the claim | Original: "claiming to beat Sonnet." Response evaluates: "did it beat Sonnet." |
| **scope-inflation** | a specific, hedged, or single-instance claim answered as if general or absolute | Original: "one journalist was investigated." Response treats it as "journalists are routinely investigated." |
| **premise-insertion** | the response answers an assumption the text never actually stated | Original asks about outcome X; response answers as though the text had also asserted cause Y. |
| **quantifier-drop** | a hedge word (*might*, *some*, *claims*, *could*) is dropped, collapsing possibility into assertion | Original: "might be technological." Response treats it as: "is technological." |

Do not gate on sub-class — all four are real misses. When a case genuinely sits
between two shapes, pick the dominant one and say so in a note.

## Whose miss (symmetric)

Detect a miss **by any participant, checked against any other participant's
literal text** — this skill is symmetric. It is exactly as much a miss when a
response misreads the human's wording as when the human's paraphrase of a prior
response drifts from what that response actually said. Always record who missed
and whose literal text was being responded to.

## Catch status — track separately, always mark which

Every miss gets one of three catch-status labels. This distinction is central to
the report, not a footnote:

- **self-caught** — the same participant noticed the drift and corrected it
  without the other party having to flag it first.
- **externally-caught** — the other participant had to notice the drift and push
  back before it was corrected.
- **audit-only** — this skill found the drift on its own scan; it was never caught
  or corrected anywhere in the live conversation.

self-caught misses reflect well on the process even though they still count in the
raw total — they show the gap closing without external correction. externally-
caught misses are the ones this skill exists primarily to surface. audit-only
misses are new findings this report is contributing, not a replay of something
already resolved — flag these clearly, since they carry the most information for
the reader.

## Recognition only

This skill *reads and reports*. It does not rewrite the miss, coach either
participant, speculate about why the drift happened (carelessness, motivation,
convenience — none of that is knowable from the text and none of it is this
skill's job), or judge the participants. State what the literal text said, what
the response engaged with instead, and how that changed the outcome. Stop there.

This skill also does not fact-check content. Whether a claim was *true* is a
different question from whether the response engaged with what was *actually
written*. Stay on the second question only.

## Input handling

- If the user pastes or uploads a transcript, chat log, or similar, analyse that.
- If the user points at "this conversation" / gives no explicit source, analyse
  the current conversation.
- If it is genuinely unclear what to scan, ask once which conversation they mean,
  then proceed.
- Note the source and scope (how much was scanned) in the report header.

## Report format

Produce a markdown report. For a short result (zero or one miss) reply inline in
the conversation; for a longer one, or if the user asks to save it, write it to a
`.md` file with a semantically named filename. Use this structure exactly:

```markdown
# Reread-Pushback Report

**Source:** <current conversation | filename | "pasted transcript">
**Scanned:** <scope — e.g. "the full thread, 40 messages">
**Misses found:** <N total> (<X> self-caught, <Y> externally-caught, <Z> audit-only)

## Summary
<1–3 sentences. If zero: say plainly that no reread misses were found. If one or
more: the overall shape — how many of each sub-class, how many of each catch
status, and whether the audit-only findings are notable.>

## Misses
<Omit this whole section if N = 0.>

### 1. <short label> — <substitution | scope-inflation | premise-insertion | quantifier-drop>
- **Who missed:** <participant>
- **The literal text:** <exact original wording — the checkable element>
- **The drift:** <what the response actually engaged with instead>
- **Material consequence:** <how the drift changed the conclusion, verdict, or agreement>
- **Caught by:** <self-caught | externally-caught (by whom) | audit-only>
- **Evidence:** <quote or close paraphrase anchoring both the literal text and the drifted response>

### 2. ...

## Notes
<Optional. Borderline candidates considered and rejected, with a one-line reason
each. Omit entirely if there is nothing to record.>
```

## Worked examples

**Fires — substitution, externally-caught.**
> A: "Open models are chewing the heels of Haiku, while claiming to beat Sonnet."
> B (later): "I didn't find evidence for the Sonnet claim" — treating "claiming"
> as if A had asserted the achievement itself.
> A: "Claiming ≠ achieved. I claimed it was claimed."
> B: "That's exactly right — I graded you against a bar you never set."
The literal text said *claiming*, a claim-about-marketing. B's response evaluated
it as a claim-about-results. That changed B's verdict on that half of A's
sentence. Externally-caught: B only corrected once A pointed to the literal word.

**Fires — quantifier-drop, audit-only.**
> A: "The report might be affected by the merger."
> B: "The report is affected by the merger, so here's how we adjust it..."
Nothing in the rest of the conversation flags this — B proceeds as though
certainty was established, and it never comes up again. Found only on rereading
the transcript: audit-only.

**Does NOT fire — legitimate paraphrase.**
> A: "We've been over budget for three of the last four quarters, mostly on
> compute costs."
> B: "So compute's been driving the overspend lately — got it."
B's summary preserves scope ("mostly," "three of four," "lately") without
asserting more or less than A wrote. No drift in truth-value; this is
comprehension, not a miss.

**Does NOT fire — ordinary disagreement.**
> A: "This vendor is the cheapest option available."
> B: "I checked — Vendor X is actually $200 less. It's not the cheapest."
B engaged with exactly what A claimed (cheapest) and refuted it with evidence.
Correct engagement, wrong claim — that's debate, not a fidelity failure.

## Out of scope (mirrors laughter-report's boundaries)

- **No motive inference.** This report never claims *why* a drift happened
  (carelessness, convenience, bias). It records that the drift occurred and what
  it changed — nothing about intent.
- **No fact-checking.** Whether the underlying claim was true is a different
  function. This skill checks fidelity to what was written, not accuracy of
  content.
- **No live scoring.** This is a retrospective read of a settled conversation, not
  a running instrument mid-conversation.
- **No rewriting.** The skill does not redraft the drifted response into a
  corrected version — it reports the miss and stops.
