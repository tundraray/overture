---
name: reverse-engineer
description: Generate PRD and Design Docs from existing codebase through discovery, generation, verification, and review workflow
argument-hint: <target path or module scope>
---

**Command Context**: Write documentation from existing code. Target: $ARGUMENTS

Before starting, and again after the conversation is compacted, load `${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/SKILL.md` and `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`.

**gamedev-overture**: no agent writes a feature spec from code, so Phase 1 is skipped, Step 0 offers Design Docs only, and Phase 2 runs against the existing feature spec (`docs/mechanics/{mechanic}/{mechanic}-spec.md`) wherever a step says PRD (`workflow-orchestration`, "Gamedev Substitutions"). No feature spec for the target → stop and ask the user to write one first.

## Step 0: Configuration

AskUserQuestion:
1. **Target path** to document
2. **Depth**: PRD only, or PRD + Design Docs
3. **Reference architecture**: layered / mvc / clean / hexagonal / none
4. **Human review**: yes (recommended) / no (fully autonomous)

Outputs: `prd.md` and `design-{part}.md` in the feature folder. Pass each step's JSON on as `$STEP_N_OUTPUT`.

## Phase 1: PRD

### Step 1: Scope Discovery

```
subagent_type: scope-discoverer
prompt: |
  scope_type: prd
  target_path: $USER_TARGET_PATH
  reference_architecture: $USER_RA_CHOICE
  focus_area: $USER_FOCUS_AREA (if specified)
```

No units → ask the user for hints. Human review on → confirm the units.

### Steps 2-5: Per Unit

Finish 2→5 for one unit before the next.

**Step 2: Generate**
```
subagent_type: prd-creator
prompt: |
  Operation Mode: reverse-engineer
  Depth: full
  External Scope Provided: true
  Feature: $UNIT_NAME
  Description: $UNIT_DESCRIPTION
  Related Files: $UNIT_RELATED_FILES
  Entry Points: $UNIT_ENTRY_POINTS
  Skip independent scope discovery; write the final PRD from the code within this scope.
```

**Step 3: Verify**
```
subagent_type: code-verifier
prompt: |
  doc_type: prd
  document_path: $STEP_2_OUTPUT
  code_paths: $UNIT_RELATED_FILES
```

**Step 4: Review** — the discrepancy list is passed as code evidence (`workflow-orchestration`, "Reviewers Are Cold Readers"):
```
subagent_type: document-reviewer
prompt: |
  doc_type: PRD
  depth: full
  target: $STEP_2_OUTPUT
  review_scope: full
  Code verification evidence: $STEP_3_OUTPUT
```

**Step 5: Revise** when the verdict is `approved_with_conditions` or `needs_revision`, when `$STEP_3_OUTPUT` holds critical discrepancies, or when `consistencyScore` < 70:
```
subagent_type: prd-creator
prompt: |
  Operation Mode: update
  Depth: full
  Existing PRD: $STEP_2_OUTPUT
  Review issues: [critical and important issues from $STEP_4_OUTPUT]
  Discrepancies: [critical and major from $STEP_3_OUTPUT]
```
Re-review and round cap: `workflow-orchestration`, "Revision Loop". A `rejected` verdict, a re-review that is not `approved`, or `consistencyScore` < 50 is flagged for human review, never auto-approved.

A unit is done when its verdict is `approved` or `approved_with_conditions` and human review (if on) passed.

## Phase 2: Design Docs (only if requested)

### Step 6: Scope Discovery (per approved PRD)

```
subagent_type: scope-discoverer
prompt: |
  scope_type: design-doc
  existing_prd: $APPROVED_PRD_PATH
  target_path: $PRD_RELATED_PATHS
  reference_architecture: $USER_RA_CHOICE
```

No components → ask the user for hints. Assign each component to the part of the PRD's Delivery Parts that covers it; without a parts list, name one part. One part gets one Design Doc.

### Steps 7-10: Per Part

Take the parts in dependency order. Same loop as Steps 2-5:
- **Step 7**: `technical-designer`, `Operation Mode: create`, with `Part: $PART_NAME`, the Design Doc paths of its `dependsOn` parts, the Component, Responsibility, Primary Files, Public Interfaces and Dependencies of each component of the part (from `$STEP_6_OUTPUT`) and `Parent PRD: $APPROVED_PRD_PATH`; "Document current architecture. Do not propose changes."
- **Step 8**: `code-verifier`, `doc_type: design-doc`, `code_paths`: the Primary Files of the part's components
- **Step 9**: `document-reviewer`, `doc_type: DesignDoc`, `review_scope: full`, code evidence `$STEP_8_OUTPUT`
- **Step 10**: `technical-designer`, `Operation Mode: update`, `Part: $PART_NAME`, under the Step 5 conditions

## Final Report

A table of generated documents (type, path, consistencyScore, verdict), then the critical discrepancies, undocumented features and items flagged for human review. A failed generation is logged, the run continues with the other units, and the failure is listed here.
