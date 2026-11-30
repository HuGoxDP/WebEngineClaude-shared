# Plan: R8b — safe republish of a streamed scenario

**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** simple
**Review cadence:** 1
**Check-ins:** quiet
**Size:** S, ~120 changed lines
**Base:** virtual-lab `ms/2` `9ded4f5`

## Context
Second of R8. Research `code-foundations/R8a/research.md` fact 5, D4. The manifest is mutable and named for the scenario; a student must never read a manifest whose objects are not all there yet.

## Constraints
New test files only. Read `backend/scripts/import-release-assets.mjs` and its existing test `backend/test/unit/import-release-assets.test.js` first: if order and atomicity are already right, this plan shrinks to the test (DW-1.1 only) and the final report says "already correct".

## Implementation Phases

### Phase 1: order and atomicity
**Skills:** code-foundations:cc-defensive-programming
**Model:** sonnet
**Gate:** Standard
**Depends on:** none
**File scope:** virtual-lab: backend/scripts/import-release-assets.mjs, backend/test/unit/import-publish-order.test.js
**AC:** MS-3 (to be assigned): objects reach the store before the manifest and the manifest appears by rename, never half-written.
**Risk:** risk

**Goal:** no window in which `/a/<id>.json` names an object that is absent.
**Scope:** IN: extract the "copy into the store" step into an exported function `publishToStore({stagingDir, storeDir, manifests})` (`copyFile` objects to `*.part` then `rename`, then manifests the same way, in that order); the script's `--stage-only` and compose-copy paths keep working (the compose path copies the staged tree: make it copy `objects/` first and manifests second, two `docker compose cp` calls if it is one today); verify each manifest's referenced objects exist in the store before renaming it, else throw and leave the old manifest. OUT: UI, API route.
**Edge cases:** old manifest present (republish) stays until the new one is complete; a missing object aborts before any manifest rename; an existing object with the same hash is skipped.
**Done when:**
- [ ] DW-1.1: test with a temp store records call order: every object rename precedes every manifest rename.
- [ ] DW-1.2: dirty test: a manifest naming a missing object throws and the previous manifest bytes are unchanged.
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/import-publish-order.test.js`

## Test Coverage
New function fully.

## Test Plan
Unit with temp dirs.

## Notes
Serial files: `import-release-assets.mjs` (no in-flight row; existing `import-release-assets.test.js` must pass unmodified). Not a P4 dependency.
