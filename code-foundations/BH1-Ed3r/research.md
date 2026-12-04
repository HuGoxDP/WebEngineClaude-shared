# BH1-Ed3r research
Source: Opus review of merge 71fccc7 (BH1-Ed3), 2026-12-04, editor at ms/3.
- commands.service.ts:676 `openSceneFile` never stops Play: a clean scene loads into the play world; Stop restores the old snapshot; Save then writes it to DEFAULT_SCENE.
- commands.service.ts:~855 `_checkDisk` runs on focus during Play: reloads into the play world and marks clean; Stop restores the stale snapshot still marked clean, so the next Save overwrites the outside change.
- history.service.ts:74/110 `record`/`pushSnapshot` record Play-time edits; after Stop, Undo loads the play world into the edit world, and Save writes it.
- toolbar.component.ts Save button and hierarchy.component.ts context menu stay enabled in Play (they do nothing, but AC-33 says disabled).
- commands.service.ts:688 `openProjectEntry` stops Play before checking the entry kind.
- e2e/checks/BH1Ed3b.mjs presses Stop before Close Project, so close/open stopping Play is untested.
Chosen: gate each path on PlayModeService.isPlaying() (the spec's single signal). Rejected: snapshot/restore of history across Play (bigger, not needed for AC-33).
