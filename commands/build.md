---
name: build
description: Execute an approved work plan phase by phase in autonomous execution mode
argument-hint: [work plan path - defaults to the plan with open work items]
---

**Command Context**: Build one approved work plan in autonomous mode with `task-executor` and `quality-fixer`; ends when every phase is committed or an escalation stops it. You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

Before starting, and again after the conversation is compacted, load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md` and `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`.

Work plan: $ARGUMENTS

**Plan**: resolve it per `workflow-execution`, "Resolving the Plan to Execute" (`$ARGUMENTS` is the path when given); stop when "Which agents run it" gives it to `/front-build`.

**gamedev-overture**: a `gamedev-work-planner` plan (phases grouped into the five game stages) runs here; other names map per `workflow-orchestration`, "Gamedev Substitutions".

## Steps

`workflow-execution` owns each step and every status the agents return; stop at once on a requirement change ("Stopping Autonomous Execution").

1. **Batch approval and commit strategy** — one question: the plan path, approval, the commit strategy and how the feature ends ("Commit Strategy Selection"). A strategy chosen earlier in the session is kept; a plan already approved in this session (`/implement`, `/create-plan`) is not asked again — when none was chosen with it (`/create-plan`, `/front-plan` ask none), ask the strategy alone
2. **Phase cycle** from the first phase with an unticked or `[🔄]` item ("The Phase Cycle"):
   - task-executor: `prompt: "Work plan: [plan path]. Phase: N."`
   - integration-test-reviewer when `requiresTestReview`: `prompt: "testFiles: [integration and E2E files of that executor run]. designDoc: [path, if any]. plan: [plan path]. Phase: N."`
   - quality-fixer: `prompt: "scope: phase. changedFiles: [filesModified and testsAdded of that executor run]"`
   - commit per strategy
3. **Post-Implementation Verification** on the part's file list, with its fix cycles
4. **Feature run** (`scope: feature`) when this plan ends its part's chain and every other part in the PRD's Delivery Parts is built; otherwise the report says it is still to come and names the next part to design
5. **Final Cleanup**, then the Completion Report

Append to every subagent prompt, verifiers included: `[SYSTEM CONSTRAINT] This agent operates within build command scope.`

**Out of scope**: new design documents (`/design`), requirement or PRD changes (`/update-doc`), plan restructuring (`/create-plan`), deployment, config or dependency changes the plan does not name.

```
Implementation phase completed.
- Phases: [n]; quality checks passed; commits: [n]
- Feature run: [approved, with each check and its result | still to come — next part: [part]]
- Acceptance criteria no test proves: [ids with `provenBy`, or none]
```
