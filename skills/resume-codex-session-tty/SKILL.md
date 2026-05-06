---
name: resume-codex-session-tty
description: Resume a saved Codex session when the user gives `codex resume <session-id>` or asks to re-attach to a prior thread. Use this when attach/verification matters more than code changes.
argument-hint: "<session-id>"
disable-model-invocation: true
user-invocable: false
allowed-tools:
  - Bash
---

# Resume Codex Session In TTY

## When to use

Use this when the task is to reopen a saved Codex thread, verify that the interactive session attached, and exit cleanly.

Do not use this for normal repo coding tasks or when the user explicitly wants file edits instead of a session re-attach.

## Inputs / context to gather

1. Confirm the target working directory and the exact session handle or `codex resume <session-id>` line from the user.
2. Check whether the task is verification-only or should continue with coding after attach.
3. If there is an existing plan, read it first so the resume target is treated literally.

## Procedure

1. Start in the requested project directory.
2. Run `codex resume $0` in an interactive TTY/PTY path from the start.
3. Watch for attach evidence:
   - Codex banner/prompt appears.
   - prior thread context is visible.
4. If the request is verification-only, exit cleanly with `Ctrl+C`.
5. Capture the printed continuation line `To continue this session, run codex resume ...`.
6. Report only the attach result, exit result, and continuation handle unless the user asked for more.

## Efficiency plan

1. Do not spend time on exploratory discussion if the user already gave the literal resume command.
2. Use PTY first; do not waste retries on plain non-interactive execution.
3. Ignore unrelated environment warnings unless they block the attach or the user asks about them.
4. Stop once attach is verified and the continuation handle is recorded.

## Pitfalls and fixes

- `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`
  - Likely cause: sandboxed/non-interactive launch path.
  - Fix: retry with the interactive TTY workflow instead of iterating on the same plain command.

- `Error: stdin is not a terminal`
  - Likely cause: command was launched without a TTY.
  - Fix: use PTY/TTY execution from the start.

- Attach succeeded but future continuation is unclear
  - Likely cause: continuation handle was not captured on exit.
  - Fix: exit cleanly and record the printed `codex resume <session-id>` line.

## Verification checklist

- Interactive Codex banner/prompt appeared.
- Prior conversation context was visible after attach.
- Exit completed cleanly.
- Continuation handle was captured.
- No project files were changed if the request was verification-only.
