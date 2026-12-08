# Research: SL1 — a scenario load that is torn down mid-way ends quietly

**One line:** `Scenario.run()` must notice, after every await, that its own run was torn down by `unload()` /
`Application.dispose()`, and stop without a "failed to load", a "Failed to run" or a TypeError.
**Date:** 2026-12-08 (Claude pass). **Status:** confirmed (requirements = MS-4 spec AC-2, AC-3, U-4; DEBT
D-20261130T1030Z-62, D-20261207T111439Z-abrt). **Still open:** nothing.
**Base read:** WebEngineTS `origin/ms/4` = `973d032`, `src/engine/core/scenario/Scenario.ts`.

## Facts
1. `run()` (`Scenario.ts:574-740`) awaits, in order: `_prelinkAllScripts` (619), `_preloadCriticalAssets` (626),
   `_loadEntryPoint` (632), `_importRemainingScripts` (638), `_importTests` (650), `entry._systemInit(context)`
   (673, the async awake), `_loadEntryScene` (701). Only two of these points check for a teardown: after
   `_importRemainingScripts` (648) and after awake (687-695).
2. `unload()` (`897-930`) is idempotent (returns when `Unloaded`), destroys the entry, revokes every script blob
   URL and sets `_assets`, `_scripts`, `_streaming` **and `_manifest`** to null, then `Unloaded`.
3. **AC-2 cause (measured by the MS-4 hidden test):** an `unload()` while the entry module's `import()` is pending.
   `_loadEntryPoint` resolves (it captured the manifest first), `run()` continues, and `_importRemainingScripts`
   reads `this._manifest!.entryPoint` (≈1240) on the now-null manifest → `TypeError: Cannot read properties of null
   (reading 'entryPoint')` → the catch logs `[Scenario] Failed to run: …` and `run()` rejects with the TypeError.
4. **AC-3 cause:** an `unload()` while an async `awake()` is pending, and the awake goes on to call
   `context.importScript()`. `_importScriptFromContext` throws "Cannot import script — scenario is not loaded."
   (1379), the awake rejects with it, and the catch's guard only knows the exact prefix
   `"[Scenario] Unloaded during awake"` (724-729) → `console.error("[Scenario] Failed to run: …")`.
5. **DEBT -62 is half fixed:** the loop in `_importRemainingScripts` (1240-1272) already sets `_importAborted` and
   returns quietly when a *remaining* import fails after an unload. **DEBT abrt:** `_importAborted` is set but never
   reset (`run()` 606-612 resets the other per-run fields), so after one aborted run on a `Scenario` object every
   later run of that object returns quietly at line 648; and the awake teardown is recognised by an error-message
   prefix (726).
6. No visible engine test pins `_importAborted` or the "Unloaded during awake" message (`grep tests/`). The awake
   rejection is described in the code comments as MS-3 AC-22's; keeping `run()` rejecting there costs nothing.
7. U-4 (MS-4): a scenario that is **not** unloaded loads, awakes and runs exactly as on the base. `unload()` must
   still run once (it is idempotent; the hidden test counts the scene unloads).

## Decisions
- **D1 Run token, not a sticky flag.** `run()` takes `const token = ++this._runToken;` at its start; `unload()`
  increments `_runToken` too. A private `_torn(token)` is `token !== this._runToken || this._isUnloaded()`.
  Rejected: resetting `_importAborted` at the start of `run()` (keeps two mechanisms and the message prefix).
- **D2 Check after every await of `run()`** (the seven of fact 1). Before awake started: `return` quietly. After
  awake started: throw the existing `"[Scenario] Unloaded during awake: …"` error (run rejects, as today), never log.
- **D3 One quiet catch.** The catch first asks `_torn(token)`: if torn, rethrow the teardown error when awake had
  started, else return — no `console.error`, no second `unload()`. The prefix test (726) and `_importAborted`
  (288, 648, 688, 715, 1253, 1265) are removed; `_importRemainingScripts(token)` takes the token and returns on
  `_torn(token)` before each import and in its catch.
- **D4 Nothing else changes.** `unload()`'s teardown, `_loadEntryPoint`, `_importScriptFromContext` (a script calling
  it after teardown still gets its error — only the run's own log is silenced) and every log line of a normal run
  stay as they are. A comment block of at most 3 lines replaces the long ones (DEBT abrt).
