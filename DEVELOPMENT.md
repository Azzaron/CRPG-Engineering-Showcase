# Development progress

Dated **6 December 2026**. Figures are the project's acceptance records. The headline matches [README.md](README.md): development from **21 October 2026**, **35 of 115** milestones accepted, **2,741** numbered checks, **184** GDScript files.

The 184 files were counted that day, excluding the installed editor plugin and the engine cache. Eighty-eight of them sit in the systems directory. The 2,741 checks are the full headless run recorded with the 6 December acceptance: 45 files, 0 failed, 44 suites, and a clean scene scan. Windowed inventory checks that day were 140, in a separate run. Headless inventory checks inside the full run were 66. The owner then passed seven functional play checks and four interface checks.

Earlier rows below are the totals at those acceptances. They are a chronology, not rival measurements of the 6 December build. Early closes often report files passed. From late November the records also report numbered checks. The three-room space in the October row is the functional test rig, built so these systems could be run.

```mermaid
flowchart LR
  oct["22-28 Oct 2026\nMovement, interaction,\nworld state, actors"]
  nov["1-28 Nov 2026\nLocomotion, items,\ninventory, equipment"]
  dec["1-6 Dec 2026\nStatuses, interface, loot,\npersistence: 2,741 checks"]
  oct --> nov --> dec
```

## Accepted behaviour

- Main menu, settings, rebindable keys, and more than one checkpoint, with damaged files skipped and an interrupted write recoverable.
- Camera-relative WASD, click-to-move, orbit and zoom, and WASD cancelling a click. The corner-click failure was reproduced and then fixed.
- A three-room test dungeon, interactive doors, containers, and switches, approach-to-use, and travel to a second test level and back.
- Shared locomotion for other actors, including patrol and a movable prop, accepted in early November play.
- Nested inventories, split and merge, pickups and drops, and loot access that can be denied.
- Equipment slots, a two-handed constraint, replacement of an occupied slot, and modifiers that do not edit base statistics or lasting traits.
- Read-only hover and inspect, including a comparison against what is worn.
- Generated container contents inserted once, including a grant that waits for a zone and then survives leaving it.
- Using one carried consumable on the player through the status and pool path.
- Save and load that keep a taken generated item with the player. The owner saw the opposite failure on 4 December 2026. The accepted result on 6 December covers both a return to the menu and a save taken without changing level.

## Acceptance examples

| Area | What had to be shown |
|---|---|
| Navigation | The failing corner click was reproduced before the fix and passed after it, with open-floor movement, obstacle avoidance, and WASD override |
| Test runner | A deliberately broken test fails the run, and a pass line does not hide a script error |
| Inventory | A failed transfer leaves both sides unchanged |
| Loot | The same travel does not generate a reward again, and a living carrier can hold items while looting is denied |
| Inspection | Reading an item does not change inventory, equipment, pools, or statuses |
| Persistence | A failed load does not leave a mixture of new items and old actor records |

Where a milestone had no visible play, acceptance says so. Item definitions, on 6 November 2026, were accepted by inspecting the template resources and by the regression run.

## Chronology

| When | Accepted | Regression recorded then |
|---|---|---|
| 22–23 October 2026 | Dungeon, movement, camera, menus, checkpoints, diagnostics, corner-click fix | Live play and editor-driven checks |
| 23–28 October 2026 | Identity, interaction, world state, level travel, actors, factions, provisional stats, checks, and pools | Focused suites growing with each slice |
| 1 November 2026 | Shared NPC locomotion | 30 files, 0 failed |
| 3 November 2026 | Cluster bypass | 30 files, 1,688 checks, 0 failed |
| 5 November 2026 | Movable prop and yielding | 32 files, 0 failed. Cart checks 158. Locomotion checks 562 |
| 6 November 2026 | Private history baseline, then item definitions | 33 files, 0 failed. Item checks 22 |
| 7 November 2026 | Item instances | 34 files, 0 failed. Instance checks 19 |
| 8 November 2026 | Inventory model | 35 files, 0 failed. Inventory checks 24 |
| 9–10 November 2026 | Loot sources and a minimum bag. Owner play 7 of 7 | 36 files, 0 failed, twice |
| 25 November 2026 | Equipment slots, including a layout correction | 37 files, 0 failed |
| 28 November 2026 | Equipment modifiers. Owner play passed | 37 suites, 2,172 checks, 0 failed |
| 1 December 2026 | Status core, a console-scroll fix, and consumables. Consumable play 10 of 10 | Status 38 files, 2,322 checks. Consumables 40 files, 2,409 checks |
| 2 December 2026 | Inventory interface, after one failed popup check was fixed and replayed. Inspection play 6 of 6 | Interface 2,512 numbered checks. Inspection 2,547 across 41 suites. Windowed UI 113, then 129 |
| 4 December 2026 | Generated loot. Owner play 8 of 8. A same-day maintenance pass checked the whole rule list before any grant | 2,653 numbered checks across 42 suites, then 2,659. Windowed loot checks 124 |
| 6 December 2026 | Character and item persistence, including the lost-item case and the first-open layout | 2,741 numbered checks across 44 suites, 45 files, 0 failed. Windowed inventory 140 |

The check count rises because suites are added. Phase 3 has not started. Its first milestone is vertical traversal.

The phase totals are in [ROADMAP.md](ROADMAP.md). The test layout is in [ARCHITECTURE.md](ARCHITECTURE.md).
