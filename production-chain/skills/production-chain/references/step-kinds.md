# Step kinds, attributes, and `done-when` probes

*How to capture each kind of step during UPDATE, and how COMPLETE executes it.*

---

## The four kinds

### `skill` — an agent invokes a named skill

The commonest kind in a skill-heavy project.

**Capture:** the skill's exact name, what it consumes, what it emits, and any arguments the run
actually used. If the skill has modes, say which one.

**Execute:** invoke the skill and let it do its job. **Do not reimplement it inline** — the whole
value of a chain of skills is that each one owns its craft. If a skill needs a decision, that is a
`human` step and belongs in the chain as one.

```markdown
### P6. keygrip — render-ready shot prompts
- kind: skill `nonstopnews-keygrip`
- does: converts the drift chain's beats and the boards into 5-second prompt blocks, wiring
  reference images from the keyart manifest
- inputs: broadcasts/NSNN-{slug}-LOREBOOK.md, {slug}/STORY/page*.md, boards/, nsnn-{slug}-keyart.json
- outputs: keygrip/{slug}/{slug}-p*s*-*-keygrip.md
- done-when: count keygrip/{slug}/*-keygrip.md == 21
```

### `command` — a literal command

**Capture the command that actually worked**, verbatim, including the flags. A generic recipe is
how a chain drifts back into folklore.

**Execute:** run it, check the exit code, then check `done-when`. An exit code of 0 is not evidence
the artifact exists.

```markdown
### P8. render the queue
- kind: command
- does: submits every job to the local GPU host, one at a time, retrying transient faults
- command:
  ```
  pwsh -NoProfile -File skills/nonstopnews-toolkit/scripts/run-render.ps1 `
      -JobFile keygrip/{slug}/render-jobs-MEDIUM.json -SkipExisting
  ```
- law: one tier per production — never mix tiers inside one takes directory
- outputs: takes-medium/*.mp4
- done-when: count takes-medium/{slug}-*.mp4 == 64
```

### `external` — a tool or agent outside this repo's control

Slash commands from another plugin, a separate CLI, an MCP-driven application, another agent
session. You can describe and check it; you may not be able to drive it.

**Capture:** what it is, what invokes it, what it leaves behind, and — honestly — whether this
chain can run it or only wait for it.

**Execute:** run it if it is drivable. If it is not, **treat it exactly like a human step**: stop,
say what must happen elsewhere, and say what artifact will prove it happened.

```markdown
### P2. NSI4 — bucket, then the six narrative pages
- kind: external — NSI4 plugin slash commands, run by the operator
- does: builds the story bucket, then writes page0..page5 as narrative prose
- invoked by: /nsi4-start, /nsi4-bucket, /nsi4-generate
- outputs: {slug}/bucket/*.md, {slug}/STORY/page0..page5.md
- done-when: count {slug}/STORY/page*.md == 6
```

### `human` — a person

Not a footnote. In most real production chains this is the majority of the wall-clock and all of the
quality.

**Capture:** what they must judge, why no tool can do it, and **what their decision leaves behind**.

**Execute:** stop. State the judgement needed and where to record it. Never infer that a gate passed
because downstream artifacts exist — somebody may simply have carried on.

```markdown
### P9. GATE — watch the clips
- kind: human
- does: the deadpan, each voice across three passes, and the cut. No instrument can score any of it
- produces: a reject list; rejected takes renamed -superseded, never deleted
- done-when: ask
```

---

## The two attributes

### `cost:` — this step spends money

Goes on any kind. **COMPLETE always stops before a `cost:` step**, states unit cost × count = total,
and waits for an explicit go — even mid-run, even when the step would otherwise be automatic, even
if the user said "run the whole chain".

Record an `estimate:` command where one exists, so the number is computed rather than remembered.

```markdown
- cost: Higgsfield seedream_v5_pro, 3 cr per plate — stops for an explicit go, total stated first
- estimate: `pwsh skills/nonstopnews-keyart-producer/scripts/estimate-cost.ps1`
```

A free-but-slow step is **not** a cost step. Put the wall clock in `does:` instead — six hours of
local GPU is worth knowing about, but it does not need permission.

### `rejoins:` — the terminal step of a side-chain

Names the primary step this side-chain feeds. Only the last step of a side-chain carries it.

---

## `done-when` probes

Position is read from artifacts. Five forms, and they compose:

| Form | Example |
|---|---|
| `exists <path>` | `exists broadcasts/NSNN-{slug}-LOREBOOK.md` |
| `count <glob> == <n>` | `count keygrip/{slug}/*-keygrip.md == 21` |
| `count <glob> >= <n>` | `count ads/takes-medium/*.mp4 >= 9` |
| `command <cmd> (exit 0)` | `command python tools/verify-production.py --slug {slug} (exit 0)` |
| `json <file> <condition>` | `json NSNN-keyart-assets.json no asset has status "pending"` |
| `ask` | a gate whose result nothing records |

**Non-empty, always.** A zero-byte file is a failed step wearing the name of a finished one. Any
`exists` or `count` probe means non-empty files.

**A probe is not a quality check.** `count == 64` says sixty-four files are there, not that any of
them is right. That is what the `human` steps are for, and it is why they cannot be skipped.

### Stale detection

If a step's probe passes but any input is **newer** than its outputs, report the step **stale**
rather than done, and say which input moved.

Advisory only, never blocking — mtimes do not survive a clone and a touched file is not a changed
one. But a shot list older than the lorebook it derives from is exactly the kind of drift nothing
else notices.

### Writing a probe for a human step

Prefer an artifact over `ask`, every time. The good ones already exist in most projects:

- a status field a person flips (`ready` → `locked-final`)
- a reject list that is empty
- a review sheet with no unfilled rows
- a checkbox in the project's own checkpoint

When you write `done-when: ask`, **say so in the reply**. It means that gate's result was never
recorded anywhere, and the fix is usually one field in a manifest the project already maintains.
