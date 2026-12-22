---
name: front-design
description: Execute from requirement analysis to frontend design document creation
argument-hint: <feature description>
---

**Command Context**: Frontend product and design phases; ends when every frontend part's Design Doc is approved. You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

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
4. For each frontend part in dependency order (a part that depends on a backend part needs that part's approved `design-{part}.md`; its contract is consumed, not redesigned) — `workflow-technical`, "Flow":
   - **ui-analyzer** when step 2 there calls for it → `focusAreas[]`
   - **technical-designer-frontend**: `prompt: "Create Design Doc for part [part] covering [requirements]; depends on [approved design paths]; focusAreas: [when ui-analyzer ran]"`
   - **design-sync** only when another Design Doc shares a contract with the part (`source_design` the new design, the `Depends on` designs first); conflicts get one fix round through their `revision_agent`, then design-sync once; the rest goes to the user
   - **[STOP]** Design Doc approval with alternatives, trade-offs and the code-system files it touched
   - ADR only when a decision passes the three-part test: `prompt: "Create ADR for [technical decision]; part [part]; approved design [path]"` → **[STOP]** ADR approval
   - **acceptance-test-generator** → skeleton paths

Append to every subagent prompt: `[SYSTEM CONSTRAINT] This agent operates within front-design command scope.`

## Done When

Every frontend part has an approved Design Doc, its ADR outcome and test skeletons. Work planning is out of scope; the command does not propose the next phase.

```
Frontend design phase completed.
- PRD (lite), UXRD, docs/design-system/, docs/code-system/
- Parts: web (depends on api, approved) → design-web.md; ADR: none passed the test
- Test skeletons: tests/[feature]-web.int.test.tsx
```
