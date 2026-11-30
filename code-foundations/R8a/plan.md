# Plan: R8a — garbage collection for the streamed asset store

**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** medium
**Review cadence:** 1
**Check-ins:** quiet
**Size:** M, ~250 changed lines
**Base:** virtual-lab `ms/2` `9ded4f5`

## Context
First of R8a, R8b. Research `code-foundations/R8a/research.md` D1, D2. The store only grows today.

## Constraints
New test files only; GC deletes files so it needs dry run, min age (`GC_MIN_AGE_MS`) and an audit entry like the archive GC. Read `backend/storage.js` `createStore` first; do not change its public shape.

## Chosen Approach
A pure `assets-gc.js`: collect referenced object paths from manifests on disk, classify objects under `objects/`, delete orphans older than the min age.

## Rejected Approaches
`scenario_assets` table (D2).

## Implementation Phases

### Phase 1: classifier
**Skills:** code-foundations:cc-defensive-programming
**Model:** sonnet
**Gate:** Standard
**Depends on:** none
**File scope:** virtual-lab: backend/assets-gc.js, backend/test/unit/assets-gc.test.js
**AC:** MS-3 (to be assigned): given a temp store with two manifests and five objects, `classifyAssets(root, minAgeMs, now)` returns the three referenced, one orphan and one too-new orphan.
**Risk:** risk

**Goal:** read-only classification.
**Scope:** IN: `ASSET_ROOT = process.env.ASSET_ROOT || '/srv/assets'`; `referencedObjects(root)` reads every top-level `*.json` (not under `objects/`), accepts a manifest only if `JSON.parse` works, and collects each asset/script `path` or `url` string through `objectKey(url)` that reuses the same rule as `import-release-assets.mjs storePath` (last two segments `<2 hex>/<name>`; anything else is ignored); `classifyAssets` walks `objects/<2 hex>/<file>` and returns `{referenced, orphans, tooNew}` with `{key, bytes}`. A manifest that does not parse makes the whole classification throw `AssetGcUnsafe` (never classify against partial knowledge). OUT: deleting.
**Edge cases:** empty store; manifest naming a missing object; symlink entries are skipped; non-hex shard dir ignored.
**Done when:**
- [ ] DW-1.1: the five-object scenario above.
- [ ] DW-1.2: dirty test: a corrupt manifest makes `classifyAssets` throw and nothing is classified.
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/assets-gc.test.js`

### Phase 2: route and report
**Skills:** code-foundations:cc-defensive-programming
**Model:** sonnet
**Gate:** Standard
**Depends on:** Phase 1; build after P4d (same route file)
**File scope:** virtual-lab: backend/assets-gc.js, backend/routes/storage-admin.js, backend/test/unit/assets-gc-delete.test.js
**AC:** MS-3 (to be assigned): `GET /api/admin/storage` shows an `assets` section and `POST .../gc` removes orphan objects, reporting `deletedAssets`, not in dry run.
**Risk:** risk
**Rollback:** point of no return for a deleted object; mitigation: only objects no manifest names and older than `GC_MIN_AGE_MS`, and re-running `import:assets` recreates them from the release.

**Goal:** the operator can reclaim space.
**Scope:** IN: `deleteOrphans(root, orphans)` unlinks only `objects/<2 hex>/<name>` paths re-validated against a regex `^[0-9a-f]{2}/[0-9a-f]{64}\.[A-Za-z0-9]{1,10}$` and checked to stay under `root`; storage-admin `describe`-shaped `assets` section; the GC audit entry gets the counts; an `AssetGcUnsafe` makes the assets part answer `{error}` while archives and previews still work. OUT: UI, removing empty shard dirs.
**Edge cases:** dry run deletes nothing; concurrent import (new object younger than min age) is protected; non-matching file name in `objects/` is never deleted.
**Done when:**
- [ ] DW-2.1: delete test in a temp store removes only the orphan.
- [ ] DW-2.2: dirty tests: `deleteOrphans` with `../x` and a 63-hex name deletes nothing and throws.
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/assets-gc-delete.test.js`

## Test Coverage
All branches of the new module.

## Test Plan
Unit with temp dirs; both files fail on base.

## Notes
Serial files: `backend/routes/storage-admin.js` (P4d edits it first). No migration.
