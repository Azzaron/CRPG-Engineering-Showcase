# CRPG infrastructure, engineered with supervised AI

Independent, self-funded software engineering, started on **21 October 2026**. The long-term aim is an original tactical fantasy CRPG. The present stage is foundational infrastructure: the systems a game of that kind has to call, built and verified before art direction, narrative production, or world-building begin.

The current environment is a functional test rig. Presentation quality belongs to a later stage.

This record supports a request for more model capacity on the remaining infrastructure. It is not a request to fund a finished game.

## Verified on 6 December 2026

| | |
|---|---|
| Started | 21 October 2026 |
| Accepted infrastructure | **35 of 115** milestones (30.43 percent) |
| Headless regression | **2,741** numbered checks, 0 failed |
| GDScript | **184** files, excluding the editor plugin and the engine cache |
| Engine | Godot 4.7.2, Forward+, Jolt Physics, Windows |

The 2,741 checks are one full headless run recorded with that acceptance: 45 test files across 44 suites, and a clean scene scan. A separate windowed interface run passed 140 checks. Dated earlier totals are in [DEVELOPMENT.md](DEVELOPMENT.md).

## Infrastructure first

```mermaid
flowchart LR
  now["Now: foundational infrastructure\n35 of 115 accepted"]
  rest["Still infrastructure\n80 milestones specified\nspace, maps, combat systems,\nstory systems, tools, release"]
  later["Later stage\nart direction,\nnarrative production,\nworld-building"]
  now --> rest --> later
```

Inside the current stage the work is a nine-phase plan. Phases 1 and 2 of that plan are the 35 accepted milestones: world, interaction, actors, items, equipment, and saves. Phases 3 to 9 are the remaining 80. They are still engineering. Writing the story and directing the art are not in those 80. Two supplements are accepted and sit outside the 115: a boundary between lasting traits and temporary conditions, and a first status system. Counts are in [ROADMAP.md](ROADMAP.md).

## Systems already accepted

Placed objects and individual items have stable identities, separate from reusable templates. Movement is camera-relative, click-to-move cancels under keyboard input, and navigation replans when a door changes. Other actors share those walk rules. Actions are rechecked at execution. Inventories nest, equipment contributes modifiers without rewriting base statistics, and temporary conditions are stored apart from lasting traits. Generated container contents are inserted once. A checkpoint restores items, equipment, and actor records. One owner session had seen a taken item vanish on load and return to its container. The accepted persistence milestone keeps that item with the player.

Starter statistics, the current skill-check comparison, and the demonstration resource pool are accepted code with numbers marked for later replacement. The next infrastructure slice, vertical traversal, is specified and not yet authorised.

```mermaid
flowchart TB
  subgraph built [Accepted]
    ident[Identity and validation]
    input[Input and interaction]
    move[Shared movement]
    items[Items, inventory, equipment, loot]
    save[Possession checkpoints]
    tests[Regression runner]
  end
  subgraph planned [Specified, not started]
    space[Vertical space and surfaces]
    maps[Live map]
    combat[Party and combat systems]
    story[Dialogue and quest systems]
    release[Authoring tools and release engineering]
  end
  ident --> input --> items --> save
  move --> items
  save --> space
  space --> maps --> combat --> story --> release
```

Boundaries, and the test runner, are drawn in [ARCHITECTURE.md](ARCHITECTURE.md).

## How Grok and Composer are used

The owner sets the design and accepts each milestone against the running build. An independent ChatGPT supervisor writes the engineering instruction and can reject a green test log. Claude Code implemented the work from October through the equipment milestones closed in late November 2026. From 29 November 2026, Cursor instructions name **Grok 4.7** for planning and for implementation, and the standing workflow also names **Composer 2.5** for coding in an isolated copy.

```mermaid
flowchart LR
  owner[Owner design] --> sv[ChatGPT supervisor]
  sv --> plan[Grok 4.7 plan]
  plan --> code[Grok 4.7 or Composer 2.5\nin an isolated copy]
  code --> tests[Full regression]
  tests --> sv
  sv --> real[Canonical project]
  real --> accept[Owner acceptance]
```

A pass at one gate is about one candidate. The implementing model does not award it. The same cycle is how the remaining 80 milestones are meant to be built. Further model capacity would be spent on that specified work, and each milestone can add another dated note on how the models behaved. Three such notes, including rejected green builds, are in [MODEL-FEEDBACK.md](MODEL-FEEDBACK.md). The gates themselves are in [WORKFLOW.md](WORKFLOW.md).

## In this directory

| Document | Contents |
|---|---|
| [ROADMAP.md](ROADMAP.md) | Nine infrastructure phases, accepted and remaining |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System boundaries, test method, problems already solved |
| [WORKFLOW.md](WORKFLOW.md) | Owner, supervisor, isolated copies, and acceptance |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Chronology and the regression figures behind the headline |
| [MODEL-FEEDBACK.md](MODEL-FEEDBACK.md) | Grok 4.7 and Composer on three infrastructure cases |
