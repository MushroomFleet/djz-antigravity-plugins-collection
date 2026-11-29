# Examples

Three complete, filled-in `Deployment.md` files matching the original target shapes. Use these as patterns — a real one records the project's actual paths, branch, and commands.

---

## Example 1 — Local Windows (unsigned MSI)

```markdown
# Deployment.md

> Canonical deploy/release chain. Replay: "complete the deploy-chain"
> (or "...stopping before cut the release").

## Project
- Name: Widget
- Git remote: origin -> github.com/acme/widget
- Default branch: main
- Default version bump: patch

## Version files
- package.json                 -> "version"
- src-tauri/tauri.conf.json     -> "version"
- src-tauri/Cargo.toml          -> [package] version

## Required CLIs / auth
- gh    -> gh auth status
- tauri -> tauri --version
- npm   -> npm --version

## Required environment variables (names only)
- (none — MSI is unsigned)

## Chain
1. **bump-version**
   - Bump version (default patch) in all version files; keep in sync.

2. **commit-push**
   ```
   git add -A
   git commit -m "chore: release v{version}"
   git push origin main
   ```

3. **build** (tauri-msi)
   ```
   npm run tauri build
   ```
   - Artifact: src-tauri/target/release/bundle/msi/Widget_{version}_x64_en-US.msi

4. **cut-release**   <-- opt-out stops before this
   ```
   gh release create v{version} \
     "src-tauri/target/release/bundle/msi/Widget_{version}_x64_en-US.msi" \
     --title "v{version}" --generate-notes --latest
   ```

## Notes
- MSI is unsigned by design.
```

---

## Example 2 — Local macOS (signed + notarized DMG)

```markdown
# Deployment.md

> Canonical deploy/release chain. Replay: "complete the deploy-chain"
> (or "...stopping before cut the release").

## Project
- Name: Widget
- Git remote: origin -> github.com/acme/widget
- Default branch: main
- Default version bump: patch

## Version files
- package.json                 -> "version"
- src-tauri/tauri.conf.json     -> "version"
- src-tauri/Cargo.toml          -> [package] version

## Required CLIs / auth
- gh    -> gh auth status
- tauri -> tauri --version
- npm   -> npm --version

## Required environment variables (names only)
- APPLE_SIGNING_IDENTITY   # Developer ID Application identity (build step)
- APPLE_ID                 # notarization (Apple ID method)
- APPLE_PASSWORD           # app-specific password (notarization)
- APPLE_TEAM_ID            # notarization

## Chain
1. **bump-version**
   - Bump version (default patch) in all version files; keep in sync.

2. **commit-push**
   ```
   git add -A
   git commit -m "chore: release v{version}"
   git push origin main
   ```

3. **build** (tauri-dmg, signed + notarized)
   - Requires APPLE_* env vars above to be present.
   ```
   npm run tauri build
   ```
   - Tauri signs + notarizes during build; it blocks until notarization completes.
   - Artifact: src-tauri/target/release/bundle/dmg/Widget_{version}_aarch64.dmg

4. **cut-release**   <-- opt-out stops before this
   ```
   gh release create v{version} \
     "src-tauri/target/release/bundle/dmg/Widget_{version}_aarch64.dmg" \
     --title "v{version}" --generate-notes --latest
   ```

## Notes
- If a required APPLE_* var is missing, stop at preflight — do not ship an unsigned DMG.
- Arch in the artifact name is aarch64 on Apple Silicon; record x64 if building Intel.
```

---

## Example 3 — Remote deploy (Cloudflare backend + Firebase frontend)

```markdown
# Deployment.md

> Canonical deploy/release chain. Replay: "complete the deploy-chain"
> (or "...stopping before cut the release").

## Project
- Name: Widget Web
- Git remote: origin -> github.com/acme/widget-web
- Default branch: main
- Default version bump: patch

## Version files
- package.json   -> "version"

## Required CLIs / auth
- gh       -> gh auth status
- npm      -> npm --version
- wrangler -> wrangler whoami
- firebase -> firebase projects:list

## Required environment variables (names only)
- (none beyond CLI logins)

## Chain
1. **bump-version**
   - Bump version (default patch) in package.json.

2. **commit-push**
   ```
   git add -A
   git commit -m "chore: release v{version}"
   git push origin main
   ```

3. **build** (web)
   ```
   npm run build
   ```
   - Output dir: dist/

4. **migrate** (if any)
   - Detect: pending files under migrations/ not yet applied.
   - Command (production):
     ```
     wrangler d1 migrations apply widget-db --remote
     ```
   - If no pending migrations, skip cleanly.

5. **deploy-cloudflare** (backend / Worker)
   ```
   wrangler deploy
   ```
   - Capture the deployment URL/version from output.

6. **deploy-firebase** (frontend / Hosting)
   ```
   firebase deploy --only hosting --project widget-web
   ```
   - Capture the Hosting URL from output.

7. **cut-release**   <-- opt-out stops before this
   ```
   gh release create v{version} --title "v{version}" --generate-notes --latest
   ```
   - No binary artifact for a web app; the release marks the shipped version.

## Notes
- "complete the deploy-chain stopping before cut the release" runs through the
  Firebase deploy, then stops so the live deploy can be verified before tagging a release.
```
