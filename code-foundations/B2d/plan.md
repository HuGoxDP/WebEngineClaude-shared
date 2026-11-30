# Plan: B2d — Hierarchy view state: collapsed, hidden, locked; kept through undo, Play and reopen
**Created:** 2026-11-30
**Status:** draft (not reviewed; workers do not build it)
**Complexity:** medium
**Review cadence:** 1
**Check-ins:** quiet
**Size:** M (≈ 280 lines + tests). **Base:** `origin/ms/2` `14e00ec`. Read first: `code-foundations/B2/research.md` facts 8, 13, 14 and D3–D6;
constraints in `code-foundations/B2/plan.md`.
---
## Context
**Problem:** every undo, Stop and script save replaces all GameObjects, so state held by object or instance id is lost.
**Success:** the three flags follow the objects through each rebuild and live in `.editor/hierarchy.json`. No UI here (B2f, B2i, B2j).
## Constraints
- The scene file, the undo stack and the "unsaved" mark never see the flags. Nothing is written on load or on close.
## Chosen Approach
**Live sets + key memory with two `SceneService` hooks** -- covers every rebuild path at once. **Fallback:** flags reset on a rebuild.
## Rejected Approaches
- **An Angular effect on `scene.revision`:** it runs after the old objects are gone, too late to take their keys.

---
## Implementation Phases

### Phase 1: `view-state.ts` (pure)
**Skills:** code-foundations:cc-defensive-programming, code-foundations:cc-routine-and-class-design
**Model:** sonnet
**Gate:** Standard
**Depends on:** none
**File scope:** WebEngineTSEditor: app/src/app/hierarchy/view-state.ts, app/e2e/lib/hierarchy-view-state.test.mjs
**AC:** MS-3 (to be assigned): a damaged hierarchy state file reads as empty and a newer one is recognised as foreign
**Risk:** risk

**Goal:** keys, the memory, and the file format.

**Produces:**
```ts
export type ViewFlag = 'collapsed' | 'hidden' | 'locked';
export const VIEW_FLAGS: readonly ViewFlag[];
export type SceneFlags = Record<ViewFlag, string[]>;
export interface HierarchyFile { version: 1; scenes: Record<string, SceneFlags>; }
export type ReadResult = { kind: 'ok'; file: HierarchyFile } | { kind: 'foreign' };   // foreign: another version, never overwrite
export function keysOf<T>(roots: readonly T[], name: (n: T) => string, children: (n: T) => readonly T[]): Map<T, string>;
export function readHierarchyFile(text: string | null): ReadResult;
export function writeHierarchyFile(file: HierarchyFile): string;
export class ViewMemory {
    capture(live: ReadonlyMap<string, ReadonlySet<ViewFlag>>): void;
    flagsOf(key: string): ReadonlySet<ViewFlag>;
    load(flags: SceneFlags): void;
    clear(): void;
}
```

**Scope:**
- IN `keysOf`: key = parent key + `/` + segment (a root: the segment alone). Segment = the name with `%`, `/`, `#` written as `%25`, `%2F`, `%23`, plus
  `#n` for the n-th (n ≥ 1) later sibling of the same name.
- IN `capture`: for **every** live key set its flags, or delete the entry when it has none. Keys not in `live` stay: an object that was deleted and
  comes back by undo gets its flags again.
- IN `readHierarchyFile`: null, empty, not JSON, or not a plain object → `ok` with an empty file. A `version` that is not 1 → `foreign`. Per scene each
  list keeps only strings, de-duplicated, at most 10000; unknown members dropped; `scenes` is built with `Object.create(null)`.
- IN `writeHierarchyFile`: two-space JSON, final newline, scenes sorted, scenes with three empty lists left out, lists sorted.
- OUT: file access, engine, Angular.

**Edge cases:** same names; a name `A/B` beside A > B; a name `A#1` beside two objects A; empty name; emoji; a lone surrogate (no throw); deep tree.

**Done when:**
- [ ] DW-1.1: keys are unique in every edge-case tree, and equal on a second call.
- [ ] DW-1.2: memory: capture, remove the object, capture → `flagsOf` still answers. Rename the flagged object, put an unflagged one under the old
  name, capture → the old key has no flags.
- [ ] DW-1.3: write → read is the identity; a second write gives equal bytes.
- [ ] DW-1.4 (dirty): `{`, `[]`, `null`, `{"version":2}`, `{"version":1,"scenes":5}`, lists with numbers, 10001 entries, a scene named `__proto__`:
  as stated above, nothing throws.

**Done when (command):** `cd app && node --test e2e/lib/hierarchy-view-state.test.mjs && npx tsc --noEmit -p tsconfig.app.json`

### Phase 2: the service, the hooks, the call sites
**Skills:** code-foundations:aposd-designing-deep-modules, code-foundations:cc-defensive-programming
**Model:** sonnet
**Gate:** Standard
**Depends on:** Phase 1
**File scope:** WebEngineTSEditor: app/src/app/services/hierarchy-state.service.ts, app/src/app/services/scene.service.ts, app/src/app/services/commands.service.ts
**AC:** MS-3 (to be assigned): opening, saving and undoing never create `.editor/hierarchy.json` by themselves
**Risk:** risk

**Goal:** one service that answers "is this object collapsed, hidden, locked".

**Produces:**
```ts
@Injectable({ providedIn: 'root' }) export class HierarchyStateService {   // injects SceneService and ProjectService only
    readonly revision: Signal<number>;
    isCollapsed(go: GameObject): boolean; setCollapsed(go: GameObject, on: boolean, recursive?: boolean): void;
    expandTo(go: GameObject): void;                                         // its ancestors, not itself
    isHidden(go: GameObject): boolean; isHiddenInScene(go: GameObject): boolean; setHidden(go: GameObject, on: boolean): void;
    isLocked(go: GameObject): boolean; isLockedInScene(go: GameObject): boolean; setLocked(go: GameObject, on: boolean): void;
    sceneOpened(path: string | null): Promise<void>; savedAs(path: string): void;
}   // …InScene: the object or one of its ancestors
// SceneService gains: public readonly beforeClear = new Set<() => void>(); public readonly afterLoad = new Set<() => void>();
```

**Scope:**
- IN hooks: `SceneService.clear()` runs every `beforeClear` callback first (each in try/catch with `console.error`), then destroys. `loadFromJSON` runs
  `afterLoad` after the deserialize and before `_refresh()`. The service registers both in its constructor. Before: `keysOf` the live roots, then
  `memory.capture`; an empty tree captures nothing. After: keys again, the three sets refilled from the memory, `revision` bumped.
- IN `sceneOpened(path)`: sets and memory cleared, `revision` bumped; with a path it reads `.editor/hierarchy.json` (not there → empty), keeps the parsed
  file, loads that scene's flags into the memory and adds them to the sets. A token drops the answer when a later `sceneOpened` came first.
  A flag set while the file was being read is kept.
- IN call sites in `commands.service.ts`, one line each: end of `_resetScene` (`void this._hier.sceneOpened(null)`); `_loadDefaultScene` and
  `openProjectEntry` after `noteLoaded` (`await this._hier.sceneOpened(path)`); `openSceneFile` after `scenePath.set(null)`
  (`await this._hier.sceneOpened(null)`); `_writeScene` after `noteSaved` (`this._hier.savedAs(path)`). `_checkDisk`, `_offerRecovery`, undo, Play and
  script reload are **not** touched: the hooks carry them.
- IN writing: only from a setter that changed something, and from `savedAs` when the path differs from the known one and any flag is set. One write in
  flight (`project.write('.editor/hierarchy.json', text, false)`); a change meanwhile marks a second write, which runs only while `projectId()` is
  still the same. No path, `foreign` or no open project → no write (`foreign`: one `console.warn` per project). A failed write → `console.warn`, state kept.
- OUT: UI.

**Edge cases:** Stop (`clear()` then `loadFromJSON`: the second capture sees an empty tree); project switch during a write; `sceneOpened` overtaken;
the deserialize throws (`afterLoad` not run, the next load heals it); a destroyed object in a set (pruned with `exists()` when the file is built).

**Done when:**
- [ ] DW-2.1: the five call sites and the two hooks exist; `scene.service.ts` does not import the state service.
- [ ] DW-2.2: the existing checks C4r7, C4r9, C4r15 and C4r18 stay green.

**Done when (command):** `cd app && npx tsc --noEmit -p tsconfig.app.json && npx ng build --base-href /editor/`

### Phase 3: check
**Skills:** none -- one browser check file
**Model:** sonnet
**Gate:** Standard
**Depends on:** Phase 2
**File scope:** WebEngineTSEditor: app/e2e/checks/B2d.mjs
**AC:** MS-3 (to be assigned): a damaged or newer `.editor/hierarchy.json` never blocks opening a project, and a newer one is never overwritten
**Risk:** normal

**Goal:** the file is harmless, and the service reads it.

**Done when:**
- [ ] DW-3.1: open, Alt+Shift+N, Ctrl+S, Ctrl+Z, Play, Stop, Ctrl+S, close → `readDisk(page, folder, ".editor/hierarchy.json")` is null.
- [ ] DW-3.2 (dirty): seeded with `{` the project opens with no page error; seeded with `{"version":2}` it opens and the bytes are unchanged after a
  save and a close.
- [ ] DW-3.3 (fails on base): with the file seeded and `FileSystemFileHandle.prototype.getFile` wrapped, opening the project reads it exactly once.

**Done when (command):** `cd app && ONLY=B2d npm run e2e:checks -- http://localhost:4200/`

---
## Test Coverage
**Level:** 100% of `view-state.ts`; the service through the checks of B2d, B2f, B2i and B2j.
## Test Plan
- [ ] DW-1.x (node), DW-3.x (browser). Integration: B2f proves undo, Stop and reopen. Manual: none.
## Assumptions
| Assumption | Confidence | Verify Before Phase | Fallback If Wrong |
|---|---|---|---|
| Undo, Stop, script rebuild and reload all pass through `SceneService` | certain (read) | 2 | -- |
## Decision Log
| Decision | Alternatives Considered | Rationale | Phase |
|---|---|---|---|
| A foreign version is never written | migrate down | never destroy a newer editor's data | 1 |
---
## Notes
- `commands.service.ts`: B2e comes after this row; C4r9a edits it too. `scene.service.ts`: C4r10. Neighbouring lines, rebase.
