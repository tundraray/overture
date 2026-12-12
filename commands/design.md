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

**CRITICAL**: NEVER skip prd-creator, design-sync, acceptance-test-generator, or a stopping point defined in the skill flows.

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
             codebase-analyzer (ui-analyzer for a frontend part)
                     ↓
             technical-designer(-frontend) (Design Doc + code system) → design-sync → [Stop: Design Doc approval — part X]
                     ↓
             technical-designer(-frontend) → ADR → [Stop: ADR approval]   (only when the three-part test passes)
                     ↓
             acceptance-test-generator → test skeletons for the part
```

After each author returns, this command reviews the document before its stop (`workflow-orchestration`, "Document Review"; a Design Doc is reviewed before design-sync). Each document stop runs as "Explicit Stop Points" describes.

A PRD is written at every scale (`full` at large, `lite` at medium and small) — it is where the Delivery Parts live, and the parts list is the only source of part names. `cutAlong: frontend` routes a part to `technical-designer-frontend` and `ui-analyzer`; anything else to `technical-designer` and `codebase-analyzer`. Small scale ends after PRD approval: there is no Design Doc, and `/create-plan` or `/implement` continue from the lite PRD.

## Scope Boundaries

**Included in this command**:
- Requirement analysis with requirement-analyzer
- PRD creation or update with prd-creator
- UXRD creation with ux-designer when the work has a UI surface, creating or extending `docs/design-system/` with it
- Fact gathering with codebase-analyzer / ui-analyzer, per part
- Design Doc creation with technical-designer(-frontend), per part, creating or extending `docs/code-system/` with it
- Review of each document with document-reviewer after its author returns, with the Revision Loop
- Design Doc consistency verification with design-sync, per part
- ADR creation only when a decision the design made passes the three-part test in `documentation-criteria`
- Test skeleton generation with acceptance-test-generator, per part

**Responsibility Boundary**: This command completes with design document approval for every part.

Requirements: $ARGUMENTS

**Think harder** Considering the deep impact on design, first engage in dialogue to understand the background and purpose of requirements:
- What problems do you want to solve?
- Expected outcomes and success criteria
- Relationship with existing systems

Once requirements are moderately clarified, analyze with requirement-analyzer, write the PRD at the scale's depth, and design each part in dependency order.

Clearly present design alternatives and trade-offs.

**Scope**: Up to design document approval for every part. Work planning and beyond are outside the scope of this command.

### Consistency Verification via design-sync

After technical-designer(-frontend) returns a part's Design Doc, run design-sync against the already-approved designs of sibling parts:

```yaml
subagent_type: design-sync
prompt: "source_design: docs/features/[feature]/design-[part].md. Compare against the other design-*.md files of this feature, starting with the designs named under Depends on."
```

design-sync detects explicit conflicts between Design Docs only; traceability to the PRD and UXRD is document-reviewer's check.

**Conflict Resolution Flow** (`workflow-orchestration`, "Revision Loop" — one fix round, then the user):
- **IF conflicts found**:
  1. Call the `revision_agent` named on each conflict — normally technical-designer(-frontend) in `update` mode — with the conflict details. A conflict with a `dependsOn` design is fixed in this design, which consumes the upstream contract as written; if the upstream contract itself must change, ask the user
  2. Re-run design-sync once to verify resolution; a fix that altered a contract also gets its `review_scope: changes` review ("Document Review")
  3. Conflicts or open review findings remaining → stop and present them to the user
- **IF no conflicts**: Present the clean verification result and proceed to the Design Doc approval stop

## Completion Criteria

- [ ] Executed requirement-analyzer and determined scale with its deciding axis
- [ ] PRD written at the scale's depth and approved with its Delivery Parts
- [ ] UXRD written and approved when the work has a UI surface
- [ ] For every part, in dependency order: fact gathering, Design Doc, design-sync, user approval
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
