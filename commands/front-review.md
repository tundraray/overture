---
name: front-review
description: Design Doc compliance validation with optional auto-fixes
argument-hint: (no arguments - reviews current implementation)
---

**Command Context**: Post-implementation Design Doc compliance check for React/TypeScript frontend, with optional fixes. You orchestrate; all work runs in subagents.

Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md` and `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md`.

Design Doc (most recent if omitted): $ARGUMENTS

## Step 1: Inputs
```bash
ls docs/features/*/design-*.md | grep -v template | tail -1   # Design Doc
git diff --name-only main...HEAD                              # implementation files
ls docs/code-system/README.md 2>/dev/null                     # code system, if any
```

## Step 2: Verify

- **code-reviewer**: `prompt: "Design Doc Path: [path]. Implementation Files: [diff list]. Code System Path: docs/code-system/ (when found)"`
- **security-reviewer**, in the same message, only under `workflow-execution`'s condition for it ("Post-Implementation Verification"): `prompt: "Review security compliance for [diff list]. Design Doc: [path]"`. A `blocked` verdict makes the result `needs-redesign` whatever the compliance rate
- **test-auditor**, in the same message, only when the diff list holds test files: `prompt: "testPaths: [test files of the diff list]. designDoc: [path]. codePaths: [the other files of the diff list]"`

## Step 3: Verdict

Pass at 70%+ for a prototype, 90%+ for production; critical items (security and the like) are required at any rate. Below the bar, when code-reviewer reports a `bug` or an unfulfilled item, when security-reviewer returns `needs_revision`, or when test-auditor reports a `merge`, `drop` or `move` on a `new` test:
```
Validation Result: [X]% compliance
Unfulfilled items: [list]
Bugs: [list]
Excess tests: [test — verdict — reason]
Execute fixes? (y/n)
```

## Step 4: Fix (on `y`)

1. **rule-advisor**: the essence of the fix (symptom vs root cause)
2. **task-executor-frontend** in Fix Mode, no plan phase: `prompt: "Design Doc: [path]. requiredFixes: [code-reviewer's unfulfilledItems and qualityIssues, security-reviewer's confirmed_risk and defense_gap findings, and test-auditor's merge, drop and move findings on new tests, as returned]"` — `candidatePatterns` stay out
3. **quality-fixer-frontend**: `prompt: "scope: change. changedFiles: [files the fix changed]"`
4. Run again each verifier whose findings were fixed or returned in `disproved`, on the diff list and the files the fix changed, told to read the callers of what it changed

Fixable here: unimplemented acceptance criteria, excess new tests, security findings, error handling, contract definitions, bugs, conformance fixes with a named target (a duplicate replaced by the existing block, an instance brought to its cited pattern). Not fixable here: changes to the documented business logic or the architecture, Design Doc gaps, code-system changes (a candidate pattern reaches the catalogue only through `/update-doc`).

Append to every subagent prompt: `[SYSTEM CONSTRAINT] This agent operates within front-review command scope.`

## Step 5: Report
```
Compliance: [X]% → [Y]%
Remaining issues: [items needing manual work]
Disproved findings: [item — evidence]
Existing tests to merge, drop or move (your decision): [test — verdict — reason]
Security notes: [`hardening` and `policy` findings, accepted risks included]
Candidate patterns (confirm via /update-doc, code system): [name — shape — locations]
```
