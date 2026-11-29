# Step recipes

How to **capture** each step type during INITIALIZE (what details to record in `Deployment.md`) and how to **execute** it during COMPLETE. Commands here are reference defaults — always prefer the exact command observed in the project. The project's `Deployment.md` overrides anything in this file.

## Contents
- [bump-version](#bump-version)
- [commit-push](#commit-push)
- [build: tauri MSI (Windows)](#build-tauri-msi-windows)
- [build: tauri DMG (macOS, signed + notarized)](#build-tauri-dmg-macos-signed--notarized)
- [build: web (npm)](#build-web-npm)
- [migrate](#migrate)
- [deploy-cloudflare](#deploy-cloudflare)
- [deploy-firebase](#deploy-firebase)
- [cut-release](#cut-release)
- [Preflight auth checks](#preflight-auth-checks)

---

## bump-version

**Capture:** Record every file holding the version and the field/pattern within it. Common spots: `package.json` (`"version"`), `src-tauri/tauri.conf.json` (`"version"`), `src-tauri/Cargo.toml` (`[package] version`), sometimes a `VERSION` file or a constant in source. Record the default bump level (`patch`) and note it's overridable.

**Execute:** Read the current version, apply the requested bump (default `patch`; `minor`/`major` only if the user said so), and write the new value to **all** recorded files so they stay in sync. Verify they now match. Keep `{version}` consistent everywhere downstream (commit message, artifact name, release tag).

A reliable patch-bump on a semver `x.y.z` increments `z`; minor sets `x.(y+1).0`; major sets `(x+1).0.0`. If a file uses a non-semver scheme, follow the scheme recorded for that project.

---

## commit-push

**Capture:** Record the commit message convention (e.g. `chore: release v{version}`) and the branch actually pushed to (don't assume `main` — record what was used). Note whether `git` or `gh` was used; plain `git` is typical for push.

**Execute:**
```
git add -A
git commit -m "chore: release v{version}"
git push origin <branch>
```
**Success check:** push exits 0 and `git status` shows a clean tree. If there is nothing to commit, note it and continue (the version bump alone may already be committed) — don't error on an empty commit unless the project expects changes.

---

## build: tauri MSI (Windows)

**Capture:** Record the exact build command (often `npm run tauri build`, or `tauri build`, or with `--bundles msi`). Record the artifact path/pattern.

**Execute:**
```
npm run tauri build            # or the recorded command
```
**Artifact (Tauri v2):** `src-tauri/target/release/bundle/msi/<ProductName>_<version>_x64_en-US.msi`
(With an explicit target triple it's `.../target/x86_64-pc-windows-msvc/release/bundle/msi/`.)
This example is **unsigned** unless Windows signing env vars are configured.
**Success check:** the `.msi` for the new version exists. If multiple bundle types are produced, pick the `.msi`.

---

## build: tauri DMG (macOS, signed + notarized)

**Capture:** Record the build command and the signing/notarization env var **names** (never values). Tauri v2 signs and notarizes during the build when these are present:
- `APPLE_SIGNING_IDENTITY` (e.g. `Developer ID Application: Name (TEAMID)`)
- For notarization via Apple ID: `APPLE_ID`, `APPLE_PASSWORD` (app-specific), `APPLE_TEAM_ID`
- Or via App Store Connect API key: `APPLE_API_ISSUER`, `APPLE_API_KEY`, `APPLE_API_KEY_PATH`
- On CI without a keychain entry: `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`

**Execute:**
```
npm run tauri build            # or the recorded command
```
Tauri performs signing + notarization automatically when the env vars are set; the build blocks until notarization completes.
**Artifact:** `src-tauri/target/release/bundle/dmg/<ProductName>_<version>_<arch>.dmg`
**Success check:** the `.dmg` exists for the new version. If the recorded chain also staples (`xcrun stapler staple <dmg>`), run that and verify. If a required `APPLE_*` var is missing, stop and name it — don't ship an unsigned DMG when the chain expects a signed one.

---

## build: web (npm)

**Capture:** Record the real build command (`npm run build`, `pnpm build`, `vite build`, etc.) and the output/dist directory, since the deploy steps consume it.

**Execute:**
```
npm run build                  # or the recorded command
```
**Success check:** the dist directory exists and is non-empty.

---

## migrate

Often "if any" — only run when there are pending migrations.

**Capture:** Record the migration tool/command and how to detect pending migrations for this project. Examples: `wrangler d1 migrations apply <DB>` (with `--remote` for production), Prisma `prisma migrate deploy`, Drizzle `drizzle-kit migrate`, a custom script.

**Execute:** Detect pending migrations per the recorded condition. If none, note "no pending migrations" and skip cleanly. If some, run the recorded command and verify it reports success before continuing.

---

## deploy-cloudflare

**Capture:** Record the Wrangler command and target. Workers: `wrangler deploy`. Pages: `wrangler pages deploy <dist-dir> --project-name <name>`. Note `wrangler.toml`/`wrangler.jsonc` presence and any `--env` used.

**Execute:** run the recorded `wrangler deploy ...`. **Success check:** Wrangler reports a successful deployment and prints the deployment URL/version — capture it for the final report.

---

## deploy-firebase

**Capture:** Record the Firebase command and scope. Hosting only is common: `firebase deploy --only hosting`. Record the project (`--project <id>`) if pinned, and whether functions/firestore rules are also deployed.

**Execute:** run the recorded `firebase deploy ...`. **Success check:** the CLI reports "Deploy complete!" and prints the Hosting URL — capture it.

---

## cut-release

The deliberate opt-out boundary. Skipped when the user says "stopping before cut the release" (or similar).

**Capture:** Record tag format (default `v{version}`), title, whether it's marked latest, and the notes source (auto-generate from commits, or a `CHANGELOG.md`). Record which built artifact(s) get attached.

**Execute (GitHub via `gh`):**
```
gh release create v{version} "<artifact path>" \
  --title "v{version}" \
  --generate-notes \
  --latest
```
- Use `--notes-file CHANGELOG.md` (or `--notes "..."`) instead of `--generate-notes` if that's the recorded convention.
- Resolve `<artifact path>` for the *new* version (the bumped one); if recorded as a glob, expect exactly one match.
**Success check:** `gh release view v{version}` shows the release with the artifact attached. Report the release URL.

---

## Preflight auth checks

Run before any mutating step; fail here rather than midway.
- `gh` — `gh auth status`
- `wrangler` — `wrangler whoami`
- `firebase` — `firebase projects:list` (or `firebase login:list`)
- `tauri`/`npm`/`cargo` — confirm the binary is on PATH (`tauri --version`, etc.)

If a check fails, stop and tell the user the specific CLI and the command to authenticate (e.g. `gh auth login`, `wrangler login`, `firebase login`). Don't proceed to bump/commit/build until the chain's required tools are ready.
