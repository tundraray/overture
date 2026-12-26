# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains [Claude Code plugins](https://docs.claude.ai/en/docs/claude-code/plugins) — extensions that add agents, commands, and skills to Claude Code CLI.

Overture is a plugin marketplace. Four of its plugins are workflow plugins built from the shared agents, commands and skills:
- **backend-overture**: Backend and general-purpose development
- **frontend-overture**: React/TypeScript specialized workflows
- **fullstack-overture**: Full-stack development combining both
- **gamedev-overture**: Game development, with its own agents and commands beside the shared ones

The marketplace also holds `strategy-overture` and five expert plugins; `.claude-plugin/marketplace.json` lists them all.

The framework implements an **agentic orchestration pattern** where specialized sub-agents coordinate through commands (orchestrators) to handle complex software development tasks.

## Architecture

### Core Pattern: Orchestrator/Conductor Model

Commands like `/implement` act as orchestrators:
- Delegate ALL work to specialized sub-agents
- Follow deterministic flow rules in `workflow-orchestration` skill
- Never perform work directly—only coordinate
- Must include constraint suffix on sub-agent prompts: `[SYSTEM CONSTRAINT] This agent operates within [command] command scope...`

### Scale-Based Workflow Routing

Scale is the highest level any of five axes triggers in `requirement-analyzer` (files, observable outcomes, contracts/data, boundaries, decision risk); file count alone never decides it. A PRD is written at every scale. `/implement` makes a direct change without a scale or documents, after the user approves the exact edit.
- **Small (typically 1-2 files)**: PRD (lite) → simplified Work Plan → Implementation → quality-fixer → commit → post-implementation verification → full run
- **Medium (typically 3-5 files)**: PRD (lite) → [UXRD] → Design Doc per part → Work Plan per part → Implementation → Review
- **Large (typically 6+ files)**: PRD (full) → [UXRD] → Design Doc per part → Work Plan per part → Implementation → Review

Parts go one at a time, in dependency order: each is designed, planned and built before a part that depends on it is designed. An independent part may be designed during the build of another.

### Parts

A **part** is an independently designable slice of a feature (`api`, `web`, `billing`, `migration`). The split is a product decision: proposed by `requirement-analyzer`, refined into the PRD's "Delivery Parts" section by `prd-creator`, and confirmed by the user at PRD approval before any design begins — at every scale, since the PRD always exists. Each part gets its own `design-{part}.md` and plan chain under `{part}/`.

- Each part in turn, in dependency order: design → its approval stop → plan → batch approval → build
- A later design that needs an earlier, built part's contract changed goes back to that part's owners as one change across documents
- Every Must Have requirement belongs to exactly one part; `dependsOn` is acyclic; one part is the common case
- Changing the parts list goes back to the product phase — never done by a designer or the orchestrator

### Document-Driven Development

Progressive document creation based on complexity:
- **PRD** (every scale; `full` at large, `lite` at medium and small): Business requirements, user value, success criteria, Delivery Parts
- **ADR** (rare, after the Design Doc): Only when a decision the design made is costly to reverse, binds beyond the feature, and was taken against real alternatives
- **Design Doc** (medium and large, one per part): Technical specifications, interfaces, acceptance criteria
- **Work Plan** (every scale, per part; simplified at small): Phases with dependencies, each carrying its work items — a phase is what one executor run finishes and one commit holds

### Explicit Stop Points for User Approval

Autonomous flow halts at (once per feature unless stated):
- After requirement-analyzer (correct how the task was understood, confirm the scale)
- After the PRD is written and reviewed (including the Delivery Parts split; every scale)
- After the UXRD is written and reviewed (when one is written)
- After a part's Design Doc is reviewed, and design-sync verifies it when another Design Doc shares a contract (once per part)
- After the ADR is written and reviewed (only when an ADR was written, after that part's design)
- After the planner returns a part's work plan (batch approval, once per part; plans, the simplified plan included, are not reviewed)

Authors never run `document-reviewer`; review is a separate orchestrator step after the author returns (`workflow-orchestration`, "Document Review"): one cold `document-reviewer` run per new document (`review_scope: full`) or per revision that alters a requirement, decision or contract (`review_scope: changes`), once over the set when several documents were written together. At each document stop the orchestrator shows the reviewer's verdict and the findings still open.

After a part's batch approval: full autonomy until that part's completion report or an escalation; the next part starts with its own design and batch approval. An independent part may be designed during the build; its approval stop waits for the completion report.

### Phase Cycle and Test Cadence

Each plan phase follows the cycle:
1. task-executor → Writes the phase's code and its tests, unit, integration and e2e; it runs no tests, typecheck, lint or build
2. Escalation judgment → Check status
3. quality-fixer (`scope: phase`) → Static checks (typecheck, lint, format, unused code); no tests, no build
4. git commit → Based on selected commit strategy

The planner cuts phases to be built in parallel wherever their code allows. Phases the plan joins with `Parallel with` run as one group: their executors start together, one quality-fixer run gates the group, and each phase is still committed on its own.

One full run (`scope: feature`) — static checks, build, whole unit suite, integration, e2e, coverage — happens once per feature, after the last part's post-implementation verification and before the completion report. No test runs before it. A fix or direct change outside a work plan is gated with `scope: change`: static checks and the unit tests of the changed files.

### Commit Strategy (User Choice)

Ask user before implementation phase:
- **per-phase** (default): Commit after each phase completes
- **per-feature**: Single commit at the end
- **manual**: User decides when to commit

Never skip the escalation check or quality-fixer.

### Document Revision Flow

A `document-reviewer` run that does not return `approved` follows `workflow-orchestration`, "Revision Loop": the owner named in `revision_agent` fixes the `critical` and `important` issues in one pass — a small edit on sonnet for `approved_with_conditions`, with no re-review unless it alters a requirement, decision or contract, one re-review with `review_scope: changes` for `needs_revision` — and anything still open goes to the user. `deferred` findings never start a fix round.

The orchestrator never edits documents directly; it delegates to the agent that owns the document. `hooks/document-guard.mjs` denies its edits.

## Symlink Architecture

The backend, frontend, fullstack and gamedev plugins symlink to shared agents/commands/skills:
- Single source of truth for shared components
- Each plugin's `.claude-plugin/plugin.json` lists the agents, commands and skills it registers
- Changes to a shared file reach every plugin that links it

## Skills (Knowledge Base)

Skills contain structured guidance used by agents:
- **workflow-orchestration**: Shared mechanics — agent invocation, response contracts, delegation boundary, conflict precedence, file ownership
- **workflow-product**: Product phase — requirement analysis, PRD, UXRD, ending at UXRD approval
- **workflow-technical**: Technical phase — codebase fact gathering, Design Doc, conditional ADR, ending with the part's test skeletons
- **workflow-execution**: Planning and execution — work plan, batch approval, the phase cycle, commit strategies, post-implementation verification, the feature's full run, auto-stop triggers. Parameterized by planner agent.
- **workflow-gamedev** (gamedev only): Replaces workflow-product — scenario detection, development modes, GDD, game design disciplines. Reuses workflow-technical unchanged.
- **documentation-criteria**: Which documents each scale needs, their definitions, storage and parts, templates; `references/authoring-rules.md` holds the rules every author follows — Writing for the Reader, Revising a Document
- **prose**: How a document reads — ISO 24495-1 plain language, checkable facts, canonical terms, no machine-sounding text
- **technical-design**: The part `technical-designer` and `technical-designer-frontend` share — investigation, contracts, ADR process, update mode, response to caller
- **code-system**: The project code system in `docs/code-system/` — architecture style, layer map, module boundaries, pattern catalogue; designing it, building to it, reviewing against it
- **work-planning**: The part `work-planner` and `gamedev-work-planner` share — the plan file, phase design, test placement, response to caller, update mode
- **mermaid-diagrams**: How every document diagram is drawn and checked — C1–C4 levels (drawn per task) and runtime flow diagrams for the Design Doc, palette, redraw test, path animation, `check-mermaid.mjs` render check
- **coding-principles**: Language-agnostic code quality standards
- **testing-principles**: Test Selection (which tests earn their place), when tests are written and run, test patterns
- **ai-development-guide**: Anti-patterns, error handling principles, fail-fast design
- **typescript-rules**: TypeScript-first development (frontend)
- **typescript-testing**: React Testing Library patterns (frontend)

## Critical Conventions

### Mandatory JSON Response

**Every agent returns a JSON object to its caller.** The caller is a program deciding what to do next — whether to advance, retry, or stop — and it cannot make that decision from prose.

This holds regardless of what the agent produces. What varies is what goes *in* the response, not whether there is one:

**Agents that return findings** — reviewers, verifiers, analyzers, searchers:

```json
{
  "status": "completed|blocked|escalation_needed",
  "findings": {...}
}
```

Agents whose verdict the orchestrator branches on return it as the top-level `status` instead: `integration-test-reviewer`, `security-reviewer`, `quality-fixer` and `quality-fixer-frontend` each define their own values, and `document-reviewer` returns its verdict as the top-level `status` (`approved | approved_with_conditions | needs_revision | rejected`) together with `revision_agent`, because the orchestrator's revision loop keys on exactly those two fields.

**Agents that produce documents** — prd-creator, technical-designer, work-planner, ux-designer:

```json
{
  "status": "completed|blocked|escalation_needed",
  "documents": [{"path": "docs/features/auth/prd.md"}],
  "openQuestions": [...]
}
```

A response carries only what the orchestrator acts on (`workflow-orchestration`, "Structured Response Specification"): no prose summary, no next-steps list.

The document goes to disk; the response carries its **path**, not its contents. A caller that receives the document inline pays for it twice — once when the agent wrote it, again in its own context — and still has no path to hand to the next agent.

**A document written without a returned path is invisible to the flow.** The orchestrator's revision loops key on `status`, and its handoffs key on `documents[].path`; an agent that writes a file and returns prose breaks both.

### Mandatory Escalation Triggers (task-executor)

Immediate escalation required for design deviations:
- Interface definition changes needed
- Layer structure violations
- Dependency direction reversals
- External library additions
- Contract definition bypass needed

### Quality Violations

Immediate escalation required:
- Contract system bypass needed
- Error handling bypass needed
- Test hollowing needed
- Deleting an existing test or weakening its assertions needed

## Modifying This Repository

### Prompt Text

Agent, skill and command texts state only current behaviour: no "previously", "now", "no longer", "replaced", "renamed", version notes or rationale about past behaviour. History goes only into `CHANGELOG.md`.

Rules are short, plain sentences. No noise, no details, no lists of examples, no exceptions. A new wish becomes one sentence in one place, or a deletion — not a new marker, section or check.

- Three texts have three standards. Skills, agents and commands follow EARS. Acceptance criteria follow Given/When/Then. Documents for people follow ISO 24495-1 (Plain language), which `prose` holds.
- Write a rule in the EARS form (Easy Approach to Requirements Syntax): "When X, do Y". If the rule always applies, write "Do Y".
- Write an abstract rule. It covers a class of cases, not one incident.
- Write only what changes the default behaviour of the model.
- Use one name for one concept.
- State the rule itself. Do not write pairs of a bad form and its replacement.
- Each rule has one owner: one skill or one agent.
- A skill stands alone. It does not refer to another skill. An agent combines skills through `skills:` in its frontmatter.
- Only the `workflow-*` skills and `task-analyzer` name other skills, because they route the work.
- In a document, cite another place only when the reader must open it to understand the text.

### Adding a Plugin

1. Create `{plugin}/.claude-plugin/plugin.json` with `name`, `version`, `description` and the `commands`, `agents` and `skills` lists. Paths start at the plugin directory: `./agents/{name}.md`, `./commands/{name}.md`, `./skills/{name}`.
2. Put a component that several plugins ship in the root `agents/`, `commands/` or `skills/`, and symlink it into each plugin. Put a component of one plugin in that plugin's own directory.
3. Add the plugin's `name`, `source` and `description` to `plugins` in `.claude-plugin/marketplace.json`.

### Adding/Modifying Agents

1. Write `agents/{name}.md`. The frontmatter holds `name` (same as the file name), a single-line `description` that says what the agent does and when to use it, `model`, `effort`, `disallowedTools` and `skills`.
2. Give an agent one job. In the body, state its input, its steps, when it stops, and the JSON it returns.
3. Put knowledge that several agents need in a skill and list it in `skills:`; the agent gets the skill's text at start.
4. When an agent only reads, deny it `Edit, Write, MultiEdit, NotebookEdit`.
5. Register the agent in the `.claude-plugin/plugin.json` of each plugin that ships it (`backend`, `frontend`, `fullstack`, `gamedev`), and create a symlink in its `agents/`.

### Adding/Modifying Commands

1. Write `commands/{name}.md`. The frontmatter holds `name` (same as the file name), `description` and `argument-hint`.
2. A command orchestrates: it names the agent for each step, what that agent receives, and what to do with each status it returns.
3. Load the skills the command needs by path: `${CLAUDE_PLUGIN_ROOT}/skills/{name}/SKILL.md`.
4. Append the constraint suffix to every sub-agent prompt.
5. Register the command in the `.claude-plugin/plugin.json` of each plugin that ships it, and create a symlink in its `commands/`.

### Adding/Modifying Skills

`.claude/commands/create-skill.md` and `.claude/commands/refine-skill.md` hold the full procedures; `skills/skill-optimization/SKILL.md` holds the writing rules and the checklist.

1. Write `skills/{name}/SKILL.md`. The frontmatter holds `name` and a single-line `description` that names the situations and phrases that load the skill.
2. Move a topic that only some readers need to a file in `references/`.
3. Add the skill to `skills:` in the frontmatter of each agent that loads it, and to `skills/task-analyzer/references/skills-index.yaml`.
4. Register the skill in the `.claude-plugin/plugin.json` of each plugin that ships it, and create a symlink in its `skills/`.

### Symlinks

- Links are relative: `../../agents/{name}.md`, `../../skills/{name}`.
- On Windows, create them with `mklink` (`mklink /d` for a skill). `ln -s` in Git Bash makes a copy.
- `gamedev` keeps its own `commands/implement.md` and `skills/documentation-criteria`. When you change the shared version, check whether the gamedev one needs the change too.

### Validation

After any change, run `node scripts/validate-plugins.mjs`. It checks registration, symlinks, frontmatter and versions; CI runs it on every pull request.

### Version Updates

Every pull request must include a version bump. Bump patch version in:
- `/.claude-plugin/marketplace.json` (always)
- The `.claude-plugin/plugin.json` of each affected plugin; a change to a shared file affects every plugin that registers it

Only one bump per PR — if the version was already bumped in this branch, do not bump again.

Describe the change in `CHANGELOG.md` under the new marketplace version.

### CLAUDE.md and AGENTS.md

The two files hold the same instructions, for Claude Code and for Codex. When you change one, make the same change in the other.
