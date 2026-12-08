# Plan: SL1 — a scenario run torn down mid-load ends quietly (MS-4)
**Created:** 2026-12-08
**Status:** ready
**Complexity:** simple
**Review cadence:** 2
**Check-ins:** quiet
**Size:** S (≈ 45 non-test lines, net negative with the removed comments). **Base:** WebEngineTS `origin/ms/4` (`973d032`).
Research: `code-foundations/SL1/research.md` facts 1–7, decisions D1–D4 — **read it first**.
---
## Context
**Problem:** `unload()` / `Application.dispose()` while `Scenario.run()` is still loading makes the run log
"Failed to run" and reject with a TypeError (entry import pending), or log "Failed to run" when an async `awake`
goes on after the teardown; `_importAborted` is never reset, and the awake teardown is recognised by a message prefix.
**Success:** MS-4 AC-2 and AC-3 hold; U-4 (a run that is not torn down behaves exactly as on the base) holds.
**Closes DEBT:** D-20261130T1030Z-62, D-20261207T111439Z-abrt.

## Constraints
- Test guard: no existing file under `tests/` changes; new tests only. No public API change, no `package.json`.
- Every log line and the order of steps of a run that is **not** torn down stay as on the base (U-4).
- `unload()` stays idempotent and is never called twice by `run()` for one teardown.
- An awake that finishes after a teardown still makes `run()` reject with the existing
  `"[Scenario] Unloaded during awake: …"` error — but nothing is logged.

---
## Implementation Phases

### Phase 1: Run token and quiet teardown
**Skills:** code-foundations:cc-defensive-programming, code-foundations:cc-control-flow-quality
**Model:** sonnet
**Gate:** Standard
**Depends on:** none
**File scope:** WebEngineTS: src/engine/core/scenario/Scenario.ts, tests/ScenarioRunTeardown.test.ts
**AC:** AC-2, AC-3 (MS-4); U-4
**Risk:** normal

**Goal:** `run()` stops silently at the first await after its own teardown, through one run token instead of a sticky flag and a message prefix.

**Scope:**
- IN: private `_runToken: number = 0`; `run()` takes `const token = ++this._runToken` right after the `isRunning`
  guard; `unload()` increments `_runToken` (before or after its teardown, inside the existing early-return guard);
  private `_torn(token: number): boolean` = `token !== this._runToken || this._isUnloaded()`.
- IN: after each await of `run()` (research fact 1: prelink, preload, entry, remaining scripts, tests, awake, entry
  scene) check `_torn(token)`: before awake → `return`; after awake → `throw new Error("[Scenario] Unloaded during
  awake: …")` (same text as today).
- IN: the catch: `if (this._torn(token)) { if (awakeStarted) throw error-as-teardown; return; }` before any log; no
  `console.error`, no `this.unload()` on that path. `awakeStarted` is a local boolean set just before `_systemInit`.
  An error with no teardown (`_torn(token)` false) falls through to the existing log + `unload()` + rethrow unchanged.
- IN: `_importRemainingScripts(token)` returns on `_torn(token)` before each import and in its catch instead of
  setting a flag. Remove `_importAborted`, its six uses and the comment that mentions it (≈951), and the message-prefix test. Long comments → ≤ 3 lines each.
- OUT: `unload()`'s teardown order, `_loadEntryPoint`, `_importScriptFromContext` (a script calling it after the
  teardown still receives its error), `_importTests` behaviour, every log line of a normal run.

**Edge cases:** teardown during prelink, during preload, during the entry import, during a remaining import,
during the tests import, during awake, during the entry scene load; `Application.dispose()` instead of `unload()`;
two runs of the same `Scenario` object (the second after an aborted first); a run of a **new** `Scenario` after an
aborted one; a genuine script failure (no teardown) still logs `failed to load` / `Failed to run` exactly as before.

**Done when:**
- [ ] DW-1.1: for each await point of the edge-case list, an `unload()` there gives zero `console.error`, no unhandled
  rejection, no `TypeError` rejection, and the scenario's scene is unloaded exactly once (spy
  `SceneManager.unloadScene` and count calls for that scene's name).
- [ ] DW-1.2: `Application.dispose()` while the entry import is pending: same as DW-1.1.
- [ ] DW-1.3: a teardown during a pending async awake that then calls `context.importScript()`: no `console.error`;
  `run()` rejects with the "Unloaded during awake" error.
- [ ] DW-1.4: after an aborted run, `run()` on the same object (reloaded) and on a new `Scenario` both reach "Running"
  and drive `start`/`update`.
- [ ] DW-1.5 (dirty): a remaining script that throws on import with no teardown still logs `Script "<path>" failed to
  load` once and the run reaches "Running"; an entry whose awake throws with no teardown still logs "Failed to run".
- [ ] DW-1.6: `grep -n "_importAborted\|startsWith(\"\[Scenario\] Unloaded" src/engine/core/scenario/Scenario.ts` is empty.

**Done when (command):** `npx vitest run tests/ScenarioRunTeardown.test.ts tests/Scenario*.test.ts && npm run typecheck`

### Phase 2: CHANGELOG (integrator)
**Skills:** none -- release-note text only
**Model:** haiku
**Gate:** Standard
**Depends on:** Phase 1
**File scope:** WebEngineTS: CHANGELOG.md
**AC:** AC-2, AC-3 (MS-4)
**Risk:** normal

**Goal:** `[Unreleased]` → *Fixed* gets one bullet: a scenario torn down while it is still loading stops quietly.
No measured number moves.

**Done when:**
- [ ] DW-2.1: one bullet under `[Unreleased]` → *Fixed* naming `unload()`/`Application.dispose()` during loading;
  nothing else in the file changes (B2a's bullet, if present, is kept).

**Done when (command):** `npm run typecheck && npx vitest run && npm run build`

---
## Test Coverage
**Level:** 100% of the changed paths.
## Test Plan
- [ ] `tests/ScenarioRunTeardown.test.ts`: DW-1.1–1.5 with an in-memory scenario source whose `import()` of a chosen
  module is held by a deferred promise (the pattern of `tests/ScenarioScriptRegistration.test.ts`), `console.error`
  spied, `unhandledrejection` captured. Must fail on the base: DW-1.1 (entry import), DW-1.3.
- [ ] Dirty: DW-1.5 (real failures still reported).
## Notes
- Engine `CHANGELOG.md` is shared with B2a: keep both bullets on a conflict.
- The engine count guard of `gate.sh` is blind to vitest deletions at the moment (DEBT gate-counts): the reviewer checks
  by hand that no existing test file changed.
