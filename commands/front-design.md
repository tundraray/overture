---
name: front-design
description: Execute from requirement analysis to frontend design document creation
argument-hint: <feature description>
---

**Command Context**: Frontend product and design phases; ends when the Design Doc of every frontend part whose dependencies are built is approved. You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

Load before starting:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`

Requirements: $ARGUMENTS

Review, revision and stops: `workflow-orchestration`, "Document Review", "Revision Loop", "Explicit Stop Points".

## Flow

1. When the problem, the expected outcome or the relation to existing systems is unclear, ask first. Then **requirement-analyzer**: `prompt: "Requirements: [user requirements]. Execute requirement analysis and scale determination."` → **[STOP]** confirm and answer questions
2. **prd-creator** (`depth` by scale, `update` when a PRD covers the feature; pass the `parts[]` proposal) → **[STOP]** PRD approval with the Delivery Parts split
3. **ux-designer** (UXRD when what the user can do on a screen changes; component specs when only the look changes) → **[STOP]** approval of what it wrote
4. For each frontend part whose dependencies are built (an upstream contract is consumed, not redesigned) — `workflow-technical`, "Flow":
   - **ui-analyzer** when step 2 there calls for it → `focusAreas[]`
   - **technical-designer-frontend**: `prompt: "Create Design Doc for part [part] covering [requirements]; depends on [approved design paths]; focusAreas: [when ui-analyzer ran]"`
   - **design-sync** only when another Design Doc shares a contract with the part (`source_design` the new design, the `Depends on` designs first)
   - **[STOP]** Design Doc approval with alternatives, trade-offs and the code-system files it touched
   - ADR only when `adrDecisions` is not empty: `prompt: "Create ADR for [adrDecisions]; part [part]; approved design [path]"` → **[STOP]** ADR approval
   - **acceptance-test-generator**: `prompt: "Generate test skeletons for part [part]. Design Doc: [path]. PRD: [path]. UXRD: [paths, if any]"` → skeleton paths and `acProof`

Append to every subagent prompt: `[SYSTEM CONSTRAINT] This agent operates within front-design command scope.`

## Done When

Every frontend part whose dependencies are built has an approved Design Doc, its ADR outcome and test skeletons; the report names the parts left to design. Work planning is out of scope; the command does not propose the next phase.

```
Frontend design phase completed.
- PRD (lite), UXRD, docs/design-system/, docs/code-system/
- Parts: web (depends on api, built) → design-web.md; ADR: none passed the test
- Test skeletons: tests/[feature]-web.int.test.tsx
```
