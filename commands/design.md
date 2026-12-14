---
name: design
description: Execute from requirement analysis through PRD to design document approval for every part
argument-hint: <feature description>
---

**Command Context**: Product and design phases. You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

Load before starting:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`

**gamedev-overture**: names map per `workflow-orchestration`, "Gamedev Substitutions": the product phase is `workflow-gamedev`'s flow (GDD, then the feature spec with its Delivery Parts by `mid-game-designer`); a `ui`, `hud` or `menu` part takes `technical-designer` with `ui-analyzer`.

Requirements: $ARGUMENTS

When the problem, the expected outcome or the relation to existing systems is unclear, ask first; then run requirement-analyzer.

## Flow

Run `workflow-product`, "Flow", then `workflow-technical`, "Flow", for every part in the PRD's Delivery Parts in dependency order, stopping at each `[Stop: ...]`. Never skip prd-creator, acceptance-test-generator or a stop. Review, revision and stops: `workflow-orchestration`, "Document Review", "Revision Loop", "Explicit Stop Points".

Run on its own, this command designs the parts back to back, so a downstream design consumes upstream contracts that are approved but not yet built (`/implement` builds each part before designing the next). Small scale ends at PRD approval; `/create-plan` or `/implement` continue from the lite PRD.

**design-sync** (only per `workflow-technical`, "Flow", step 4):
```yaml
subagent_type: design-sync
prompt: "source_design: docs/features/[feature]/design-[part].md. Compare against: [the feature's Design Docs that share a contract with this part, the Depends on designs first]."
```
Conflicts go to their `revision_agent` (`mode: update`) for one fix round — a conflict with a `dependsOn` design is fixed in this design; an upstream contract change goes to the user — then design-sync once more; what is left goes to the user at the Design Doc stop.

Append to every subagent prompt: `[SYSTEM CONSTRAINT] This agent operates within design command scope.`

## Done When

Every part has an approved `design-{part}.md`, the ADR outcome (written and approved, or "none passed the test") and its test skeletons. The command ends there and does not propose the next phase.

```
Design phase completed.
- PRD: docs/features/[feature]/prd.md (lite); parts: api → web
- Design Docs: design-api.md, design-web.md; ADR: none passed the test
- Test skeletons: tests/[feature]-api.int.test.ts, tests/[feature]-web.int.test.ts
```
