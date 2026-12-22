---
name: create-plan
description: Create work plan from design document and obtain plan approval
argument-hint: <design doc name or path>
---

**Command Context**: Planning phase; ends at plan approval. You orchestrate; the plan is written by work-planner (`workflow-execution`, "Planning").

Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md` and `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`.

**gamedev-overture**: `gamedev-work-planner` writes the plan, and the feature spec's Delivery Parts stand in for the PRD's (`workflow-orchestration`, "Gamedev Substitutions").

## Steps

1. **Design Doc**
   ! ls -la docs/features/*/design-*.md docs/mechanics/*/design-*.md 2>/dev/null | head -10
   None → at small scale, plan from the PRD with `design: none` and skip step 2; otherwise tell the user. Several → offer them (or take `$ARGUMENTS`). When a part named in the design's `Depends on` is not built yet, say so: the parts list's order puts it first.
2. **Test skeletons** — find the part's `[feature]-[part].int.test.*` / `.e2e.test.*` from the technical phase. Only when none exist: confirm with the user and generate them with acceptance-test-generator for part `[part]`; its `acProof` goes to the planner too.
3. **work-planner**: `prompt: "Create work plan for part [part]. PRD: docs/features/[feature]/prd.md; Design Doc: [path]; ADRs: [paths, or none]; test skeletons: [paths]. [SYSTEM CONSTRAINT] This agent operates within create-plan command scope."`
4. **Approval** — the plan is not reviewed; present it at the stop per `workflow-orchestration`, "Explicit Stop Points", and work with the user to approval.

```
Planning phase completed.
- Work plan: [path]
- Status: Approved

Please provide separate instructions for implementation.
```
