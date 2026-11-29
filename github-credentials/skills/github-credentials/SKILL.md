---
name: github-credentials
description: Set or fix the Git identity and GitHub credential helper for a specific repository or a directory tree of repositories. Use whenever the user is hitting push failures because Git is using the wrong GitHub account, juggling multiple GitHub identities (work vs personal, org vs solo), needs to wire a repo to a specific gh CLI user, or wants to set up includeIf conditional includes in ~/.gitconfig for path-based identity routing. Triggers on "set credentials for this project", "fix wrong-user push", "route this directory to identity X", "git keeps using the wrong email", "credential helper override", "per-project gitconfig", "gh auth git-credential", and any per-identity gitconfig include file setup. Always use this skill instead of ad-hoc git config commands — it verifies the target identity with gh auth status first, backs up ~/.gitconfig when touched, and emits the correct file format.
---

# GitHub Credentials Skill

Configure Git identity and the GitHub credential helper for a single repository **or** for an entire directory tree of repositories, using `gh` CLI as the credential helper. The skill exists because credential confusion across multiple GitHub identities is the most common cause of "wrong user" push failures, and the fix is mechanical but easy to get subtly wrong (trailing slashes, helper quoting, missing `gh` auth, etc.).

## What this skill produces

Two modes, chosen per invocation:

1. **Per-repo mode** — writes to `.git/config` inside one repository. Surgical, immediate, affects nothing else.
2. **Global conditional-include mode** — adds an `[includeIf "gitdir:..."]` block to `~/.gitconfig` and writes a separate `~/.gitconfig-<nickname>` file holding the identity. Scales when many repos sit under one parent directory (e.g. `~/Documents/_Projects/<org>/`).

Both modes assume **`gh` CLI** is the credential helper. This is a deliberate scope choice — it covers the common case cleanly. If the user explicitly wants a different helper (Keychain, libsecret, manager-core), tell them this skill is gh-only and point them at `git config --global credential.helper` documentation.

## When invoked

Ask the user, in one short message, which mode they want and collect the values needed for that mode. Do **not** dump a long form on them — keep it conversational.

### Mode selection

Ask: "Per-repo (just fix one repository) or global conditional include (route a whole directory tree to this identity)?"

If the user already mentioned a specific repo path with no parent-tree context, default to per-repo and confirm. If they mentioned `~/Documents/_Projects/<something>/` or "all repos under X", default to global and confirm.

### Values to collect

For **per-repo mode**:
- Absolute path to the repository (must contain `.git/`)
- GitHub username (the `gh` account to authenticate as)
- Git `user.name` (often same as GitHub username but not required)
- Git `user.email` (the email Git will stamp on commits — typically the GitHub no-reply address `<id>+<username>@users.noreply.github.com` if the user wants to hide their real email, or their actual email)

For **global conditional-include mode**, additionally:
- Absolute parent directory path (the `gitdir:` value, e.g. `~/Documents/_Projects/mushroomfleet/`)
- Identity nickname (used for the include file `~/.gitconfig-<nickname>`)

If the user gave only some of these, ask only for the missing ones. Don't re-ask for anything already on the table.

## Mandatory pre-flight: verify the gh identity

**Before writing any files**, run:

```bash
gh auth status
```

Read the output and check that the target GitHub username appears as an authenticated account. If it doesn't:

- If `gh` is not installed → tell the user, suggest `brew install gh` (macOS), `apt install gh` (Debian/Ubuntu), or the official installer, and stop.
- If `gh` is installed but the target user isn't authenticated → tell the user to run `gh auth login` and choose the right account, then re-invoke this skill. Stop.
- If a different user is authenticated → say so explicitly, show what `gh auth status` returned, and ask whether they want to (a) add the target account via `gh auth login`, or (b) proceed anyway (this will likely fail at push time).

Only proceed past this point if `gh auth status` confirms the target user is authenticated. This single check prevents 90% of the failure modes this skill exists to fix.

## Mode 1: Per-repo

1. Confirm the path is a git repository: `test -d <repo>/.git` (or run `git -C <repo> rev-parse --git-dir`).
2. Write three local config values:

```bash
git -C <repo-path> config user.name "<user-name>"
git -C <repo-path> config user.email "<user-email>"
git -C <repo-path> config credential.helper '!f() { echo "username=<github-username>"; echo "password=$(gh auth token --user <github-username>)"; }; f'
```

The single-quotes around the helper value are required — the `!` prefix tells Git to treat it as a shell command, and the inner spaces must not be word-split. The token-pinning form (`gh auth token --user`) returns credentials for the target account regardless of which account is currently active via `gh auth switch`; this is forward-compatible with current `gh` versions where the older `--hostname`/`--user` flags on `gh auth git-credential` have been removed.

3. Pin the username in the remote URL so Git sends it to the credential helper:

```bash
# Get current remote URL
CURRENT_URL=$(git -C <repo-path> remote get-url origin)

# If URL doesn't already contain a username, add it
if [[ "$CURRENT_URL" != *"@github.com"* ]]; then
    PINNED_URL=$(echo "$CURRENT_URL" | sed "s|https://github.com|https://<github-username>@github.com|")
    git -C <repo-path> remote set-url origin "$PINNED_URL"
fi
```

This is a second layer of defense: even if the credential helper somehow returns the wrong account, Git still requests credentials *for* `<github-username>`, which forces a mismatch error rather than a silent wrong-user push.

4. Verify by reading back:

```bash
git -C <repo-path> config --local --get user.name
git -C <repo-path> config --local --get user.email
git -C <repo-path> config --local --get credential.helper
git -C <repo-path> remote get-url origin
```

5. Show the user exactly what was written. Tell them the next `git push` should now authenticate as `<github-username>`. If they want to test without pushing: `gh auth token --user <github-username>` should print the OAuth token for the target account (no network request needed).

## Mode 2: Global conditional include

This mode touches `~/.gitconfig`. **Always back it up first**:

```bash
cp ~/.gitconfig ~/.gitconfig.backup-$(date +%Y%m%d-%H%M%S)
```

(If `~/.gitconfig` doesn't exist yet, skip the backup and `touch ~/.gitconfig`.)

### Step 1: Write the identity file

Create `~/.gitconfig-<nickname>` containing:

```ini
[user]
    name = <user-name>
    email = <user-email>
[credential]
    helper = !f() { echo \"username=<github-username>\"; echo \"password=$(gh auth token --user <github-username>)\"; }; f
```

Two quoting rules to get right here, both Mode-2 specific:

- The helper line has **no surrounding quotes** in a gitconfig file — quoting rules differ from the shell-level `git config` command in Mode 1.
- The `"` characters inside the function body **must be escaped as `\"`** because gitconfig parses double-quotes as value delimiters. In Mode 1 the shell handles this for you; in Mode 2 you write the escapes yourself.

Getting either wrong is the most common Mode-2 failure mode.

### Step 2: Append the includeIf block to ~/.gitconfig

The `gitdir:` value must end with a trailing slash to match a directory tree. Expand `~` to the absolute home path because Git's `gitdir:` matching doesn't always honour tilde:

```ini
[includeIf "gitdir:/Users/<username>/Documents/_Projects/<org>/"]
    path = ~/.gitconfig-<nickname>
```

Use `echo $HOME` or `getent passwd $USER` to discover the absolute home if not obvious.

**Critical details:**
- Trailing slash on the `gitdir:` path → matches all repos under that tree.
- Without trailing slash → matches only that exact directory, which is almost never what's wanted.
- The `path =` value **can** use `~` — only the `gitdir:` side has the tilde-expansion quirk.

Check whether an `[includeIf]` block already exists for that path. If yes, ask the user whether to replace it or leave it alone — don't silently duplicate.

For maximum reliability, also pin the username in each repo's remote URL:

```bash
git -C <repo-path> remote set-url origin "https://<github-username>@github.com/<org>/<repo>.git"
```

This ensures the credential helper receives the correct username even if Git's conditional include fails to match (e.g. due to path mismatches, symlinks, or a repo that lives outside the declared tree).

### Step 3: Verify

From inside a repo under the target directory, run:

```bash
cd <some-repo-under-target-tree>
git config --get user.name
git config --get user.email
git config --get credential.helper
```

All three should return the identity values just written. If they return the global default instead, the `gitdir:` match failed — usually because of a missing trailing slash, a wrong absolute path, or the repo not actually living under the declared tree. Walk the user through `git config --list --show-origin` to debug.

## Output style

Be concise. After running the skill, the user wants to see:

1. **What was verified** — one line confirming `gh auth status` showed the target user.
2. **What was written** — the exact files/keys touched, with paths.
3. **How to test** — one command they can run to confirm the fix worked.

No essays. They came here because something was broken and they want it fixed.

## Edge cases worth handling explicitly

- **Repo path doesn't exist or isn't a git repo** → say so, don't write anything.
- **User gave a relative path** → resolve it with `realpath` or `readlink -f` before writing, because Git stores absolute paths in includes.
- **`gh` returns multiple authenticated accounts** → fine, the `--user` argument to `gh auth token` in the helper disambiguates at push time, independent of which account is currently active via `gh auth switch`.
- **`gh auth token --user <target>` fails** → the target user isn't authenticated in `gh`. The pre-flight `gh auth status` check should have caught this — if it didn't, tell the user to run `gh auth login` for the target account.
- **User wants the same identity for several non-contiguous directories** → write multiple `[includeIf]` blocks pointing at the same `~/.gitconfig-<nickname>` file. Don't duplicate the identity file.
- **User is on Windows** → the `gh` CLI works but paths in `gitdir:` need forward slashes and the absolute form (e.g. `C:/Users/Name/repos/`). The helper command itself works unchanged.

## Why this is a skill and not a one-liner

The conditional-include mechanism has three failure modes that aren't obvious from the outside: trailing-slash semantics, tilde non-expansion in `gitdir:`, and the difference between shell-quoting (Mode 1) and gitconfig-file-quoting (Mode 2). Every time someone sets this up from scratch they hit at least one of them. Encoding the fix once, with the `gh auth status` pre-flight in front of it, removes a class of recurring bug from the user's life.

Additionally, the `gh` CLI removed the `--hostname` and `--user` flags from `gh auth git-credential` in recent versions (confirmed absent in gh 2.92.0+), breaking the previously-documented helper. The token-pinning method (`gh auth token --user`) is forward-compatible and doesn't depend on `gh auth git-credential` flag stability — it returns the OAuth token for a specific account regardless of which account is currently active.
