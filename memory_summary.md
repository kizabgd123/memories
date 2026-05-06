## User Profile

The user works heavily inside `/home/kizabgd/Desktop/kaggle-arena`, especially on Kaggle competition work and the `cli-agent-orchestrator` project. They use Codex as an execution-focused coding agent, not a discussion partner, and often expect the agent to continue from terse directives, existing plans, or prior threads with minimal ceremony. In frontend and product-facing work, they care more about visible workflow state and actual usability than decorative design. In repo work they repeatedly ask for end-to-end delivery: plan, edits, tests, and a short changelog.

They appear comfortable switching between Serbian and English, and many of their strongest steering signals are short Serbian corrections during active debugging or UI review. Good collaboration means staying anchored on the active task, reproducing the real runtime path, and proving that the right binary/server/artifact is running before claiming success. They value runnable artifacts over analysis-only output, especially for Kaggle pushes and browser workflows.

## User preferences

- When the user gives a terse operational instruction like `codex resume <session-id>` or `Implement the plan.`, execute it directly instead of spending time reframing the request.
- When reopening a saved Codex session, treat it as a verification/connection task unless the user explicitly asks for edits; attach, verify, exit cleanly, and capture the continuation handle.
- For resume/attach work, default to an interactive PTY/TTY path instead of non-interactive execution.
- When the user asks for work `end-to-end`, default to `plan -> implement -> run tests/build -> deliver a short changelog` without being reminded.
- Do not present code edits as done if verification has not run. The user repeatedly expects tests/build or equivalent proof.
- In browser/UI tasks, prioritize "da sve bude funkcionalno" over cosmetic polish.
- If a UI pass is criticized as `Nije dobro!! ne vidim tok rada ne vidim nista!! Nemoj da mi crtas crtace...`, shift toward visible workflow state, live output, file visibility, and actionability.
- When the user wants files `kao sto vidim u vs code fajlove`, default to a file tree plus preview and include navigation controls like Back/Home/Refresh.
- When the user says they want to `vidim delove uzivo na vebu kako radi`, expose real live output snippets or streaming text, not only status badges.
- When the user reports exact runtime failures such as `open terminal failed: terminal does not support clear`, `Failed to load settings`, or `500 Internal Server Error`, reproduce that exact path before changing unrelated parts of the system.
- For CAO "skills" requests, use the repo’s actual agent-profile mechanism and usage docs rather than inventing a parallel skill system.
- In Kaggle work, the user wants a runnable artifact that can actually be pushed and executed on Kaggle, not only notebook analysis or suggestions.
- When the user provides repo-local diagnosis artifacts or an installed skill for a task family, start from those materials before inventing a new workflow.
- If mixed or off-topic prompt content appears during a clearly scoped repo task, stay anchored on the active task until the user explicitly switches.

## General Tips

- In this memory set, the environment-specific reliable path for `codex resume` was PTY-first; non-interactive attempts hit `Operation not permitted` and `stdin is not a terminal`.
- For `cli-agent-orchestrator/web`, the reliable frontend verification commands are `npm test` and `npm run build`.
- In `cli-agent-orchestrator`, verify the repo-local server is running before trusting browser results; a global `cao-server` binary can mask whether local fixes are live.
- CAO browser auth needs both HTTP auth headers and a browser-safe WebSocket auth fallback using `api_key` in the query string.
- In the CAO web app, keep the API key bootstrap path visible even when protected settings endpoints return `401`.
- For Kaggle kernels in this repo, prefer `/kaggle/input` autodiscovery over rigid competition-slug paths.
- If a Kaggle kernel appears to run stale/corrupted source, a fresh slug plus push-from-clean-copy is a practical reset.
- Use existing strong artifacts in `notebooks/s6e4/` before building a fresh S6E4 approach from scratch.
- Useful reusable skill: `skills/resume-codex-session-tty/SKILL.md` for CLI session re-attach work.
- Useful reusable skill: `skills/cao-end-to-end-feature-delivery/SKILL.md` for CAO repo feature delivery with verification.

## What's in Memory

### /home/kizabgd/Desktop/kaggle-arena

#### 2026-04-28

- Codex session resume in interactive tty: codex resume, tty, pty, bubblewrap, stdin is not a terminal, continuation handle
  - desc: Resume/attach work for saved Codex sessions in `cwd=/home/kizabgd/Desktop/kaggle-arena`, including the failure path through bubblewrap and non-interactive stdin, the PTY-first fix, and the clean-exit verification flow. Search this first when the task is to reopen a thread rather than edit code.
  - learnings: The working path was interactive `codex resume <session-id>` with attach evidence from the Codex banner/context and a captured continuation handle after `Ctrl+C`; non-interactive retries were wasted motion here.
- S6E4 robust Kaggle kernel push and path-fix workflow: playground-series-s6e4, autodiscover_kaggle_triplet, FileNotFoundError, /kaggle/input, stale-source, fresh slug
  - desc: Memory for building and pushing a runnable S6E4 kernel in `cwd=/home/kizabgd/Desktop/kaggle-arena`, including where the existing strong artifacts live, how the robust script was assembled, and how Kaggle-side path/source failures were diagnosed.
  - learnings: The key recovery was replacing rigid dataset-path assumptions with `/kaggle/input` autodiscovery and resetting stale/corrupted pushes by creating a fresh kernel slug and re-pulling metadata/source to confirm what Kaggle actually ran.

### /home/kizabgd/Desktop/kaggle-arena/cli-agent-orchestrator/web

#### 2026-04-21

- Auth-enabled browser CAO workflows, live output, workspace explorer, and flow-run caveat: CAO_AUTH_ENABLED, api_key, WorkspaceExplorer, SettingsPanel, list_agent_profiles, GET /health, flow 500
  - desc: Browser and backend runbook for `cwd=/home/kizabgd/Desktop/kaggle-arena/cli-agent-orchestrator/web` and sibling backend, covering auth plumbing, live terminal output, workspace tree/file endpoints, settings bootstrap, agent-profile packaging, repo-local server verification, and the unresolved `POST /flows/{name}/run` 500 issue.
  - learnings: The decisive fixes were browser-safe WS auth via `api_key`, keeping the key-entry path visible despite `401` settings fetches, and proving the repo-local backend on port `9889` was the one serving the UI before trusting any browser result.
- Dashboard search/status filtering end-to-end: DashboardHome, dashboardFilters.ts, TerminalStatusFilter, waiting_user_answer, npm test, npm run build
  - desc: Focused feature-delivery memory for adding search/status filters in the CAO dashboard, with reusable helper-module structure, UI integration points, and full frontend verification. Search this first when adding a contained dashboard feature without changing backend contracts.
  - learnings: Filtering fit cleanly as a helper layer over existing session/terminal polling; `npm test` and `npm run build` were the completion bar, and missing statuses were normalized to `unknown`.

### /home/kizabgd/Desktop/kaggle-arena/cli-agent-orchestrator

#### 2026-04-21

- `cao env import` partial feature implementation: cao env import, import_env_vars_from_file, ENV_KEY_PATTERN, CAO_ENV_FILE, test_env.py, turn_aborted
  - desc: Recovery point for the interrupted CLI feature work in `cwd=/home/kizabgd/Desktop/kaggle-arena/cli-agent-orchestrator`, showing where the `cao env` command and env helpers live, what the unfinished import implementation already does, and why it must still be treated as unverified.
  - learnings: This repo’s `env` command group is a good low-blast-radius feature surface, but for this user the work is still incomplete until the relevant CLI tests run and a short changelog is delivered.

### Older Memory Topics

No older memory topics yet; the current durable memory set is entirely from 2026-04-21 and 2026-04-28.
