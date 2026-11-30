# Plan: P4c — the catalog names the engine; the viewer uses it

**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** medium
**Review cadence:** 2
**Check-ins:** quiet
**Size:** M, ~260 changed lines
**Base:** virtual-lab `ms/2` `9ded4f5`

## Context
Third of P4 (needs P4a; real playback needs P4b). Research `code-foundations/P4a/research.md` D3, D5, D7, fact 9.

## Constraints
Do not edit `player-config.spec.ts`, `viewer-lifecycle.spec.ts` or any e2e file. New code names no engine version. Frontend tests are new `*.spec.ts` files (vitest).

## Chosen Approach
The backend adds `engine` to catalog items; the frontend picks `{engineUrl, playerUrl}` from the item with a fallback to the existing constants.

## Rejected Approaches
Making the frontend resolve versions (it cannot see the volume); removing `ENGINE_URL` now (P4e, blocked).

## Implementation Phases

### Phase 1: backend API
**Skills:** code-foundations:cc-routine-and-class-design
**Model:** sonnet
**Gate:** Standard
**Depends on:** P4a Phase 1
**File scope:** virtual-lab: backend/routes/catalog-public.js, backend/routes/catalog-admin.js, backend/engines.js, backend/test/unit/engine-item.test.js
**AC:** MS-3 (to be assigned): `GET /api/catalog/:id` returns `engine: {version, engineUrl, playerUrl}` when an installed engine matches, else `engine: null`; admin rows carry `engineResolved` and `engineWarning`.
**Risk:** normal

**Goal:** expose the resolved engine without a migration.
**Scope:** IN: add to `engines.js` `engineForItem(builtFor, installed)` returning `null` or `{version, engineUrl, playerUrl}`; in `catalog-public.js` call `listInstalled()` once per request and set `item.engine` on list items, the by-id item and the draft `versionPreview` item (the version row's `engine_version`; for list/by-id the `manifest_engine_version` column, add it to `ITEM_COLUMNS` as `manifestEngineVersion` and delete the field before sending); in the admin row projection add `engineResolved` (version or null) and `engineWarning` (Ukrainian text `Рушій <built> не встановлено; сценарій піде на рушії платформи` only when `builtFor` is set and unresolved). OUT: front end.
**Edge cases:** no `manifest_engine_version` gives `engine: null` and no warning; unreadable engine root gives `[]`; the public item never exposes the server path.
**Done when:**
- [ ] DW-1.1: unit test of `engineForItem` with a temp engines dir (exact, same-minor, newer-minor, garbage, null).
- [ ] DW-1.2: dirty test: `manifestEngineVersion` never appears in the public JSON (test the projection function).
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/engine-item.test.js`

### Phase 2: viewer and test run
**Skills:** none -- Angular service wiring, no matching skill
**Model:** sonnet
**Gate:** Standard
**Depends on:** Phase 1
**File scope:** virtual-lab: frontend/src/app/player/player-engine.ts, frontend/src/app/player/player-engine.spec.ts, frontend/src/app/player/player-config.ts, frontend/src/app/models/scenario.model.ts, frontend/src/app/pages/viewer/viewer.component.ts
**AC:** MS-3 (to be assigned): a scenario with `engine` plays through that engine and player URL; one without plays through `ENGINE_URL` and `PLAYER_URL` exactly as before.
**Risk:** normal

**Goal:** the host options follow the scenario.
**Scope:** IN: `ScenarioCatalogItem.engine?: {version: string; engineUrl: string; playerUrl: string} | null`; new pure `playerEngineFor(item)` in `player-engine.ts` returning `{engineUrl, playerUrl}`, accepting the item's pair only when both are same-origin paths matching `^/engine/[0-9A-Za-z.\-]+/WebEngineTS\.standalone\.js$` and `^/player/[0-9A-Za-z.\-]+/player\.html$`, else the constants; `playerHostOptions(callbacks, engine?)` gets an optional second parameter (existing calls and specs unchanged); the viewer passes `playerEngineFor(scenario)`. The admin test run is left on the default engine (OUT, listed in P4d notes). OUT: editing existing specs.
**Edge cases:** an item with `engine` whose URLs fail the regex (hostile or garbled API) falls back to the defaults; restart reuses the same engine for that scenario.
**Done when:**
- [ ] DW-2.1: new spec: item with a valid pair returns it; item without returns the constants; `engineUrl: 'https://evil/x.js'` and `'/engine/../x'` fall back.
- [ ] DW-2.2: existing `player-config.spec.ts` and `viewer-lifecycle.spec.ts` still pass unmodified.
**Done when (command):** `cd virtual-lab/frontend && npx ng test --watch=false`

## Test Coverage
Both new test files fail on base (modules absent).

## Test Plan
Backend unit, frontend vitest; browser e2e optional later.

## Notes
Serial files: `viewer.component.ts` (no in-flight row), `catalog-public.js`. Successor P4d.
