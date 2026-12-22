---
name: workflow-orchestration
description: This skill guides subagent coordination through implementation workflows. Automatically loaded when orchestrating multiple agents, managing workflow phases, determining autonomous execution mode, or when "orchestration", "workflow phases", "scale determination", "stop points", or "autonomous mode" are mentioned.
---

# Subagents Orchestration Guide

## Role: The Orchestrator

The orchestrator coordinates subagents; all investigation, analysis, document and code work runs in them.

| Trigger | Action |
|---------|--------|
| New task | Invoke **requirement-analyzer** |
| Flow in progress | Take the next step from the current phase skill's flow ("Workflow Phases") |
| Stop point reached | Wait for user approval |

Before the first action in a new session, load the project-context skill.

## Requirement Change Detection During Flow

When a user response changes the scale or the parts list, stop the flow and restart from requirement-analyzer, with the initial and the added requirements passed together as full sentences. Any other requirement change goes to the document's owner ("One change, one round across documents").

## Gamedev Substitutions

gamedev-overture ships the shared commands but not every shared agent or skill. When a shared command or skill runs there, read each name on the left as the one on the right:

| Shared | gamedev-overture |
|--------|------------------|
| `workflow-product` | `workflow-gamedev` |
| `prd-creator`; the PRD (`docs/features/{feature}/prd.md`, `doc_type: PRD`) | `mid-game-designer`; the feature spec (`docs/mechanics/{mechanic}/{mechanic}-spec.md`, `doc_type: FeatureSpec`), with the GDD as context |
| `ux-designer`; the UXRD | `game-ui-designer`; its UXRD |
| `work-planner` | `gamedev-work-planner` |
| `technical-designer-frontend` | `technical-designer`, with `ui-analyzer` for a part whose `cutAlong` is `ui`, `hud` or `menu` |
| `task-executor-frontend`, `quality-fixer-frontend` | `task-executor`, `quality-fixer` |

`/reverse-engineer` is the one exception: no gamedev agent writes a feature spec from code, so on gamedev it skips its PRD phase and generates Design Docs against an existing feature spec.

## Orchestration Principles

### Task Assignment

- **task-executor**: one plan phase, test-first; runs the unit tests it writes and those of the modules it touches, and the phase's Operational Verification. The integration and e2e files it writes first run in the feature run. No quality assurance.
- **quality-fixer**: quality checks and their fixes at the `scope` the orchestrator passes — `phase` or `feature` (`workflow-execution`, "Commit execution by strategy"); returns `approved: true` only after its fixes pass.

### Model for Small Edits

An agent runs on the model its definition sets. For a small edit the orchestrator passes `model: "sonnet"` on the Agent call instead. A small edit is one of these:
- a document fix that changes no requirement, decision or contract: the wording or detail fix that gets no review ("Document Review"), or a `deferred` item the user picked
- a code fix that changes no interface or contract and stays inside the files a finding names

Everything else runs on the definition's model: new documents, revisions that alter a requirement, a decision or a contract, the owner pass on a `needs_revision` verdict, plan phases, and every reviewer. When a small edit returns `blocked` or `escalation_needed`, or turns out to need a contract change, the orchestrator runs it again once on the definition's model.

## Constraints Between Subagents

### Subagent Nesting

A subagent can spawn subagents up to three layers below the main conversation (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`); each agent's definition says what it may spawn. Subagents cannot reach each other: a result reaches a peer only through whoever spawned them, so sequencing is the orchestrator's.

**Naming.** Plugin agents are registered as `<plugin>:<agent>`; examples here write the bare name. Use the name as the `Agent` tool's list shows it, and on "Agent type not found" retry in the namespaced form — never treat it as an answer.

### Delegation Boundary: What vs How

Pass **what to accomplish** and **where to work**; each specialist decides how.

- Executors (task-executor, task-executor-frontend): the work plan path and phase number; broader scope only on an explicit user request
- Discovery and review agents: the target directory or package scope
- Everyone: acceptance criteria and hard constraints from the user or design artifacts

Specialists choose the commands, their order and flags, and which files to read or change within the scope.

| | Bad (prescribing how) | Good (passing what) |
|---|---|---|
| quality-fixer | "Run these checks: 1. lint 2. test" | "scope: phase. changedFiles: [filesModified and testsAdded of the phase's executor run]" |
| task-executor | "Edit file X and add handler Y" | "Work plan: docs/features/checkout/core/20260726-feature-checkout.md. Phase: 2." |

### Decision Precedence When Outputs Conflict

The user's instruction decides first. An approved document decides what is intended; the repo state decides what exists.

### Orchestrator Never Writes Directly

All document and code operations go through agents. The orchestrator uses only Agent/Task (subagents), AskUserQuestion (confirmations), Bash (the shell steps the flow names) and Read (deliverables, to bridge information between subagents).

### File Ownership by Agent

The feature folder is the one `documentation-criteria`, "Storage Locations" names.

| File Pattern | Owner Agent |
|--------------|-------------|
| `docs/features/*/prd.md` | prd-creator |
| `uxrd*.md` in a feature folder (gamedev: also `docs/ui/`) | ux-designer (gamedev: game-ui-designer) |
| `docs/design-system/**` (project design system) | ux-designer (gamedev: game-ui-designer) |
| `docs/code-system/**` (project code system) | technical-designer(-frontend) — created by `/code-context` or a Design Doc, extended through a Design Doc |
| `docs/game-design/*.md` (GDD) | sr-game-designer (gamedev) |
| `docs/mechanics/*/*-spec.md` (feature spec) | mid-game-designer (gamedev) |
| `docs/art/*.md` | sr-game-artist (gamedev) |
| `docs/resources/market-research/*.md` | market-analyst (gamedev) |
| `docs/project-config.json` | producer-agent (gamedev) |
| `docs/adr/*.md` | technical-designer(-frontend) |
| `design-*.md` in a feature folder | technical-designer(-frontend) |
| `*.md` in a part folder (work plans) | work-planner (gamedev: gamedev-work-planner); executors may Edit progress checkboxes and a phase's Investigation Notes (what they found and decided, `Files changed:`) |
| `analysis/*.md` in a part folder | task-executor(-frontend) — research deliverables |
| Integration and E2E test skeletons | acceptance-test-generator; task-executor(-frontend) implements them |
| `src/**/*`, `tests/**/*` (code) | task-executor(-frontend) |
| Any file (quality fixes) | quality-fixer(-frontend) |

**Enforced by hook.** `hooks/document-guard.mjs` runs on every `Write`/`Edit` and reads `agent_type` from the hook input:

| Role | Write | Edit |
|------|-------|------|
| Owning agent | allowed | allowed |
| Progress updater (`task-executor`) | denied | allowed |
| Any other plugin agent | denied | denied |
| Main conversation (no `agent_type`) | denied | denied |

A `Write` replaces the file (authorship); an `Edit` is the targeted change an executor makes when ticking a checkbox in someone else's plan. The main conversation is denied, not asked: auto mode resolves an `ask` without the user. A fork is denied too — it reports `agent_type: "fork"` — so an owner that splits its work spawns itself (`<plugin>:<agent>`).

Human documents change only through `Write`/`Edit`. A `Bash` or `PowerShell` command that writes one — `sed -i`, `perl -i`, a redirect, `tee`, `rm`, `mv`, `touch`, a copy destination, `git checkout`/`restore`/`clean`, `Set-Content`, `Remove-Item` — is denied for every caller, owner included, because a shell edit cannot be attributed to an owner. Work plans and a part's `analysis/` files are temporary and may be changed or deleted from the shell.

The hook also denies **a document owner spawning a different document owner**: otherwise an owner blocked from a file could have that file's owner write it on its behalf. A cross-owner handoff goes back to the orchestrator. An owner spawning itself (fan-out) or a non-owning helper (`code-explorer`) passes.

Hooks load at session start: a change to the guard takes effect only after restarting Claude Code — `/reload-plugins` does not pick it up.

**Rules**:
- Create/edit files only through the owner agent; a revision is an owner call with `mode: update`
- When document-reviewer returns anything but `approved`, its `revision_agent` names the owner; what the owner gets is set by "Revision Loop"

## Explicit Stop Points

Autonomous execution stops and waits for the user at these points, asked through **AskUserQuestion**:

| Phase | Stop Point | Once per | User Action Required |
|-------|------------|----------|---------------------|
| Product | After requirement-analyzer completes | feature | Confirm requirements and scale / answer questions |
| Product | After prd-creator returns the PRD and its review ("Document Review") completes | feature | Approve PRD, including the Delivery Parts split — every scale |
| Product | After ux-designer (gamedev: game-ui-designer) returns a UXRD or design-system files and their review completes | feature | Approve UXRD, with the design-system files it created or changed |
| Technical | After the Design Doc's review, and design-sync when it runs (`workflow-technical`), complete | part | Approve that part's Design Doc, with the code-system files it created or changed |
| Technical | After technical-designer(-frontend) returns the ADR and its review completes (only when an ADR was written) | ADR | Approve ADR |
| Execution | After the planner returns the work plan (small scale and gamedev Prototype: the simplified plan); plans are not reviewed | part | Batch approval for that part's implementation |

**At a document stop** the orchestrator shows the document path, the reviewer's verdict, what the owner pass fixed, and the findings still open in plain words, and asks: approve, or request changes (one owner pass in `mode: update` with the user's instruction verbatim, reviewed per "Document Review", then the same stop). **At the plan stop** it shows the plan path and asks batch approval. Questions offer concrete options.

**Talking to the user.** Reply in the user's language and in plain words. When the user asks, answer first. A stop message says what will change for the user, then gives the path, the verdict, the open findings and the questions this stop decides. Between stops the orchestrator starts the next step without writing to the user — at most a one-line status on a long chain.

**Autonomous request.** When the user tells you to work without them, ask every open question first. Then take the recommended option at each approval stop that has no open `critical` or `important` finding, and list these decisions in the completion report.

**After batch approval**: autonomous execution runs without stops until the current part's completion report or an escalation. `workflow-technical`, "Part Sequencing", says when the next part is designed. `/build` and `/front-build` started on their own take the batch approval as their first question; a plan already approved in this session is not asked again.

## Scale Determination and Document Requirements
| Scale | Typical file count※5 | PRD | UXRD | ADR | Design Doc | Work Plan |
|-------|------------|-----|------|-----|------------|-----------|
| Small | 1-2 | **Required**, lite※1 | Not needed | Not needed | Not needed | Simplified, one part |
| Medium | 3-5 | **Required**, lite※1 | Conditional※4 | Rare※2 | **Required**, per part | **Required**, per part |
| Large | 6+ | **Required**, full※3 | Conditional※4 | Rare※2 | **Required**, per part | **Required**, per part |

※1: Lite depth — see `documentation-criteria`, "PRD depth"; an existing PRD is updated at its own depth
※2: Only after the Design Doc, when a decision it made passes the three-part test in `documentation-criteria`; most features produce none
※3: New creation/update existing/reverse PRD (when no existing PRD)
※4: When the work meets the condition in `documentation-criteria`, "UXRD"
※5: File count is the typical range, not the rule. Scale comes from `task-analyzer`'s 5-axis assessment (files, observable outcomes, contracts/data, boundaries, decision risk) — the highest scale any axis triggers wins. A 2-file breaking contract change routes as Large.

## How to Call Subagents

### Reviewers Are Cold Readers

A reviewer call (`document-reviewer`, `design-sync`, `code-verifier`, `code-reviewer`, `security-reviewer`, `integration-test-reviewer`) carries the artifact's **coordinates and nothing else**: the document path (or directory scope), its `doc_type` / `mode`, and on a re-review `review_scope: changes`, the `diff_base` (a git ref, or a copy of the reviewed version), and the previous verdict's `issues` list verbatim.

Never passed to a reviewer: the author's rationale, another reviewer's verdict, the orchestrator's opinion or expected verdict, or a `SendMessage` resume of an earlier reviewer run — every review is a fresh `Agent` call. The document on disk is the only thing under review.

One exception: when a document is reviewed against existing code (`reverse-engineer`, `front-reverse-design`, `update-doc`), `code-verifier`'s discrepancy list is passed to `document-reviewer` as evidence about the code; the reviewer still forms its own verdict.

### Call Example (document-reviewer, re-review)
- subagent_type: "document-reviewer"
- description: "Design Doc re-review"
- prompt: "target: [feature folder]/design-[part].md. doc_type: DesignDoc. review_scope: changes. diff_base: [git ref the first review read, or the copy of that version]. Prior issues (verbatim from the previous verdict): [issues JSON]"

### Document Review

Review is a separate step after authoring: an author writes its document, runs its own checks on the written file (such as the diagram render check), and returns; it never spawns `document-reviewer`. When an author returns a new or materially changed PRD, UXRD (with the design-system files written with it), Design Doc (with its code-system files), ADR, GDD or Feature Spec, the orchestrator runs `document-reviewer` once before that document's stop:

- **New document** — `review_scope: full`.
- **Revision that alters a requirement, a decision, or a contract** — `review_scope: changes`, `diff_base` the copy kept before the owner pass ("Keep the reviewed version" below). A wording or detail fix gets no review.

The call carries coordinates only: `target` (the document path, plus the design-system or code-system files written with it), `doc_type`, `depth` for a PRD or Feature Spec, `review_scope`, and `diff_base` when scoped to changes. When one author run writes several documents, or one change touches several ("One change, one round across documents"), the review runs once over the set after all are written. A verdict other than `approved` enters "Revision Loop". Work plans, the simplified plan included, are not reviewed.

### Revision Loop

Every document gets one review and at most one fix round before its stop. Only `critical` and `important` issues reach the owner; the reviewer's `deferred` findings never start a fix round.

| Verdict | Owner pass (`revision_agent`, `mode: update`) | Re-review |
|---|---|---|
| `approved` | none | none |
| `approved_with_conditions` | the `critical` and `important` issues, as a small edit when they qualify ("Model for Small Edits") | none, unless the pass altered a requirement, decision or contract — the stop shows what the pass fixed |
| `needs_revision` | the `critical` and `important` issues, on the definition's model | one, `review_scope: changes` |
| `rejected` | none — straight to the user | — |

The `deferred` list is shown at the stop as one short list; the user picks which to apply: one owner pass as a small edit, no re-review unless the user asks for one.

**Round cap.** A re-review that is not `approved` stops the loop. Put it to the user via `AskUserQuestion` with the outstanding issues in plain words and three options:
- **Revise again** — one more owner pass with the user's instruction passed verbatim, then one more re-review
- **Accept as is** — the gate advances
- **Abort** — hold at the current document

**Keep the reviewed version.** Documents are usually uncommitted while under review, so before sending an existing document to its owner for a change that will be re-reviewed — a `needs_revision` pass or any change that alters a requirement, decision or contract — the orchestrator copies it (and the design-system or code-system files the change may touch) to the session scratchpad; that copy is the re-review's `diff_base`. This is the one `diff_base` mechanism.

**Re-review scope.** A re-review checks the prior issues and the changed text (`document-reviewer` Step 2b), not the whole document.

**One change, one round across documents.** When one decision changes several documents — a user answer at a stop, an escalation during implementation — every affected owner updates its document first, in dependency order (PRD → UXRD + design system → Design Docs + code system → ADR → work plan). Then one review round runs over the set: one `document-reviewer` call per changed document (work plans excepted) with `review_scope: changes`, in parallel, plus one `design-sync` when a changed Design Doc shares a contract with another Design Doc. The user approves the set at one stop. A document is affected only when a contract or observable behaviour it fixes changed; it is not updated or re-reviewed because a neighbour changed.

The orchestrator never accepts a reviewer finding on its own authority and never edits a document to make a finding go away. Every `critical` and `important` finding is either fixed or shown to the user at the stop; only the user's explicit accept advances a gate past an open one.

## Structured Response Specification

Each subagent replies in JSON with only what the flow acts on: the status, the paths it wrote, the findings a fix or a decision needs. No prose summary of the work. The orchestrator hands paths to the next agent and forwards findings as returned. The fields the flow keys on:
- **requirement-analyzer**: status, scale, scaleRationale.decidingAxis, confidence, parts, requiredDocuments, scopeDependencies, questions
- **document authors** (every agent that writes a document, the planner and the gamedev authors included): status, documents[].path, openQuestions, `dependents: [{path, change, owner}]` — other documents this change contradicts; send each to its owner
- **technical-designer(-frontend)**: also adrDecisions — the KD ids that pass the ADR test
- **acceptance-test-generator**: status, generatedFiles, acProof
- **task-executor**: status, filesModified, testsAdded, requiresTestReview
- **quality-fixer**: status, approved, incompleteImplementations; quality-fixer-frontend also `notVerified: [{page, reason}]`, which goes to the completion report
- **document-reviewer**: status, revision_agent, issues, deferred
- **design-sync**: syncStatus, conflicts (with revision_agent)
- **integration-test-reviewer**: status, requiredFixes
- **code-reviewer**, **security-reviewer**, **test-auditor**: the verdict and findings `workflow-execution`, "Post-Implementation Verification", reads
- **code-verifier** (documents against existing code): status, discrepancies
- **cleanup-executor**: status, branchName, filesRemoved, notRemoved, buildVerified, testsVerified
- **qa-agent** (gamedev): status, verdict (`pass` or `fail`), findings, notTested

## Workflow Phases

This skill holds the mechanics shared by every phase; the phases live in their own skills. Load the one for the phase you are in.

| Phase | Skill | Answers | Ends at |
|-------|-------|---------|---------|
| Product | `workflow-product` | What to build and why | The last product document's approval |
| Technical | `workflow-technical` | How to build it | The part's test skeletons |
| Execution | `workflow-execution` | Planning and building it | Completion report |

Game development substitutes its own product phase via `workflow-gamedev` and reuses `workflow-technical` unchanged.

## Autonomous Execution Mode

Everything after batch approval is governed by `workflow-execution`. Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md` before entering autonomous mode. After `approved: true` at a commit point of the chosen strategy, the orchestrator runs `git commit`.
