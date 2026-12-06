# Architecture

Dated **6 December 2026**. This is the shape of the accepted build. Schemas and file-level design stay in the private project.

## Engine

Godot 4.7.2, Forward+, GDScript, and Jolt Physics. The owner chose Godot because the engine and editor are open source, under the MIT licence, and able to host both the game and later authoring tools.

The visible level is a temporary test rig for the systems below. Presentation is a later stage. The application opens on a main menu: new game, load, settings, and quit. The 3D scene has a follow camera, the player, the level, and an escape menu that does not pause the simulation. Settings hold preferences and key bindings. One session object owns the menu stack.

```mermaid
flowchart TB
  subgraph authored [Authored data]
    resources["Definitions as resources"]
    scenes["Scenes, placements, and variants"]
  end
  subgraph rules [Rule modules]
    identity["Identity and validation"]
    interaction["Interaction and input"]
    actors["Actors, stats, pools, factions"]
    items["Items, inventory, equipment, loot"]
    locomotion["Shared movement"]
  end
  subgraph presentation [What the player sees]
    world["Level geometry and props"]
    ui["Menus, inventory, tooltips"]
    camera["Orbit and follow camera"]
  end
  subgraph persistence [Checkpoints]
    worldState["Object state"]
    possessions["Items, equipment, actor records"]
  end
  resources --> rules
  scenes --> world
  rules --> world
  rules --> ui
  locomotion --> world
  world --> worldState
  items --> possessions
  possessions --> rules
```

Definitions are resources. Rule modules can be tested without the rendered scene. Presentation listens to those results. A second framework layer is added only when a second real use exists.

## Boundaries that stay intact

Later milestones call the earlier contract.

| Concern | Where it lives |
|---|---|
| Placed-object identity | Separate from the reusable template |
| Whether an action may run | Rechecked at execution, separate from the mouse menu and from walking into range |
| Placed-object state | Checkpoints, separate from inventories |
| Lasting traits, temporary conditions, numbers, faction relationships, future story facts | Five different stores |
| Equipment modifiers | Applied and removed without rewriting base statistics or lasting traits |
| Inspection | Reads live facts and does not equip, spend, or transfer an item in order to compare it |
| Possessions across a level change | The session, then, from the latest milestone, the checkpoint as well |

Scene variants use Godot's own inheritance. A template is not a persistent object. Each placement receives its own identity, so regenerating geometry does not rewrite a saved object.

## Movement

The player is a physics body. WASD is camera-relative and overrides click-to-move. Other actors use the same walk rules for idle, patrol, and approach, including a cluster of static blockers and a tested movable prop. Opening a door updates navigation and paths replan. Level exits use stable arrival points.

## Testing

```mermaid
flowchart TD
  runner["Regression runner"] --> isolation["Confirm saves and settings are untouched"]
  runner --> child["One Godot process per test file"]
  child --> result["Require an explicit pass line"]
  child --> errors["Fail the file if the engine reports a script error"]
  runner --> scan["Read-only scan of identities and references"]
  runner --> exit["Exit 0 only when every selected file passed"]
```

A printed pass does not hide a script error. A test that performs no checks fails. Owner saves and settings are hashed before and after the run. Tests write to temporary directories. Deliberately failing fixtures prove the runner itself can return a non-zero exit.

Focused checks arrive with the milestone they protect, and a full run is required before acceptance. The full run recorded with the 6 December 2026 acceptance is 45 files, 0 failed, **2,741** numbered checks across 44 suites, plus a clean scan. Windowed inventory checks are a separate run of 140. The owner then plays the canonical project. That play session is a different kind of evidence from the headless suite.

## Problems already solved

| Problem | Result in the accepted build |
|---|---|
| A click did nothing with the character against an obstacle corner | Reproduced before the fix. The agent was skipping the corner waypoint. The same case passed afterwards, with open-floor movement, obstacle avoidance, and WASD override |
| The navigation mesh sits above the floor | Isolated bakes attributed it to the engine's voxel grid. Movement compensates. Bake settings were not silently retuned |
| Several systems reading one mouse click | One path owns the click. A menu blocks new gameplay input |
| A bag inside a pack and a container in the world | One inventory model for both. Transfers are atomic, and a failed transfer leaves both sides unchanged |
| Generated loot granted twice, or to the wrong actor | Reward state is separate from the items. Travel does not roll the table again. The whole rule list is checked before any grant |
| A taken item lost on load, then back in its container | Found by the owner after the loot milestone had passed. Fixed in the persistence milestone for a menu reload and for a save taken without changing level |
| The first inventory open using a width from before the window had settled | Found in owner play. A narrow layout correction, then the same play check |
| A promoted build failing startup on unregistered script classes | Diagnosed as a stale import cache. Source was left as promoted. Startup was confirmed clean before play continued |

Vertical traversal, combat, dialogue, and the map are later phases, described in [ROADMAP.md](ROADMAP.md). The acceptance dates behind these rows are in [DEVELOPMENT.md](DEVELOPMENT.md).
