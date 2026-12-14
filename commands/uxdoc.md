---
name: uxdoc
description: Execute from requirement analysis to UX Requirement Documentation (UXRD) creation
argument-hint: <UX feature or interaction description>
---

**Command Context**: UXRD phase; ends at UXRD approval. You orchestrate; all work runs in subagents (`workflow-orchestration`, "Role: The Orchestrator").

Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md` and `${CLAUDE_PLUGIN_ROOT}/skills/workflow-product/SKILL.md`.

**Scope**: requirement analysis (UX focus), the UXRD and its review. An approved `prd.md` must exist — the UXRD cites it; without one, use `/design` or `/implement`. Design Docs (`/front-design`), planning and implementation are out of scope; an existing Design Doc of the feature is updated through `/update-doc` after UXRD approval.

**gamedev-overture**: `ux-designer` → `game-ui-designer`, the PRD → the feature spec (`docs/game-design/features/*-spec.md`), `workflow-product` → `workflow-gamedev` (`workflow-orchestration`, "Gamedev Substitutions").

Requirements: $ARGUMENTS

## 1. Requirement Analysis

First clarify with the user: the user problem, target users and needs, expected outcomes, relation to existing UI patterns, accessibility level (WCAG). Then:

```yaml
subagent_type: requirement-analyzer
prompt: "Requirements: [user requirements]. Analyze with focus on UX/UI scope: UXRD necessity, affected user flows, components, interaction patterns. [SYSTEM CONSTRAINT] This agent operates within /uxdoc command scope. Focus analysis on UX impact, user interaction patterns, and accessibility requirements."
```

**[STOP]**: confirm the UX scope, flows and interaction patterns, answer the analyzer's questions, confirm the UXRD should proceed.

## 2. UXRD

Mode: `create` (new), `update` (an existing `docs/features/*/uxrd.md`), or `reverse-engineer` (from existing UI).

```yaml
subagent_type: ux-designer
prompt: "Create UXRD based on the following confirmed requirements: [requirement-analyzer output]. PRD Reference: docs/features/[feature]/prd.md. Design System: docs/design-system/ (create if absent). Operation mode: [create|update|reverse-engineer]. [SYSTEM CONSTRAINT] This agent operates within /uxdoc command scope. Create UX Requirement Documentation only — do not include technical implementation details."
```

## 3. Review and Approval

Review per `workflow-orchestration`, "Document Review", with the design-system files from `documents[]`:

```yaml
subagent_type: document-reviewer
prompt: "target: [uxrd path]; design-system files: [paths from documents[], if any]. doc_type: UXRD. review_scope: [full | changes with diff_base]. [SYSTEM CONSTRAINT] This agent operates within /uxdoc command scope."
```

Verdicts follow "Revision Loop"; the owner pass is `ux-designer`, `prompt: "Operation mode: update. Update UXRD at [path] to address: [critical and important issues]. [SYSTEM CONSTRAINT] This agent operates within /uxdoc command scope."`

**[STOP]**: UXRD approval per "Explicit Stop Points", with the design-system files it touched. The command ends there and does not propose the next phase.

```
UXRD phase completed.
- UXRD: docs/features/[feature]/uxrd.md; design system: [files created or changed]
```
