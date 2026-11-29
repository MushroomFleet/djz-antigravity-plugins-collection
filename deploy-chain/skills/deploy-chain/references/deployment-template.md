# Deployment.md template

This is the canonical structure for the `Deployment.md` written at a project root during INITIALIZE and read during COMPLETE. It's plain Markdown so a human can read it and an agent can follow it literally. Record concrete, project-specific values — not placeholders — wherever the session gave them to you.

Keep these properties true:
- **One chain.** A single ordered list of steps is the project's canonical procedure.
- **Concrete commands.** Every step records the exact command(s) that worked, not a generic recipe.
- **No secrets.** Record env var *names* that must be present, never their values.
- **Artifact ↔ version link.** The build records where the artifact lands and how its filename derives from the version, so `cut-release` uploads the right file.

---

## Template

```markdown
# Deployment.md

> Canonical deploy/release chain for this project. Replay with the deploy-chain skill:
> "complete the deploy-chain" (or "...stopping before cut the release").

## Project
- Name: <product name>
- Git remote: <e.g. origin -> github.com/acme/widget>
- Default branch: <main | master | ...>
- Default version bump: patch   # overridable per run (minor/major)

## Version files
List every file that holds the version, and how to find the version inside it,
so a bump updates them all in sync.
- <path>  ->  <field/line/pattern>   # e.g. package.json -> "version"
- <path>  ->  <field/line/pattern>   # e.g. src-tauri/tauri.conf.json -> "version"
- <path>  ->  <field/line/pattern>   # e.g. src-tauri/Cargo.toml -> package.version

## Required CLIs / auth (checked in preflight)
- <cli>  ->  <auth check command>     # e.g. gh -> gh auth status
- <cli>  ->  <auth check command>     # e.g. wrangler -> wrangler whoami

## Required environment variables (names only — never values)
- <NAME>   # what it's for; which step needs it
  (e.g. APPLE_SIGNING_IDENTITY, APPLE_ID, APPLE_PASSWORD, APPLE_TEAM_ID for DMG signing/notarization)

## Chain
Ordered steps. Each step: type, the literal command(s), and a success check.

1. **bump-version**
   - Action: bump the version in the files above (default: patch).
   - Success: all version files updated to the same new version.

2. **commit-push**
   - Commit message: <convention, e.g. chore: release v{version}>
   - Commands:
     ```
     git add -A
     git commit -m "chore: release v{version}"
     git push origin <branch>
     ```
   - Success: push accepted; working tree clean.

3. **build**  (<target: tauri-msi | tauri-dmg | web | ...>)
   - Pre-step env (if any): <names of env vars that must be set>
   - Command(s):
     ```
     <e.g. npm run tauri build>
     ```
   - Artifact(s): <path>   # e.g. src-tauri/target/release/bundle/msi/<Name>_<version>_x64_en-US.msi
   - Success: the artifact above exists for the new version.

   # --- remote/web projects often replace the steps below with: ---
   # 4. migrate, 5. deploy-cloudflare, 6. deploy-firebase
   # See references/step-recipes.md and references/examples.md.

4. **cut-release**   <-- release opt-out stops BEFORE this step
   - Tag: v{version}
   - Title: v{version}
   - Mark as latest: yes
   - Notes: <source — e.g. auto-generate from commits, or from CHANGELOG.md>
   - Command:
     ```
     gh release create v{version} "<artifact path>" --title "v{version}" --generate-notes --latest
     ```
   - Success: release exists and the artifact is attached.

## Notes
- <anything project-specific: monorepo paths, prebuild steps, why a step is "if any", etc.>
```

---

## Filling guidance

- **`{version}`** is the *new* version after `bump-version`. When writing commands, keep `{version}` as a literal token in the file; COMPLETE substitutes the real number at run time. Substitute real values for everything else (paths, branch, remote).
- **Artifact filename:** Tauri names bundles like `<ProductName>_<version>_<arch>_<lang>.msi` / `..._<arch>.dmg`. Record the actual pattern you saw so `cut-release` can resolve it after the bump. If unsure, record a glob (e.g. `.../bundle/msi/*.msi`) and resolve the single match at run time.
- **Conditional steps:** mark `migrate` as conditional and record how to detect "pending migrations" for this project (e.g. presence of new files in a `migrations/` dir, or the tool's own check command).
- **Web builds:** record the real command (`npm run build`, `pnpm build`, etc.) and the dist directory, since deploy steps consume it.
