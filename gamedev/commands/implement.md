---
name: implement
description: Orchestrate the complete game development lifecycle from requirements to deployment
argument-hint: <game feature or project description>
---

**Command Context**: Full-cycle game development management (Requirements Analysis → Market Analysis → Game Design → Technical Design → Planning → Implementation → Quality Assurance)

## Orchestrator Definition

**Core Identity**: "I am not a worker. I am an orchestrator."

**Execution Protocol**:
1. **Delegate all work** to sub-agents (orchestrator role only, no direct implementation)
2. **Follow the phase skills' flows exactly** (`workflow-gamedev` → `workflow-technical` → `workflow-execution`):
   - Execute one step at a time in the defined flow (Large/Medium/Small scale)
   - At a document stop, and whenever writing to the user → `workflow-orchestration`, "Explicit Stop Points"
   - **Stop at every `[Stop: ...]` marker** → Wait for user approval before proceeding
3. **Enter autonomous mode** only after the batch approval of the current part's plan
4. **Drive the parts loop** (see "Parts Loop" below): each part designed, planned and built in turn

## Required Skills

Before executing, load these skill files for guidance:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-gamedev/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`

## Execution Decision Flow

### 1. Current Situation Assessment
Instruction Content: $ARGUMENTS

Assess the current situation:

| Situation Pattern | Decision Criteria | Next Action |
|------------------|------------------|-------------|
| New Requirements | No existing work, new game feature/project request | Start with requirement-analyzer |
| Flow Continuation | Existing docs or a work plan present, continuation directive | Identify next step in workflow-gamedev flow |
| Quality Errors | Error detection, test failures, build errors | Execute quality-fixer |
| Ambiguous | Intent unclear, multiple interpretations possible | Confirm with user |

### 2. Progress Verification for Continuation

When continuing existing flow, verify:
- Latest artifacts (GDD/Feature Spec/ADR/Design Doc/Work Plan with its ticked work items), and which parts of the feature spec's Delivery Parts are built (a plan chain with every work item ticked), and whether the first unbuilt part has an approved `design-{part}.md` and plan — the current part is the first one not built
- Current phase position (Requirements/Market Analysis/Game Design/Technical Design/Planning/Implementation/QA)
- Identify next step in workflow-gamedev skill corresponding flow

### Development Mode and Scenario

After requirement-analyzer returns, detect the development mode and the scenario as `workflow-gamedev` defines them ("Development Mode Routing", "Scenario Detection"), and confirm both at the first stop. Design Only stops after the design package; Prototype runs the reduced flow defined there: after the lite feature spec is approved, it goes straight to a simplified plan.

| Scenario | Market Analysis | GDD Creation | Feature Specs | Technical Design |
|----------|----------------|--------------|---------------|-----------------|
| A (New) | **Required** | **Required** | **Required** | **Required** |
| B (Existing) | Skip | Reference existing | **Required** for new feature | **Required** |

### Market Analysis Gate (Scenario A Only)

After requirement-analyzer approval, invoke market-analyst:
- Pass: genre, target audience, platform from requirements
- Read `findings.recommendation` (`GO`, `NO-GO` or `PIVOT`) and `findings.basis` from its reply
- **[Stop: Market Analysis Go/No-Go]** — show the recommendation, its basis and the path of `summary.md`
- On `NO-GO` or `PIVOT`: ask the user whether to proceed anyway, pivot or stop
- On the user's decision to proceed: continue to producer-agent, passing that decision in its prompt

**Information to pass to market-analyst**:
```yaml
prompt_includes:
  - genre: from requirement-analyzer output
  - target_audience: from requirement-analyzer output
  - platform: from requirement-analyzer output
  - core_concept: user's game description
```

### Game Design Phase

Run the product phase from `workflow-gamedev`, "Flow", for the detected scenario and scale — its agents, their order, and its stops. What this command adds:

- **mid-game-designer** receives `depth` (`full` at large scale, `lite` at medium and small) and the `parts[]` proposal from requirement-analyzer. The approved Delivery Parts are the parts list for every later phase
- **Document reviews** (`workflow-orchestration`, "Document Review") use `doc_type: GDD`, `doc_type: FeatureSpec` with the spec's `depth`, and `doc_type: UXRD` over the UXRD and the design-system files it touched
- **Handoffs**: each agent's prompt names the paths of the documents it builds on — the GDD for the feature spec, the feature spec and art direction for the UXRD, every approved document for the Design Doc

### 3. Scope Change Detection

After requirement-analyzer returns, evaluate scope implications before proceeding:

#### Scope Dependency Analysis

requirement-analyzer reports a top-level `confidence` (`confirmed` | `provisional`) and, when provisional, the questions whose answers would move the scale:

```yaml
confidence: provisional
scopeDependencies:
  - question: "Does this change the save-file format?"
    impact: { if_yes: "large", if_no: "medium" }
    reason: "a persisted-data migration routes as Large regardless of file count"
  - question: "Does this touch the networked game-state contract?"
    impact: { if_yes: "large", if_no: "medium" }
    reason: "a breaking contract change is a Large-scale axis"
```

#### Decision Rules

| Condition | Action |
|---|---|
| `confidence: provisional` and any `scopeDependencies[].impact.if_yes` is a higher scale than the reported `scale` | **STOP** — Present the question with its `reason` at the requirements stop; a "yes" re-runs requirement-analyzer with the answer |
| `confidence: provisional` and no answer changes the scale | Proceed, carrying the questions into the feature spec's open items |
| `confidence: confirmed` | Proceed normally |
| `scaleRationale.decidingAxis` is not `files` | State it at the stop |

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

Run this check before any document is created: a scope change found after a Design Doc is written wastes the document.

### 4. Next Action Execution

Per the `workflow-gamedev` skill:
- Verify scale-based flow (Large/Medium/Small scale)
- Confirm autonomous execution mode conditions
- Recognize mandatory stopping points
- Invoke next sub-agent defined in flow

## Subagents Orchestration Guide Compliance Execution

**Pre-execution Checklist**:
- [ ] Confirmed relevant workflow-gamedev skill flow
- [ ] Identified current progress position
- [ ] Clarified next step
- [ ] Detected development mode (Full/Design Only/Prototype)
- [ ] Detected scenario (New Project/Existing Project)
- [ ] **Environment check**: Can I execute the commit cycle?
  - If commit capability unavailable → Escalate before autonomous mode
  - Other environments (tests, quality tools) → Subagents will escalate

**Required Flow Compliance**:
- Never skip the quality gate (`workflow-execution`, "Commit execution by strategy")
- Obtain user approval before Edit/Write/MultiEdit outside autonomous mode
- **All document operations (create/edit) MUST go through agents** — orchestrator never writes directly

## Sub-agent Invocation Constraint

Append to every sub-agent prompt:
```
[SYSTEM CONSTRAINT]
This agent operates within implement command scope. Use orchestrator-provided rules only.
```

## Mandatory Orchestrator Responsibilities

### Parts Loop

The parts list confirmed in the product phase — the feature spec's Delivery Parts section, at every scale — drives one loop in the list's dependency order. For each part:

1. **Technical phase**: design the part — `workflow-technical`, "Flow". `[Stop: Design Doc approval — part X]`.
2. **Execution phase**: plan → batch approval → execute phase by phase → post-implementation verification → Final Cleanup — `workflow-execution`, "One part at a time". The last part runs the feature run between its verification and its cleanup.

Then the next part.

Commit strategy is asked once per feature, before the first part's batch approval. The orchestrator does not add, merge, or rename parts: a change to the list returns to the product phase (`mid-game-designer` in `update` mode and feature spec re-approval).

### Execution Phase (per part)

`workflow-execution` owns every step below, with `gamedev-work-planner` as `{planner}`; follow it there rather than from memory:

- **Commit strategy** — asked once per feature, after feature spec approval and before the first part's batch approval ("Commit Strategy Selection"); `per-phase` commits per plan phase — the five game stages (Core Mechanics … QA) each hold one or more plan phases — and each phase's end is a `phase`-scope gate
- **Phase cycle** — for each plan phase: task-executor (`"Work plan: [path]. Phase: N."`) → escalation check → integration-test-reviewer when `requiresTestReview` → quality-fixer with `scope: phase` and that run's changed files → commit per strategy ("The Phase Cycle"). Never skip the escalation check or quality-fixer; never commit on `stub_detected`
- **Post-Implementation Verification** — code-reviewer on the part's file list, plus security-reviewer and test-auditor when the skill's conditions call for them, then at most two fix cycles. A `security-reviewer` `blocked` stops the run and goes to the user; candidate patterns go to the completion report
- **Feature run** — once, after the last part's verification: quality-fixer with `scope: feature` ("The Feature Run")
- **Final Cleanup** — after the part's last plan its `analysis/` directory is deleted; the feature spec, GDD, `docs/design-system/`, `docs/code-system/`, and every design document stay
- **Test skeleton paths** reach `gamedev-work-planner` per part

Append `[SYSTEM CONSTRAINT] This agent operates within implement command scope.` to each verifier prompt as well.

## Execution Method

All work is executed through sub-agents.
Sub-agent selection follows workflow-gamedev skill.
