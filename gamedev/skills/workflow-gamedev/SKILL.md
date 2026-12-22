---
name: workflow-gamedev
description: This skill governs the product phase for game development — scenario detection, development modes, market analysis, GDD, and the game design disciplines that precede technical design. Automatically loaded when orchestrating game development work, or when "GDD", "game design", "core loop", "game feel", "art direction", or "prototype mode" are mentioned.
---

# Game Development Product Phase

This skill replaces `workflow-product` for game development. Everything after it is unchanged: the technical phase is `workflow-technical`, and planning plus execution is `workflow-execution` (substituting `gamedev-work-planner` for the planner). Shared mechanics — invoking agents, response contracts, delegation boundaries, file ownership — are in `workflow-orchestration`.

A game feature and a service endpoint need the same design rigour, the same codebase fact gathering, and the same verification. What differs is upstream: what "the product" is, who defines it, and how a project starts.

## Scope

**In scope**: scenario detection, development-mode routing, market analysis, GDD, feature specs, art direction, game UI/UX, and the stop points gating each.

**Out of scope**: codebase fact gathering, Design Doc, ADR, and test skeletons — all `workflow-technical`, used unchanged. Work plan, batch approval, and execution — all `workflow-execution`.

## Gamedev Agents

| Agent | Owns |
|-------|------|
| **producer-agent** | Project scope and timeline; project config, team selection, resource plan |
| **market-analyst** | Market analysis, competitor research, Go/No-Go |
| **sr-game-designer** | Game vision — GDD (pillars, core loop, list of mechanics) |
| **mid-game-designer** | Feature specifications derived from GDD systems |
| **sr-game-artist** | Art direction, style guide, colour palette |
| **game-ui-designer** | Game UI/UX — HUD, menus, interaction, accessibility |
| **qa-agent** | The played feature against its documents, after the feature run |

### Principles

- **The GDD holds the vision, the core loop and the list of mechanics**; changes to it require the user's approval at the GDD stop. How a mechanic works is in its feature spec.
- **producer-agent holds scope authority.** When a design decision expands scope or timeline, ask it for a scope ruling before the document's stop; what it escalates goes to the user.

## Scenario Detection

The orchestrator selects the flow from what already exists in the repository, after `requirement-analyzer` returns:

```yaml
scenarioDetection:
  checkProjectConfig: "Does docs/project-config.json exist?"
  checkGDD: "Does docs/game-design/*-gdd.md exist?"

  rules:
    - condition: "No project-config.json AND no GDD"
      scenario: "A (New Project)"
    - condition: "GDD exists"
      scenario: "B (Existing Project)"
    - condition: "project-config.json exists AND no GDD"
      scenario: "B (Existing Project, pre-GDD)"
      note: "Ask at the first stop whether to create the GDD first — feature specs derive from it"
```

## Development Mode Routing

Detected by the orchestrator from the user's request, after `requirement-analyzer` returns. Confirm the detected mode at the first stop rather than assuming it.

| Mode | Trigger words |
|------|---------------|
| Full Development | "full", "complete game", "production" — and the default when none match |
| Design Only | "design only", "concept", "documentation only" |
| Prototype | "prototype", "proof of concept", "POC", "rapid" |

| Mode | Description | Flow modification |
|------|-------------|-------------------|
| **Full Development** | Standard scale-based flow | None |
| **Design Only** | Run the product phase to completion, stop before technical design | Deliver the design package; no implementation |
| **Prototype** | requirement-analyzer → [Stop: requirements + development mode] → sr-game-designer (core loop only) → mid-game-designer (lite feature spec, one part) → one review over both → [Stop: GDD and Feature Spec approval] → simplified plan with `design: none`, at any scale | Skip market analysis, art direction, UI, and the technical phase; the lite spec still exists, so the parts list holds, and the plan's traceability maps to the spec's acceptance criteria |

## Flow

### Scenario A — New Project

1. **requirement-analyzer** → requirements + project discovery + preliminary part proposal
   **[Stop: requirements + development mode selection]**
2. **market-analyst** → market analysis, competitor research, Go/No-Go
   **[Stop: Go/No-Go]**
3. **producer-agent** → project config, team selection, resource plan
4. **sr-game-designer** → GDD (vision, pillars, core loop, list of mechanics), then its review
   **[Stop: GDD approval]**
5. **mid-game-designer** (`depth: full`) → one feature spec per mechanic in scope, each with its **Delivery Parts** section refining the part proposal, then its review
   **[Stop: Feature Spec approval — includes the parts split]** — once per feature
6. *[When producer-agent's `disciplines` marks it needed]* **sr-game-artist** → art direction, style guide, palette
7. *[When producer-agent's `disciplines` marks it needed]* **game-ui-designer** → UXRD for the game UI (HUD, menus, interaction, accessibility) and the `docs/design-system/` files it touches, then its review
   **[Stop: UXRD approval]**

**Design Only mode stops here** — deliver the design package.

→ hand off to `workflow-technical`, **once per feature spec**: each feature has its own spec, its own parts list, and its own run of the technical and execution phases. The exit gate and handoff below are evaluated per feature.

### Scenario B — Large Feature in an existing project

1. **requirement-analyzer** → requirements analysis + preliminary part proposal
   **[Stop: requirements confirmation]**
2. *[Conditional]* **sr-game-designer** → GDD update (when the feature adds a mechanic to the list), then its review
   **[Stop: GDD approval]**
3. **mid-game-designer** (`depth: full`, or `update` when a spec already covers the feature) → feature spec with Delivery Parts, then its review
   **[Stop: Feature Spec approval — includes the parts split]**
4. *[Conditional]* **sr-game-artist** (when the art direction changes), **game-ui-designer** (as in "Medium scale", step 4)

→ hand off to `workflow-technical`

### Medium scale

1. **requirement-analyzer** → requirement analysis + preliminary part proposal
   **[Stop: requirements confirmation]**
2. *[Conditional]* **sr-game-designer** → GDD update (when new mechanics are involved), then its review
   **[Stop: GDD approval]**
3. **mid-game-designer** (`depth: lite`, or `update` when a spec already covers the feature) → feature spec with Delivery Parts, then its review
   **[Stop: Feature Spec approval — includes the parts split]**
4. *[Conditional]* **game-ui-designer** (when what the player can do on a screen changes: UXRD, or `update` when one already covers the screen; when only the look changes: the component specs; then its review, then **[Stop: UXRD approval]**)

→ hand off to `workflow-technical`

### Small scale

1. **requirement-analyzer** → requirement analysis + single-part proposal
   **[Stop: requirements confirmation]**
2. **mid-game-designer** (`depth: lite`, or `update` when a spec already covers the feature) → a short feature spec: the change, its acceptance criteria, one part, then its review
   **[Stop: Feature Spec approval]**

No technical documents → `workflow-execution` for a simplified plan whose traceability maps to the spec's acceptance criteria.

## Stop Points

| Stop | After | What the user decides |
|------|-------|----------------------|
| Requirements + mode | requirement-analyzer | Scope, scale, which development mode applies; a first look at the proposed parts |
| Go/No-Go | market-analyst | Whether the project proceeds at all (Scenario A) |
| GDD approval | the GDD's review completes | Whether the vision, pillars, and core loop are right (Scenario A and B) |
| Feature Spec approval | the feature spec's review completes | Whether the acceptance criteria are right, and whether the Delivery Parts split is the right one — every scale |
| UXRD approval | the UXRD's review completes | Whether the flows, screen states, and accessibility are right, and the design-system files the UXRD created or changed — only when a UXRD or a design-system file was written |

Each document is reviewed once after its author returns and before its stop, and the stop shows the verdict and the findings still open — see `workflow-orchestration`, "Document Review" and "Explicit Stop Points".

Each stop happens once per feature (Scenario A: once per feature in scope). Per-part stops begin in `workflow-technical`.

The technical phase adds Design Doc approval and, when one is written, ADR approval. Batch approval belongs to `workflow-execution`.

## Exit Gate [BLOCKING]

Run before handing off to `workflow-technical`. It stands in for `workflow-product`, "Handoff to `workflow-technical`", with the game artifacts substituted.

☐ The user has confirmed requirements and the detected development mode
☐ Scenario (A or B) is recorded, with the evidence that selected it
☐ Go/No-Go decision recorded (Scenario A)
☐ GDD exists and is approved, or an explicit note that this feature does not change it
☐ Feature spec exists at the depth the scale requires and is approved
☐ Conditional disciplines are either produced or explicitly marked not applicable — art direction, UI/UX
☐ The parts list is confirmed — the approved feature spec's Delivery Parts section. Every part has a name, what it covers, a `cutAlong` seam, and `dependsOn` entries naming other parts in the list, with no cycle
☐ Every open question is written down with the decision it blocks and who resolves it
☐ Every `critical` or `important` finding from a document's review is resolved, or the user accepted it at the stop

**Handoff payload**:

| Item | Form |
|------|------|
| GDD | `docs/game-design/{project}-gdd.md`, or "unchanged by this feature" — context for the designers |
| Feature spec | `docs/mechanics/{mechanic}/{mechanic}-spec.md`, with its depth — stands in for the PRD in the technical phase |
| Discipline outputs | Paths for art direction, UI/UX — or "N/A" each; the `game-ui-designer` output stands in for the UXRD, with the `docs/design-system/` files it created or changed |
| Parts list | `{name, covers, cutAlong, dependsOn}` per part, in dependency order — copied from the feature spec's Delivery Parts; `workflow-technical` designs one `design-{part}.md` per entry |
| Scale | `{small\|medium\|large}` plus `decidingAxis` |
| Open questions | List of `question → decision it blocks → owner` |

**Design Only mode terminates here** — deliver the payload as the design package rather than handing off.

**ENFORCEMENT**: an unchecked item means the phase is not finished. A discipline left neither produced nor marked N/A becomes an unowned gap that surfaces during implementation.

## QA Check

When the feature changes what the player sees, run **qa-agent** after the feature run and before Final Cleanup. Pass it the paths of the feature spec, the UXRD, the Design Docs and the GDD that exist, the files the feature changed, and the run command.

- `pass` → Final Cleanup.
- `fail` → `task-executor` Fix Mode with `findings` as `requiredFixes`, under the steps and the limit of `workflow-execution`, "Fix cycle"; then qa-agent checks the fixes. What is left after the limit goes to the user.
- `blocked` → the user.

`notTested` goes to the completion report. Under `per-feature`, the feature's commit waits for this check.

## Phase Note for Execution

The 5 game development stages (Core Mechanics, Game Feel, Art, UI, QA) are stages **within one work plan**, not separate plans. A stage holds one or more plan phases, numbered sequentially through the plan; a plan phase is what one executor run finishes and one commit holds. The `per-phase` commit strategy in `workflow-execution` commits per plan phase, and quality-fixer's `phase` scope runs at the end of each. Reach for a second plan only when a later pass is genuinely deferred — a post-playtest tuning round — rather than to model the stage sequence.
