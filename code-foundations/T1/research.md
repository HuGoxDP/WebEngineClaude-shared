# T1 research: engine suite flakes under load

**Summary:** the row's remedy edits existing tests, which the guard forbids; no production-side change makes the cold import cheaper in a bounded way. Verdict: blocked: test guard.
**Date:** 2026-11-30. **Status:** confirmed. **Base:** WebEngineTS `db8aa0f`.

1. `vitest.config.ts` already sets `testTimeout`/`hookTimeout` 30000 with a comment on the cold `import()` of Application. Runner config is guarded and the row forbids raising it.
2. 34 test files use `await import(` in a body (e.g. `TimeResetOnDispose.test.ts:60,64`, `ApplicationCaptureFrame.test.ts:68,75,133`, `ApplicationDisposeInput.test.ts:75`). Moving them to `beforeAll` means editing those files: blocked: test guard.
3. `ClaudeTypecheckHooks.test.ts` has no dynamic import of the engine (its `beforeAll` builds temp checkouts); it spawns processes, so its timeout cause differs and is not fixable by the row's remedy. `PlayerRuntime.test.ts` has no `import(` match at all; the row's list is partly stale.
4. A new setup file cannot be registered (needs `setupFiles` in the guarded config). A new test file warms nothing for others (each file is its own module graph per worker).
5. Production side: only shrinking the Application import graph (lazy-loading rarely used subsystems) would cut transform cost. That is a large refactor touching in-flight Application.ts work (C6r3) with no measured gain: rejected as out of proportion.

## Decisions
- D1: Row is blocked: test guard. Rejected: raising timeouts (row forbids), production lazy-import refactor.
- D2: Reopen only with a reviewed test-guard exception; then the whole fix is mechanical (move imports into `beforeAll`).

**Still open:** owner decision on a guard exception.
