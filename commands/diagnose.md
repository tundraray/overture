---
name: diagnose
description: Investigate problem, verify findings, and derive solutions
argument-hint: <problem description>
---

**Command Context**: Find the root cause of a problem and present solutions. You orchestrate investigator → verifier → solver, passing each only the previous step's JSON. Append to every subagent prompt of Steps 0-4: `[SYSTEM CONSTRAINT] This agent operates within diagnose command scope.`

Target problem: $ARGUMENTS

## Step 0: Structure the Problem

1. **Type**: *change failure* (something changed before it broke) or *new discovery*. Unsure → ask whether anything changed right before. For a change failure, ask (AskUserQuestion) what changed, what broke and what links them, when unclear.
2. **rule-advisor**: `prompt: "Identify the essence and required rules for this problem: [user's report]"`. Take `metaCognitiveGuidance.taskEssence`, `selectedRules` and `warningPatterns`.
3. The investigator prompt carries the essence, a short summary of the selected rules, and `investigationFocus` — the warning patterns rewritten as the points this investigation could confuse or miss. For a change failure add: analyse the change, what it shares with the broken area, and whether it is a correct fix or a new bug (with the comparison baseline).

## Step 1: Investigate

`investigator`: `prompt: "Comprehensively collect information related to the following phenomenon. Phenomenon: [user's report]"` plus the Step 0 items.

## Step 2: Check the Investigation

The JSON must hold `comparisonAnalysis`, a `causalChain` reaching its stop condition and a `causeCategory` per hypothesis, and cover every `investigationFocus` item. Missing → re-run the investigator naming the gaps.

`causeCategory: design_gap` or `recurrenceRisk: high` → before the verifier, ask (AskUserQuestion) "A design-level issue was detected. How should we proceed?" — A: fix within the current design; B: include design reconsideration (then `includeRedesign: true` to the solver).

## Step 3: Verify

`verifier`: `prompt: "Verify the following investigation results. Investigation results: [investigator JSON]"`. The verifier sets `confidence`.

## Step 4: Solve

```
subagent_type: solver
prompt: Derive solutions based on the following verified conclusion.
Causes: [conclusion.causes]
Causes relationship: [causesRelationship]
Confidence: [confidence]
User report: [user's report]
Impact analysis: [investigator's impactAnalysis]
includeRedesign: [true if the user chose B]
```

Below `high` confidence: back to Step 1 with `conclusion.recommendedVerification` as `investigationFocus`, at most 2 more iterations; then ask the user whether to keep investigating or act at the current confidence.

## Step 5: Report

```
## Diagnosis Result
Causes: [list] (relationship: [independent/dependent/exclusive])
Investigation: [scope]; not reached: [unexploredAreas]; extra iterations: [0-2]; alternative hypotheses: [n]
Recommended solution: [solution] — rationale: [why]
Steps: 1. … 2. …
Alternatives: [list]
Residual risks: [solver's residualRisks]
Verify after the fix: [items]
```

When the user asks for the fix, follow `${CLAUDE_PLUGIN_ROOT}/commands/implement.md` with the user's report, the causes and the chosen solution with its steps as the instruction.
