---
name: implement
description: Orchestrate the complete implementation lifecycle from requirements to deployment
argument-hint: <feature description>
---

**Command Context**: Full-cycle implementation (requirements → design → planning → implementation → quality assurance). You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

Load before starting, and again after the conversation is compacted:
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-technical/SKILL.md`
- `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`

Follow the phase skills' flows step by step (`workflow-product` → `workflow-technical` → `workflow-execution`), stop at every `[Stop: ...]` marker, and enter autonomous mode only after the current part's batch approval.

## 1. Situation Assessment

Instruction: $ARGUMENTS

| Situation | Signal | Next action |
|---|---|---|
| Direct change | The request leaves nothing to decide, the whole edit fits in one message, and it changes no contract, stored data, access rule or documented requirement | "Direct Change" below |
| New requirements | No existing work on this request | requirement-analyzer |
| Flow continuation | Docs or a work plan for this request exist | Next step of the current phase skill's flow |
| Quality errors | Test, build or check failures | quality-fixer |
| Ambiguous | Several readings possible | Ask the user |

**On continuation** find the latest artifacts (PRD, UXRD, Design Doc, ADR, plan with its ticked items) and the parts list (PRD "Delivery Parts"). The current part is the first one not built (some plan item unticked); check whether it has an approved `design-{part}.md` and plan.

### Direct Change

1. `code-explorer` finds the place and any document that states the current behaviour. Show the user the exact edit and the reason for it.
   **[Stop: approval of the edit and its commit]**
2. Run the executor and quality-fixer pair for the code it touches: the executor in Fix Mode with the approved edit as `requiredFixes`, then the quality-fixer with `scope: phase` and the executor's files as `changedFiles`. Then commit.

When an agent does not complete its step, or the change grows beyond the approved edit, stop and tell the user. When the edit no longer meets the signal, start with requirement-analyzer.

## 2. Scale Check After requirement-analyzer

Before any document is written:

| Condition | Action |
|---|---|
| `confidence: provisional` and some `scopeDependencies[].impact.if_yes` is a higher scale than `scale` | Stop: ask that question with its `reason` at the requirement confirmation stop; a "yes" re-runs requirement-analyzer with the answer |
| `confidence: provisional`, no answer changes the scale | Proceed; the questions go to the PRD's Open Questions |
| `confidence: confirmed` | Proceed |

State a `decidingAxis` other than `files` at the stop (`workflow-product`, "Stop Points").

## 3. Parts Loop

For each part in the PRD's Delivery Parts, in dependency order:
1. Design it — `workflow-technical`, "Flow" → `[Stop: Design Doc approval — part X]`
2. Plan, batch approval, phase cycle, post-implementation verification, Final Cleanup — `workflow-execution`; the last part runs the feature run before its cleanup

Commit strategy is asked once, in the first part's batch approval. The executor/quality-fixer pair follows the part (`workflow-execution`, "Which agents run it"). Test skeleton paths reach the planner per part. The orchestrator never adds, merges or renames parts: a change to the list restarts from requirement-analyzer.

## Subagent Prompt Suffix

Append to every subagent prompt, verifiers included:
```
[SYSTEM CONSTRAINT]
This agent operates within implement command scope. Use orchestrator-provided rules only.
```
