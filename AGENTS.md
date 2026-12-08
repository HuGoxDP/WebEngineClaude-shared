# AGENTS.md: working on WebEngineTS scenarios

For any AI assistant (Claude, GPT/Codex, Gemini, opencode). Vendor-neutral; no tool-specific syntax.
WebEngineTS is a Unity-like 3D engine in TypeScript. Scenario code imports only from `"WebEngineTS"`.

## Rule one: do not guess the API from Unity

The names look like Unity's but are not the same (`go.getComponent(Camera)`, `Transform.rotate(Vector3)`,
`EngineObject.Instantiate`, no `Random`, no `OnCollisionEnter`). Look it up first.

Docs ship in the engine package under `docs/ai/` (in the engine repo: `WebEngineTS/docs/ai/`, built by
`npm run docs:ai`; also inside the packed tarball at `node_modules/WebEngineTS/docs/ai/`):

| File | Use it for |
|---|---|
| `llms.txt` | Map: what exists, exports grouped by area |
| `llms-full.txt` | Every public export: signature plus one-line doc. Members read `Class.member`. `(undocumented)` marks a missing doc comment |
| `api.json` | Same API as TypeDoc JSON, for tools (the `api_lookup` tool reads it) |
| `unity-map.md` | Unity API to WebEngineTS equivalent, or "missing" |
| `scenario-guide.md` | Folder layout, build rules, one minimal runnable scenario, host-side Debug and RuntimeBridge |
| `example-scenario/` | That scenario as files |

Read `scenario-guide.md` before writing a scenario and `unity-map.md` before using any Unity name.
Search `llms-full.txt` for a method before calling it.

## Hard rules

- Never import `three` or expose Three.js types. The engine hides it.
- Data flows one way: engine, then tarball or standalone bundle, then consumers. The engine imports from no consumer.
- A scenario never embeds benchmark or diagnostics harnesses, and never opens `Debug.capture` or `RuntimeBridge`; those are host-only.
- If the engine cannot do something, do not work around it silently: add a row to `.claude-shared/ENGINE-GAPS.md` and write the full entry in your repo's own gap list. Re-check the current build first; the list ages quickly.
- An engine change reaches consumers only through `npm run release:local` in `WebEngineTS/`.
- Comments in code are few and short; code, identifiers and comments are English.

## Observing a running scenario (hosts)

Both facilities are closed unless the host opens them before scenario scripts run.

- `Debug.capture.allowHost()` then `Debug.capture.start(capacity)`: ring buffer of console output and uncaught errors; `Debug.capture.read(sinceSeq)` returns `{ entries, nextSeq, dropped }`.
- `RuntimeBridge.enable()` publishes `globalThis.__webengine_bridge__` (v1, read-only): `tree`, `get(path)`, `logs`, `capture`, `memory`, `types`, `build`. Every call returns `{ ok, value }` or `{ ok: false, code, message }`; objects are addressed by hierarchy path (`Root/Child[2]`). `RuntimeBridge.lockHost()` freezes the lock.

Details and an example: `scenario-guide.md`, section "Seeing what ran".

## Agent tools: WebEngineTS-Agent

A separate repo (`WebEngineTS-Agent/` in the workspace) builds and runs a scenario headlessly and lets an
assistant read what happened. Read-only by default; it can drive or change a scenario only with the `control` / `mutate` groups below. Full reference:
`WebEngineTS-Agent/docs/tools.md`.

- `webengine-mcp`: stdio MCP server, id `webengine`, registered by the workspace `.mcp.json`
  (`node WebEngineTS-Agent/bin/webengine-mcp.mjs`; `clone-all.*` writes the file). Tools: `scenario_build`,
  `scenario_open`, `scenario_run`, `scene_tree`, `inspect`, `logs`, `screenshot`, `memory`, `wait_frames`,
  `query`, `api_lookup`, `session_close`.
- `wetools <tool> '<json>'`: the same tools as a CLI for agents without MCP. Each call is its own process, so
  use `wetools batch` (JSON lines on stdin) to keep one session across calls.
- Reports are compact by default (error stacks only, tree 2 levels); `detail:"full"` / `--full` for all of it.
  `format:"text"` on `scene_tree`/`query` is ~4x smaller; `file` on `scene_tree`/`query`/`logs`/`scenario_run`
  writes a big output inside an allowed root.
- `query` finds objects by name/components/active; the `nN` refs it returns work in `inspect` and `scene_tree`
  (`inspect` of a ref adds world pose, parent, activeInHierarchy). `inspect {id:"@scenario"}` shows the
  scenario's own fields, `_private` included.
- Errors carry `source: {file, line, col}` (`scripts/<File>.ts:<line>`; folder sources are packed with source
  maps); a failed build returns `diagnostics` (file, line, col, TS code). A hung scenario is detected in 15 s
  (`session-lost`); timeouts say phase, `framesRun`, reason, hint. `wetools` exits 1 on a failed scenario;
  `batch` stops at the first failure (`--keep-going`).
- `api_lookup` lists inherited members once, signatures, and `knownIssue` from `docs/ai/known-issues.json`.
- Tool groups, chosen with `--caps` / `WETOOLS_CAPS`: `core` (always, plus `visible`), `control` (`pause`,
  `resume`, `step`, `input`, `click`: drive the scenario, then inspect), `test` (`scenario_test`: runs the
  scenario's `tests/*.ts`, packed with `build-package --with-tests`), `profile` (`profile`), `mutate` (`mutate`:
  set/call/add/remove component; the engine accepts writes only with this cap). `screenshot` takes
  camera/object/size; `wait_frames` takes pause/timeScale.
- P3 additions (2026-12-08): `core` gets `batch` (up to 25 calls in one), `visible {why}` (says why an object
  is not seen), cursor paging on `query`/`visible`, and `file` output on profile/memory/visible/screenshot;
  `control` gets `seed`, `record`, `replay`, `replay_to_test`, `capture_frames`; `test` gets `scenario_lint`
  (static and live rules, baseline), `screenshot_compare` (goldens in `<scenario>/tests/__golden__/`) and
  `scenario_test {include, names}`; `profile` gets `perf_check` (`tests/perf.baseline.json`). A bad argument,
  enum value or key name returns a did-you-mean `bad-input`. `wetools doctor` checks the setup (engine bundle,
  browser, Playwright). Order of use: `docs/tools.md`, "P3 workflow".
- P4 additions (2026-12-08): `test` gets `explore` (bug hunter: seeded random keys/clicks/pointer; finds
  exceptions, NaN or runaway transforms, live-lint errors, optional frame spikes; saves a replay with `expect`
  per finding; `wetools` exits 1 when there are findings); `replay` answers `reproduced`. `core` gets
  `report_gap` (writes a draft gap entry, never edits ENGINE-GAPS). `visible {why}` is complete on
  render-state engines (renderer-disabled, layer-culled, transparent; no `unchecked`).
- P5 additions (2026-12-08): resources `webengine://schema/scenario-meta` and `webengine://schema/scene` (JSON
  Schemas) and the `scenario_lint` rule `scene-schema`; `query {where, select}`; `inspect {nonDefault}` (marks
  `defaultsUnknown` on older engines); `mutate` keeps a journal and `mutate_undo` reverts it (mutate group);
  `scene_diff {since?, mark?}` and `raycast` (core; screen point or world ray, collider and mesh hits by distance);
  prompts `role-author`, `role-tester`, `role-bug-hunter`. Needs the engine release with bridge `raycast`/`defaults`.
- MCP resources `webengine://docs/{scenario-guide,llms,unity-map,known-issues,tools}`, tool `get_guide`, and prompts
  `write-scenario`, `debug-invisible`, `frame-spike`, `leak-after-reload`, `write-test`, `play-test`. Without Edge the browser falls back to Playwright's bundled Chromium
  (`WETOOLS_BROWSER_CHANNEL=none` forces it).
- opencode (the swarm): registered globally as `webengine`; tools are called as `tools.webengine.<tool>(args)`.
- `scenario-run <folder|zip|url> [--frames N] [--shots 0,119] [--json r.json]`: one-shot run, report with
  `status`, logs, errors, scene tree, memory, screenshots. Exit 0 clean, 1 scenario error or timeout, 2 tool failure.

The loop: edit scenario files with your own file tools, `scenario_build`, `scenario_open`, `wait_frames`, then
`scene_tree` / `inspect` / `logs` / `screenshot`. A scenario is clean when `status` is `ok`.

Setup: `npm run release:local` in `WebEngineTS/` (delivers the engine bundle), Edge or
`WETOOLS_BROWSER_PATH`, Playwright borrowed from `virtual-lab/e2e` (`npm ci` there). Env knobs:
`WETOOLS_SCENARIO_CREATOR` (packer for scenario folders), `WETOOLS_BROWSER_PATH`, `WETOOLS_API_JSON`
(default `WebEngineTS/docs/ai/api.json`), `WETOOLS_ROOTS` (allowed `src` roots), `WETOOLS_BROWSER=0` (tests only).
`src` must be inside an allowed root or an http(s) URL; a URL may reach localhost and internal hosts, so run it
only on a machine where that is acceptable.
