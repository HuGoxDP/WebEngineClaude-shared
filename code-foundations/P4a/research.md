# Research: P4 — per-scenario engine pinning

**One line:** serve several engine versions side by side and let each scenario run on the engine it was built for, with no migration and no version literal in new code.
**Date:** 2026-11-30 (Claude pass). **Status:** confirmed. **Base read:** virtual-lab `ms/2` `9ded4f5`.

## Facts
1. One engine only: the image installs one tarball (`frontend/package.json:39`), `angular.json:32` publishes it under `/engine/0.2.0`, `player-config.ts:17` names it in `ENGINE_URL`. The player is one fixed `PLAYER_URL=/player/player.html` (`player-config.ts:12`).
2. The player loads the engine at run time: `PlayerHost` sends `engineUrl` in the `load` message (`WebEngineTS/src/player/protocol.ts:106`), `PlayerRuntime.ts:192` does `import(engineUrl)`. So a frame can run any engine bundle the server serves; `playerUrl` and `engineUrl` are both per-host options (`playerHostOptions`).
3. The backend already stores `scenarios.manifest_engine_version` (migration 004) and `scenario_versions.engine_version` (010), shown in admin (`scenario-rows.js:34`, `versions.js` VERSION_SELECT). Upload fills them from `manifest.engineVersion` (`routes/archives.js:258`). Local builds write stamps like `0.1.0-local.<ms>`; ScenarioCreator writes the installed engine's version (`build-package.mjs:373`).
4. nginx: `location ^~ /engine/` serves the image's `html/engine/<v>/` immutable with `ACAO: *` and the CSP include. `location ^~ /player/ { return 404 }` blocks everything under `/player/` except the two exact player locations from the engine snippet (`player.nginx.conf`: CSP with `sandbox allow-scripts allow-pointer-lock`, never `allow-same-origin`). A `^~` prefix stops regex matching, so a per-version player needs a nested location inside it.
5. Volumes are declared in `docker-compose.yml` and renamed in `docker-compose.scratch.yml`, `.selfcheck.yml`, `.restore.yml`. A new volume must be added to all four or the overlays break.
6. GC pattern to copy: `routes/storage-admin.js` `referencedArchives()` + `classifyObjects(minAge)`; dry-run and audit already exist.
7. The literal problem (`A10b/research.md` fact 6): `player-config.spec.ts:29` demands `ENGINE_URL` carry the installed version while `viewer-lifecycle.spec.ts:136` demands the literal; both are guarded, so `ENGINE_URL` cannot be bumped without owner decision #31.
8. The tarball ships `dist/WebEngineTS.standalone.js` and `dist/player/{player.html,player.js,player.nginx.conf}` (`package.json` `files: dist`; `Dockerfile.frontend` copies the conf from there).
9. Draft previews: `versionPreview` in `routes/catalog-public.js:166-190` builds an item for one version row (`scenarioUrl`, `archiveBytes`); the engine of that version must be added there too.

## Decisions
- **D1 No migration.** The resolved engine is computed at read time from the `engine_version` columns plus the engines on disk. Rejected: a stored `engine_pin` column (stale after a re-upload; migrations are a risk area).
- **D2 Extra engines live in a new volume `virtual_lab_engines` (`/srv/engines/<version>/`), filled by `npm run import:engine`.** The image's own engine stays in the image. Rejected: tarballs as npm aliases (an image rebuild per old version) and a runtime download (network, no checksum).
- **D3 Resolution rule:** an installed extra engine with the same MAJOR.MINOR as the built-for version (suffix after `-` ignored), highest patch wins; none means `null`, and the viewer uses the image default. The backend never needs to know the default. Local stamps resolve by their `0.1.0` base.
- **D4 Per-version player** at `/player/<version>/player.html|js`, from the same tarball, because player and engine are one build. Rejected: one shared player for all engines (protocol drift hides until a scenario breaks).
- **D5 The catalog item gets `engine: { version, engineUrl, playerUrl } | null`.** The viewer uses it when present and falls back to `ENGINE_URL`/`PLAYER_URL`. Guarded specs keep passing because their fixtures carry no `engine`.
- **D6 Import takes one `.tgz`, extracts exactly four named members, validates the version from the tarball's own `package.json`, never trusts member paths.** Rejected: general `tar -x`.
- **D7 Removing the literal for good** (delete `ENGINE_URL`, serve the default from the server) edits guarded specs: sub-row P4e, "blocked: test guard", same owner decision as A10b #31. Until then every new test reads the version dynamically and no new code names a version.
- **D8 No manual pin override** (see D1); admin shows the resolved engine and a warning when none matches.

## Still open
- The Basis transcoder stays global (`/assets/basis/`), not per engine.
- A scenario built for a newer minor than the image engine and with none installed runs on the default; the admin warning says so, nothing blocks it.
