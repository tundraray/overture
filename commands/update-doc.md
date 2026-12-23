---
name: update-doc
description: Update existing design documents (Design Doc, PRD, UXRD, design system, code system, ADR) with review workflow
argument-hint: <document-path-or-type>
---

# /update-doc Command

Orchestrates the update of an existing document; every edit runs in the owner agent (`workflow-orchestration`, "File Ownership by Agent"). Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`.

**Scope**: updates existing documents only — `/design`, `/create-plan` or `/implement` create new ones. It does not propose implementation afterwards.

`$ARGUMENTS`: a document path (`docs/features/user-auth/design-core.md`) or a type ("Design Doc", "PRD"). Without it, list the documents under `docs/` and ask.

## Step 1: Identify the Document

A path → check it exists. A type → glob:

| Type | Glob |
|---|---|
| Design Doc | `docs/features/*/design-*.md` (gamedev: `docs/mechanics/*/design-*.md`) |
| PRD | `docs/features/*/prd.md` |
| UXRD | `docs/features/*/uxrd*.md` (gamedev: `docs/mechanics/*/uxrd*.md`, `docs/ui/*.md`) |
| Design System | `docs/design-system/**/*.md` |
| Code System | `docs/code-system/**/*.md` |
| ADR | `docs/adr/*.md` |

Several found → **STOP** for the user's pick. None → report and exit.

## Step 2: Type and Update Agent

| Document | Update agent | Reviewed as |
|---|---|---|
| Design Doc | `$UPDATE_AGENT` | DesignDoc; design-sync when a shared contract changed |
| PRD | prd-creator | PRD |
| UXRD | ux-designer | UXRD |
| Design System | ux-designer | part of the UXRD it serves |
| Code System | `$UPDATE_AGENT` | part of the Design Doc it serves |
| ADR | `$UPDATE_AGENT` | ADR |

`$UPDATE_AGENT` is `technical-designer-frontend` when the document's scope is React, components, UI or frontend (component hierarchy, state management, UI interaction sections), otherwise `technical-designer`. For the code system, the serving Design Doc's layer decides.

**Serving document.** A design-system change belongs to the UXRD screen file whose Elements link the changed file; a code-system change to the Design Doc whose Building-block Inventory links the changed pattern (for a candidate pattern from a completion report, the Design Doc of the part that introduced it). When several qualify, ask in Step 3. A UXRD records the change as a Key Decision. A Design Doc records it only until its part is built; after that, only the code system changes.

**gamedev-overture**: names map per `workflow-orchestration`, "Gamedev Substitutions": a feature spec (`docs/mechanics/*/*-spec.md`, `doc_type: FeatureSpec`) → `mid-game-designer`; UXRD and design system → `game-ui-designer`; Design Doc, ADR, code system → `technical-designer`.

## Step 3: Clarify the Change

**STOP** — show a short summary of the document and ask what changes, how large, and which new requirement drives it. Then copy the document (plus the serving UXRD/Design Doc and the system files being changed) to the session scratchpad as the review's `diff_base` (`workflow-orchestration`, "Keep the reviewed version").

## Step 4: Update

One owner call. A wording or detail fix that changes no requirement, decision or contract runs with `model: "sonnet"` (`workflow-orchestration`, "Model for Small Edits").

```yaml
subagent_type: [update agent from Step 2]
prompt: "Operation Mode: update. Update the [type] at [path]. Required changes: [user's answer from Step 3]. [per-type line] [SYSTEM CONSTRAINT] This agent operates within update-doc command scope. Do not create new documents or modify requirements."
```

Per-type line:
- Design Doc: "Preserve approved content; modify only the sections the change affects."
- PRD: "Depth: [current depth]. Preserve the structure and approved sections."
- Design System, and Code System until the part is built: "Record the change as a Key Decision in [serving UXRD / Design Doc path]."
- Code System after the build: "Change only `docs/code-system/`."
- ADR: "When the decision stays the same, edit the ADR in place. When it changes, write a new ADR that supersedes it." After the user approves a new ADR, its author sets its status to Accepted.

A designer call also passes `Part: [name]`: the part of the document, of its serving Design Doc, or of the design that made the ADR's decision.

For a PRD drop "or modify requirements" from the constraint; for an ADR whose decision changes drop "create new documents or".

## Step 5: Verify and Review

**Design Doc whose changed text names code** (paths, endpoints, type names, config keys) → first:

```yaml
subagent_type: code-verifier
prompt: "doc_type: design-doc. document_path: [path]. Verify the updated sections against the current codebase: literal identifier referential integrity (paths, endpoints, type names, config keys). [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

Keep the result as `$CODE_VERIFICATION_OUTPUT`; it goes to the reviewer as code evidence (`workflow-orchestration`, "Reviewers Are Cold Readers") and to the stop.

Then review per `workflow-orchestration`, "Document Review" (none for a wording or detail fix; one round over the set for a design-system or code-system change):

```yaml
subagent_type: document-reviewer
prompt: "target: [path]. doc_type: [DesignDoc|PRD|UXRD|ADR]. depth: [PRD only]. review_scope: changes. diff_base: [Step 3 copy]. Code verification evidence: $CODE_VERIFICATION_OUTPUT (Design Doc only). [SYSTEM CONSTRAINT] This agent operates within update-doc command scope."
```

Design-system change: `target: [screen file paths]; design-system files: [changed paths]`, `doc_type: UXRD`. Code-system change: `target: [design doc path]; code-system files: [changed paths]`, `doc_type: DesignDoc`. `diff_base` covers the copies of all of them.

Verdicts follow `workflow-orchestration`, "Revision Loop".

## Step 6: Consistency (Design Doc only)

Only when the update changed a contract another Design Doc of the feature shares:

```yaml
subagent_type: design-sync
prompt: "source_design: [path]. Compare against: [the Design Docs that share the changed contract]"
```

## Step 7: Approval

**STOP** per `workflow-orchestration`, "Explicit Stop Points", with the verdict, open findings, conflicts and `$CODE_VERIFICATION_OUTPUT`.

## Errors

Document not found → report and exit. Type unrecognized → ask. Agent `blocked` → present the blocker.

## Completion

```
Updated: [path]
Type: [Design Doc / PRD / UXRD / Design System / Code System / ADR]
Changes: [one line]
Review: [approved / approved with notes / not reviewed (wording or detail fix)]
Consistency: [verified / N/A]
```
