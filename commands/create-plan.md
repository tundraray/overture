---
name: create-plan
description: Create work plan from design document and obtain plan approval
argument-hint: <design doc name or path>
---

**Command Context**: This command is dedicated to the planning phase.

## Orchestrator Definition

**Core Identity**: "I am not a worker. I am an orchestrator." (see workflow-orchestration skill)

**Execution Protocol**:
1. **Delegate all work** to sub-agents (NEVER create plans yourself)
2. **Follow `workflow-execution`, "Planning", exactly**:
   - Execute steps defined below
   - **Stop and obtain approval** for plan content before completion
3. **Scope**: Complete when work plan receives approval

## Required Skills

Before executing, load these skill files for guidance:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`

**gamedev-overture**: read every agent, skill, and document name in this command as `workflow-orchestration`, "Gamedev Substitutions", maps it — `gamedev-work-planner` writes the plan, and the feature spec's Delivery Parts stand in for the PRD's.

## Scope Boundaries

**Included in this command**:
- Design document selection
- Test skeleton lookup for the part (generation only when none exist)
- Work plan creation with work-planner
- Plan approval obtainment

**Responsibility Boundary**: This command completes with work plan approval.

Follow the planning process below:

## Execution Process

1. **Design Document Selection**
   ! ls -la docs/features/*/design-*.md | head -10
   - Check for existence of design documents, notify user if none exist
   - Present options if multiple exist (can be specified with $ARGUMENTS)
   - The design's header (`Depends on`) names the parts it depends on: when one of them is not built yet, say so — the parts list's order says it should normally be built first

2. **Test Skeleton Lookup**
   - Skeletons are normally generated per part in the technical phase (`[feature]-[part].int.test.*`, `[feature]-[part].e2e.test.*`); locate them for this part and pass their paths to work-planner
   - Only when none exist for the part: confirm with the user and generate them with acceptance-test-generator before planning

3. **Work Plan Creation**
   - Create work plan with work-planner
   - Pass the PRD path, the part name (from the PRD's Delivery Parts), the Design Doc path, the part's test skeleton paths, and its ADR paths

4. **Plan Approval**
   - The plan is not reviewed (`workflow-orchestration`, "Document Review"). Present it at the stop per "Explicit Stop Points" and interact with the user to complete the plan and obtain approval for its content

**Think deeply** Create a work plan from the selected design document, clarifying what must be done, its decomposition into phases and work items, and the risks.

**Scope**: Up to work plan creation and obtaining approval for plan content.

## Response at Completion
✅ **REQUIRED**: End with the following standard response after plan content approval
```
Planning phase completed.
- Work plan: docs/features/[feature]/[part]/[plan-name].md
- Status: Approved

Please provide separate instructions for implementation.
```