---
name: workflow-product
description: This skill governs the product phase of a workflow — turning a request into agreed requirements, a PRD, and a UXRD before any technical design begins. Automatically loaded when analyzing requirements, creating or updating a PRD or UXRD, or when "requirements", "product scope", "user value", "PRD", or "UXRD" are mentioned.
---

# Product Phase

The product phase answers **what to build and why**, and ends when requirements and user experience are agreed. Shared mechanics live in `workflow-orchestration`; technical design follows in `workflow-technical`.

## Scope

**In scope**: requirement analysis and scale determination, the split into parts and its confirmation, PRD creation and review, UXRD creation and review, and the stop points that gate each.

**Out of scope**: architecture decisions, interface definitions, data models, implementation planning — all `workflow-technical`. When a product question can only be settled by a technical fact ("is this even feasible?"), record it as an open question and resolve it in the technical phase rather than pre-deciding the design here.

## Before the First Agent

Locate any existing PRD or UXRD for this feature (glob `docs/features/*/prd.md`, `docs/features/*/uxrd*.md`): an existing document is updated, and starting without it produces a second one, neither of them authoritative.

## Flow

The flow is the same shape at every scale — a PRD is always written — and differs in the PRD's depth (`documentation-criteria`, "PRD depth") and in whether a UXRD follows. Scale comes from `task-analyzer`'s five-axis assessment, not from file count alone — see `workflow-orchestration`, "Scale Determination".

### Large and medium scale

1. **requirement-analyzer** → requirement analysis + check for an existing PRD + part proposal (at medium, rarely more than two parts)
   **[Stop: requirement confirmation / question handling]**
2. **prd-creator** (`depth: full` at large, `lite` at medium; `update` when a PRD already covers the feature) → PRD with the **Delivery Parts** section that refines the proposal, then its review
   **[Stop: PRD approval — includes the parts split]**
3. **ux-designer** → UXRD (when the work changes what the user can do on a screen), creating or extending the project design system in `docs/design-system/` with it, then its review. When only the look changes, it updates the component specs
   **[Stop: UXRD approval — includes the design-system files it touched]**

→ hand off to `workflow-technical`

### Small scale

1. **requirement-analyzer** → requirement analysis + single-part proposal
   **[Stop: requirement confirmation / question handling]**
2. **prd-creator** (`depth: lite`) → a short PRD: the requirement, its acceptance criterion, one part, then its review
   **[Stop: PRD approval]**
3. *[Only when the look changes and the project has a design system]* **ux-designer** → the component specs, then their review
   **[Stop: approval of the design-system files]**

No UXRD, no technical documents → `workflow-execution` for a simplified plan.

A lite PRD for a two-file fix is a page: the acceptance criterion and the part name, which the plan's work items cite.

## Parts

Criteria, the record format, and who proposes, refines, and confirms the split: `documentation-criteria`, "Parts".

Present the split as a decision at the PRD stop, not as a line in a summary: name each part, what it covers, and what it depends on, and offer the alternative — fewer parts, or a different seam. One part is a legitimate answer and the common one; the question put to the user is whether the proposed seam is real.

## Stop Points

Review, revision and the stop itself: `workflow-orchestration`, "Document Review", "Revision Loop" and "Explicit Stop Points". The owners in this phase are `prd-creator` (PRD) and `ux-designer` (UXRD).

| Stop | After | What the user decides |
|------|-------|----------------------|
| Requirement confirmation | requirement-analyzer | Whether the understood scope and scale match intent; answers to open questions; a first look at the proposed parts |
| PRD approval | the PRD's review completes | Whether the requirements are right, and whether the Delivery Parts split is the right one — every scale |
| UXRD approval | the UXRD's review completes | Whether the flows and states are right, and the design-system foundations and components the UXRD created or changed — only when a UXRD or a design-system file was written |

Each stop happens **once per feature**. Per-part stops begin in the technical phase.

When `requirement-analyzer` reports a `decidingAxis` other than `files`, state it at the confirmation stop: "2 files but routed as Large because this is a breaking contract change" is information the user needs in order to approve or override the routing.

## Requirement Changes

**Stop the flow and return to requirement-analyzer** when a user response matches `workflow-orchestration`, "Requirement Change Detection During Flow", or contains:
- A change to which parts exist or what they cover — a PRD change, through `prd-creator` in `update` mode and PRD re-approval

Restart from `requirement-analyzer` with the integrated requirements rather than patching the current document. A change that arrives during execution is applied as `workflow-execution`, "Resuming after a stop that changes documents", describes. Two things survive a restart: an already implemented part is **frozen** (its code is committed; a change to it is a new feature), and a part whose requirements the change does not touch keeps its approved design.

## Handoff to `workflow-technical`

The phase hands over once the requirements are confirmed, the PRD (and the UXRD, when one is written) is approved, and every open question is written down. **Payload** — paths, not a summary:

| Item | Form |
|------|------|
| PRD | `docs/features/{feature}/prd.md`, with its depth |
| UXRD | `docs/features/{feature}/uxrd*.md` and `docs/design-system/`, or "no UXRD" |
| Parts list | `{name, covers, cutAlong, dependsOn}` per part, in dependency order — copied from the PRD's Delivery Parts section. `cutAlong` is what the technical phase routes on (`frontend` → `technical-designer-frontend` and `ui-analyzer`) |
| Scale | `{small\|medium\|large}` plus `decidingAxis` |
| Open questions | List of `question → decision it blocks → owner` |
