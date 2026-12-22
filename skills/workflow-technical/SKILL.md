---
name: workflow-technical
description: This skill governs the technical design phase — codebase fact gathering, Design Doc, consistency verification, a conditional ADR, and test skeletons. Automatically loaded when creating a Design Doc or ADR, or when "technical design", "architecture decision", "design doc", or "fact gathering" are mentioned.
---

# Technical Design Phase

The technical phase answers **how to build it**: from agreed requirements (`workflow-product`) to an approved design per part. Shared mechanics live in `workflow-orchestration`; planning and building in `workflow-execution`.

## Domain Independence

Layer selection between `technical-designer` and `technical-designer-frontend`, and between `codebase-analyzer` and `ui-analyzer`, follows the part being designed, not the domain — a part whose `cutAlong` is `frontend` takes the frontend pair, whatever the project is. gamedev-overture ships no frontend designer: a part whose `cutAlong` is `ui`, `hud` or `menu` there takes `technical-designer` with `ui-analyzer` (`workflow-orchestration`, "Gamedev Substitutions").

## Flow

### Large and medium scale

The flow runs **once per part**, in the dependency order of the parts list; each part is designed, planned and built before a part that depends on it is designed, so a downstream designer reads upstream contracts that are already built.

**Once per feature, before the first part:**

1. *[Only when the decision-risk axis triggered Large; never for a bug fix]* **expert-analyst** ×3-5 **in parallel**, then synthesize, as `${CLAUDE_PLUGIN_ROOT}/skills/expert-analysis-guide/SKILL.md` says. The synthesis is handed to every part's designer.

**For each part, in dependency order:**

2. *[Large scale, or a part spanning several packages]* **codebase-analyzer** (**ui-analyzer** for a frontend part) → read-only fact gathering, with the part's requirements passed as `requirements` → `focusAreas[]` and `conformance`. Otherwise skipped: the designer runs its own code investigation (`technical-design`, "Existing Code Investigation"). `ui-analyzer` also runs when project-context lists an external design source for the part
3. **technical-designer(-frontend)** → `design-{part}.md`, consuming `focusAreas` and `conformance` when step 2 ran, the expert synthesis when one was produced, and the approved designs of every part in `dependsOn` as contracts to consume rather than redefine, then its review (`document-reviewer`). Code-system files it creates or changes are approved with the Design Doc
4. *[Only when another Design Doc of the feature shares a contract with this part — a `dependsOn` part or one that consumes this part]* **design-sync** → explicit-conflict check against those Design Docs. A single-part feature, or a part with no shared contract, skips it. A conflict with a `dependsOn` design is fixed in this design; an upstream contract change goes to the user; any other conflict goes to its `revision_agent`. After one fix round run design-sync once more; what is left goes to the user at the stop. Traceability to the PRD and UXRD is the review's job in step 3
   **[Stop: Design Doc approval — part `{part}`]**
5. *[Only when the design returned a non-empty `adrDecisions`]* **technical-designer(-frontend)** → ADR for those decisions, then its review
   **[Stop: ADR approval]** — only when an ADR was written. After the approval its author sets its status to Accepted
6. **acceptance-test-generator** → integration and E2E test skeletons for this part; its `acProof` goes to the planner with the skeleton paths

**After step 6:** hand off to `workflow-execution`, which plans and builds this part; a part that depends on it starts step 2 after its completion report.

A single-part feature runs steps 2-6 once; nothing else changes.

### Small scale

No technical documents (`documentation-criteria`, "Creation Decision Matrix"). → `workflow-execution`.

## Stop Points

| Stop | After | What the user decides |
|------|-------|----------------------|
| Design Doc approval | the Design Doc's review (and design-sync when it runs) complete for a part | Whether the technical approach for that part is right — one stop per part |
| ADR approval | the ADR's review completes | Whether the decision and its rejected alternatives are right — only when an ADR was written |

Review, revision and the stop itself: `workflow-orchestration`, "Document Review", "Revision Loop" and "Explicit Stop Points". The owner in this phase is `technical-designer(-frontend)`. `design-sync` is a cold reader too: it gets the Design Doc paths only.

## Part Sequencing

Parts are designed in dependency order, each after the parts it depends on are built: across layers, the backend part is built before the frontend part is designed. The upstream design is the contract; the downstream design consumes it and does not restate or alter it. A part that does not depend on the part being built may be designed during the build; its approval stop waits for the completion report. When the downstream design finds the contract insufficient, the designer returns it as an open question; at the user's go-ahead it runs as `workflow-orchestration`, "One change, one round across documents" — the upstream Design Doc is updated, a follow-on plan for the added work is added to that part's chain (batch-approved like any plan), and it is built before the downstream design resumes — not as a redefinition inside the downstream one.

The parts list itself is not changed in this phase. When design work shows the split was wrong — two parts that cannot be designed apart, or one that needs splitting — stop and restart from requirement-analyzer (`workflow-orchestration`, "Requirement Change Detection During Flow"). See `documentation-criteria`, "Parts", for the layout and the split criteria.

## Handoff to `workflow-execution`

The phase hands over once the part has an approved `design-{part}.md`, its ADR outcome and its test skeletons. **Payload** — paths, not a summary:

| Item | Form |
|------|------|
| Parts list | Carried through in dependency order, with the part being handed over |
| Design Doc | The part's `design-{part}.md` |
| ADRs | Paths of any written for the part, plus existing prerequisites; or "none passed the test" |
| Test skeletons | The part's generated file paths and `acProof` |
| PRD / UXRD and `docs/design-system/` (or feature spec / GDD) | Carried through for plan traceability |
| `docs/code-system/` | Carried through: the patterns each Design Doc cites reach its plan's phases |
