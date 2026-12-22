---
name: workflow-execution
description: This skill governs planning and execution — work plan creation, batch approval, the phase cycle, commit strategies and quality-fixer scopes, whole-implementation verification, the feature run, and the conditions that force a stop. Automatically loaded when creating a work plan, entering autonomous mode, or when "work plan", "plan approval", "autonomous execution", "phase cycle", "commit strategy", or "feature run" are mentioned.
---

# Autonomous Execution Workflows

From an approved design (`workflow-technical`) to built code: planning, batch approval, and the autonomous loop. Shared mechanics live in `workflow-orchestration`.

## Planning

### Planner agent

| Domain | Planner |
|--------|---------|
| Default (backend, frontend, fullstack) | `work-planner` |
| Game development | `gamedev-work-planner` |

Substitute the domain's agent wherever this skill says **`{planner}`**. Nothing else varies by domain.

### One part at a time

Planning and execution run **per part**, in the dependency order of the parts list: the part just designed is planned, takes its batch approval and is built through its completion report; then the next part is designed (`workflow-technical`, "Flow"). Every part a plan depends on is built, so the executor builds on code that exists. When the next part does not depend on the part being built, design it during the build. Its approval stop waits for the completion report.

Commit strategy is asked once, in the first part's batch approval, and holds for the feature. Batch approval is taken per part: it approves one plan, and one plan covers one part.

### Flow

Run for the current part, then repeat for the next part in the list:

1. **`{planner}`** → work plan at `{part}/{plan-name}.md` in the feature folder, carrying, when the part has more than one plan, the frontmatter that positions it within its part (`plan: N of M`, `depends-on`), and incorporating the part's test skeleton paths
   **[Stop: batch approval — part `{part}`]** — shows the plan path; the plan is not reviewed (`workflow-orchestration`, "Document Review"). At the first part the same question asks the commit strategy ("Commit Strategy Selection")

2. The phase cycle, post-implementation verification, and Final Cleanup below, for this part. Its completion report names the next part in the list; the last part runs the feature run before its cleanup, and its report closes the feature

### Batch approval is the authority boundary

After it the part runs autonomously until completion or escalation; do not reach it with an unresolved question.

Small scale, and gamedev Prototype mode at any scale: `{planner}` writes a simplified plan with `design: none` whose work items cite the lite PRD's requirements (the lite feature spec on the gamedev path), batch approval is taken, and the loop runs. The parts list has one entry.

## Resolving the Plan to Execute

A command that resumes execution (`/build`, `/front-build`) finds its plan this way:

- **A plan path was given**: use it
- **No path**: read the plans in the part folders of every feature folder and take the one that holds an unticked or `[🔄]` work item and whose `depends-on` plans are fully ticked. A plan with every work item ticked is finished
- **Several plans qualify**: take the most recently modified plan file — the executor ticks work items in it — and report the choice and the alternatives
- **No plan found**: stop — "No work plan found. Pass a work plan path, or complete the planning phase first."

**Which agents run it.** Look up the plan's `part` (frontmatter) in the PRD's Delivery Parts: a part whose "Cut along" is `frontend` runs with `task-executor-frontend` and `quality-fixer-frontend` (`/front-build`), every other part with `task-executor` and `quality-fixer` (`/build`). Each of the two commands stops when the resolved plan belongs to the other and names the command to run instead. gamedev-overture has one pair and skips this check.

Execution resumes at the plan's first `### Phase N` that holds an unticked or `[🔄]` work item; the executor continues from the unticked items. A phase whose items are all `[x]` while its files are still uncommitted under `per-phase` gets its gate (`scope: phase`, `changedFiles` from the phase's `Files changed:` list) and its commit first.

## Entry Conditions

Before entering the loop, check that commits are possible; when they are not, escalate before starting. Missing quality tools or test runner are quality-fixer's to detect and escalate.

### Authority Delegation

Batch approval delegates authority to the subagents:

| Agent | Delegated authority |
|-------|---------------------|
| task-executor(-frontend) | Implementation — may Edit/Write whatever code in its part the phase's work items require |
| quality-fixer(-frontend) | Fix authority — automatic quality error fixes |

The orchestrator itself gains no write authority: it still coordinates only.

## Commit Strategy Selection

**Ask in the batch-approval question**, so the user approves the plan and its commit granularity together; `/build` and `/front-build` started on their own do the same.

| Strategy | When to Commit |
|----------|----------------|
| **per-phase** (default) | After each phase completes |
| **per-feature** | Single commit after the feature run |
| **manual** | When the user asks, between phases |

In the same question, ask how the feature ends: with the commits, a pull request, or a merge after CI passes. After the feature run, do what the user chose. For a pull request or a merge, commit the feature first.

## The Phase Cycle

A plan phase is the unit of execution: one executor run implements it, one gate checks it, one commit holds it. The orchestrator runs the plan's phases in order, each through this cycle; a `Parallel with` group runs together ("Parallel phases" below).

```mermaid
flowchart TD
    TE[task-executor: phase N] -->|escalation_needed / blocked| U[Escalate to user]
    TE -->|requiresTestReview| ITR[integration-test-reviewer]
    TE -->|completed| QF[quality-fixer: phase scope]
    ITR -->|needs_revision: requiredFixes| FIX_ITR[task-executor Fix Mode]
    ITR -->|blocked| U
    ITR -->|approved| QF
    QF -->|approved| CP{Commit point?}
    CP -->|yes| C[Commit]
    CP -->|no| N[Next phase]
    C --> N
    FIX_ITR --> ITR
    FIX_ITR -->|escalation_needed| U
    QF -->|stub_detected: incompleteImplementations| FIX_QF[task-executor Fix Mode]
    QF -->|blocked| U
    FIX_QF --> QF
    FIX_QF -->|escalation_needed| U
```

The executor takes `"Work plan: <path>. Phase: N."`, works the phase's items test-first and ticks them in the plan. It runs only the unit tests it writes and the unit test files of the modules it touches — no typecheck, lint, format or build (the gate's and the feature run's); the integration and e2e files the phase calls for are written and left for the feature run. Never commit on `stub_detected`: a stub can pass every other check while implementing nothing.

### Parallel phases

Phases the plan joins with `Parallel with` run as one group. The orchestrator starts their executors in one message, each with its own `Work plan: <path>. Phase: N.`, and waits for all of them. An escalation from any of them is handled first. Then one `quality-fixer` run with `scope: phase` gates the whole group, with `changedFiles` the union of their results. Under `per-phase` each phase is still committed on its own, in number order, with its own files. When two executors report the same file in `filesModified`, the plan's split was wrong: the gate still runs, and the overlap goes to the completion report. A project rule that limits concurrent test runs or builds overrides this, and the group then runs in order.

### Commit execution by strategy

`quality-fixer` runs at the `scope` the orchestrator passes:

| Scope | When | What runs |
|-------|------|-----------|
| `phase` | After every plan phase, and after a verification fix | Static checks (typecheck, lint, format, unused code) plus the unit test files of what changed — no build. The orchestrator passes `changedFiles`: the union of `filesModified` and `testsAdded` from the executor run being gated |
| `feature` | Once, at the end of the feature — "The Feature Run" | Static checks, the build, the whole unit suite, integration, e2e, coverage |

| Strategy | quality-fixer | Commit |
|----------|---------------|--------|
| **per-phase** | `phase` scope at phase end | After `approved: true` |
| **per-feature** | `phase` scope at each phase end | One commit after the feature run |
| **manual** | `phase` scope at each phase end | On request between phases, staged changes |

## Post-Implementation Verification

After **all** phase cycles of the part finish — before the completion report — one whole-implementation pass checks the code against the Design Doc. The phase cycle checks each phase in isolation and cannot see drift across the part.

**Verifiers** (in parallel, one message, when more than one runs):

| Verifier | Runs | Inputs |
|----------|------|--------|
| `code-reviewer` | always | `Design Doc Path`, `Implementation Files`: the part's file list, `Code System Path: docs/code-system/` when it exists — acceptance criteria, contracts, drift, code-system conformance |
| `security-reviewer` | only when the part's files touch authentication, authorization or permissions, an entry point that takes external input (route, handler, form, file upload, webhook), secrets or credentials, crypto, or queries built from input | Design Doc path, the part's file list |
| `test-auditor` | only at large scale, or when the user asks | `testPaths`: the test files in the part's file list; Design Doc path |

**The part's file list** is the union of `filesModified` and `testsAdded` from this run's phase results, committed or not, plus, for this part's phases completed before this run, the `Files changed:` lists in their Investigation Notes (a resumed `/build` has no earlier results in context). Not a `git diff` against `main`: it misses uncommitted work and, from the second part on, carries the first part's code into a check against the wrong Design Doc.

**Small scale** (and gamedev Prototype mode) has no Design Doc: the verifiers take the lite PRD (gamedev: the lite feature spec) in its place, and Fix Mode below receives the same path.

**`test-auditor` is advisory, never a gate.** Its findings are never dispatched to `task-executor`: deleting or merging an existing test is the user's decision. A `bloated` verdict goes into the completion report as `merge` / `drop` / `move` rows with their reasons, plus the `gaps` list.

**Drift** (code-reviewer's `drift`: the code moved past the document) goes to the completion report, not to the executor. A document is updated for it only under `workflow-orchestration`, "One change, one round across documents".

**Candidate patterns.** The completion report lists, under one heading, code-reviewer's `drift` entries whose `classification` begins `architectural:` and its `candidatePatterns`. The user confirms which become catalogue entries; each confirmed one goes to the technical designer through `/update-doc` (code system) after the completion report, outside the autonomous run. A candidate is never dispatched to Fix Mode, and nothing in the run writes to `docs/code-system/`.

**Fix cycle** (maximum 2 cycles; a `security-reviewer` `blocked` goes to the user; when the findings hold nothing to fix, skip it and report them):

1. `task-executor` in **Fix Mode** with `requiredFixes`, as returned: code-reviewer's `unfulfilledItems` and its `duplicate-block`, `boundary-violation` and `pattern-mismatch` issues, and security-reviewer's `confirmed_risk` and `defense_gap` findings — every other finding goes to the completion report, and a finding with no code location goes to the user. With them, `Design Doc: [path]` (small scale: the lite PRD or feature spec) — no plan phase; Fix Mode takes its file scope from the fix locations and ticks nothing. A fix that changes no interface or contract runs as a small edit (`workflow-orchestration`, "Model for Small Edits")
2. `quality-fixer` with `phase` scope and `changedFiles` = the files the fix changed → commit per strategy. Then re-run a verifier only on the fix locations, and only where the fix changed behaviour; a rename or a moved block needs no second look

After cycle 2, escalate every remaining finding.

## The Feature Run

Once per feature, after the last part's post-implementation verification and its fix cycle and before that part's Final Cleanup, `quality-fixer` runs with `scope: feature`: static checks, the build, the whole unit suite, integration, e2e, and coverage. The integration and e2e test files written during implementation execute here for the first time. The last part is the one whose plan chain is finished while every other part in the parts list is already built — every work item of its plans ticked.

- `approved: true` → commit per strategy: the run's fixes, or under `per-feature` the feature's one commit; under `manual` the changes stay in the working tree until the user asks
- `stub_detected` → `task-executor` Fix Mode with `incompleteImplementations`, then the feature run again
- `blocked` → escalate to user

A run that ends on any other part (`/build` on one part) ends without the feature run, and its completion report says the run is still to come.

## Final Cleanup

Before the completion report:

- After the last plan of the part's chain, delete the part's `analysis/` folder — the executors' research deliverables are working state, not a durable artifact (a Bash `rm`, not a document edit)
- **Preserve** sibling plans — a part may hold several, and only the executed one is finished
- **Preserve** `prd.md`, `uxrd*.md`, `design-{part}.md`, and everything under `docs/adr/`, `docs/design-system/` and `docs/code-system/` — in gamedev also the GDD, the feature specs and `docs/ui/`

- Stop every process the run started, except an application the user wants to see

If deletion fails, report the failure but do not block the completion report.

## Stopping Autonomous Execution

### Conditions that force a stop

1. **Escalation from a subagent** — `status: "escalation_needed"` or `status: "blocked"`
2. **Requirement change detected** — any match in the requirement-change checklist; stop and re-analyze with integrated requirements via requirement-analyzer
3. **User explicitly stops** — direct instruction or interruption

**Resuming after a stop that changes documents.** When the user's answer to an escalation changes the PRD, UXRD, a Design Doc, the code system, or the plan, apply it with `workflow-orchestration`, "Revision Loop" → "One change, one round across documents": every owner updates first, one review round over the changed set, one approval. Then the phase cycle resumes at the phase that escalated.

An `out_of_scope_file` escalation means the phase needs a change to another part's code, or to an exported signature, shared type, schema or route that code outside this part consumes and the Design Doc (at `design: none`, the PRD) does not state — the executor makes and records any other change itself — so it goes to the user like any other escalation, with the file and the reason.

### Quantitative Auto-Stop Triggers

These numeric thresholds MUST trigger immediate orchestrator action. They are non-negotiable safety boundaries, and they take priority over autonomous mode.

| Trigger Condition | Required Action |
|---|---|
| **Same error occurs 3 times** | STOP. Present the error and a proposed approach to the user; fix only after approval. |
| **2nd consecutive error fix attempt** | Run rule-advisor. The previous approach has failed — reassess task essence and strategy. |

**Enforcement rules**:

1. Counters reset at the start of each phase
2. The orchestrator counts from the subagents' returned JSON (statuses, error reports) — it does not see their individual edits
3. Auto-stop triggers take priority over autonomous execution
4. After any auto-stop, present a status report before resuming
5. A user may override with "continue" — but the stop MUST occur first

## Completion Report

The run ends with a completion report that names every gap:

- What was built and what was verified; any phase left unticked, uncommitted (under `manual`, and under `per-feature` on a part that is not the last, the changes are in the working tree) or escalated
- Verification findings still open after cycle 2, and `security-reviewer` notes from an `approved_with_notes` verdict
- Last part: the feature run's result. Any other part: that the feature run is still to come
- Acceptance criteria proven only against mocks (no real-dependency check yet) and any verification deferred to another part
- Candidate patterns and architectural drift under one heading, for the user to confirm into the code system — or that there were none
- The next plan in the part's chain, or the next part to design
