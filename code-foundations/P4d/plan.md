# Plan: P4d — engines in the storage report and GC (+ P4e pointer)

**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** medium
**Review cadence:** 1
**Check-ins:** quiet
**Size:** M, ~200 changed lines
**Base:** virtual-lab `ms/2` `9ded4f5`

## Context
Last buildable P4 row: "GC counts engine versions like archives". Pattern: `backend/routes/storage-admin.js` `referencedArchives` / `classifyBoth` / `describe` (research fact 6).

## Constraints
New test files only; GC must support dry run, honour `GC_MIN_AGE_MS`, write an audit entry. Deleting a directory tree is destructive.

## Implementation Phases

### Phase 1: engine GC
**Skills:** code-foundations:cc-defensive-programming
**Model:** sonnet
**Gate:** Standard
**Depends on:** P4a Phase 1
**File scope:** virtual-lab: backend/engines.js, backend/routes/storage-admin.js, backend/test/unit/engine-gc.test.js
**AC:** MS-3 (to be assigned): the storage report lists installed engines as referenced or orphan, and GC removes only orphans older than the minimum age.
**Risk:** risk
**Rollback:** an engine is restored by `npm run import:engine` from its tarball; point of no return for a tarball nobody kept (the report says so in `note`).

**Goal:** an unused old engine can be reclaimed.
**Scope:** IN: `engines.js` exports `classifyEngines(installed, builtForList, now, minAgeMs, statFn)` (pure, `statFn` injected) returning `{referenced, orphans, tooNew}` where an engine is referenced when `resolveEngine(builtFor, installed)` equals it for any `builtFor` in `SELECT manifest_engine_version FROM scenarios UNION SELECT engine_version FROM scenario_versions` (all states); `removeEngine(version, root)` validates `isValidVersion`, then `fs.rm(path.join(root, version), {recursive: true})` after checking the resolved path starts with `root + path.sep`; storage-admin: `GET /api/admin/storage` gets `engines: {total, referenced, orphans, protectedByAge}` in the shape of `describe`, and `POST .../gc` also removes orphan engines (not in dry run) and reports `deletedEngines`, audited in the existing `storage.gc` entry. OUT: UI, importing.
**Edge cases:** empty database means every engine is an orphan but `tooNew` protects a fresh import; version names that fail validation are never touched; a `builtFor` of null is ignored.
**Done when:**
- [ ] DW-1.1: `classifyEngines` tests: referenced via same-minor, orphan, too new.
- [ ] DW-1.2: dirty tests: `removeEngine('../x')`, `removeEngine('0.2.0/..')` throw and delete nothing (temp dir with a sentinel file outside root).
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/engine-gc.test.js`

## Test Coverage
All branches of the two new functions.

## Test Plan
Unit with a temp directory; the route wiring is covered by the existing integration suite pattern only when Postgres is up.

## Notes
Serial files: `backend/routes/storage-admin.js` (R8a also edits it: build P4d before R8a, or rebase R8a on it). The admin-UI line for storage and the admin test run on a pinned engine are not planned here (frontend admin, later row).
