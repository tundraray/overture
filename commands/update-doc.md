---
name: update-doc
description: Update existing design documents (Design Doc, PRD, UXRD, design system, code system, ADR) with review workflow
argument-hint: <document-path-or-type>
---

# /update-doc Command

## Orchestrator Definition

### Core Identity
This command orchestrates the update of existing design documents. It NEVER edits documents directly — all modifications are delegated to specialized agents.

### Steps
1. Target document identification
2. Document type and layer determination
3. Change clarification (STOP for user input)
4. Document update via layer-appropriate agent
5. Code verification via code-verifier (Design Doc changes that name code), review via document-reviewer (skipped for a wording or detail fix), then approval (STOP for approval)
6. Consistency verification via design-sync (Design Doc whose changed contract another Design Doc shares)

## Requirements

- `$ARGUMENTS`: Document path or type (e.g., "docs/features/user-auth/design-core.md" or "Design Doc" or "PRD")
- If not provided, search `docs/` directory for existing documents and present list to user

## Workflow

### Step 1: Target Document Identification

**Think deeply** about which document the user wants to update.

If `$ARGUMENTS` is a file path → verify it exists
If `$ARGUMENTS` is a type name → search for matching documents:
```bash
# Search patterns by type
Design Doc: docs/features/*/design-*.md
PRD: docs/features/*/prd.md
UXRD: docs/features/*/uxrd.md
Design System: docs/design-system/**/*.md
Code System: docs/code-system/**/*.md
ADR: docs/adr/*.md
```

If multiple documents found → present list and **STOP** for user selection.
If no documents found → report and exit.

### Step 2: Document Type and Layer Determination

Determine the document type from path or content, then determine the layer to select the correct update agent:

| Path Pattern | Document Type | Update Agent | Review |
|---|---|---|---|
| `docs/features/*/design-*.md` | Design Doc | technical-designer or technical-designer-frontend | design-sync; document-reviewer |
| `docs/features/*/prd.md` | PRD | prd-creator | document-reviewer |
| `docs/features/*/uxrd.md` | UXRD | ux-designer | document-reviewer |
| `docs/design-system/**` | Design System | ux-designer | document-reviewer, as part of a UXRD |
| `docs/code-system/**` | Code System | technical-designer or technical-designer-frontend | document-reviewer, as part of a Design Doc |
| `docs/adr/*.md` | ADR | technical-designer or technical-designer-frontend | document-reviewer |

**Layer detection** (Design Doc and ADR only):

Read the document and determine its layer from content signals:
- **Frontend** (→ `technical-designer-frontend`): title/scope mentions React, components, UI, or frontend; or the file contains a component hierarchy, state management, or UI interaction sections
- **Backend** (→ `technical-designer`): all other cases (API, data layer, business logic, infrastructure)

Record the resolved agent as `$UPDATE_AGENT` and use it in Step 4.

**gamedev-overture**: read every agent, skill, and document name in this command as `workflow-orchestration`, "Gamedev Substitutions", maps it: a feature spec (`docs/game-design/features/*-spec.md`, `doc_type: FeatureSpec`) goes to `mid-game-designer`, a UXRD and the design system to `game-ui-designer`, and every Design Doc, ADR, or code-system file to `technical-designer`.

**Design system**: there is no separate review type for it. A change to `docs/design-system/` is reviewed as part of the UXRD it serves — the one whose Component Inventory links the changed file; when several do, ask the user in Step 3 which one carries the change. That UXRD records the change as a Key Decision.

**Code system**: likewise. A change to `docs/code-system/` is reviewed as part of the Design Doc it serves — the one whose Building-block Inventory links the changed pattern, or, for a candidate pattern confirmed from a completion report, the Design Doc of the part that introduced it; when several do, ask the user in Step 3 which one carries the change. That Design Doc records the change as a Key Decision, and the layer of that Design Doc picks `$UPDATE_AGENT`.

### Step 3: Change Clarification

**STOP** — Present current document summary and ask user:
- What specific changes are needed?
- Is this a minor update or a significant revision?
- Are there new requirements driving this change?

Record the user's response for the update agent.
Before Step 4, copy the document to the session scratchpad — the Step 5 review diffs against that copy (`workflow-orchestration`, "Keep the reviewed version"). For a design-system change, copy the UXRD and the design-system files being changed; for a code-system change, the Design Doc and the code-system files.

### Step 4: Document Update

Call the appropriate agent based on document type. A wording or detail fix that changes no requirement, decision or contract runs with `model: "sonnet"` (`workflow-orchestration`, "Model for Small Edits").

**For Design Doc:**
```yaml
subagent_type: $UPDATE_AGENT   # technical-designer or technical-designer-frontend, resolved in Step 2
prompt: "Operation Mode: update. Update the Design Doc at [path]. Required changes: [user's changes from Step 3]. Preserve existing approved content. Only modify sections affected by the changes. [SYSTEM CONSTRAINT] This agent operates within update-doc command scope. Do not create new documents or modify requirements."
```

**For PRD:**
```yaml
subagent_type: prd-creator
prompt: "Operation Mode: update. Depth: [the PRD's current depth]. Update the PRD at [path]. Required changes: [user's changes from Step 3]. Preserve existing structure and approved sections. [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

**For UXRD:**
```yaml
subagent_type: ux-designer
prompt: "Operation Mode: update. Update the UXRD at [path]. Required changes: [user's changes from Step 3]. [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

**For Design System:**
```yaml
subagent_type: ux-designer
prompt: "Operation Mode: update. Update the design system at [path(s) under docs/design-system/]. Required changes: [user's changes from Step 3]. Record the change as a Key Decision in the UXRD at [uxrd path]. [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

**For Code System:**
```yaml
subagent_type: $UPDATE_AGENT   # technical-designer or technical-designer-frontend, resolved in Step 2
prompt: "Operation Mode: update. Update the code system at [path(s) under docs/code-system/]. Required changes: [user's changes from Step 3]. Record the change as a Key Decision in the Design Doc at [design doc path]. [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

**For ADR:**
```yaml
subagent_type: $UPDATE_AGENT   # technical-designer or technical-designer-frontend, resolved in Step 2
prompt: "Operation Mode: update. Update the ADR at [path]. For minor changes: update relevant sections. For major changes: consider creating a new ADR that supersedes this one. Required changes: [user's changes from Step 3]. [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

### ADR-Specific Guidance

| Change Type | Action |
|---|---|
| Minor (typo, clarification) | Edit existing ADR in place |
| Moderate (new considerations) | Add new sections to existing ADR |
| Major (decision reversal) | Create new ADR with status "Supersedes ADR-XXX" |

### Step 5: Document Review

**For a Design Doc update whose changed text names code** (paths, endpoints, type names, config keys) — before the stop, invoke `code-verifier`:

```yaml
subagent_type: code-verifier
prompt: |
  doc_type: design-doc
  document_path: [path from Step 1]
  Verify the updated Design Doc against the current codebase.

  Verification focus: literal identifier referential integrity in the updated
  sections (paths, endpoints, type names, config keys).
  [SYSTEM CONSTRAINT] This agent operates within update-doc command scope.
```

Store output as `$CODE_VERIFICATION_OUTPUT`; show it at the stop, and pass it to `document-reviewer`, as evidence about the code (the one exception to cold reading — `workflow-orchestration`, "Reviewers Are Cold Readers").

Then review the change without asking (`workflow-orchestration`, "Document Review"), unless it is a wording or detail fix. A design-system or code-system change touches several documents and gets one review round over the set. Review call:

```yaml
subagent_type: document-reviewer
prompt: "target: [path]. doc_type: [DesignDoc|PRD|UXRD|ADR]. depth: [PRD depth] (PRD only). review_scope: changes. diff_base: [copy of the document taken before Step 4]. Code verification evidence: $CODE_VERIFICATION_OUTPUT (Design Doc only). [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

For a design-system change: `target: [uxrd path]; design-system files: [changed paths]`, `doc_type: UXRD`, and `diff_base` covers the copies of all of them. For a code-system change: `target: [design doc path]; code-system files: [changed paths]`, `doc_type: DesignDoc`, likewise.

A verdict other than `approved` follows `workflow-orchestration`, "Revision Loop": `approved_with_conditions` → one small-edit owner pass, no re-review; `needs_revision` → one owner pass, then one re-review with `review_scope: changes`, a `diff_base` copied before that pass, and the prior issues verbatim. A re-review that is not `approved`, or a `rejected` verdict → **STOP** and present issues to user.

**STOP** — Present the updated document at the stop per `workflow-orchestration`, "Explicit Stop Points", with the review verdict, the findings still open, and `$CODE_VERIFICATION_OUTPUT` (Design Doc only).

### Step 6: Consistency Verification (Design Doc only)

Only when the update changed a contract that another Design Doc of the feature shares:

```yaml
subagent_type: design-sync
prompt: "source_design: [path]. Compare against: [the Design Docs that share the changed contract]"
```

**IF conflicts found** → Present to user and **STOP**
**IF clean** → Report success

## Error Handling

| Error | Action |
|---|---|
| Document not found | Report and exit |
| Document type unrecognized | Ask user to specify type |
| Agent reports blocked status | Present blocker to user |
| Re-review not `approved` | Present unresolved issues to user |

## Completion Criteria

**REQUIRED** completion response:
```
Updated: [document path]
Type: [Design Doc / PRD / UXRD / Design System / ADR]
Changes: [summary of changes made]
Review: [approved / approved with notes / not reviewed (wording or detail fix)]
Consistency: [verified / N/A]
```

## Scope

**Scope**: Update existing documents only. This command does NOT create new documents — use `/design`, `/create-plan`, or `/implement` for document creation.

**Important**: This command does not propose transition to implementation phase. After update, the user decides next steps.
