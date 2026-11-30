# Research: R8 — streaming end to end

**One line:** most of R8 already exists; what is missing is garbage collection and a safe republish for the streamed store, and the "where objects live" question is already answered by the code.
**Date:** 2026-11-30 (Claude pass). **Status:** confirmed. **Base read:** virtual-lab `ms/2` `9ded4f5`, ScenarioCreator `4eaaf2c`.

## Facts (the row's claims, re-verified)
1. "Manifests from SC": already done. ScenarioCreator `npm run manifest:all -- --tests` writes `<name>.scenario.json` plus a shared `objects/` store; verifiers `manifest:verify`, `-fetch`, `-render` exist and run in its CI (`ScenarioCreator/CLAUDE.md` streaming section; `ReleaseScenarios/solar-system-scenario.scenario.json`). PLAN.md §4.1 is stale.
2. "Where hashed objects live": already decided by the code. Shared content-addressed `virtual_lab_assets:/srv/assets/objects/<2 chars>/<sha256>.<ext>`, manifest at `/srv/assets/<id>.json`, served by nginx `/a/` (`nginx.conf` locations `^~ /a/objects/` immutable, `^~ /a/` no-cache; `virtual-lab/CLAUDE.md` Streaming delivery). PLAN.md §4.4 ("directory beside the archive or CAS") is answered: CAS, shared between scenarios. Stage 3 object store stays deferred.
3. Platform wiring exists: `backend/scripts/import-release-assets.mjs` stages, validates manifests (`player-formats.js`), copies, registers `manifest_url` via `PUT /api/catalog/:id`; catalog exposes `manifestUrl`; viewer streams only with `?stream=1` (`viewer.component.ts:335`).
4. G2 is closed (`ENGINE-GAPS.md`): streamed 96.8 MB equals ZIP 96.8 MB, textures 20/20, first frame 41.1 s vs 40.6 s. So there is no longer a VRAM reason to keep streaming opt-in, but also no measured win on the tested hardware: default stays ZIP (D3).
5. Gaps: no GC for `/srv/assets` (`storage-admin.js` reports archives and previews only, `classifyBoth`); the import script writes the manifest with `writeFile` into staging (line ~256) and copies afterwards, so ordering and atomicity on the volume are unverified; a manifest is named for the scenario and mutable, with no history (unlike `scenario_versions`); no check that a catalog `manifest_url` file exists.

## Decisions
- **D1 Objects stay content-addressed and shared.** Rejected: a directory per scenario beside its archive (no dedup between scenarios).
- **D2 Reference accounting is the manifests themselves**, no `scenario_assets` table (keeps CLAUDE.md's stance): an object is referenced when any `/srv/assets/*.json` lists its path. Rejected: a table now (duplicates the manifest, no reader but GC).
- **D3 Viewer policy unchanged** (`?stream=1`); revisit only with a measured win. Owner may flip it later; not planned.
- **D4 Republish order:** objects first, then the manifest by temp-write and `rename`; verify before assuming (R8b Phase 1 reads the script first and only changes what is wrong).
- **D5 Streaming is not in the P2 offline scope** (many small files).

## Still open
- Whether to expose the manifest in the admin "Файл" tab (UI), and an authenticated upload route for manifests instead of the CLI: both later, no reader today.
