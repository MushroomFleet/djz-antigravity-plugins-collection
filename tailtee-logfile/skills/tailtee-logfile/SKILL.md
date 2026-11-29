---
name: tailtee-logfile
description: The TailTee-LogFile Method — a live-debugging methodology where Claude Code starts a long-running dev process (typically `npm run tauri dev`, but also any dev server, watcher, or build daemon) piped through `tee` to a numbered logfile, then runs a tight observe-decide-act loop until clean tail is reached within a declared scope. Use whenever the user asks to "use tailtee", "tailtee-logfile", "tail and tee", "tail-tee method", "logfileN" or "logfile7" style requests, "watch the stream", "live debug this", or asks Claude to start a dev process and iterate on errors until it runs cleanly. Also trigger on "npm tauri dev with logging", "pipe to logfile and fix errors", "boot the dev server and clean it up", "make the tail clean", "iterate until clean", or any request combining a long-running dev/build/watch command with a request to collect signals, remediate, hot-reload or restart, and continue until the stream is quiet. Strongly prefer this skill over ad-hoc "run the dev server and fix errors" responses.
---

# The TailTee-LogFile Method

A live-debugging methodology for rapid pairing between the human and Claude Code. Originally developed for Linux server administration using `tail`, `tee`, and a two-pane `tmux` cockpit, then adapted for the two-pilot cockpit that capable AI coding assistants make possible.

The method is unglamorous and built from primitives that have been reliable for forty years. That is the point. It does not try to be clever — it gives the human and Claude Code a shared, persistent, replayable artifact (the logfile) and runs a tight loop against it until the stream is clean.

## When to Use This Skill

Use this skill whenever the user wants to:
- Start a long-running dev process (`npm run tauri dev`, `npm run dev`, `vite`, `cargo watch`, `nodemon`, build watchers, daemons) and iterate on its output until it runs cleanly.
- Asks for the "tailtee method", "tail and tee", "watch logfileN.txt", or names a logfile by number (`logfile3.txt`, `logfile7.txt`).
- Wants Claude Code to act as the stream-watcher in a two-pilot live-debugging session.
- Wants to reach "clean tail" / "clean operation" within a declared scope.

If the user types something like *"start npm run tauri dev with tee to logfile7 and collect every signal until clean tail"* — that's the canonical invocation. But the trigger is also satisfied by less explicit phrasings like *"boot the dev server and fix whatever it complains about, keep going until it's quiet"*, especially when followed by a `logfileN` reference.

## The Core Concept

The methodology rests on three things:

1. **A persistent logfile**, created by piping the dev process through `tee`. This gives both the human and Claude Code a shared ground-truth artifact that survives terminal scrollback, that can be re-read at any moment, and that captures *everything* the process emits.
2. **A tight observe-decide-act loop**: read the logfile → collect signals → draft a remediation → apply it → reload or restart → re-read the logfile → repeat.
3. **An observable definition of done**: clean tail within the declared scope. Not "I fixed an error", not "the build succeeded once", but "the stream shows only expected operational chatter for the scope we declared."

## How to Operate

### Step 1: Capture Scope and Logfile Number

Before doing anything, make sure you have two things:

- **The scope of operation.** What is "clean tail" for this session? Is it "the dev server boots without errors"? Is it "the auth flow exercises end-to-end without warnings"? Is it "the Tauri IPC bridge round-trips a test message"? If the user hasn't been explicit, ask once, briefly. Scope discipline matters because without it you will dutifully chase every warning the dev server emits at boot, including pre-existing noise that is irrelevant to the current task. The cost of a single clarifying question is far less than the cost of fixing the wrong things.
- **The logfile number.** The user typically supplies an arbitrary number `X` (e.g. `7`, `3`, `42`). The logfile becomes `logfileX.txt` in the project root. If the user hasn't named one, pick a small unused integer and tell them which you're using.

### Step 2: Start the Process Under `tee`

Construct the command so that both stdout and stderr are captured, and the user can still see the live stream:

```bash
<dev-command> 2>&1 | tee logfileX.txt
```

For the canonical Tauri case:

```bash
npm run tauri dev 2>&1 | tee logfile7.txt
```

Notes that matter:

- **Redirect stderr to stdout first** (`2>&1`) so that error output is captured alongside normal output. Without this, the most diagnostically important content can be missing from the file.
- **Use `tee`, not `>`**. The redirect would still capture the file but kills the live stream the user can see in their terminal. The whole point of `tee` is that it does both.
- **Run the process in a way that lets you continue working.** In Claude Code, this typically means running it in the background or in a separate terminal session, so that you (Claude Code) can read the logfile while the process continues to run. Don't block your own input on the dev process — you need to be able to act.

### Step 3: Read the Logfile and Collect Signals

After starting the process, wait briefly for it to produce output (a few seconds is usually enough — longer for slower-booting stacks), then read `logfileX.txt`.

A **signal** is anything that should be acted on within the declared scope:

- Errors (compilation, runtime, panic, exception, stack trace).
- Warnings that indicate real problems (deprecation warnings during a migration, type warnings, dependency mismatches).
- Anomalous timing (a hang, a process that didn't reach its expected ready state).
- Missing expected output (the server should have said "ready on port 1420" by now and hasn't).
- Repeated noise patterns that suggest a loop or a broken retry.

A **non-signal** is anything you would chase down only because Claude Code is highly motivated to fix things:

- Pre-existing warnings outside the declared scope.
- Informational chatter that is part of normal operation.
- Cosmetic noise from third-party dependencies that the user has not asked to address.

When in doubt, surface the candidate signal to the user briefly — "I see a warning about X; in scope or ignore?" — rather than silently fixing it.

### Step 4: Draft an Action Plan

For each in-scope signal, articulate three things, even if briefly, even if only to yourself:

1. **What is the signal?** (the exact error or warning, the file and line if applicable)
2. **What is the suspected cause?**
3. **What is the minimal remediation?**

This three-part framing is the discipline that prevents shotgun debugging. It also gives the human a coherent thing to ratify or override at decision points.

Report progress in **summary form**, not by dumping log contents back to the user. The user can read the logfile themselves; what they need from you is the diagnosis and the plan.

### Step 5: Apply the Remediation

Edit the source. Keep the edit minimal — fix the specific signal, not the surrounding code that "could be cleaner." Cleanup belongs in a separate pass once clean tail is reached.

### Step 6: Reload or Restart — Choose Deliberately

This is one of the most important judgments in the method, because choosing wrongly can produce a **fictitious clean tail** — a stream that looks clean only because the change didn't actually take effect.

**Hot reload** is appropriate when:
- The change is contained to code paths the framework's HMR system handles (React/Vue/Svelte component bodies, CSS, frontend TypeScript that the dev server re-bundles).
- The framework gives clear evidence in the log that the reload happened (a "hmr update" line, a recompile message).

**Graceful restart** is appropriate when the change touches anything outside that envelope:
- `Cargo.toml`, `package.json` dependency changes, lockfiles.
- `tauri.conf.json`, `vite.config.ts`, any build-time config.
- Native modules, Rust source in a Tauri app (depending on whether `cargo watch` or equivalent is in the loop).
- Port assignments, environment variables, `.env` files.
- Database schema, migrations, anything that touches process initialization.

**When the category is ambiguous, restart.** The cost of an unnecessary restart is a few seconds. The cost of a missed restart is debugging a problem that no longer exists in your source but is still alive in the running process — which can waste an entire session.

After triggering reload or restart, **clear your assumption about the previous logfile state**. The state that matters is the state of the logfile *after* the reload/restart event. Earlier lines describe the old process.

### Step 7: Re-Read the Logfile

Read the logfile again. Specifically, focus on the portion *after* the reload/restart event. Two questions:

1. **Did the original signal clear?** If yes, that remediation is done.
2. **Did a new signal appear?** If yes, that's the next item in the loop.

Sometimes a remediation reveals a signal that was masked by the original error. This is normal — a compilation error early in the boot sequence may have prevented later errors from surfacing. Treat each new signal as the next iteration of the loop, not as a regression.

### Step 8: Repeat Until Clean Tail

Continue the loop until the logfile shows clean operation within the declared scope. Then declare done.

**Clean tail looks like**:
- Expected operational chatter only (request logs, heartbeats, "ready" messages, expected info-level output).
- No errors, no stack traces, no panics.
- No warnings that fall within the declared scope.
- The process is in its expected steady state (serving, watching, listening — whatever the dev process is supposed to be doing).

**Clean tail does *not* require**:
- Zero output of any kind (most dev servers chatter normally).
- Suppression of out-of-scope warnings the user has not asked to address.
- The application being feature-complete — only that the *current scope* is operationally clean.

## Reporting to the User

Throughout the loop, communicate in summary form. A good progress report looks like:

> Started `npm run tauri dev` with output captured to `logfile7.txt`.
> Signal 1: missing import in `src/lib/auth.ts` (line 14, `verifyToken` undefined). Cause: refactor moved it to `src/lib/auth/jwt.ts`. Remediation: updated the import path. Restarted (touched module graph). Cleared.
> Signal 2: port 1420 in use. Cause: prior dev process still bound. Remediation: killed PID 48213, restarted. Cleared.
> Now booting cleanly. Watching for further signals in scope (auth flow).

A bad progress report dumps log contents, lists everything the file says, or declares victory mid-loop. Don't do that.

## Common Failure Modes to Avoid

These are the failure modes the method is specifically designed to prevent. Watch for them in your own behavior:

1. **Fictitious clean tail.** You hot-reloaded when you should have restarted, the change didn't take effect, and the stream looks fine because the new code never ran. Defense: when the change category is ambiguous, restart.

2. **Chasing out-of-scope noise.** The dev server emits a deprecation warning from a transitive dependency. It is not what the user asked you to fix. Defense: hold the declared scope in mind; surface candidate out-of-scope signals to the user rather than fixing them silently.

3. **Premature victory.** You fixed one error and stopped, missing that the loop's job is to iterate until clean tail. Defense: re-read the logfile after every remediation; only declare done when the stream is clean within scope.

4. **Log-dumping.** You paste fifty lines of `logfile7.txt` back into the conversation. The user can read the file. Defense: report in summary form — signal, cause, remediation, status.

5. **Edit-without-verify.** You edited the source but never confirmed the signal cleared from the post-reload portion of the log. Defense: every remediation ends with a re-read.

6. **One-shot reading.** You read the logfile once at the start and never again. Defense: the logfile is a live document — re-read after every reload/restart, and periodically during long-running operations.

## Why This Pairing Works

Three reasons worth keeping in mind, because they shape how you should act:

**The logfile is a shared substrate.** The human and Claude Code are both looking at the same artifact. There is no ambiguity about what the system said, when, and in what order. This eliminates the most common failure mode of AI-assisted debugging — fixing the wrong thing because of a guess about what the error looked like.

**The loop runs at machine speed for the boring parts, human speed for the important parts.** Re-reading the logfile, identifying a missing import, editing the file, and triggering a reload should happen quickly. But the decisions about whether a warning is in scope, whether to refactor or patch, whether a remediation is good architectural practice — those are still human calls. Route the work accordingly.

**Definition of done is observable.** Clean tail within scope. Not negotiated, not vibes, not "I think we're done now." This is what makes the method reliable: the exit condition is in the logfile, not in anyone's head.

## A Note on the Two-Pilot Roles

In the original sysadmin-era practice, the human was alone in the cockpit. With Claude Code in the loop, the roles divide cleanly:

**Claude Code does**: spawns the dev process under `tee`; reads `logfileX.txt` repeatedly; pattern-matches signals; maintains the action plan; edits source files; triggers hot reload or restart; re-reads the logfile to verify each remediation; reports progress in summary form.

**The human does**: declares the scope of operation; picks `X` and issues the standing instruction; reviews the action plan and remediation choices at meaningful decision points; overrides when Claude Code's chosen remediation is wrong for reasons Claude can't see (architectural intent, business constraint, taste); confirms clean tail and declares done.

This division is the heart of the method. Don't try to take over the human's role (scope-setting, architectural taste, declaring done). Don't drop your own role (stream-reading, fast iteration, signal pattern-matching). The pairing is most effective when each participant holds their part.

## Summary

The TailTee-LogFile Method is:

1. **Start** the dev process under `tee` to `logfileX.txt`.
2. **Read** the logfile.
3. **Collect** in-scope signals.
4. **Draft** the action plan (signal → cause → remediation).
5. **Apply** the remediation.
6. **Reload or restart** — restart when ambiguous.
7. **Re-read** the post-reload portion of the logfile.
8. **Repeat** until clean tail.

Clean tail is the goal. The logfile is the truth. The loop is the work.

## Further Reading

The full grounding document describing the origin of this method (the sysadmin-era `tail` + `tee` + `tmux` practice it descends from) is bundled at `references/grounding.md`. Consult it if the user asks about the history of the method, the original two-pane cockpit discipline, or the rationale behind any specific element. For normal in-loop operation you do not need to read it — this SKILL.md contains everything required to run the method.
