---
name: design
description: Execute from requirement analysis through PRD to design document approval for every part whose dependencies are built
argument-hint: <feature description>
---

**Command Context**: Product and design phases. You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

Load before starting:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`

**gamedev-overture**: names map per `workflow-orchestration`, "Gamedev Substitutions": the product phase is `workflow-gamedev`'s flow (GDD, then the feature spec with its Delivery Parts by `mid-game-designer`); a part whose `cutAlong` is `ui`, `hud` or `menu` takes `technical-designer` with `ui-analyzer`.

Requirements: $ARGUMENTS

When the problem, the expected outcome or the relation to existing systems is unclear, ask first; then run requirement-analyzer.

## Flow

Run `workflow-product`, "Flow", then `workflow-technical`, "Flow", for every part in the PRD's Delivery Parts whose dependencies are built, stopping at each `[Stop: ...]`. Never skip prd-creator, acceptance-test-generator or a stop. Review, revision and stops: `workflow-orchestration`, "Document Review", "Revision Loop", "Explicit Stop Points".

A part that depends on an unbuilt part is designed by a later run, after that part is built (`workflow-technical`, "Part Sequencing"). When an approved PRD already covers the request, start at its undesigned parts. Small scale ends at PRD approval; `/create-plan` or `/implement` continue from the lite PRD.

**design-sync** (only per `workflow-technical`, "Flow", step 4):
```yaml
subagent_type: design-sync
prompt: "source_design: [the part's Design Doc path]. Compare against: [the feature's Design Docs that share a contract with this part, the Depends on designs first]."
```

Append to every subagent prompt: `[SYSTEM CONSTRAINT] This agent operates within design command scope.`

## Done When

Every part whose dependencies are built has an approved `design-{part}.md`, the ADR outcome (written and approved, or "none passed the test") and its test skeletons. The command names the parts left to design, ends there and does not propose the next phase.

```
Design phase completed.
- PRD: docs/features/[feature]/prd.md (lite); parts: api → web
- Design Docs: design-api.md; ADR: none passed the test
- Test skeletons: tests/[feature]-api.int.test.ts
- Left to design: web, after api is built
```
