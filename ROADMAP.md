# Roadmap

Dated **6 December 2026**. This is the infrastructure plan for the current development stage. Art direction, narrative production, and world-building come afterwards, and they are not rows in this table. The plan has 115 milestones in nine dependency-ordered phases. **35 are accepted and committed to the private repository. 80 have not been started.** Supplements accepted and committed to the private repository do not increase 115.

```mermaid
flowchart LR
  p1["1. World"] --> p2["2. Actors and items"]
  p2 --> p3["3. Space"]
  p3 --> p4["4. Maps"]
  p4 --> p5["5. Combat"]
  p5 --> p6["6. Narrative"]
  p6 --> p7["7. Economy"]
  p7 --> p8["8. Tools"]
  p8 --> p9["9. Release"]
```

| Phase | Milestones | Accepted | Remaining | What the phase is for |
|---|---:|---:|---:|---|
| 1. World and interaction | 16 | 16 | 0 | Identities, input, interaction, world state, saves, and travel between two test levels |
| 2. Actors, items, and inventory | 19 | 19 | 0 | Shared characters, items, nested inventories, equipment, loot, inspection, and possession saves |
| 3. Space and environment | 9 | 0 | 9 | Stairs and multiple floors, perception, hazards, and environmental surfaces |
| 4. Live map | 14 | 0 | 14 | A minimap and a full map rendered from the loaded geometry, including multiple floors |
| 5. Party and combat | 22 | 0 | 22 | Party control and turn-based combat, after the owner writes the combat rules |
| 6. Narrative and progression | 16 | 0 | 16 | Dialogue, quests, levelling, companions, reputation, and rest |
| 7. Economy | 3 | 0 | 3 | Vendors, crafting, and deeper equipment |
| 8. Authoring tools | 6 | 0 | 6 | Editor tools for interactions, quests, encounters, and later adventures |
| 9. Presentation and release | 10 | 0 | 10 | Animation, audio, accessibility, performance, and a standalone build |
| **Total** | **115** | **35** | **80** | |

Phases 1 and 2 are the accepted infrastructure. On the functional test rig, the owner can move, interact, carry and equip items, generate container contents once, and restore those possessions from a checkpoint. Other actors share the player's movement rules. Lasting traits, temporary conditions, numbers, faction relationships, and future story facts are separate stores.

Also accepted and committed to the private repository, and not part of the 35:

- A short boundary note that keeps those stores from collapsing into one another.
- Two locomotion extensions: skirting a cluster of static blockers, and pushing a movable prop.
- A first status system. Later status work extends it.

Phase 3 is next in order. Its first milestone is vertical traversal, and it is not authorised. Until multiple floors exist, the test space is a single level, and the navigation mesh's height offset is a local compensation rather than a general solution.

Phase 4 includes a mandatory project-wide test campaign before the multistorey map milestone can close, and before terrain work begins. Phase 5 does not assume a tabletop ruleset. Combat implementation waits on an owner-written specification. Optional multiplayer is the last milestone in phase 9, and it is not a commitment.

The individual milestone list is kept in the private project record. Dates and regression counts for the accepted milestones are in [DEVELOPMENT.md](DEVELOPMENT.md).
