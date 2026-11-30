# Plan: P4b — serve extra engines and their players (nginx, compose)

**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** medium
**Review cadence:** 1
**Check-ins:** quiet
**Size:** M, ~150 changed lines
**Base:** virtual-lab `ms/2` `9ded4f5`

## Context
Second of P4. Research `code-foundations/P4a/research.md` (facts 4, 5; D2, D4). Serving headers and a new volume are the risk here.

## Constraints
Tests: new `node --test` file reading `nginx/nginx.conf` as text (pattern of `backend/test/unit/csp-conf.test.js`). Docker is often off, so no stack run is required. No existing test file edited. HO1i edits `install.ps1` and `docs/self-host.md` only; this plan touches neither.

## Chosen Approach
`virtual_lab_engines` volume: rw in backend, ro in frontend, mounted at `/srv/engines`. In nginx: `/engine/` tries the image first, then falls back to the volume; `/player/<version>/player.html|js` served from the volume with the engine's player headers.

## Rejected Approaches
Copying the image's engine into the volume at start (unneeded, rw frontend); one wildcard `^~ /engine/` alias to the volume only (would drop the image's default engine).

## Implementation Phases

### Phase 1: nginx locations and volume
**Skills:** none -- config work, no matching skill
**Model:** sonnet
**Gate:** Standard
**Depends on:** none
**File scope:** virtual-lab: nginx/nginx.conf, docker-compose.yml, docker-compose.scratch.yml, docker-compose.selfcheck.yml, docker-compose.restore.yml, backend/test/unit/engine-nginx.test.js
**AC:** MS-3 (to be assigned): `/engine/<v>/…` falls back to the engines volume and `/player/<v>/player.html` carries the sandbox CSP without `allow-same-origin`.
**Risk:** risk
**Security-sensitive:** yes

**Goal:** the files P4a imports become reachable with the right headers.
**Scope:**
- IN: in `location ^~ /engine/` add `try_files $uri @engines;` after the existing headers, and a named location `@engines` with `root /srv/engines;`, `rewrite ^/engine/(.*)$ /$1 break;` and the same headers as `/engine/` (ACAO `*`, immutable, nosniff, Referrer-Policy, X-Frame-Options, `include /etc/nginx/csp.conf;`). Inside `location ^~ /player/` (keep `return 404` as the default) add a nested `location ~ ^/player/(?<ever>[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.]+)?)/(?<pfile>player\.(html|js))$` with `root /srv/engines;`, `rewrite ^ /$ever/player/$pfile break;` and headers copied from the engine snippet: for html the CSP `default-src 'none'; script-src $scheme://$http_host blob: 'unsafe-eval'; connect-src $scheme://$http_host blob:; img-src blob:; frame-ancestors 'self'; sandbox allow-scripts allow-pointer-lock`, ACAO `*`, nosniff, `Referrer-Policy no-referrer`, `Cache-Control no-cache`; for js ACAO, nosniff, no-cache (two nested regex locations, one per file type). Compose: volume `virtual_lab_engines` in `docker-compose.yml` (backend `- virtual_lab_engines:/srv/engines`, frontend `- virtual_lab_engines:/srv/engines:ro`); the same volume name mapped to `scratch_virtual_lab_engines` / the selfcheck and restore naming in the three overlays, following exactly how `virtual_lab_previews` is handled in each.
- OUT: P4a code, the backend API.
**Edge cases:** a version like `0.2.0/../../x` cannot match the regex; a missing engine answers 404 (never the SPA shell); the image default `/engine/<default>/…` still wins because `try_files` checks the image first.
**Done when:**
- [ ] DW-1.1: test asserts `@engines` has `root /srv/engines`, `include /etc/nginx/csp.conf`, `immutable`, ACAO `*`.
- [ ] DW-1.2: test asserts the player regex location contains `sandbox allow-scripts allow-pointer-lock` and does NOT contain `allow-same-origin` or `X-Frame-Options`; the `/player/` default still has `return 404`.
- [ ] DW-1.3: dirty test: the regex rejects `0.2.0/..`, `../0.2.0`, `0.2` and `0.2.0/x/player.html`.
- [ ] DW-1.4: every compose file that declares `virtual_lab_previews` also declares `virtual_lab_engines`.
**Done when (command):** `cd virtual-lab/backend && node --test test/unit/engine-nginx.test.js`

## Test Coverage
Text assertions on the config; the real header check is the optional e2e (below).

## Test Plan
Unit as above. Optional, only when Docker is on: after P4a import, `curl -I /player/<v>/player.html` shows the CSP (manual note in the final report; no new e2e file required).

## Notes
Serial files: `nginx/nginx.conf` and compose files, no in-flight row. Predecessor: none for code, P4a for real use. Successor P4c.
