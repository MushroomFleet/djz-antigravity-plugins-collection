# PRODUCTION.md template

The canonical structure for the `PRODUCTION.md` written at a project root during UPDATE and read
during COMPLETE. Plain Markdown so a person can read it; disciplined enough that an agent can follow
it literally.

Keep these properties true:

- **One primary chain**, plus named side-chains that each declare where they rejoin.
- **Every step has a `done-when`**, or the chain cannot report position.
- **Concrete values.** Real paths, real commands, real counts — never placeholders, except `{slug}`
  and similar tokens that genuinely vary per production.
- **No secrets.** Env var *names* only.
- **Human steps are steps.**

---

## Template

```markdown
# PRODUCTION.md

> The proven production chain for this project. Follow it with the production-chain skill:
> "complete the production.md chain" to advance, "update the production.md chain" to revise.
> Procedure lives here. State lives in CONTINUANCE.md. This file never records where a
> particular production stands.

## Project
- Name: <project>
- Makes: <one line — what a completed run produces>
- Per-production token: {slug}   # how a production names itself, e.g. warm-summer-some-rain
- Proven on: <the production that established this chain, and when>

## Required tools (checked in preflight)
- <tool>  ->  <availability / auth check>      # e.g. higgsfield -> higgsfield account status
- <tool>  ->  <check>                          # e.g. ComfyUI host 'genuine' -> Test-TINAComfyConnection

## Required environment variables (names only — never values)
- <NAME>   # what it is for; which step needs it

## Chains
- **primary** — <one line>
- **<side-chain name>** — <one line> · rejoins: <step id>
- **<side-chain name>** — <one line> · rejoins: <step id>

---

## Primary chain

### P1. <short name>
- kind: <skill `name` | command | external | human>
- does: <one sentence — what this step is for>
- inputs: <paths, or "the user's idea">
- outputs: <paths>
- done-when: <probe — see step-kinds.md>

### P2. <short name>
- kind: command
- does: <...>
- command:
  ```
  <the literal command that worked>
  ```
- inputs: <...>
- outputs: <...>
- done-when: <probe>

### P3. GATE — <what a person decides>
- kind: human
- does: <what they must judge, and why no tool can>
- produces: <the artifact their decision leaves behind>
- done-when: <probe on that artifact, or `ask`>

### P4. <short name>
- kind: skill `<name>`
- cost: <vendor>, <unit cost> per <unit> — stops for an explicit go, total stated first
- estimate: `<command that prints the cost before committing>`
- does: <...>
- inputs / outputs / done-when: <...>

---

## Side-chain: <name>

> <One line: what it produces and why it is independent of the primary.>
> Rejoins the primary at **<step id>**.

### <name>1. <short name>
- kind: <...>
- ...
- done-when: <probe>

### <name>2. <short name>
- ...
- rejoins: <step id>          # terminal step of this side-chain

---

## Convergence

State plainly what <the convergence step> requires from each chain before it can run, and what
happens if a chain is behind. This is the paragraph that prevents a deliverable that assembles
cleanly and is quietly missing something.

## Notes
- <anything the chain cannot express: standing laws, cost policy, naming conventions, known gaps,
  open questions recorded rather than guessed at>
```

---

## Filling guidance

- **`{slug}`** stays a literal token in the file. COMPLETE substitutes the current production's name
  at run time, taking it from the user, or from the single obvious match on disk when there is one.
- **Step ids** are stable handles (`P1`, `P2`, `ads1`). Side-chains use their own prefix so a
  `rejoins:` reference reads unambiguously. **Never renumber** — a `rejoins:` pointing at a step
  that moved is worse than none.
- **`does:` is one sentence and answers "why", not "how".** The how is the command and the skill.
- **Prefer a probe over a promise.** `done-when: count X == 21` is worth more than any amount of
  prose about the step being finished.
- **Record the estimate command, not the estimate.** Prices change; the command that prints them
  does not.
- **When a step has a standing law attached** — never delete a take, never render without a go,
  never mix tiers within a production — put it on the step, not only in `## Notes`. It is read at
  the moment it applies.
