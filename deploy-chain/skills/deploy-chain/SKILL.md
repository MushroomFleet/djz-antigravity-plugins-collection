---
name: deploy-chain
description: Record and replay a project's release/deploy procedure as a per-project Deployment.md. Use the INITIALIZE mode when the user has just finished a successful deploy or release and says something like "set the deploy chain to repeat what we just did", "save this as the deploy chain", "create the Deployment.md", or lists the steps they ran (e.g. "bump the version, commit and push, build with tauri for MSI, cut the release"). Use the COMPLETE mode when the user says "complete the deploy-chain", "run the deploy chain", "do a release", or "complete the deploy-chain stopping before cut the release". Trigger whenever a Deployment.md exists or the user refers to "the deploy chain", a release procedure, bumping the version then building/cutting a release, or deploying to Cloudflare/Firebase via the recorded chain. This prevents drift across many projects by following only that project's recorded procedure.
---

# Deploy Chain

A per-project skill for capturing a release/deploy procedure once and replaying it reliably. The procedure lives in a single `Deployment.md` at the project root. There is exactly one chain per project — the canonical way that project ships.

## Why this exists

When you work across many projects, the deploy steps differ (Windows MSI vs. notarized macOS DMG vs. a web app pushed to Cloudflare + Firebase), and it's easy to run the wrong procedure or forget a step. `Deployment.md` pins the *exact* commands, files, and conventions for **this** project so a replay is faithful and drift-free. The skill never invents a generic procedure — it records what actually worked here and replays that.

## Two modes

Decide which mode applies from what the user said:

- **INITIALIZE** — capture a procedure into `Deployment.md`. The deploy has *already happened successfully* in this session (or the user is dictating the steps). The user is now saying "remember this as the chain." You write the file; you do not re-run anything.
- **COMPLETE** — execute the procedure recorded in `Deployment.md`, top to bottom, stopping on the first error.

If `Deployment.md` does not exist and the user asks to *complete*, say so and offer to initialize one. If it exists and the user asks to *initialize* again, treat it as an update: show what changed and confirm before overwriting.

---

## INITIALIZE mode

Goal: write a faithful, replayable `Deployment.md` from what just happened.

1. **Reconstruct the chain from this session first.** You almost always already have the material — the version files you edited, the exact git/build/deploy commands you ran, the branch, the artifact paths, the release tag format. Extract these from the conversation rather than asking the user to re-type them. The user's summary line (e.g. "bump the version, commit and push, build with tauri for MSI, cut the release") tells you the *ordered steps*; your job is to attach the *concrete command and details* observed for each.

2. **Map each named step to a step type.** The canonical step types are: `bump-version`, `commit-push`, `build`, `migrate`, `deploy-cloudflare`, `deploy-firebase`, `cut-release`. A project uses any ordered subset. See `references/step-recipes.md` for how to capture each one (what details to record) and how it will later be executed.

3. **Fill gaps only where the session is genuinely silent.** If something truly can't be recovered (e.g. the release-notes convention, or which files hold the version when you didn't touch all of them), ask one concise question. Don't interrogate — prefer recording what you observed and noting assumptions inline in the file.

4. **Write `Deployment.md` at the project root** using the structure in `references/deployment-template.md`. Record:
   - Project name, git remote, default branch (whatever was actually used — `main`, `master`, etc.).
   - Default version bump = `patch` unless the user states otherwise. Note that it's overridable per run.
   - Version files and the line/pattern in each that holds the version.
   - For each step, the literal command(s) and any environment variables required (record env var *names* needed for signing/notarization/deploy — never record secret values).
   - Build artifact path(s) and how the artifact filename is derived from the version.
   - Release conventions: tag format (default `v{version}`), title, whether it's marked latest, and where notes come from.
   - Which step is `cut-release` (the deliberate stop boundary for the opt-out).
   - CLIs the chain depends on (`gh`, `tauri`, `wrangler`, `firebase`, `npm`, …) so COMPLETE can check auth up front.

5. **Show the user the finished `Deployment.md` and confirm.** A short summary of the ordered chain plus "I've written Deployment.md — does this match your procedure?" is enough. This file is the contract; it's worth one confirmation.

See `references/examples.md` for three complete, filled-in `Deployment.md` files (Windows MSI, notarized macOS DMG, remote Cloudflare + Firebase).

---

## COMPLETE mode

Goal: faithfully replay the recorded chain, fail fast, and respect the release opt-out.

1. **Read `Deployment.md` from the project root.** This is the single source of truth. Do not substitute remembered or generic steps — if the file and your memory disagree, the file wins. If it's missing, stop and offer to initialize.

2. **Parse the request for modifiers:**
   - **Bump level**: default `patch`. Honor an override such as "complete the deploy-chain with a minor bump" or "...as a major release."
   - **Release opt-out**: phrases like "stopping before cut the release", "don't cut the release", "skip the release", or "build only" mean: run every step *up to but not including* `cut-release`, then stop and report that the artifact is ready for human-gated testing. This is the one intentional gate.
   - Any other explicit scoping the user gives (e.g. "skip migrations").

3. **Preflight — check the tools before changing anything.** For each CLI the file lists, verify it's available and authenticated (e.g. `gh auth status`, `wrangler whoami`, `firebase projects:list`). If one isn't logged in, stop *before* the first mutating step and tell the user exactly which CLI needs auth and the command to fix it. Failing here is cheap; failing halfway through is not. See `references/step-recipes.md` for the per-CLI checks.

4. **Execute steps in order, fail-fast.** Run each recorded command. After each step, confirm it actually succeeded (exit code, and for builds, that the expected artifact exists at the recorded path) before moving on. The user chose run-straight-through, so don't pause for confirmation on normal steps — but **stop immediately on any error** and report which step failed, the command, and the output, without attempting the rest. A broken build must never reach `cut-release`.

5. **Handle conditional steps.** `migrate` is often "if any" — if the recorded condition isn't met (no pending migrations), note it and skip cleanly rather than erroring.

6. **At `cut-release`** (unless opted out): create/upload the release per the recorded convention (default: tag `v{version}`, attach the built artifact, mark as latest). Confirm the release was created and report its URL.

7. **Report a concise summary** at the end: the new version, each step's outcome, artifact path, and the release/deploy URLs. If you stopped early (opt-out or error), make the stopping point and current state explicit so the user knows what's done and what remains.

---

## Step types (quick reference)

Full capture/execute detail is in `references/step-recipes.md`. In brief:

- **bump-version** — increment the version across the recorded files (default `patch`). Keep all files in sync.
- **commit-push** — stage, commit (recorded message convention, e.g. `chore: release v{version}`), and push to the recorded branch via `git`/`gh`.
- **build** — run the recorded build. Desktop: `tauri build` producing an MSI (`target/release/bundle/msi/`) or a signed+notarized DMG (`target/release/bundle/dmg/`). Web: the recorded `npm`/build command producing the dist dir.
- **migrate** — run the recorded migration command if there are pending migrations.
- **deploy-cloudflare** — `wrangler deploy` (Workers/Pages) per recorded config.
- **deploy-firebase** — `firebase deploy` (often `--only hosting`) per recorded config.
- **cut-release** — `gh release create` with the artifact attached, marked latest. This is the opt-out boundary.

## Things to get right

- **The file is the contract.** Faithful replay beats clever improvisation. When unsure, follow `Deployment.md` literally.
- **Never store secrets.** Record only the *names* of required env vars (e.g. `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID`, `APPLE_SIGNING_IDENTITY`); assume they're provided by the environment and report clearly if one is missing.
- **One chain per project.** If a project genuinely ships to several targets, that's a single ordered chain (e.g. build, then deploy backend, then deploy frontend) — not multiple competing procedures.
- **Keep the artifact ↔ version link explicit** so `cut-release` uploads the file the build just produced, not a stale one.
