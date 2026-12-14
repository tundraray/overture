---
name: documentation-criteria
description: This skill should be used when the user asks to "create a PRD", "write a UXRD", "write an ADR", "create a design doc", "make a work plan", "update the design system", or "revise a document", or needs guidance on document templates, writing a document for its reader, creation criteria, or determining which documents are required for a given change scope.
---

# Documentation Creation Criteria

Read [authoring-rules.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/authoring-rules.md) before writing, revising, or reviewing any document. It holds Writing for the Reader and Revising a Document.

## Templates

- **[prd-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/prd-template.md)** - Product Requirements Document template
- **[adr-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/adr-template.md)** - Architecture Decision Record template
- **[design-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/design-template.md)** - Technical Design Document template
- **[plan-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/plan-template.md)** - Work Plan template
- **[uxrd-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/uxrd-template.md)** - UX Requirements Document template
- **[design-system-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/design-system-template.md)** - Design system templates: README, foundations, component spec
- **[code-system-template.md](${CLAUDE_PLUGIN_ROOT}/skills/documentation-criteria/references/code-system-template.md)** - Code system templates: README, pattern spec

## Creation Decision Matrix

| Scale | Required Documents (`[brackets]`: conditional) |
|-------|-------------------|
| Large | PRD (full) → [UXRD] → Design Doc per part → [ADR] → Work Plan per part |
| Medium | PRD (lite) → [UXRD] → Design Doc per part → [ADR] → Work Plan per part |
| Small | PRD (lite) → simplified Work Plan |

A PRD is written at every scale (depth: "PRD depth" below); Design Docs and work plans per part ("Parts" below). The scale and its `decidingAxis` come from `task-analyzer`'s five-axis assessment ("Estimate Task Scale"); file count alone never decides it.

## ADR Creation Conditions

An ADR is written after the Design Doc, extracting a decision the design made; most features produce none.

### The test

Write an ADR only when **all three** hold; otherwise the reasoning stays in the Design Doc:

1. **Costly to reverse** — undoing it means migrating data, breaking consumers, or coordinated changes across repositories.
2. **Binds beyond this feature** — future unrelated work must comply with it.
3. **Had real alternatives** — a genuine choice existed and one was taken; a single viable option is a constraint stated in the Design Doc.

### Signals worth applying the test to (not automatic triggers)

- **Persistence and data flow**: storage medium changes, a new persisted format, a change in where the system of record lives
- **Contract shape crossing a boundary**: a schema or API shape other teams or services consume
- **Dependency direction**: a new layer, an inverted dependency, a module boundary moved
- **Foundational external dependency**: a framework or platform choice future code will be written against — *not* every library addition
- **Security or compliance posture**: an authentication model, a data residency or retention decision

Deep nesting, a shared function, a new state in an existing machine, coordinating a few async calls, or adopting a utility library are ordinary design work for the Design Doc's Key Decisions.

## Detailed Document Definitions

**One fact, one document.** Each document owns its content, and no other document retells it, even briefly — it cites it by path and ID (`UC-2`, `AC-01.3`, `FR-05`, `KD-3`, `uxrd.md` MC-8; `references/authoring-rules.md`, "Cite, never retell"). The PRD owns what the user gets and why — requirements and acceptance criteria; the UXRD how the interface looks and behaves, its exact copy included; the Design Doc how the part is built and what crosses its boundaries, exact contract values included; an ADR one costly decision, carrying the reasoning of the Design Doc KD-n it records (the one sanctioned duplicate); the work plan the order of work; the design system and the code system the project-wide components and patterns. A section that refines a fact another document owns holds only the refinement and the cited ID.

ADR, Design Doc and Work Plan definitions: `references/authoring-rules.md`, "Document Definitions".

### PRD (Product Requirements Document)

**Purpose**: Define business requirements and user value

**Includes**: business requirements and user value; users and use cases; functional requirements, each a capability with an observable outcome and an acceptance criterion, prioritized by MoSCoW, with every Won't Have exclusion and its reason; success criteria (how, after release, the goal is seen to be reached); product-level constraints, assumptions and risks; **Delivery Parts** ("Parts" below) and, for three or more parts, their dependency diagram.

**PRD depth**:

| Depth | When | Sections |
|-------|------|----------|
| `full` | Large scale | Every template section not marked *when applicable* |
| `lite` | Medium and small scale | Snapshot, Background, Users and Use Cases, Functional Requirements with MoSCoW and acceptance criteria, Non-Functional Requirements, Delivery Parts, Success Criteria and Constraints and Risks when the feature has any, Undetermined Items while any remain |

In a lite PRD every requirement still carries an acceptance criterion and a MoSCoW priority, and every Must Have belongs to a part. An existing PRD is updated rather than duplicated, at the depth it already has.

**Excludes**:
- **How the system does it** (→Design Doc) — field and schema lists, storage technology, protocols, library choices and versions, file paths, process and recovery mechanics; an inventory of existing dependencies (→the design's codebase analysis). A requirement states the capability and its observable outcome; a technical choice the user fixed is one line in Constraints; a choice the author would make goes to the Design Doc
- Technical selection rationale (→ADR)
- **Implementation phases and work breakdown** (→Work Plan) — a part is a slice of *what* is built, a phase a step in *when*
- **How the interface looks and behaves** (→UXRD and the design system) — screen states (loading, empty, error), microcopy, ARIA attributes and focus behaviour, breakpoints, design tokens, animation. The PRD states the observable outcome ("the open thread is marked as current") and, in Non-Functional Requirements, the target level ("WCAG 2.1 AA", "usable from 360 px") — not how either is met
- **Decisions for the design and ADR signals** (→requirement-analyzer output and the Design Doc)

### UXRD (UX Requirements Document)

**Purpose**: Specify what the user sees and does for the PRD's requirements that have a user-visible surface. Written when the work has a UI surface, after PRD approval.

**Includes**: each user-visible PRD acceptance criterion cited by ID in the flow or screen state that delivers it; a Component Inventory linking each component to its design-system spec, marked reused, extended, or new; user flows, each citing the PRD use cases it implements; screens with wireframe, placement, behaviour and their own states (loading, empty, error); global accessibility rules (focus moves no component spec decides, announcements), responsive behaviour per screen, and the feature's one list of microcopy; UX decisions with IDs, including any change to an existing foundation or component.

**Excludes**:
- Summary, background, users, use cases, requirements, and acceptance criteria text (→PRD; cite by ID)
- Success metrics and priorities (→PRD)
- Component specs — anatomy, variants, states, per-component accessibility — and foundations — typography, color, spacing, shape, motion, icons (→Design System; link)
- Component implementation, state management, API contracts (→Design Doc)
- Terms already in the PRD's Terms

### Design System

**Purpose**: The product's visual language and reusable components — how they look and work, without code. Lives in `docs/design-system/`, shared by every feature, owned by `ux-designer`.

**Includes**: `README.md` — the source (brand book, external design system, or defined here), the direction in one phrase with references, an index; `foundations.md` — typography, color roles for light and dark, spacing and density, shape and elevation, motion, iconography; `components/{component-name}.md` — purpose, anatomy, variants and sizes, states, content rules, accessibility.

**Excludes**:
- Feature flows, screens, and copy (→UXRD)
- Code of any kind — CSS, token source, props, markup (→implementation)
- What a brand book or external design system already defines (cite it; fill only its gaps)

**Lifecycle**: the `design-system` skill, "Workflow".

### Code System

**Purpose**: The project's way of structuring code — architecture style, layer map, module boundaries, and the canonical pattern for each recurring problem — without code. Lives in `docs/code-system/`, shared by every feature, owned by `technical-designer` and `technical-designer-frontend`. Created by `/code-context` or by the first Design Doc that needs it, extended through the Design Docs that cite it, and approved and reviewed only as part of such a Design Doc.

**Includes**: `README.md` — the source (derived from the code, a reference architecture, or defined here), the style in one paragraph, the layer map with its dependency rule, the module boundaries, an index; `patterns/{pattern-name}.md` — problem, shape, the reference implementation's path, and what it is not for.

**Excludes**:
- Feature-specific wiring, contracts, and flows (→Design Doc)
- Code of any kind — snippets, signatures, config (→implementation; the Reference path points at it)
- A single decision taken against alternatives (→ADR, or a Key Decision in the Design Doc)
- What a framework convention or reference architecture already defines (cite it; fill only its gaps)

**Lifecycle**: the `code-system` skill, "Workflow".

## Storage Locations

Documents are grouped by feature. ADRs, the design system, and the code system are global.

```
docs/
├── adr/
│   └── ADR-0007-token-storage.md
├── design-system/
│   ├── README.md
│   ├── foundations.md
│   └── components/
│       └── {component-name}.md
├── code-system/
│   ├── README.md
│   └── patterns/
│       └── {pattern-name}.md
└── features/
    └── {feature}/
        ├── prd.md
        ├── uxrd.md
        ├── design-{part}.md
        └── {part}/
            ├── {plan-name}.md          # e.g. 20260726-feature-auth.md
            └── analysis/
                └── {topic}.md
```

ADR files are named `ADR-[4-digits]-[title].md`; work plans `YYYYMMDD-{type}-{description}.md`.

### Parts

A **part** is one independently designable slice of a feature, named in short kebab-case (`core`, `api`, `checkout-ui`, `migration`); every feature has at least one. `design-{part}.md` states what to build; the directory `{part}/` holds the plans that build it.

Parts are settled in the product phase, before any design: `requirement-analyzer` proposes `parts[]`, `prd-creator` refines it into the PRD's "Delivery Parts" section — the authoritative record — and the user confirms it at PRD approval. Small scale has one part; medium rarely more than two. The confirmed Delivery Parts section is the **parts list** and the only source of part names: a designer does not invent one, and a plan's `part:` frontmatter names one from it.

A part record carries:

| Field | Meaning |
|-------|---------|
| `name` | Short kebab-case identifier; becomes `design-{name}.md` and `{name}/` |
| `covers` | The requirements this part delivers — by id or title from the PRD or the requirement analysis |
| `cutAlong` | The seam the slice is cut on: `backend`, `frontend`, `domain` (a bounded context), `release-unit` |
| `dependsOn` | Parts whose approved design this part consumes as a contract; empty for the first |
| `rationale` | Why this is a separate part — or why the feature is one part — in one sentence |

#### How to split

Cut along a seam where the two sides carry different design concerns and meet at a contract:

- **By layer** — a service contract and the screen consuming it (`api`, `web`)
- **By domain** — two bounded contexts with their own data owners (`billing`, `notifications`)
- **By release unit** — a data migration that must land before the feature it enables (`migration`, `core`)

Keep **one part** — the common case — when the requirements share one layer and one domain. Do **not** split by schedule (foundation / core / integration are work-plan phases), by estimated size, or into a part that owns no Must Have requirement.

#### Rules

- **Every Must Have requirement belongs to exactly one part.** Should Have and Could Have requirements belong to a part or are explicitly deferred.
- **Dependencies are acyclic, and design order is dependency order.** A part is designed only after every part in its `dependsOn` has an approved design.
- **PRD and UXRD sit at feature level**; a UI part reads the feature's single `uxrd.md`.
- **Changing the parts list is a PRD change** (`prd-creator`, `update` mode, back to the PRD approval stop). Designs of untouched parts stay approved; an implemented part is frozen — altering it is a new feature.

### Plans within a part

When a part has more than one work plan, each declares its position in frontmatter; a single plan carries neither `plan` nor `depends-on`:

```yaml
---
feature: user-auth              # required
part: core                      # required
design: design-core.md          # required — back-reference to the governing design
plan: 2 of 3                    # only when the part has more than one plan — position and expected total
depends-on: 20260726-feature-auth.md  # only when the part has more than one plan; omitted for the first
temporary: true               # required — AI working file (authoring-rules.md, Temporary Working Files)
---
```

The frontmatter is the single source of truth for plan sequencing: the part has `M` plans (one when no plan carries `plan:`); the plan that runs now holds an unticked work item and its `depends-on` plans are fully ticked; order follows the `depends-on` chain, never filename sort; the part is done when every work item of every plan is ticked and the file count matches `M`.

**Escalate rather than guess** when the number of plan files disagrees with `M`, or a `depends-on` names a file that does not exist.

### Resolution globs

PRDs `docs/features/*/prd.md` (parts list: its "Delivery Parts" section); UXRDs `docs/features/*/uxrd.md`; Design Docs `docs/features/*/design-*.md`; work plans `docs/features/*/*/*.md` (one part: `docs/features/{feature}/{part}/*.md`); ADRs `docs/adr/ADR-*.md`; component specs `docs/design-system/components/*.md`; pattern specs `docs/code-system/patterns/*.md`.

A design's layer is not in its filename: read the document (React/component/UI versus API/data/infrastructure signals) or take it from a layer-defined part name.

### Small scale

Small scale produces a lite PRD and a simplified work plan, and no Design Doc. The plan's `design:` frontmatter is `none` with the note `small scale — the PRD is the specification`; `work-planner`'s rule that a plan needs an approved design is exempted at this scale only, and the plan's work items cite PRD requirements.

## Diagram Requirements

Every diagram follows the `mermaid-diagrams` skill (palette, redraw test, path animation, render check):

| Document | Required Diagrams |
|----------|------------------|
| PRD | Part dependency diagram (three or more parts, either depth) |
| ADR | Option comparison diagram (when needed) |
| Design Doc | The C1–C4 levels the change touches, at least one (`mermaid-diagrams` `references/c4-levels.md`); a sequence diagram per AC that crosses a container boundary or has a failure path that changes state |
