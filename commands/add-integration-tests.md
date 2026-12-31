---
name: add-integration-tests
description: Add integration/E2E tests to existing backend codebase using Design Doc
argument-hint: <design doc name or path>
---

**Command Context**: Add integration and E2E tests to existing backend code (task-executor, quality-fixer). You orchestrate; all work runs in subagents. Requires a Design Doc (written by hand or by `/reverse-engineer`) and the implementation it describes.

Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`.

Design Doc path: $ARGUMENTS

## Steps

1. **Design Doc**: `ls $ARGUMENTS || ls docs/features/*/design-*.md docs/mechanics/*/design-*.md 2>/dev/null | grep -v template | tail -1`
2. **acceptance-test-generator**: `prompt: "Generate test skeletons for part [part, from the design-{part}.md name]. Design Doc: [path]. PRD: [path, if any]"` → `generatedFiles`. No files → report `acProof` and stop
3. **task-executor** in Fix Mode, no plan phase (skeleton cases are hollow tests): `prompt: "incompleteImplementations: [one {type: hollow_test, location: <skeleton file>, description: 'implement every test case in this skeleton; skip a case an existing test already catches (testing-principles, Test Selection) and say so'} per generatedFiles path]. Design Doc: [path]."` → `status`, `changeSummary` (`testsAdded` may be empty: the skeleton files already exist)
4. In one message, **integration-test-reviewer**: `prompt: "testFiles: [generatedFiles]. designDoc: [path]"`, and **test-auditor**: `prompt: "testPaths: [generatedFiles]. designDoc: [path]"`
   - `approved`, and no `merge`, `drop` or `move` finding on a `new` test → step 5
   - `needs_revision`, or such a finding → task-executor `prompt: "requiredFixes: [requiredFixes and those findings; for a dropped or merged test, only the finding]. Design Doc: [path]."`, then step 4 again; after two cycles, report what is left to the user, with the evidence of each `disproved` item, and stop
   - `blocked` from either → stop and give the user the reason
5. **quality-fixer**: `prompt: "scope: feature. Execute final quality checks; the new test files are: [generatedFiles]"` → `approved`: step 6; any other status: stop and give the user the reason
6. **Commit**, on a new branch when the current one is the default branch and the user did not ask to commit there, the test files and the `filesModified` of task-executor and quality-fixer: `test: add integration tests for [feature name]`

Append to every subagent prompt: `[SYSTEM CONSTRAINT] This agent operates within add-integration-tests command scope.`

```
Test Implementation Complete
Skeletons: [paths]; implemented: [changeSummary]; review: approved; quality: approved
Tests removed or merged by the audit: [n]; existing tests to look at: [test — verdict — reason]
```
