---
name: design
description: Execute from requirement analysis through PRD to design document approval for every part
argument-hint: <feature description>
---

**Command Context**: This command is dedicated to the product and design phases. It ends when every part's Design Doc is approved.

## Orchestrator Definition

**Core Identity**: "I am not a worker. I am an orchestrator." (see workflow-orchestration skill)

**Execution Protocol**:
1. **Delegate all work** to sub-agents (NEVER investigate/analyze yourself)
2. **Follow the `workflow-product` and `workflow-technical` flows exactly**, in that order
   - **Stop at every `[Stop: ...]` marker** → Wait for user approval before proceeding
3. **Scope**: Complete when every part in the PRD's Delivery Parts has an approved `design-{part}.md`
   - Run on its own, this command designs the parts back to back, so a downstream design consumes upstream contracts that are approved but not yet built; `/implement` builds each part before designing the next (`workflow-technical`, "Flow")

**CRITICAL**: NEVER skip prd-creator, acceptance-test-generator, or a stopping point defined in the skill flows.

## Required Skills

Before executing, load these skill files for guidance:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`

**gamedev-overture**: read every agent, skill, and document name in this command as `workflow-orchestration`, "Gamedev Substitutions", maps it: the product phase is `workflow-gamedev`'s flow (GDD, then the feature spec with its Delivery Parts, written by `mid-game-designer`), and a `ui`, `hud`, or `menu` part takes `technical-designer` with `ui-analyzer`.

## Workflow Overview

```
Requirements → requirement-analyzer → [Stop: requirement confirmation]
                     ↓
             prd-creator (depth by scale) → [Stop: PRD approval — includes the parts split]
                     ↓
             ux-designer (UXRD + design system) → [Stop: UXRD approval]   (only when the work has a UI surface)
                     ↓
   for each part in the PRD's Delivery Parts, in dependency order:
             [codebase-analyzer / ui-analyzer — when workflow-technical calls for it]
                     ↓
             technical-designer(-frontend) (Design Doc + code system) → [design-sync — when another Design Doc shares a contract] → [Stop: Design Doc approval — part X]
                     ↓
             technical-designer(-frontend) → ADR → [Stop: ADR approval]   (only when the three-part test passes)
                     ↓
             acceptance-test-generator → test skeletons for the part
```

After each author returns, this command reviews the document before its stop (`workflow-orchestration`, "Document Review"; a Design Doc is reviewed before design-sync when it runs). Each document stop runs as "Explicit Stop Points" describes.

A PRD is written at every scale (`full` at large, `lite` at medium and small) — it is where the Delivery Parts live, and the parts list is the only source of part names. `cutAlong: frontend` routes a part to `technical-designer-frontend` and `ui-analyzer`; anything else to `technical-designer` and `codebase-analyzer`. Small scale ends after PRD approval: there is no Design Doc, and `/create-plan` or `/implement` continue from the lite PRD.

Requirements: $ARGUMENTS

When the request leaves the problem, the expected outcome or the relation to existing systems unclear, ask first; then run requirement-analyzer.

### Consistency Verification via design-sync

When `workflow-technical`, "Flow", step 4 calls for it:

```yaml
subagent_type: design-sync
prompt: "source_design: docs/features/[feature]/design-[part].md. Compare against: [the feature's Design Docs that share a contract with this part, the Depends on designs first]."
```

Conflicts go to the `revision_agent` on each (normally technical-designer(-frontend), `mode: update`) for one fix round — a conflict with a `dependsOn` design is fixed in this design; an upstream contract change goes to the user — then design-sync once more; anything left goes to the user at the Design Doc stop.

## Completion Criteria

- [ ] Executed requirement-analyzer and determined scale with its deciding axis
- [ ] PRD written at the scale's depth and approved with its Delivery Parts
- [ ] UXRD written and approved when the work has a UI surface
- [ ] For every part, in dependency order: Design Doc (with fact gathering and design-sync when called for), user approval
- [ ] ADR written and approved for any decision that passed the three-part test, or "none passed" recorded
- [ ] Test skeletons generated per part

## Output Example
Design phase completed.
- PRD: docs/features/[feature]/prd.md (lite)
- Parts: api → web
- Design documents: docs/features/[feature]/design-api.md, docs/features/[feature]/design-web.md; ADR: docs/adr/ADR-[number]-[title].md or "none passed the test"
- Test skeletons: tests/[feature]-api.int.test.ts, tests/[feature]-web.int.test.ts
- Approval status: User approved, all parts

**Important**: This command ends with design approval. Does not propose transition to next phase.
