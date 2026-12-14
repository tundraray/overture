---
name: front-reverse-design
description: Generate frontend Design Docs from existing codebase using existing PRD
argument-hint: <PRD name or path>
---

**Command Context**: Write frontend Design Docs from existing code against an existing PRD (from `/reverse-engineer` or written by hand). Target PRD: $ARGUMENTS

Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`.

## Step 0: Configuration

AskUserQuestion:
1. **PRD path** (not found → ask for the right one)
2. **Target path**: frontend directory or module to document
3. **Human review**: yes (recommended) / no (fully autonomous)

Output: `docs/features/{feature}/design-{part}.md`. Pass each step's JSON on as `$STEP_N_OUTPUT`.

## Step 1: Scope Discovery

```
subagent_type: scope-discoverer
prompt: |
  scope_type: design-doc
  existing_prd: $USER_PRD_PATH
  target_path: $USER_TARGET_PATH
  focus_area: frontend (React/TypeScript components, hooks, state management)
```

No components → ask the user for hints. Human review on → confirm the components.

## Steps 2-5: Per Component

Finish 2→5 for one component before the next.

**Step 2: Generate**
```
subagent_type: technical-designer-frontend
prompt: |
  Operation Mode: create
  Component: $COMPONENT_NAME
  Responsibility: $COMPONENT_RESPONSIBILITY
  Primary Files: $COMPONENT_PRIMARY_FILES
  Public Interfaces: $COMPONENT_PUBLIC_INTERFACES
  Dependencies: $COMPONENT_DEPENDENCIES
  Parent PRD: $USER_PRD_PATH
  Document current architecture. Do not propose changes.
```

**Step 3: Verify**
```
subagent_type: code-verifier
prompt: |
  doc_type: design-doc
  document_path: $STEP_2_OUTPUT
  code_paths: $COMPONENT_PRIMARY_FILES
```

**Step 4: Review** — the discrepancy list is passed as code evidence (`workflow-orchestration`, "Reviewers Are Cold Readers"):
```
subagent_type: document-reviewer
prompt: |
  doc_type: DesignDoc
  target: $STEP_2_OUTPUT
  review_scope: full
  Code verification evidence: $STEP_3_OUTPUT
```

**Step 5: Revise** when the verdict is `approved_with_conditions` or `needs_revision`, when `$STEP_3_OUTPUT` holds critical discrepancies, or when `consistencyScore` < 70:
```
subagent_type: technical-designer-frontend
prompt: |
  Operation Mode: update
  Existing Design Doc: $STEP_2_OUTPUT
  Review issues: [critical and important issues from $STEP_4_OUTPUT]
  Discrepancies: [critical and major from $STEP_3_OUTPUT]
```
Re-review and round cap: `workflow-orchestration`, "Revision Loop". A `rejected` verdict, a re-review that is not `approved`, or `consistencyScore` < 50 is flagged for human review, never auto-approved.

A component is done when its verdict is `approved` or `approved_with_conditions` and human review (if on) passed.

## Final Report

A table of components (Design Doc path, consistencyScore, verdict), then the critical discrepancies, undocumented features and items flagged for human review. A failed generation is logged, the run continues with the other components, and the failure is listed here.
