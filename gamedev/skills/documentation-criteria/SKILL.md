---
name: documentation-criteria
description: This skill should be used when the user asks to "write a GDD", "write a feature spec", "write a market analysis", "write a UXRD", "write an ADR", "create a design doc", "make a work plan", "update the design system", or "revise a document", or needs guidance on document templates, writing a document for its reader, creation criteria, or determining which documents are required for a given change scope.
---

# Documentation Creation Criteria

Read [authoring-rules.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/authoring-rules.md) before writing, revising, or reviewing any document. It holds Writing for the Reader and Revising a Document.

## Templates

- **[adr-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/adr-template.md)** - Architecture Decision Record template
- **[design-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/design-template.md)** - Technical Design Document template
- **[plan-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/plan-template.md)** - Work Plan template
- **[uxrd-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/uxrd-template.md)** - UX Requirements Document template
- **[design-system-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/design-system-template.md)** - Design system templates: README, foundations, component spec
- **[code-system-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/code-system-template.md)** - Code system templates: README, pattern spec
- **[gdd-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/gdd-template.md)** - Game Design Document template
- **[market-analysis-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/market-analysis-template.md)** - Market Analysis template
- **[feature-spec-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/feature-spec-template.md)** - Feature Specification template

## Creation Decision Matrix

| Condition | Required Documents | Creation Order |
|-----------|-------------------|----------------|
| New Game Project | Market Analysis → GDD → Feature Spec (full) per feature → [UXRD] → Design Doc per part → [ADR] → Work Plan per part | After Feature Spec approval |
| New Game Feature (large) | Feature Spec (full) → [UXRD] → Design Doc per part → [ADR] → Work Plan per part | After Feature Spec approval |
| Medium scale | Feature Spec (lite) → [UXRD] → Design Doc per part → [ADR] → Work Plan per part | After Feature Spec approval |
| Small scale, or Prototype mode at any scale | Feature Spec (lite) → simplified Work Plan | After Feature Spec approval |

Documents in `[brackets]` are conditional.

**A feature spec is written at every scale.** There is one spec per mechanic, and it says how the mechanic works today: a feature that changes a mechanic edits its spec, and a new mechanic gets a new one. It plays the PRD's role in the shared workflow, and its depth follows the scale: `full` at large, `lite` at medium and small (the sections marked *(full depth)* are omitted). At either depth Snapshot, Acceptance Criteria, and Delivery Parts are present, and a section that does not apply is deleted. Design Docs and work plans are written per part; the parts list is the feature spec's Delivery Parts section (see "Parts and plans").

## ADR Creation Conditions

**An ADR is written after the Design Doc, not before it**, and only when a decision the design made passes all three parts of the test:

1. **Costly to reverse** — undoing it later means migrating data, breaking consumers, or coordinated changes across repositories
2. **Binds beyond this feature** — future unrelated work must comply with it
3. **Had real alternatives** — a genuine choice existed and one was taken

Fail any one → no ADR; record the reasoning in the Design Doc. Most features produce none.

Game-specific decisions that commonly meet all three: save-file format, netcode authority model, the engine or renderer target, and the analytics event schema other tools consume. Ordinary mechanics tuning, adding a state to an existing machine, or picking a tween library do not.

## Detailed Document Definitions

**One fact, one document.** Each document owns its content, and no other document retells it, even briefly — it cites it by path and ID (`AC-1`, `OQ-2`, `KD-3`, `uxrd-shop.md` E-8; `references/authoring-rules.md`, "Cite, never retell"). The GDD owns the game's vision, pillars, core loop, list of mechanics and game-wide targets; the Feature Spec how one mechanic works today — acceptance criteria and its balancing values; the UXRD how the HUD and menus look and behave, their exact copy included; the Design Doc how the part is built and what crosses its boundaries, exact contract values included; an ADR one costly decision, carrying the reasoning of the Design Doc KD-n it records (the one sanctioned duplicate); the work plan the order of work; the design system and the code system the project-wide components and patterns. A design decision is written in the GDD when it is game-wide and in the spec when it is one mechanic's.

ADR, Design Doc and Work Plan definitions: `references/authoring-rules.md`, "Document Definitions".

*No PRD is produced on the gamedev path: the feature spec plays its role and carries the Delivery Parts.*

### GDD (Game Design Document)

**Purpose**: Define the game's vision, core loop and list of mechanics

**Includes**:
- Core loop
- Game pillars
- List of mechanics

**Excludes**:
- Technical implementation (→Design Doc)
- Market analysis (→Market Analysis)
- How a mechanic works (→Feature Spec)
- Detailed art specifications (→the Art Direction document; the GDD states the direction in a few lines)

### Market Analysis

**Purpose**: Validate market opportunity and competitive positioning

**Includes**:
- Competitor analysis
- Market sizing
- Target audience
- Monetization potential
- Risk assessment
- Go/No-Go recommendation

**Excludes**:
- Game design details (→GDD)
- Technical specs (→Design Doc)

### Feature Specification

**Purpose**: How one mechanic or screen works today

**Includes**:
- Acceptance criteria (Must / Should / Could)
- **Delivery Parts** — the partition of the acceptance criteria into independently designable parts, with dependencies (see "Parts and plans")
- The existing systems the feature connects to
- Balancing parameters and edge cases (full depth)

**Excludes**:
- Full game vision (→GDD)
- Technical implementation details and the questions the design must settle (→Design Doc)
- Implementation plan (→Work Plan)
- **How the interface looks and behaves** (→UXRD and the design system) — HUD and menu states, microcopy, focus and input navigation, resolutions, design tokens, UI animation. The spec states the observable outcome ("the player sees remaining ammo at all times") and the target level ("readable at 720p", "WCAG 2.1 AA for menus") — not how either is met

### UXRD (UX Requirements Document)

**Purpose**: Specify what the player sees and does for the feature spec's acceptance criteria that have a UI surface — HUD, menus, dialogs. Written by `game-ui-designer` when the feature adds or changes what the player can do on a screen, after Feature Spec approval. When only the look changes, the component specs are updated instead. A UXRD is one file per screen. A screen file holds only what is specific to that screen. What all screens share is written once, in the design system.

**Includes**:
- AC coverage: each user-visible feature-spec acceptance criterion cited by ID in the flow or screen state that delivers it
- Each screen's layout, elements with their text, states and flow
- UX decisions taken here, each with an ID other documents cite — including any change to an existing foundation or component

**Excludes**:
- Feature overview and acceptance criteria text (→Feature Spec; cite by ID)
- Component specs — anatomy, variants, states, per-component accessibility — and foundations — typography, color, spacing, shape, motion, icons (→Design System; link)
- Component implementation, state management, API contracts (→Design Doc)

### Design System

**Purpose**: Hold the game's UI visual language and its reusable components — how they look and work, without code. It lives in `docs/design-system/`, is shared by every feature, and is owned by `game-ui-designer`.

**Includes**:
- `README.md`: the source (the art direction in `docs/art/`, the GDD, an external design system, or defined here), the direction in one phrase with references, and an index
- `foundations.md`: typography, color roles, spacing and density, shape and elevation, motion, iconography, all screens
- `components/{component-name}.md`: purpose, anatomy, variants and sizes, states, content rules, accessibility

**Excludes**:
- Feature flows, screens, and copy (→UXRD)
- Code of any kind — theme config, token source, GameObject setup, markup (→implementation)
- What the art direction or an external design system already defines (cite it; fill only its gaps)

### Code System

**Purpose**: The project's way of structuring code — architecture style, layer map, module boundaries, and the canonical pattern for each recurring problem — without code. Lives in `docs/code-system/`, shared by every feature, owned by `technical-designer`. Created by `/code-context` or by the first Design Doc that needs it, and approved and reviewed only as part of a Design Doc.

**Excludes**:
- Feature-specific wiring, contracts, and flows (→Design Doc)
- Code of any kind (→implementation; the Reference path points at it)
- A single decision taken against alternatives (→ADR, or a Key Decision in the Design Doc)
- What an engine convention or reference architecture already defines (cite it; fill only its gaps)

## Scale Axes

**File count is one scale signal, not the deciding rule.** Contract, data, boundary, and decision risk can each raise the scale on their own — a two-file change that breaks a save-file format or a networked contract is not a small-scale change. A save-format migration counts as a persisted-data migration. The highest scale any axis triggers wins.

## Storage Locations

Documents are grouped **by mechanic**, not by document type: the feature folder is `docs/mechanics/{mechanic}/`. Game-wide documents (GDD, market analysis) stay global, as do ADRs — a decision usually outlives and spans features — and the design system and the code system, which every feature shares.

```
docs/
├── adr/ADR-0007-save-format.md
├── design-system/{README,foundations}.md, components/{component-name}.md
├── code-system/README.md, patterns/{pattern-name}.md
├── game-design/{project}-gdd.md
├── art/{project}-art-direction.md
├── resources/market-research/{market_overview,summary}.md
├── ui/uxrd-{screen}.md
└── mechanics/{mechanic}/
    ├── {mechanic}-spec.md
    ├── uxrd-{screen}.md
    ├── design-{part}.md
    └── {part}/
        ├── {plan-name}.md
        └── analysis/{topic}.md
```

| Document | Path | Naming Convention | Template |
|----------|------|------------------|----------|
| ADR | `docs/adr/` | `ADR-[4-digits]-[title].md` | [adr-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/adr-template.md) |
| Design Doc | `docs/mechanics/{mechanic}/` | `design-{part}.md` | [design-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/design-template.md) |
| Work Plan | `docs/mechanics/{mechanic}/{part}/` | `YYYYMMDD-{type}-{description}.md` | [plan-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/plan-template.md) |
| Analysis deliverable | `docs/mechanics/{mechanic}/{part}/analysis/` | `{topic}.md` | — |
| UXRD | `docs/mechanics/{mechanic}/`; game-wide screens `docs/ui/` | `uxrd-{screen}.md`; `uxrd.md` with several screens | [uxrd-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/uxrd-template.md) |
| Design System | `docs/design-system/` | `README.md`, `foundations.md`, `components/{component-name}.md` | [design-system-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/design-system-template.md) |
| Code System | `docs/code-system/` | `README.md`, `patterns/{pattern-name}.md` | [code-system-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/code-system-template.md) |
| GDD | `docs/game-design/` | `[project-name]-gdd.md` | [gdd-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/gdd-template.md) |
| Market Analysis | `docs/resources/market-research/` | `market_overview.md`, `summary.md` | [market-analysis-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/market-analysis-template.md) |
| Feature Spec | `docs/mechanics/{mechanic}/` | `{mechanic}-spec.md` | [feature-spec-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/feature-spec-template.md) |
| Art Direction | `docs/art/` | `[project-name]-art-direction.md` | N/A |


### Parts and plans

A **part** is one independently designable slice of a feature — `core`, `combat`, `hud`, `save-migration`. Every feature has at least one, so every agent resolves paths with a single glob. `design-{part}.md` and the directory `{part}/` share the part name and are read as a pair.

The split is a product-phase decision: `requirement-analyzer` proposes it in `parts[]`, `mid-game-designer` refines it into the feature spec's Delivery Parts section, and the user confirms it at Feature Spec approval, before any design begins. The confirmed Delivery Parts are the only source of part names — a designer does not invent one. When a feature has no parts list, the caller names one part. Cut along a real seam (engine systems versus HUD, a save-format migration versus the feature it enables, two mechanics with separate state owners); keep one part when one Design Doc holds the feature coherently. Do not split by schedule — the five game stages are stages within one plan, not parts. Every Must Have acceptance criterion belongs to exactly one part, and a Should Have or Could Have belongs to a part or is explicitly deferred; `dependsOn` is acyclic and fixes the order parts are designed and built in; a change to the list restarts from `requirement-analyzer` and returns to Feature Spec approval. A built part changes through a new plan in its folder.

A part may hold several plans. When it does, each plan declares its position in frontmatter; a part with one plan carries neither `plan` nor `depends-on`:

```yaml
---
feature: combat-rework
part: core
design: design-core.md
plan: 2 of 3
depends-on: 20260726-feature-combat.md  # previous plan filename; omit for the first
temporary: true               # AI working file (documentation-criteria)
---
```

`design` is `none` only for a simplified plan — small scale, or Prototype mode at any scale — where the lite feature spec is the specification and the plan traces to its acceptance criteria.

The part is done when every work item of every plan is ticked and the file count matches `M`. The plan that runs now holds an unticked work item, and its `depends-on` plans are fully ticked.

Escalate rather than guess when the file count disagrees with the `M` in `plan: N of M`, or when a `depends-on` names a missing file.

## Diagram Requirements

Required diagrams for each document:

| Document | Required Diagrams | Purpose |
|----------|------------------|---------|
| GDD | Core loop diagram | Show the loop the player repeats before the text describes it |
| Feature Spec | Part dependency diagram (three or more parts) | Show the order parts are designed and built in |
| UXRD | A wireframe and a user flow per screen | Show what the player sees and the path through the screen |
| ADR | Option comparison diagram (when needed) | Visualize trade-offs |
| Design Doc | the C1–C4 levels the change touches, at least one; each AC that crosses a container boundary, or has a failure path that changes state, is shown in a sequence diagram | Zoom from context to code as far as the change reaches; show each such flow as the running system executes it |
