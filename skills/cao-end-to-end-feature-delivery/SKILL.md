---
name: cao-end-to-end-feature-delivery
description: Deliver a new feature end-to-end in `cli-agent-orchestrator` when the user asks for a plan, code changes, tests, and a short changelog. Covers both `web/` frontend work and small CLI features.
argument-hint: "[web|cli] [feature-area]"
disable-model-invocation: false
user-invocable: false
allowed-tools:
  - Bash
  - Read
  - Edit
---

# CAO End-To-End Feature Delivery

## When to use

Use this in `/home/kizabgd/Desktop/kaggle-arena/cli-agent-orchestrator` when the user explicitly wants a feature implemented end-to-end and expects a brief completion summary.

Do not use this for one-off exploratory debugging where no implementation is requested.

## Inputs / context to gather

1. Confirm whether the target area is `web/` or the CLI/backend.
2. Find the smallest existing surface that already owns the behavior:
   - `web/src/components/` for UI logic
   - `web/src/test/` for frontend tests
   - `src/cli_agent_orchestrator/cli/commands/` for CLI entrypoints
   - `src/cli_agent_orchestrator/utils/` for shared helpers
   - `test/cli/commands/` for focused CLI tests
3. Check whether auth, browser WebSocket behavior, or repo-local server startup are part of the runtime path.

## Procedure

1. Write a short plan before editing.
2. Inspect the existing module boundaries and reuse them instead of introducing a parallel abstraction.
3. Implement the smallest coherent feature slice.
4. For `web/` work:
   - prefer helper-module logic when behavior can be isolated cleanly
   - integrate the UI in `DashboardHome.tsx` or the owning component
   - run `npm test`
   - run `npm run build`
5. For CLI/backend work:
   - patch the command entrypoint and the shared helper layer together
   - run the most relevant focused test file first, especially under `test/cli/commands/`
6. If browser behavior depends on the backend:
   - verify the repo-local backend is the one running
   - check `curl http://127.0.0.1:9889/health`
7. Finish with a short changelog that states what changed and what was verified.

## Efficiency plan

1. Choose low-blast-radius surfaces first.
2. Reuse existing polling/data-flow patterns in `DashboardHome.tsx` instead of changing backend contracts unless the feature truly requires it.
3. In auth-enabled browser work, check the full HTTP + WebSocket path early to avoid cosmetic-only fixes.
4. Stop only after the relevant verification commands pass or after you can state precisely what blocked verification.

## Pitfalls and fixes

- `npm test --runInBand` fails
  - Likely cause: invalid Vitest flag for this repo.
  - Fix: use plain `npm test`.

- Browser fix looks right but UI still behaves like the old version
  - Likely cause: wrong backend/server instance is running.
  - Fix: verify the process serving port `9889` and prefer the repo-local module entrypoint.

- Settings page locks the user out with `Failed to load settings`
  - Likely cause: auth bootstrap is hidden behind a protected endpoint.
  - Fix: keep API key entry visible even when protected settings fetches fail.

- Feature was coded but not accepted as complete
  - Likely cause: no tests/build or no changelog.
  - Fix: treat end-to-end delivery as incomplete until verification and a short summary are done.

## Verification checklist

- A short plan was produced before edits.
- The feature was implemented in the owning module(s), not bolted on as a parallel path.
- Repo-appropriate verification ran:
  - `npm test` and `npm run build` for `web/`, or
  - focused CLI/backend tests for command work.
- If runtime behavior depended on the backend, the repo-local server was verified.
- Final report included a short changelog and any remaining risks/blockers.
