# Changelog

## 1.2.12
- docs: the agent prerequisite tables in the README and in the generated `CLAUDE.md` did not match what the launcher enforces (`AGENT_PREREQUISITES`). README: backend LOGIC, AUTH and JOBS named API instead of their real prerequisites, backend TESTING omitted INIT and LOGIC, backend EVENTS omitted INIT, and client TESTING omitted LOGIC. Template `CLAUDE.md`: DB was listed as an entry point, and LOGIC, AUTH and JOBS omitted INIT. No workflow code changed.
- docs: README Guard System. The skeleton guard and CLOUD gate descriptions and the CLOUD roster row now state the rules the launcher applies.
- docs: README Architecture tree. Backend agent files are listed in roster order, the laravel and rails framework guides are listed, and `.workflow/` lists every script that is copied.
- note: the corrected `CLAUDE.md` table reaches new projects only. Existing projects keep their generated `CLAUDE.md` and are not migrated; the updater copies workflow scripts only.

## 1.2.11
- fix: the Backend scope prerequisites prompt assumed the client had been built first. In a project set up backend first, it still listed "Client scope" and "CONTRACTS.md" as unmet, even though in that order the client is built later. init now stores `blockOrder` in `.scaffold/.config.json`. When the stored order starts with backend or has no client block, the gate skips the client checks. Projects scaffolded before this version have no `blockOrder` and keep the previous client-first behavior.
- fix: the backend agent order is now by prerequisites (INIT, API, DB, LOGIC, AUTH, TESTING, EVENTS, JOBS) in the agent menu, restart and the next-agent hint printed by `npm run complete`, so the hint matches the menu.
- fix: choosing "Go back" at the architecture, backend prerequisites or shared prerequisites prompt in a pre-scoped run (`restart` or `complete` launching the agent with `--scope`) re-rendered the same prompt, because there is no scope menu to return to. It now exits. Interactive runs still return to the scope menu.
- fix: the agent lists printed in the init summary were hard-coded and had drifted from the roster. They are now built from the roster.

## 1.2.10
- fix: UI verification could pass for an app with no working navigation. The check "every defined route resolves" holds vacuously when zero routes are defined, so a generated app with no router and a prop-driven sidebar passed. UI now owns internal navigation (router setup, route table, nav items, pages), and its verification requires every delivered page to be reachable by following the app's own navigation from the entry page.
- chore: retired the client ROUTING agent. Guard implementation and navigation that leaves the client now belong to LOGIC, and UI marks guard points with `TODO(LOGIC)` in plain code files only. ROUTING is removed from the roster, agent menu, project status, BUILD_STATE.md and tracking. Existing projects keep their generated templates and are not migrated; a leftover ROUTING tracking slot has no effect.
- chore: added a Routing section to the Vite + React and Nuxt framework files (react-router data mode with a plain `.ts` route table; Nuxt `pages/` with `<NuxtPage />`).

## 1.2.9
- fix: require a directory boundary in the matchesGlob /** branch. Before this, client/** also matched sibling paths such as clientele/secret.ts and backend-old/x.ts, so out-of-scope files could pass scope validation. findInScope had the same defect in the opposite direction. The defect shipped with the scope gate in v1.0.54. It could only affect completions where validation actually ran: v1.0.54 to v1.0.60, and v1.2.7 to v1.2.8. From v1.0.61 to v1.2.6 launches wrote no scope.json, so validation was skipped (see 1.2.7). Backend INIT worktrees were never validated before v1.2.7.
- test: unit tests for matchesGlob, findViolations, resolveScope, findInScope and the preflight assess decision paths.
- chore: test script, prepublishOnly gate, CI on push to main and on pull requests.

## 1.2.8
- fix: `npm run complete` no longer auto-selects the first worktree in non-interactive runs. The completion target is resolved from the caller's worktree identity, a conflicting `--branch` fails closed, and a non-interactive run from the repo root requires an explicit selector. Identity-resolution failures exit non-zero.

## 1.2.7
- fix: scope validation was skipped without failing (completion printed a dim info line and continued). Commit 5a768b9 (first shipped in v1.0.61) removed the scope.json writer during a refactor, and completion treated a missing scope.json as nothing to validate. Worktrees launched from v1.0.61 through v1.2.6 had no scope.json, and backend INIT worktrees never had one. Completion now fails closed and regenerates a missing scope.json from the tracking state.
- fix: restored the scope.json writer on the main launch path and added one for backend INIT.
- fix: the updater never downgrades project workflow scripts (an inequality check treated any version mismatch as behind).
- fix: sync no longer marks a zero-commit ACTIVE session as merged; it now requires worktree presence and TASK.md confirmation.
- docs: Shared Orchestration is labelled experimental; the --force hint, re-init commit handling and wipe warning text were made accurate.
