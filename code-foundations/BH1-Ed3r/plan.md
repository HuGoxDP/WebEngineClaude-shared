# BH1-Ed3r plan: close the Play-seal gaps the review found

**Status:** ready. **Date:** 2026-12-04. **Size:** S. **Risk:** risk (data loss). **AC:** AC-33 (same AC as BH1-Ed3).
**Source:** Claude review of the BH1-Ed3 merge `71fccc7` (2026-12-04). Existing tests and `app/e2e/run.mjs` are not edited.

## Phase 1 — Remaining Play paths
**File scope:** WebEngineTSEditor: app/src/app/services/commands.service.ts, app/src/app/services/history.service.ts
**Risk:** risk
Steps:
- `openSceneFile()` (Ctrl+O / File > Open Scene / toolbar Open): call `this._stopPlay()` first, like `openProjectEntry`.
- `openProjectEntry()`: move `_stopPlay()` after the `entry.kind !== 'scene'` early return, so double-clicking an image or model during Play does not end Play.
- `_checkDisk()` (runs on window focus): return early while `PlayModeService.isPlaying()`; the check runs again on the next focus after Stop.
- `HistoryService.record()` and `pushSnapshot()`: while Play is on, run the action without recording (record) or drop the snapshot (pushSnapshot), so no history entry holds the simulated world. Inject `PlayModeService`; avoid an import cycle (if one appears, have PlayModeService set a static flag on HistoryService instead).
**Done when:** `cd app && npx tsc -p tsconfig.json` clean.
- [ ] DW-1.1 Open Scene during Play stops Play, then opens the scene into the edit world
- [ ] DW-1.2 a scene changed on disk during Play is not reloaded until after Stop
- [ ] DW-1.3 inspector/gizmo/hierarchy edits during Play leave no undo entry

## Phase 2 — Disabled controls
**File scope:** WebEngineTSEditor: app/src/app/shell/toolbar.component.ts, app/src/app/panels/hierarchy/hierarchy.component.ts
**Risk:** normal
Steps: the toolbar Save button gets `[disabled]` bound to `isPlaying()` like Undo/Redo; the hierarchy context menu marks Cut, Paste, Duplicate and Delete disabled while Play is on (the same mechanism the menu already uses for disabled items).
**Done when:** tsc clean.
- [ ] DW-2.1 toolbar Save disabled in Play
- [ ] DW-2.2 hierarchy context menu items disabled in Play

## Phase 3 — Check script and gate
**File scope:** WebEngineTSEditor: app/e2e/checks/BH1Ed3c.mjs (new)
New check in the style of `app/e2e/checks/BH1Ed3a.mjs` against a production build (`MSYS_NO_PATHCONV=1 npx ng build --base-href /editor/`, served on a free port, not 8044): during Play — Close Project **without** pressing Stop first and verify the reopened project shows its own scene (not the pre-Play snapshot); Open Scene stops Play; toolbar Save and the context-menu items are disabled; Undo after Stop does not restore a Play-time state. Keep the header comment to one or two lines.
**Done when:** the new check, `BH1Ed3a.mjs`, `BH1Ed3b.mjs` and `app/e2e/run.mjs` pass on the build; `bash .workers/gate.sh <worktree> --full` PASS.
