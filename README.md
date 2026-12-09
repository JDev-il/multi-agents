# multi-agents-cli

A structured workflow tool that orchestrates multiple Claude Code agents working in parallel - each isolated in its own git worktree, owning a specific scope of the codebase.

Instead of one session carrying the entire build, each agent carries a narrower, domain-specific context. Shared state files carry progress between sessions and drive prerequisite-aware next-agent recommendations.

**The result:** each agent works on its own branch in its own worktree, and its git diff is checked against its permitted scope before it merges to main.

---

## Install

```bash
npm install -g multi-agents-cli
```

---

## Quickstart

```bash
multi-agents init my-project
cd my-project
npm run agent
```

`multi-agents init` will:
- Guide you through project name, stack, IDE, and build trajectory using arrow-key selection
- Generate `BUILD_STATE.md`, `CONTRACTS.md`, `CLAUDE.md`, `CLOUD_STATE.md`
- Generate `shared/wiring.config.json` with client/backend env var conventions
- Write `.scaffold/.config.json`, `.scaffold/.tracking.json`, `.scaffold/scope-policy.json`
- Copy agent instruction files and framework scaffold guides from the bundled `core/`
- Initialize git, install pre-commit hook, and create the initial commit

---

## Commands

| Command | Purpose |
|---------|---------|
| `npm run agent` | Start a new task with an agent |
| `npm run complete` | Merge agent work into main and update project state |
| `npm run restart` | Wipe and relaunch a specific agent |
| `npm run reset` | Nuclear wipe - removes all worktrees and resets project state |
| `npm run init` | Re-run initialization (locked after first run) |

All commands self-relocate to the repo root via `git rev-parse --git-common-dir`. Run them from the worktree terminal, the repo root, or anywhere inside the git tree.

---

## Workflow

### 1. Start a task

```bash
npm run agent
```

Select scope (client / backend / shared), then agent, then describe the task.
The workspace opens in your IDE and Claude Code CLI launches automatically.

The agent reads `TASK.md` and executes autonomously.

### 2. Complete a task

```bash
npm run complete
```

Validates scope boundaries via `git diff`, merges the branch into main, updates `BUILD_STATE.md` and `TASKS_HISTORY.md`, and clears the tracking slot.

### 3. Repeat

Pick the next agent and continue building.

---

## Build Trajectories

Choose during `multi-agents init`:

**Multi-Agent Driven Orchestration** *(recommended)*
Every task starts with `npm run agent`. Each agent works in its own git worktree - an isolated branch and folder that merges back into main via `npm run complete`.

**Shared Orchestration** *(experimental — not yet tested end-to-end)*
You and agents co-build - each owning a defined part of the codebase. Agent tasks run in git worktrees; your work happens directly in the project. Define boundaries before work begins.

---

## Framework Guides

### Client
Next.js - Angular - Vue/Nuxt - SvelteKit - Vite+React - Remix

### Backend (separate)
Express - NestJS - Fastify - FastAPI - Django - Laravel - Rails

Each framework has a dedicated scaffold instruction file in `.frameworks/client/` and `.frameworks/backend/` - agents read these before scaffolding to ensure files land in the correct location.

---

## Agent Roster

### Client

| Agent | Default task | Requires |
|-------|-------------|---------|
| `UI` | Scaffolds full project structure + client wiring config + internal navigation | - |
| `LOGIC` | State management, API integration, hooks, route guards | UI done |
| `FORMS` | Form components, validation, submission | UI done |
| `TESTING` | Unit and integration tests | UI + LOGIC done |
| `ACCESSIBILITY` | a11y compliance, keyboard navigation | UI done |

### Backend (separate only)

| Agent | Default task | Requires |
|-------|-------------|---------|
| `INIT` | Scaffolds backend structure, wiring config, CONTRACTS.md | - |
| `API` | REST/GraphQL endpoint implementation | INIT done |
| `DB` | Database schemas, migrations, queries | INIT done |
| `LOGIC` | Business logic, services, data processing | INIT + DB done |
| `AUTH` | Authentication, authorization, sessions | INIT + LOGIC done |
| `TESTING` | API and integration tests | INIT + API + LOGIC done |
| `EVENTS` | Event queues, pub/sub, webhooks | INIT + API done |
| `JOBS` | Background jobs, scheduled tasks | INIT + DB done |

### Shared

| Agent | Default task | Requires |
|-------|-------------|---------|
| `CLOUD` | Deployment config, CI/CD, environment wiring | Client UI + LOGIC done, plus backend INIT if separate (see CLOUD gate) |
| `SECURITY` | Shared auth utilities, encryption, validation | - |

Start with `UI` (client) or `INIT` (backend). The launcher recommends the correct next agent dynamically based on what is already completed.

---

## Scope Validation

The committed diff of every agent merge is validated before it touches main.

When a worktree is created, `agent.js` writes a `scope.json` file declaring the agent's identity and policy. When `npm run complete` runs, it:

1. Reads `scope.json` from the worktree
2. Loads `.scaffold/scope-policy.json` (written at init time)
3. Runs `git diff --name-only main...HEAD` to get every changed file
4. Blocks the merge if any file falls outside the allowed paths for that scope

**Policy summary:**

| Scope | Allowed | Blocked |
|-------|---------|---------|
| client | `client/**` | `backend/**`, `shared/**`, `CONTRACTS.md` |
| client/UI (scaffold only) | `client/**`, `shared/wiring.config.json` | `backend/**`, `CONTRACTS.md` |
| backend | `backend/**` | `client/**`, `shared/**`, `CONTRACTS.md` |
| backend/INIT (scaffold only) | `backend/**`, `shared/wiring.config.json`, `CONTRACTS.md` | `client/**` |
| shared/CLOUD | deployment files only | `client/**`, `backend/**`, `CONTRACTS.md` |

Scaffold-only overrides expire automatically after the first successful merge for that scope.

---

## Wiring Config

`shared/wiring.config.json` is the client-backend interface contract for environment variables. It contains conventional variable names only - no values, no ports.

```json
{
  "client": {
    "apiBaseUrlVar": "API_BASE_URL",
    "environments": {
      "development": {},
      "staging": {},
      "production": {}
    }
  },
  "backend": {
    "portVar": "PORT",
    "corsOriginVar": "CORS_ORIGIN",
    "environments": {
      "development": {},
      "staging": {},
      "production": {}
    }
  }
}
```

The `UI` agent populates the client section on first scaffold. The `INIT` agent populates the backend section. The `CLOUD` agent reads both sections to wire per-environment values correctly.

---

## Remote Setup

`multi-agents init` does not configure a GitHub remote. The first agent session handles remote setup automatically:

1. Checks SSH, gh CLI, and HTTPS credentials in order
2. If a remote repo exists - evaluates its state (orphaned branches, completion status, age)
3. Auto-clears old sessions or surfaces a decision when unfinished work is detected
4. If no remote - opens your browser to `github.com/new` with the repo name pre-filled

---

## Key Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Global coordination rules - every agent reads this first |
| `BUILD_STATE.md` | Living project state - what is built, what is next |
| `CONTRACTS.md` | Shared types and interfaces - single source of truth |
| `TASKS_HISTORY.md` | Full audit trail of all agent sessions |
| `CLOUD_STATE.md` | Cloud deployment state and prereq checklist |
| `shared/wiring.config.json` | Client-backend env var name conventions |
| `TASK.md` | Per-task instructions - lives in the agent worktree |
| `.scaffold/.config.json` | Project config written at init time |
| `.scaffold/.tracking.json` | Active agent state - managed by workflow scripts |
| `.scaffold/scope-policy.json` | Allowed/blocked path rules per scope and agent |

Never edit `BUILD_STATE.md` or `TASKS_HISTORY.md` directly. Workflow scripts own all updates.

---

## Guard System

The launcher checks structural rules before any worktree is created:

- **Skeleton guard** - every client and backend agent other than UI and INIT needs at least one completed agent in its scope before it can start
- **Prerequisite check** - surfaces unmet dependencies, lets you proceed or repick
- **Active agent gate** - if the same agent is already running, offers Resume / Restart / Cancel with cascade warnings
- **MISSING gate** - if a worktree was deleted without completing, mandatory Recover or Reset decision
- **CLOUD gate** - CLOUD agent is only selectable once client UI and LOGIC are completed, plus backend INIT when the backend is separate. With a separate backend and no completed client UI, backend INIT alone is enough. It stays hidden when cloud deployment is marked skipped in the config. Shows readiness table

---

## Architecture

```
my-project/
├── .agents/                        <- agent instruction files (bundled in core/)
│   ├── client/                     <- UI.md, LOGIC.md, FORMS.md, TESTING.md, ACCESSIBILITY.md
│   ├── backend/                    <- INIT.md, API.md, DB.md, LOGIC.md, AUTH.md, TESTING.md, EVENTS.md, JOBS.md
│   └── shared/                     <- CLOUD.md, SECURITY.md, CLOUD_TEARDOWN.md
├── .frameworks/                    <- framework scaffold instructions (bundled in core/)
│   ├── client/                     <- nextjs.md, angular.md, vite-react.md, nuxt.md, sveltekit.md, remix.md
│   └── backend/                    <- express.md, nestjs.md, fastify.md, fastapi.md, django.md, laravel.md, rails.md
├── .workflow/                      <- workflow scripts (agent.js, complete.js, guards.js, preflight.js, reset.js, restart.js, run.js, scope-utils.js, sync.js, tasks_history.js, agent-config.js)
├── .scaffold/                      <- runtime state (.config.json, .tracking.json, scope-policy.json, .initialized)
├── client/                         <- built by client agents
├── backend/                        <- built by backend agents (if separate)
├── shared/
│   └── wiring.config.json          <- client-backend env var conventions
├── worktrees/                      <- local only, gitignored
├── CLAUDE.md
├── BUILD_STATE.md
├── CONTRACTS.md
├── TASKS_HISTORY.md
└── CLOUD_STATE.md
```

Each agent works in its own `worktrees/` folder on a dedicated branch.
On completion, scope is validated and work merges into `main`. The intended end state is a complete, runnable application on `main`.

---

## Tracking

`.scaffold/.tracking.json` is the runtime state ledger:

```json
{
  "client": {
    "UI": {
      "branch": "agent/client/ui/1780403456467",
      "status": "ACTIVE",
      "launchedAt": "2026-06-04T10:21:00Z",
      "missingCount": 0,
      "worktreePath": "/path/to/worktrees/..."
    }
  }
}
```

**Status values:** `null` (never launched) - `ACTIVE` (running) - `COMPLETED` (merged into main) - `MISSING` (worktree deleted without completing)

Managed entirely by `agent.js` and `complete.js`. Never edit manually.

---

## Limitations

multi-agents-cli is a workflow layer around Claude Code, not a sandbox. Known limits as of v1.2.12:

- **Completion-time check.** Scope is validated once, at `npm run complete`, against the committed diff (`git diff --name-only main...HEAD`). It does not stop an agent from writing outside its scope while it works.
- **Staged files are not re-validated.** Files staged by the auto-commit at completion are not re-checked against the blocked list. This only matters where allowed and blocked patterns overlap in the shipped policy.
- **No concurrent-write protection.** Tracking and state files are written with plain `fs.writeFileSync` and no locking. Two commands running at the same moment can overwrite each other, and the last write wins.
- **Shared Orchestration is untested.** This trajectory has not been tested end-to-end. Treat it as experimental.
- **Updates reach existing projects only through `npm run agent`.** When the installed multi-agents-cli (found in the project's `node_modules`, or in the global install via `npm root -g`) is newer than the version stamped in `.workflow/.version`, the launcher copies the new workflow scripts over `.workflow/` before it starts. It never downgrades. The updater copies workflow scripts only: agent instruction files, framework guides and `CLAUDE.md` files generated at init are not refreshed. `sync` can detect a stale `.workflow/` directory but does not update it.

## What's new in v1.2.12

**Documentation corrections (no workflow code changed)**
- The agent prerequisite tables in this README and in the `CLAUDE.md` generated at init now match what the launcher enforces. Backend LOGIC, AUTH, TESTING, EVENTS and JOBS and client TESTING listed wrong or incomplete prerequisites.
- The Guard System and Architecture sections were corrected the same way.
- The corrected `CLAUDE.md` reaches new projects only. Existing projects keep their generated `CLAUDE.md` and are not migrated.

**Also in v1.2.11: backend-first projects**
- `multi-agents init` now stores the chosen block order (`blockOrder`) in `.scaffold/.config.json`. In a project set up backend first, the Backend scope no longer warns about a missing client scope or CONTRACTS.md. Projects scaffolded before this version have no `blockOrder` and keep the previous client-first behavior.
- The backend agent order follows prerequisites in the agent menu, in restart and in the next-agent hint printed by `npm run complete`: INIT, API, DB, LOGIC, AUTH, TESTING, EVENTS, JOBS.

**Also in v1.2.11: launcher fixes**
- Choosing "Go back" at a prerequisite prompt in a pre-scoped run (`restart` or `complete` launching an agent) exits instead of showing the same prompt again. Interactive runs still return to the scope menu.
- The agent lists printed in the init summary are built from the roster instead of being hard-coded.

**Also in v1.2.10**
- UI owns internal navigation (router setup, route table, nav items, pages). Its verification requires every delivered page to be reachable through the app's own navigation from the entry page; before, the check passed when no routes were defined.
- The client ROUTING agent is retired. Route guards and navigation that leaves the client belong to LOGIC, and UI marks guard points with `TODO(LOGIC)`. Existing projects keep their generated templates and are not migrated.
- Routing sections were added to the Vite + React and Nuxt framework guides.

Full release notes are in `CHANGELOG.md` in the repository.
