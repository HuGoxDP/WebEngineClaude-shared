# Plan: P4a — engine store, resolver and import script (virtual-lab backend)

**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** medium
**Review cadence:** 2
**Check-ins:** quiet
**Size:** M, ~280 changed lines
**Base:** virtual-lab `ms/2` `9ded4f5`

## Context
First of P4a-P4d (P4e blocked). Research: `code-foundations/P4a/research.md`. The backend must know which extra engines exist, pick one for a built-for version, and an operator must be able to add one safely.

## Constraints
New test files only, `node --test` in `backend/test/unit/`. Ukrainian user-facing messages, comments in English. No new npm dependency (system `tar` via `execFile`). Windows dev machine.

## Chosen Approach
Pure module `backend/engines.js` plus `backend/scripts/import-engine.mjs`; no DB change (D1).

## Rejected Approaches
Stored pin column; generic tar extraction; npm aliases (research D1, D2, D6).

## Implementation Phases

### Phase 1: engines.js
**Skills:** code-foundations:aposd-designing-deep-modules
**Model:** sonnet
**Gate:** Standard
**Depends on:** none
**File scope:** virtual-lab: backend/engines.js, backend/test/unit/engines.test.js
**AC:** MS-3 (to be assigned): `resolveEngine('0.2.0', ['0.2.3','0.3.0'])` returns `'0.2.3'` and an unmatched version returns `null`.
**Risk:** normal

**Goal:** one deep module for version parsing, resolution and listing installed engines.
**Scope:** IN: `ENGINE_ROOT = process.env.ENGINE_ROOT || '/srv/engines'`; `parseVersion(s)` returns `{major,minor,patch}` or `null` unless it matches `^(\d+)\.(\d+)\.(\d+)(-[0-9A-Za-z.]+)?$` and is at most 100 chars; `isValidVersion(s)`; `resolveEngine(builtFor, installed)` per D3 (null or garbage gives `null`); `listInstalled(root = ENGINE_ROOT)` returns sorted versions of subdirectories that pass `isValidVersion` and contain `WebEngineTS.standalone.js` and `player/player.html` (missing root gives `[]`); `engineUrls(version)` returns `{engineUrl: '/engine/<v>/WebEngineTS.standalone.js', playerUrl: '/player/<v>/player.html'}`. OUT: HTTP, DB.
**Edge cases:** `0.1.0-local.1786479071411` resolves by `0.1.0`; `../x`, `1.2`, empty and a 101-char string are invalid; a directory without the bundle is not listed.
**Produces:** exports `parseVersion, isValidVersion, resolveEngine, listInstalled, engineUrls, ENGINE_ROOT`.
**Done when:**
- [ ] DW-1.1: tests cover the examples above and fail on base (module missing).
- [ ] DW-1.2: dirty test: `listInstalled` on a temp dir holding a dir named `..x`, a plain file named `0.2.0` and one valid engine returns only the valid one.
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/engines.test.js`

### Phase 2: import-engine script
**Skills:** code-foundations:cc-defensive-programming
**Model:** sonnet
**Gate:** Standard
**Depends on:** Phase 1
**File scope:** virtual-lab: backend/scripts/import-engine.mjs, backend/package.json, backend/test/unit/import-engine.test.js
**AC:** MS-3 (to be assigned): importing an engine tarball puts exactly three files under `<root>/<version>/` and a tarball with a hostile member is refused.
**Risk:** risk
**Security-sensitive:** yes

**Goal:** `npm run import:engine -- --tgz <file> [--root <dir>]`.
**Scope:** IN: script `"import:engine": "node scripts/import-engine.mjs"` in `backend/package.json`; list members with `tar -tzf`; refuse any member that is absolute or contains `..`; require the members `package/package.json`, `package/dist/WebEngineTS.standalone.js`, `package/dist/player/player.html`, `package/dist/player/player.js`; extract only those four into a fresh `os.tmpdir()` dir; read `package.json` (`name === 'WebEngineTS'`, `version` valid per `isValidVersion`); refuse if `<root>/<version>` exists (message: remove it by hand); copy to `<root>/<version>/WebEngineTS.standalone.js` and `<root>/<version>/player/player.html|js` through a temp name and `rename`; print version and sha256 of the bundle; clean the temp dir in `finally`. Export `importEngine({tgz, root})`. OUT: network, deleting.
**Edge cases:** member `package/../evil`; wrong package name; version `../0.2.0`; second import of one version; tarball without the player.
**Done when:**
- [ ] DW-2.1: test builds a tiny tgz with the system `tar` (returns early when `tar` is missing) and checks the three files and the printed version.
- [ ] DW-2.2: dirty tests: hostile member, wrong name and duplicate import each throw and leave `<root>` unchanged.
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/import-engine.test.js`

## Test Coverage
All branches of both modules.

## Test Plan
Unit only, no Docker. Both test files fail on base because the modules do not exist.

## Notes
Serial files: `backend/package.json` (no known in-flight row). Predecessor of P4b, P4c, P4d. Usage after P4b: `docker compose exec backend npm run import:engine -- --tgz /tmp/WebEngineTS-0.2.0.tgz`.
