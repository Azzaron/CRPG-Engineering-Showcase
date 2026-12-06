# Development workflow

Dated **6 December 2026**. This is the method that produced the accepted milestones, and the tools that actually did the work.

## Authority

The human owner is the only person who can accept gameplay, approve a design change, or allow the canonical project to be updated. The owner is learning Godot, so instructions and reports are written in plain language.

An independent **ChatGPT supervisor** reviews scope and evidence. The supervisor writes the engineering instruction for a milestone and checks the result against that instruction, including when the test log is green. The supervisor has no direct access to the owner's machine or the Godot editor. The owner, or a local relay the owner controls, carries instructions and evidence across. The relay does not decide design and does not award a pass. Supervisor advice is not permission to change the project.

**Claude Code** was the primary implementer from the start of the sandbox in October 2026 through the equipment milestones closed in late November 2026. Project documents from that period name Claude Code, and some early milestone records name Claude Sonnet, as the agent that edited the project and drove the Godot editor.

**Cursor** is the current editor for agent work. A briefing on 29 November 2026 selects **Grok 4.7 High** for a planning stage and a separate implementation stage. The standing workflow also specifies **Composer 2.5** for implementation in an isolated copy. Both names appear in real instructions. [MODEL-FEEDBACK.md](MODEL-FEEDBACK.md) attributes a delivery only where a review or a session identifies the model. The project has no complete vendor usage export.

Design documents written for this project say what a milestone must do. An agent plan does not override them. Source describes current behaviour. It becomes a new design only when the owner accepts that change.

## One milestone at a time

Each milestone has a written contract: what it owns, what it must leave alone, and the checks that would show it failed. The next milestone starts when the owner authorises it.

Provisional numbers stay labelled. Accepted item transactions leave the final combat economy, skill-check mathematics, and character statistics still to be designed.

## The cycle

```mermaid
flowchart TD
  design["Owner-approved design"] --> instruct["Supervisor writes a planning instruction"]
  instruct --> plan["Agent writes an implementation plan"]
  plan --> planReview["Supervisor: plan pass or revise"]
  planReview --> code["Agent implements in an isolated copy"]
  code --> tests["Focused tests and full regression"]
  tests --> scratchReview["Supervisor: scratch pass or revise"]
  scratchReview --> promote["Owner authorises promotion of that exact candidate"]
  promote --> realTest["Same checks on the canonical project"]
  realTest --> realReview["Supervisor reviews the canonical evidence"]
  realReview --> play["Owner plays the build"]
  play --> close["Closeout, then a separate publication decision"]
```

A pass applies to one candidate. It is not permission to keep editing. The implementing agent does not award its own pass.

## Isolated copy, then the canonical project

Implementation happens in a disposable copy. The canonical project receives a named set of files only after that candidate has passed review and the owner has authorised promotion. Further corrections are made in the isolated copy and reviewed again.

Project settings, navigation bake settings, physics, the input map, and installed editor plugins stay as they are unless the owner has approved that specific change. The owner's live saves and settings sit outside version control. Every test run records whether those files changed.

A review package contains the report, file hashes, logs, the diff, and the files that would be promoted. A later revision keeps the earlier package.

## Automated regression, then play

Every milestone extends its focused checks and runs the full headless suite. The suite fails on a script error, a missing result, or a change to owner saves. The count is stored with that milestone, so a later write-up cannot quietly replace it.

Windowed interface checks are a separate run when they need a real window. After the supervisor accepts the automated evidence, the owner plays the canonical project against a written list.

Two December 2026 play results show the gate working:

- An inventory menu stayed open after a successful unequip. The check failed, a small dismissal fix followed, and the owner played that case again.
- After a loot milestone's own checks had passed, a taken item was gone on load and back in its container. That case became a requirement of the next milestone, which had to follow the whole save and load chain. The loot code was left unchanged.

Acceptance is recorded before publication of the private history. A version tag, when the owner asks for one, stays on the accepted publication.

## Version control

Private history begins on 6 November 2026, after the October sandbox and the locomotion work were already accepted. The record of 21 October 2026 through that baseline lives in project documents and evidence packages. This showcase is a separate summary. It does not publish that history.

## What the gates are for

Each gate checks a named candidate. The automated suite protects behaviour that already has a test. The supervisor also reads the contract, because a green run has still missed authority and lifecycle faults. The owner then exercises the canonical project. Together, those steps leave a dated record of which behaviour was checked, which test count belongs to which day, and which numbers are still provisional stand-ins.

The remaining 80 infrastructure milestones are specified to go through this same cycle. Model capacity on this project is capacity for that work.
