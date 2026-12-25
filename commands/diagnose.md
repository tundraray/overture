---
name: diagnose
description: Find and verify the cause of a problem, then derive solutions when the user wants a fix
argument-hint: <problem description>
---

**Command Context**: Find the root cause of a problem, show the diagnosis, and derive solutions only when the user asks for them. You orchestrate investigator → verifier → solver, passing each only the previous step's JSON. Append to every subagent prompt of Steps 0-5: `[SYSTEM CONSTRAINT] This agent operates within diagnose command scope.`

Target problem: $ARGUMENTS

## Step 0: Structure the Problem

1. **Type**: *change failure* (something changed before it broke) or *new discovery*. Unsure → ask whether anything changed right before. For a change failure, ask (AskUserQuestion) what changed, what broke and what links them, when unclear.
2. **rule-advisor**: `prompt: "Identify the essence and required rules for this problem: [user's report]"`. Take `metaCognitiveGuidance.taskEssence`, `selectedRules` and `warningPatterns`.
3. The investigator prompt carries the essence, a short summary of the selected rules, and `investigationFocus` — the warning patterns rewritten as the points this investigation could confuse or miss. For a change failure add: analyse the change, what it shares with the broken area, and whether it is a correct fix or a new bug (with the comparison baseline).

## Step 1: Investigate

`investigator`: `prompt: "Comprehensively collect information related to the following phenomenon. Phenomenon: [user's report]"` plus the Step 0 items.

## Step 2: Check the Investigation

The JSON must hold `comparisonAnalysis`, a `causalChain` reaching its stop condition and a `causeCategory` per hypothesis, and cover every `investigationFocus` item. Missing → re-run the investigator naming the gaps.

## Step 3: Verify

`verifier`: `prompt: "Verify the following investigation results. Investigation results: [investigator JSON]"`. The verifier sets `confidence`.

Below `high` confidence: back to Step 1 with `conclusion.recommendedVerification` as `investigationFocus`, at most 2 more iterations; then go on at the current confidence.

## Step 4: Show the Diagnosis and Stop

```
## Diagnosis
Problem: [phenomenon] — affects: [problemSummary.scope]
Causes: [list with status] (relationship: [independent/dependent/exclusive])
Confidence: [confidence] — [confidenceRationale]
Same pattern elsewhere: [impactScope]; recurrence risk: [recurrenceRisk]
Investigation: [scope]; not reached: [unexploredAreas]; extra iterations: [0-2]; alternative hypotheses: [n]
```

Ask the user (AskUserQuestion) what to do with it:
- **Derive solutions** → Step 5.
- **Derive solutions with design reconsideration**, offered when `causeCategory` is `design_gap` or `recurrenceRisk` is `high` → Step 5 with `includeRedesign: true`.
- **Investigate further**, offered below `high` confidence → Step 1 with `conclusion.recommendedVerification` as `investigationFocus`.
- **Leave it** → the command ends with the diagnosis.

## Step 5: Solve

```
subagent_type: solver
prompt: Derive solutions based on the following verified conclusion.
Causes: [conclusion.causes]
Causes relationship: [causesRelationship]
Confidence: [confidence]
User report: [user's report]
Impact analysis: [investigator's impactAnalysis]
includeRedesign: [true when the user chose design reconsideration]
```

## Step 6: Report

```
## Solutions
Recommended solution: [solution] — rationale: [why]
Steps: 1. … 2. …
Alternatives: [list]
Residual risks: [solver's residualRisks]
Verify after the fix: [items]
```

When the user asks for the fix, follow `${CLAUDE_PLUGIN_ROOT}/commands/implement.md` with the user's report, the causes and the chosen solution with its steps as the instruction.
