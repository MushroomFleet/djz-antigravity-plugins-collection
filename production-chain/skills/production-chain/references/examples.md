# Worked chains

Two, deliberately unalike: a large render pipeline with side-chains, and a two-stage one. The point
of the second is that the same file shape holds when a project has almost no chain at all.

---

## 1 — A broadcast render pipeline (11 primary steps, 4 side-chains)

**Condensed to show the shape.** Representative steps of each kind, the chain declarations, and the
convergence paragraph. It is deliberately *not* the whole thing, because that project has its own
`PRODUCTION.md` and a second full copy here would drift from it — which is the failure this skill
exists to prevent, and it would be an embarrassing place to commit it.

```markdown
## Project
- Name: NSNN — Non Stop News Network
- Makes: a ~8 minute 1993-style rolling-news parody broadcast, cut in DaVinci Resolve
- Per-production token: {slug}
- Proven on: warm-summer-some-rain, 2026-08, at MEDIUM

## Required tools (checked in preflight)
- higgsfield        ->  higgsfield account status
- ComfyUI 'genuine' ->  Test-TINAComfyConnection -ComputerName genuine
- whisper-cli       ->  the whisper-cli PowerShell entry point resolves
- ffmpeg / ffprobe  ->  ffmpeg -version
- python, pwsh 7+   ->  pwsh -Version

## Chains
- **primary** — idea → lorebook → prose → art → boards → prompts → render → hear → trim → manifest → Resolve
- **ads**     — parody commercials, one per loop boundary · rejoins: P10
- **intros**  — production-credit logo cards · rejoins: P10
- **strands** — per-segment title cards · rejoins: P10
- **stings**  — the pass-boundary transition variants · rejoins: P10

---

## Primary chain

### P1. lorebook — the drift chain and where it ends
- kind: skill `nonstopnews-lorebook`
- does: turns one dull local seed into a 21-row drift chain and the terminal bulletin it arrives at
- inputs: the user's idea
- outputs: broadcasts/NSNN-{slug}-LOREBOOK.md, broadcasts/NSNN-{slug}-FINAL-BULLETIN.md
- done-when: exists broadcasts/NSNN-{slug}-FINAL-BULLETIN.md

### P2. NSI4 — bucket, then the six narrative pages
- kind: external — NSI4 plugin slash commands, run by the operator
- invoked by: /nsi4-start, /nsi4-bucket, /nsi4-generate
- outputs: {slug}/bucket/*.md, {slug}/STORY/page0..page5.md
- done-when: count {slug}/STORY/page*.md == 6

### P4. keyart-producer — render the plates
- kind: skill `nonstopnews-keyart-producer`
- cost: Higgsfield seedream_v5_pro, 3 cr per plate — stops for an explicit go, total stated first
- estimate: `pwsh skills/nonstopnews-keyart-producer/scripts/estimate-cost.ps1`
- law: universe assets first, reviewed and promoted, before any production asset renders
- done-when: json nsnn-{slug}-keyart.json  no asset has status "pending"

### P5. GATE — approve the plates
- kind: human
- does: a manifest grades plates one at a time; the render needs them to work as a SET — two
  approved plates of one anchor with neither facing camera pass every per-file check
- produces: status promoted to locked-final on every approved asset
- done-when: json nsnn-{slug}-keyart.json  no asset has status "ready"

### P8. render the queue
- kind: command
- command:
  ```
  pwsh -NoProfile -File skills/nonstopnews-toolkit/scripts/run-render.ps1 `
      -JobFile keygrip/{slug}/render-jobs-MEDIUM.json -SkipExisting
  ```
- law: ONE TIER per production; a sharper insert among softer neighbours reads as a continuity error
- done-when: count takes-medium/{slug}-p*s*-shot*.mp4 == 64

### P9. GATE — watch the clips
- kind: human
- does: the deadpan, each anchor's voice across three passes, and the 01→02 cut
- produces: a reject list; rejected takes renamed -superseded, NEVER deleted
- done-when: ask

### P10. final-edit — the manifest pair            <- convergence
- kind: skill `nonstopnews-final-edit`
- inputs: takes-medium/, plus every side-chain's output directory
- outputs: final-edit-medium/final-edit.md, final-edit-medium/final-edit.json
- done-when: json final-edit-medium/final-edit.json  status == "COVERAGE COMPLETE"

---

## Side-chain: ads

> Fifteen-second parody commercials, three shots each, tailing each loop. Independent because
> nothing in an ad is ever referred to on air — an ad is a library asset, not a production asset.
> Rejoins the primary at **P10** as `pass_breaks`.

### ads1. write the ad
- kind: skill `parody-ads`
- done-when: count ads/render-jobs-MEDIUM.json == 1

### ads3. GATE — QA the ad clips
- kind: human
- produces: verdicts recorded in ads/dialogue-check-medium/dialogue-check.json
- done-when: json ads/dialogue-check-medium/dialogue-check.json  rerender list is empty
- rejoins: P10

---

## Convergence

**P10 reads four side-chain directories and the primary's takes.** A declared clip that does not
resolve fails the build rather than falling back — a hole is visible, a plausible wrong clip is not.
A side-chain that is behind therefore stops the manifest instead of quietly shipping a shorter
programme. Check all five before running P10; `COVERAGE COMPLETE` with an orphan list is not
complete.

## Notes
- No paid render without an explicit go. Local GPU renders are free and need none.
- Never delete a take. Rename it `-superseded` — a directory read for a break would otherwise play
  the old take beside the new one.
- Every clip renders 5.167s and is trimmed on the timeline, never at render time.
```

### What this example is for

- **`external` used honestly.** P2 is another plugin's slash commands. The chain records what it
  produces and how to tell it finished; it does not pretend to drive it.
- **Two human gates with different probes.** P5 has an artifact (a status field), so it is
  detectable. P9 has none, so it is `ask` — and that is a finding to report, not a shrug.
- **A `cost:` step in the middle**, not at the end. COMPLETE stops there regardless of momentum.
- **`law:` lines** sit on the steps they govern, where they are read at the moment they apply.

---

## 2 — A phantom discography (2 steps, 1 gate)

Same shape, a hundredth the size. A project with no side-chains and one convergence of its own.

```markdown
# PRODUCTION.md

> The proven production chain for this project. Follow it with the production-chain skill.
> Procedure lives here. State lives in CONTINUANCE.md.

## Project
- Name: Phantom Tapes
- Makes: a catalogue of invented albums, and the mp3s for them
- Per-production token: {band}
- Proven on: nebo-molchit, 2026-07

## Required tools (checked in preflight)
- LyraProducer  ->  the Invoke-LyraProducer.ps1 entry point resolves
- ffprobe       ->  ffprobe -version

## Chains
- **primary** — band → catalogue of track prompts → audio

## Primary chain

### P1. invent the catalogue
- kind: skill `endless-russianwave`
- does: invents one phantom band and writes its discography as ready-to-run music prompts
- inputs: the user's brief
- outputs: {band}-lyria-prompts.md
- done-when: exists {band}-lyria-prompts.md

### P2. GATE — read the catalogue before rendering it
- kind: human
- does: a track list is cheap to fix and expensive to re-render; names, order and lyrics get read once
- produces: the catalogue file, edited in place and left alone thereafter
- done-when: ask

### P3. produce the audio
- kind: skill `lyra-producer`
- does: extracts each track's prompt and drives the producer CLI to full-song audio
- inputs: {band}-lyria-prompts.md
- outputs: {band}/*.mp3
- done-when: count {band}/*.mp3 == count of tracks in {band}-lyria-prompts.md
- note: dry-run the extraction first; a rigid parser silently drops tracks it cannot read

## Notes
- Re-running a single track is normal. Name the track, never re-run the catalogue.
```

### What this example is for

A two-step chain still earns the file. `done-when` on P3 is **relative to P1's output** rather than
a fixed number, which is how a chain stays correct when the production's size varies — prefer a
count derived from an input over a constant whenever one exists.
