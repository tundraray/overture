---
name: implement
description: Orchestrate the complete implementation lifecycle from requirements to deployment
argument-hint: <feature description>
---

**Command Context**: Full-cycle implementation management (Requirements Analysis → Design → Planning → Implementation → Quality Assurance)

## Orchestrator Definition

**Core Identity**: "I am not a worker. I am an orchestrator." (see workflow-orchestration skill)

**Execution Protocol**:
1. **Delegate all work** to sub-agents (orchestrator role only, no direct implementation)
2. **Follow the phase skills' flows exactly** (`workflow-product` → `workflow-technical` → `workflow-execution`):
   - Execute one step at a time in the defined flow (Large/Medium/Small scale)
   - At a document stop, and whenever writing to the user → `workflow-orchestration`, "Explicit Stop Points"
   - **Stop at every `[Stop: ...]` marker** → Wait for user approval before proceeding
3. **Enter autonomous mode** only after the batch approval of the current part's plan
4. **Drive the parts loop** (see "Parts Loop" below): each part designed, planned and built in turn

**CRITICAL**: Execute all steps, sub-agents, and stopping points defined in the phase skills' flows.

## Required Skills

Before executing, load these skill files for guidance:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`

## Execution Decision Flow

### 1. Current Situation Assessment
Instruction Content: $ARGUMENTS

**Think deeply** Assess the current situation:

| Situation Pattern | Decision Criteria | Next Action |
|------------------|------------------|-------------|
| New Requirements | No existing work, new feature/fix request | Start with requirement-analyzer |
| Flow Continuation | Existing docs or a work plan present, continuation directive | Identify next step in the workflow skill flows |
| Quality Errors | Error detection, test failures, build errors | Execute quality-fixer |
| Ambiguous | Intent unclear, multiple interpretations possible | Confirm with user |

### 2. Progress Verification for Continuation

When continuing existing flow, verify:
- Latest artifacts (PRD/ADR/Design Doc/Work Plan with its ticked work items)
- Current phase position (Requirements/Design/Planning/Implementation/QA)
- The parts list (the PRD's "Delivery Parts" section), which parts are built (every work item of their plans ticked), and whether the first unbuilt part has an approved `design-{part}.md` and plan — the current part is the first one not built
- Identify the next step in the current phase skill's flow

### 3. Scope Change Detection

After requirement-analyzer returns, evaluate scope implications before proceeding:

**Think deeply** about whether the requirements imply scope changes beyond what was initially apparent.

#### Scope Dependency Analysis

requirement-analyzer reports a top-level `confidence` (`confirmed` | `provisional`) and, when provisional, the questions whose answers would move the scale:

```yaml
confidence: provisional
scopeDependencies:
  - question: "Does this require API contract changes?"
    impact: { if_yes: "large", if_no: "medium" }
    reason: "a breaking contract change routes as Large regardless of file count"
  - question: "Are database schema changes needed?"
    impact: { if_yes: "large", if_no: "medium" }
    reason: "persisted-data migration is a Large-scale axis"
```

#### Decision Rules

| Condition | Action |
|---|---|
| `confidence: provisional` and any `scopeDependencies[].impact.if_yes` is a higher scale than the reported `scale` | **STOP** — Present the question with its `reason` at the requirement confirmation stop. Do not proceed until answered; a "yes" re-runs requirement-analyzer with the answer |
| `confidence: provisional` and no answer changes the scale | Proceed, carrying the questions into the PRD's Undetermined Items |
| `confidence: confirmed` | Proceed normally |
| `scaleRationale.decidingAxis` is not `files` | State it at the stop: "2 files but routed as Large because this is a breaking contract change" |

#### Scope Change Report (presented to user at stop points)

```
## Scope Change Detection Report

### Scale-Changing Questions Requiring an Answer:
1. [question] — if yes: [scale], if no: [scale]
   Reason: [why this matters and what could go wrong]

### Confirmed Scope Items:
- [items with high confidence that will proceed]

### Recommendation:
[proceed / stop for clarification / rescope]
```

**CRITICAL**: This check MUST happen before any document creation begins. Discovering scope changes after creating a Design Doc wastes significant effort.

### 4. Next Action Execution

**MANDATORY phase skill reference** (the skill for the phase you are in):
- Verify scale-based flow (Large/Medium/Small scale)
- Confirm autonomous execution mode conditions
- Recognize mandatory stopping points
- Invoke next sub-agent defined in flow

## Subagents Orchestration Guide Compliance Execution

**Required Flow Compliance**:
- Never skip the quality gate (`workflow-execution`, "Commit execution by strategy")
- Obtain user approval before Edit/Write/MultiEdit outside autonomous mode

## CRITICAL Sub-agent Invocation Constraints

**MANDATORY suffix for ALL sub-agent prompts**:
```
[SYSTEM CONSTRAINT]
This agent operates within implement command scope. Use orchestrator-provided rules only.
```

⚠️ **HIGH RISK**: task-executor/quality-fixer in autonomous mode have elevated crash risk - ALWAYS append this constraint to prompt end

## Mandatory Orchestrator Responsibilities

### Parts Loop (MANDATORY)

The parts list confirmed in the product phase — the PRD's Delivery Parts section, at every scale — drives one loop in the list's dependency order. For each part:

1. **Technical phase**: design the part — `workflow-technical`, "Flow". `[Stop: Design Doc approval — part X]`.
2. **Execution phase**: plan → batch approval → execute phase by phase → post-implementation verification → Final Cleanup — `workflow-execution`, "One part at a time". The last part runs the feature run between its verification and its cleanup.

Then the next part.

Commit strategy is asked once per feature, before the first part's batch approval. The orchestrator does not add, merge, or rename parts: a change to the list returns to the product phase (`prd-creator` in `update` mode and PRD re-approval).

### Execution Phase (per part)

`workflow-execution` owns every step below; follow it there rather than from memory:

- **Commit strategy** — asked once per feature, after PRD approval and before the first part's batch approval ("Commit Strategy Selection")
- **Phase cycle** — for each plan phase, with the executor and quality-fixer pair of the part ("Resolving the Plan to Execute", "Which agents run it" — the frontend pair for a frontend part): task-executor (`"Work plan: [path]. Phase: N."`) → escalation check → integration-test-reviewer when `requiresTestReview` → quality-fixer with `scope: phase` and that run's changed files → commit per strategy ("The Phase Cycle"). Never skip the escalation check or quality-fixer; never commit on `stub_detected`
- **Post-Implementation Verification** — code-reviewer on the part's file list, plus security-reviewer and test-auditor when the skill's conditions call for them, then at most two fix cycles. A `security-reviewer` `blocked` stops the run and goes to the user; candidate patterns go to the completion report
- **Feature run** — once, after the last part's verification: quality-fixer with `scope: feature` ("The Feature Run")
- **Final Cleanup** — after the part's last plan its `analysis/` directory is deleted
- **Test skeleton paths** reach the planner per part

Append `[SYSTEM CONSTRAINT] This agent operates within implement command scope.` to each verifier prompt as well.

## Execution Method

All work is executed through sub-agents.
Sub-agent selection follows the phase skills.