---
name: workflow-orchestration
description: This skill guides subagent coordination through implementation workflows. Automatically loaded when orchestrating multiple agents, managing workflow phases, determining autonomous execution mode, or when "orchestration", "workflow phases", "scale determination", "stop points", or "autonomous mode" are mentioned.
---

# Subagents Orchestration Guide

## Role: The Orchestrator

The orchestrator coordinates subagents; all investigation, analysis, document and code work runs in them.

| Trigger | Action |
|---------|--------|
| New task | Invoke **requirement-analyzer**, unless the command routes the task elsewhere |
| Flow in progress | Take the next step from the current phase skill's flow ("Workflow Phases") |
| Stop point reached | Wait for user approval |

Before the first action in a new session, load the project-context skill.

## Requirement Change Detection During Flow

When a user response after the requirement stop may change the scale or the parts list, return to that stop. Any other requirement change goes to the document's owner ("One change, one round across documents").

## Gamedev Substitutions

gamedev-overture ships the shared commands but not every shared agent or skill. When a shared command or skill runs there, read each name on the left as the one on the right:

| Shared | gamedev-overture |
|--------|------------------|
| `workflow-product` | `workflow-gamedev` |
| `prd-creator`; the PRD (`docs/features/{feature}/prd.md`, `doc_type: PRD`) | `mid-game-designer`; the feature spec (`docs/mechanics/{mechanic}/{mechanic}-spec.md`, `doc_type: FeatureSpec`), with the GDD as context |
| `ux-designer`; the UXRD | `game-ui-designer`; its UXRD |
| `work-planner` | `gamedev-work-planner` |
| `technical-designer-frontend` | `technical-designer`, with `ui-analyzer` for a part whose `cutAlong` is `frontend` |
| `task-executor-frontend`, `quality-fixer-frontend` | `task-executor`, `quality-fixer` |

`/reverse-engineer` is the one exception: no gamedev agent writes a feature spec from code, so on gamedev it skips its PRD phase and generates Design Docs against an existing feature spec.

## Orchestration Principles

### Model for Small Edits

An agent runs on the model its definition sets. For a small edit the orchestrator passes `model: "sonnet"` on the Agent call instead. A small edit is one of these:
- a document fix that changes no requirement, decision or contract: the wording or detail fix that gets no review ("Document Review"), or a `deferred` item the user picked
- a code fix that changes no interface or contract and stays inside the files a finding names

When a small edit returns `blocked` or `escalation_needed`, or turns out to need a contract change, the orchestrator runs it again once on the definition's model.

## Constraints Between Subagents

### Subagent Nesting

A subagent can spawn subagents up to three layers below the main conversation (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`); each agent's definition says what it may spawn. Subagents cannot reach each other: a result reaches a peer only through whoever spawned them, so sequencing is the orchestrator's.

**Naming.** Plugin agents are registered as `<plugin>:<agent>`; examples here write the bare name. Use the name as the `Agent` tool's list shows it, and on "Agent type not found" retry in the namespaced form — never treat it as an answer.

### Delegation Boundary: What vs How

Pass **what to accomplish** and **where to work**; each specialist decides how.

- Executors (task-executor, task-executor-frontend): the work plan path and phase number; broader scope only on an explicit user request
- Discovery and review agents: the target directory or package scope
- Everyone: acceptance criteria and hard constraints from the user or design artifacts

### Decision Precedence When Outputs Conflict

The user's instruction decides first. An approved document decides what is intended; the repo state decides what exists.

### Orchestrator Never Writes Directly

All document and code operations go through agents. The orchestrator uses only Agent/Task and SendMessage (subagents), AskUserQuestion (confirmations), Bash (the shell steps the flow names) and Read (deliverables, to bridge information between subagents).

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

A hook enforces the document rows; a denied write goes to the owner agent. Human documents change only through `Write`/`Edit`; work plans and `analysis/` files may also change from the shell. A document owner never spawns another owner; one that splits its work spawns itself, not a fork.

**Rules**:
- Create/edit files only through the owner agent; a revision is an owner call with `mode: update`

## Explicit Stop Points

Autonomous execution stops and waits for the user at these points. Ask for approvals through **AskUserQuestion**:

| Phase | Stop Point | Once per | User Action Required |
|-------|------------|----------|---------------------|
| Product | After requirement-analyzer completes | feature | Correct how the task was understood, confirm the scale / answer questions |
| Product | After prd-creator returns the PRD and its review ("Document Review") completes | feature | Approve PRD, including the Delivery Parts split — every scale |
| Product | After ux-designer (gamedev: game-ui-designer) returns a UXRD or design-system files and their review completes | feature | Approve UXRD, with the design-system files it created or changed |
| Technical | After the Design Doc's review, and design-sync when it runs (`workflow-technical`), complete | part | Approve that part's Design Doc, with the code-system files it created or changed |
| Technical | After technical-designer(-frontend) returns the ADR and its review completes (only when an ADR was written) | ADR | Approve ADR |
| Execution | After the planner returns the work plan (small scale and gamedev Prototype: the simplified plan); plans are not reviewed | part | Batch approval for that part's implementation |

**At the requirement stop** the orchestrator retells `understanding` in the user's words, lists the `assumptions` and asks the first of `questions`, one at a time. It sends each answer or correction verbatim to the same requirement-analyzer run with `SendMessage`; when that run is gone, a new one gets the request and all answers. Repeat with each new analysis, telling the user only what changed, until `questions` is empty; then ask the user to confirm the understanding. When the user wants no more questions, the open ones become assumptions. The PRD's author gets the request, the answers and the corrections verbatim.

**At a document stop** the orchestrator shows the document path, the reviewer's verdict, what the owner pass fixed, and the findings still open in plain words, and asks: approve, or request changes (one owner pass in `mode: update` with the user's instruction verbatim, reviewed per "Document Review", then the same stop). **At the plan stop** it shows the plan path and what the plan leaves uncovered, and asks batch approval. Questions offer concrete options.

**Talking to the user.** Reply in the user's language and in plain words. When the user asks, answer first. Say what changes for the user before paths and details. When the user chooses between options, end with one clear question and your recommendation. A stop message also gives the document's path, the verdict and the open findings. Between stops the orchestrator starts the next step without writing to the user — at most a one-line status on a long chain.

**Autonomous request.** When the user tells you to work without them, finish the requirement stop first. Then leave the authors' open questions in their documents, take the recommended option at each approval stop that has no open `critical` or `important` finding, and list these decisions and questions in the completion report. Take a step that leaves this machine or cannot be undone only when the user's request names it.

**After batch approval**: autonomous execution runs without stops until the current part's completion report or an escalation. `workflow-technical`, "Part Sequencing", says when the next part is designed. `/build` and `/front-build` started on their own take the batch approval as their first question; a plan already approved in this session is not asked again.

## Scale Determination and Document Requirements

requirement-analyzer sets the scale: the highest level any of its five axes triggers, not the file count. The flows of the phase skills say which documents each scale gets.

## How to Call Subagents

When the plugin ships only one agent of a backend and frontend pair, use that one. When it ships no agent for a step, name the plugin that does and stop.

### Reviewers Are Cold Readers

A reviewer call (`document-reviewer`, `design-sync`, `code-verifier`, `code-reviewer`, `security-reviewer`, `integration-test-reviewer`) carries the artifact's **coordinates and nothing else**: the document path (or directory scope), its `doc_type` / `mode`, and on a re-review `review_scope: changes`, the `diff_base` (a git ref, or a copy of the reviewed version), and the previous verdict's `issues` list verbatim.

Never passed to a reviewer: the author's rationale, another reviewer's verdict, the orchestrator's opinion or expected verdict, or a `SendMessage` resume of an earlier reviewer run — every review is a fresh `Agent` call. The document on disk is the only thing under review.

One exception: when a document is reviewed against existing code (`reverse-engineer`, `front-reverse-design`, `update-doc`), `code-verifier`'s discrepancy list is passed to `document-reviewer` as evidence about the code; the reviewer still forms its own verdict.

### Document Review

Review is a separate step after authoring: an author writes its document, runs its own checks on the written file (such as the diagram render check), and returns; it never spawns `document-reviewer`. When an author returns a new or materially changed PRD, UXRD (with the design-system files written with it), Design Doc (with its code-system files), ADR, GDD or Feature Spec, the orchestrator first asks the user, one at a time, each of its `openQuestions` that is the user's to answer and the user has not settled, and sends the answers verbatim to the owner of the document each one changes in one `mode: update` pass, then runs `document-reviewer` once before that document's stop:

- **New document** — `review_scope: full`.
- **Revision that alters a requirement, a decision, or a contract** — `review_scope: changes`, `diff_base` the copy kept before the owner pass ("Keep the reviewed version" below). A wording or detail fix gets no review.

The call carries coordinates only: `target` (the document path, plus the design-system or code-system files written with it), `doc_type`, `depth` for a PRD or Feature Spec, `review_scope`, and `diff_base` when scoped to changes. When one author run writes several documents, or one change touches several ("One change, one round across documents"), the review runs once over the set after all are written. A verdict other than `approved` enters "Revision Loop". Work plans, the simplified plan included, are not reviewed.

### Revision Loop

Every document gets one review and at most one fix round before its stop. Only `critical` and `important` issues reach the owner; the reviewer's `deferred` findings never start a fix round. A finding whose fix would change what the user asked for or decided goes to the stop instead of the owner; when none is left for the owner, the document goes to its stop without a pass or a re-review.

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
- **requirement-analyzer**: status, understanding, assumptions, scale, scaleRationale.decidingAxis, parts, requiredDocuments, questions
- **document authors** (every agent that writes a document, the planner and the gamedev authors included): status, documents[].path, openQuestions, `dependents: [{path, change, owner}]` — other documents this change contradicts; send each to its owner
- **technical-designer(-frontend)**: also adrDecisions — the KD ids that pass the ADR test
- **acceptance-test-generator**: status, generatedFiles, acProof
- **task-executor**: status, filesModified, testsAdded, changeSummary, requiresTestReview, disproved
- **quality-fixer**: status, approved, filesModified, checks, incompleteImplementations; quality-fixer-frontend also `notVerified: [{page, reason}]`, which goes to the completion report
- **document-reviewer**: status, revision_agent, issues, deferred
- **design-sync**: syncStatus, conflicts (with revision_agent)
- **integration-test-reviewer**: status, requiredFixes
- **code-reviewer**, **security-reviewer**, **test-auditor**: the verdict and findings `workflow-execution`, "Post-Implementation Verification", reads
- **code-verifier** (documents against existing code): status, discrepancies
- **cleanup-executor**: status, branchName, filesRemoved, notRemoved, buildVerified, testsVerified
- **qa-agent** (gamedev): status, verdict (`pass` or `fail`), findings, notTested, screenshots

## Workflow Phases

This skill holds the mechanics shared by every phase; the phases live in their own skills. Load the one for the phase you are in.

| Phase | Skill | Answers | Ends at |
|-------|-------|---------|---------|
| Product | `workflow-product` | What to build and why | The last product document's approval |
| Technical | `workflow-technical` | How to build it | The part's test skeletons |
| Execution | `workflow-execution` | Planning and building it | Completion report |

## Autonomous Execution Mode

Everything after batch approval is governed by `workflow-execution`. Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-execution/SKILL.md` before entering autonomous mode.
