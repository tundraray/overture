# Gamedev Workflows

Detailed workflow diagrams for the gamedev-overture plugin. These extend the [shared overture workflows](workflows.md) with game-specific phases and agents.

---

## Scenario Detection

When you run `/implement`, the requirement-analyzer inspects your project to determine the right workflow path. Two factors drive routing: **scenario** (new vs existing project) and **scale** — the highest of five axes (files, observable outcomes, contracts/data, boundaries, decision risk); file count alone never decides.

**Detection logic**:
- If no `project-config.json` and no GDD exist — **Scenario A: New Project**. Full pipeline including market analysis and GDD creation from scratch
- If a GDD already exists — **Scenario B: Existing Project**. Skip market analysis; the GDD is updated only when the feature adds a mechanic to its list
- If `project-config.json` exists but no GDD — **Pre-GDD Project**. Treated as Scenario B (the project exists but design hasn't started)

After scenario detection, scale determines the depth of the design pipeline: Large (typically 6+ files), Medium (typically 3-5), or Small (typically 1-2) — or higher when another axis, such as a save-format change, raises it.

```mermaid
graph TD
    A[User Request] --> B[requirement-analyzer]
    B --> C{project-config.json exists?}
    C --> |No| D{GDD exists?}
    C --> |Yes| E{GDD exists?}
    D --> |No| F[Scenario A: New Project]
    D --> |Yes| H[Scenario B: Existing Project]
    E --> |Yes| H
    E --> |No| G[Scenario B: Pre-GDD Project]
    F --> SC{Scale?}
    H --> SC
    G --> SC
    SC --> |Large| L[Large Flow]
    SC --> |Medium| M[Medium Flow]
    SC --> |Small| S[Small Flow]
```

---

## Development Modes

The requirement-analyzer also determines the development mode based on your request. This controls how far the pipeline runs.

- **Full Development** — Standard scale-based flow. Goes from design through implementation and quality checks. Use for production features
- **Design Only** — Executes design phases (market analysis, GDD, feature specs, art direction, UI) but stops before implementation. Delivers a design package you can implement later or hand off to another team
- **Prototype** — Minimal pipeline focused on getting a playable core loop fast. Skips market analysis and art direction. Creates a simplified plan targeting mechanics execution only

```mermaid
graph LR
    REQ[requirement-analyzer] --> MODE{Development Mode?}
    MODE --> |Full Development| FULL[Standard scale-based flow]
    MODE --> |Design Only| DESIGN[Execute through design phases only]
    MODE --> |Prototype| PROTO[Core mechanics only]
    DESIGN --> STOP[Deliver design package]
    PROTO --> SIMPLE[Simplified plan → mechanics execution]
```

---

## Large Scale — Scenario A: New Project

The most comprehensive flow. Used when creating a new game from scratch with 6+ files expected. Covers the full lifecycle from market research to deployment-ready code.

**Key characteristics**:
- Market analysis with explicit Go/No-Go gate — if market conditions are unfavorable, the workflow stops here
- GDD is created from scratch by sr-game-designer, establishing vision, pillars, core loop, and the list of mechanics
- Specialist agents contribute their domain (art, UI)
- Conditional ADR if architecture changes are needed (new frameworks, data flow redesigns)
- Stop points for user approval: requirements, Go/No-Go, GDD, each feature spec (with its parts split), the UXRD, each part's Design Doc, each part's plan

**Agent sequence**:
1. requirement-analyzer → scope, requirements, development mode selection
2. market-analyst → market size, competitors, monetization, Go/No-Go recommendation
3. producer-agent → project config, team selection, resource plan
4. sr-game-designer → GDD (vision, pillars, core loop, list of mechanics)
5. document-reviewer → GDD quality review
6. mid-game-designer → one feature spec per mechanic with acceptance criteria, balancing, and **Delivery Parts** — the split into independently designable parts, approved by you per feature
7. sr-game-artist, when the project config needs it → art direction, style guide, palette
8. game-ui-designer, when the project config needs it → HUD, menus, interaction patterns, accessibility
9. technical-designer → Design Doc for each part in turn
10. gamedev-work-planner → plan for the part, phases grouped by stage
11. Autonomous execution: task-executor per plan phase, a quality gate and commit at each phase end; one full test run closes the feature, then qa-agent plays it when the player sees a change

```mermaid
graph TB
    A[User Request] --> B[requirement-analyzer]
    B --> |"Stop: Requirements + Dev Mode"| MA[market-analyst]
    MA --> |"Stop: Go/No-Go"| PA[producer-agent]
    PA --> SGD[sr-game-designer → GDD]
    SGD --> DR1[document-reviewer]
    DR1 --> |"Stop: GDD Approval"| MGD[mid-game-designer → feature spec with Delivery Parts]
    MGD --> DRF[document-reviewer]
    DRF --> |"Stop: Feature Spec Approval, per feature"| ART[sr-game-artist]
    ART --> UI[game-ui-designer → UXRD]
    UI --> |"Stop: UXRD Approval"| PART[Next part in dependency order]
    PART --> TD2[technical-designer → Design Doc for the part]
    TD2 --> DR3[document-reviewer]
    DR3 --> SYNC[design-sync]
    SYNC --> |"Stop: Design Doc Approval, per part"| ADR{Decision passes the ADR test?}
    ADR --> |Yes| TD1[technical-designer → ADR]
    TD1 --> DR2[document-reviewer]
    DR2 --> |"Stop: ADR Approval"| ATG[acceptance-test-generator]
    ADR --> |No| ATG
    ATG --> WP[gamedev-work-planner → plan for the part]
    WP --> |"Stop: Batch Approval, per part"| LOOP[task-executor per plan phase → quality gate and commit per phase]
    LOOP --> MORE{More parts?}
    MORE --> |Yes| PART
    MORE --> |No| FULL[Full run, once per feature]
    FULL --> QA[qa-agent, when the player sees a change]
    QA --> DONE[Completion Report]
```

---

## Large Scale — Scenario B: Large Feature (Existing Project)

Used when adding a major feature (6+ files) to an existing project that already has a GDD. Skips market analysis and project setup — goes straight to the feature spec.

**Key differences from Scenario A**:
- No market analysis or producer-agent — the project already exists
- GDD is updated only when the feature adds a mechanic to its list; a spec that already covers the mechanic is edited in place
- Specialist agents are conditional based on feature type — a pure code feature won't involve sr-game-artist or game-ui-designer
- Fewer stop points since project context is already established

**Feature-type routing**: After the feature spec, the workflow branches based on what the feature involves:
- **Art** → sr-game-artist (new visual assets, style changes)
- **UI** → game-ui-designer (new screens, HUD elements, menu changes)
- **Code only** → straight to technical-designer

```mermaid
graph TB
    A[User Request] --> B[requirement-analyzer]
    B --> |"Stop: Requirements"| NEW{Adds a mechanic to the list?}
    NEW --> |Yes| SGD[sr-game-designer → GDD update]
    NEW --> |No| MGD
    SGD --> DR1[document-reviewer]
    DR1 --> |"Stop: GDD Approval"| MGD[mid-game-designer → feature spec with Delivery Parts]
    MGD --> DRF[document-reviewer]
    DRF --> |"Stop: Feature Spec Approval"| COND{Feature type?}
    COND --> |Art| ART[sr-game-artist]
    COND --> |UI| UI[game-ui-designer]
    COND --> |Code only| TD
    ART --> TD[technical-designer → Design Doc]
    UI --> TD
    TD --> DR2[document-reviewer]
    DR2 --> SYNC[design-sync]
    SYNC --> |"Stop: Design Doc Approval, per part"| ADR{Decision passes the ADR test?}
    ADR --> |Yes| TDA[technical-designer → ADR]
    TDA --> DRA[document-reviewer]
    DRA --> |"Stop: ADR Approval"| ATG[acceptance-test-generator]
    ADR --> |No| ATG
    ATG --> WP[gamedev-work-planner → plan for the part]
    WP --> |"Stop: Batch Approval, per part"| AUTO[Autonomous Execution]
    AUTO --> MORE{More parts?}
    MORE --> |Yes| TD
    MORE --> |No| DONE[Completion Report]
```

---

## Medium Scale (3-5 Files)

For mid-size features — enough complexity to need a design doc but not a market analysis or a GDD update. Common for adding a new game system, a UI screen, or a set of related mechanics.

**How it works**:

1. requirement-analyzer determines scope and proposes a part split
2. **Mechanics check** — if the feature adds a mechanic to the list, sr-game-designer updates the GDD first
3. mid-game-designer writes a lite feature spec with Delivery Parts, or edits the spec that already covers the mechanic; you approve it, parts split included
4. **UI check** — if the feature involves UI changes, game-ui-designer writes the UXRD
5. Each part in turn: technical-designer produces its Design Doc, gamedev-work-planner its plan, then autonomous execution

```mermaid
graph TB
    A[User Request] --> B[requirement-analyzer]
    B --> |"Stop: Requirements"| COND{New mechanic?}
    COND --> |Yes| SGD[sr-game-designer → GDD update]
    COND --> |No| MGD
    SGD --> MGD[mid-game-designer → lite feature spec with Delivery Parts]
    MGD --> DRF[document-reviewer]
    DRF --> |"Stop: Feature Spec Approval"| COND2{UI work?}
    COND2 --> |Yes| UI[game-ui-designer → UXRD]
    COND2 --> |No| TD
    UI --> |"Stop: UXRD Approval"| TD[technical-designer → Design Doc]
    TD --> DR[document-reviewer]
    DR --> SYNC[design-sync]
    SYNC --> |"Stop: Design Doc Approval, per part"| ADR{Decision passes the ADR test?}
    ADR --> |Yes| TDA[technical-designer → ADR]
    TDA --> DRA[document-reviewer]
    DRA --> |"Stop: ADR Approval"| ATG[acceptance-test-generator]
    ADR --> |No| ATG
    ATG --> WP[gamedev-work-planner → plan for the part]
    WP --> |"Stop: Batch Approval, per part"| AUTO[Autonomous Execution]
    AUTO --> MORE{More parts?}
    MORE --> |Yes| TD
    MORE --> |No| DONE[Completion Report]
```

---

## Small Scale (1-2 Files)

For quick changes — bug fixes, parameter tweaks, single-file additions. Same as the shared overture small scale flow: a one-page lite feature spec, a simplified plan, no Design Doc.

**How it works**:

1. requirement-analyzer determines scope
2. mid-game-designer writes a short lite feature spec, or edits the spec that already covers the mechanic — the change, its acceptance criteria, one part — and you approve it
3. A simplified plan is generated from the spec and you batch-approve it
4. Direct implementation, then quality-fixer runs the static checks and the unit tests of what changed, and one full run closes the feature

**When to use**: Bug fixes, config changes, balancing tweaks, single scene modifications, adding a simple sound effect.

```mermaid
graph LR
    A[User Request] --> RA[requirement-analyzer]
    RA --> |"Stop: Requirements"| FS[mid-game-designer → lite feature spec]
    FS --> |"Stop: Feature Spec Approval"| B[Simplified Plan]
    B --> |"Stop: Batch Approval"| C[Direct Implementation]
    C --> D[quality-fixer]
    D --> F[Full run]
    F --> E[Ready to Commit]
```

---

## Staged Game Work Planning

The gamedev-work-planner groups plan phases into game-specific stages instead of the generic Foundation → Core → Integration → QA used in backend/frontend. A stage the part does not touch is absent. A stage holds one or more plan phases, numbered sequentially through the plan; a phase is what one executor run finishes and one commit holds.

| Stage | Focus | Output |
|-------|-------|--------|
| **Stage 1: Core Mechanics** | Game systems, state machines, physics, input handling, object pooling | Playable game logic |
| **Stage 2: Game Feel** | Screen shake, particles, audio cues, tweens, visual feedback | Polished interactions |
| **Stage 3: Art Integration** | Asset pipeline, texture atlases, shaders, sprite animations | Visual assets in-engine |
| **Stage 4: UI Implementation** | HUD, menus, game flow screens, transitions | Complete game interface |
| **Stage 5: QA & Performance** | Performance and memory profiling against the stated targets, final integration checks | Verified targets |

```mermaid
graph LR
    P1[Stage 1: Core Mechanics] --> P2[Stage 2: Game Feel]
    P2 --> P3[Stage 3: Art Integration]
    P3 --> P4[Stage 4: UI Implementation]
    P4 --> P5[Stage 5: QA & Performance]
```

### Stage Dependencies

Stages don't always run strictly sequentially. Some can overlap based on their actual dependencies:

- **Stage 2 (Game Feel)** depends on Stage 1 — needs game systems to attach feedback to
- **Stage 3 (Art)** can partially parallel Stage 1 — asset pipeline setup is independent of game logic
- **Stage 4 (UI)** depends on Stage 1 (game state to display) and Stage 3 (visual assets for UI elements)
- **Stage 5 (QA)** depends on all previous stages but can start performance baselines early

```mermaid
graph TB
    P1[Stage 1: Core Mechanics] --> P2[Stage 2: Game Feel]
    P1 --> P3[Stage 3: Art Integration]
    P1 --> P4[Stage 4: UI]
    P3 --> P4
    P2 --> P5[Stage 5: QA]
    P3 --> P5
    P4 --> P5

    style P1 fill:#e1f5fe
    style P2 fill:#fff3e0
    style P3 fill:#f3e5f5
    style P4 fill:#e8f5e9
    style P5 fill:#fce4ec
    style P6 fill:#fff9c4
```

---

## Phase Cycle and Test Cadence

Every plan phase goes through the same cycle. This is the shared overture pattern — identical across backend, frontend, and gamedev.

The executor implements one plan phase per run, test-first, running only the unit tests of what it touches. At the end of the phase, quality-fixer runs the static checks and the unit tests of the changed files, then the phase is committed per the commit strategy. Integration and e2e tests are written with the code and run once, in the full run — whole suite, integration, e2e, coverage — at the end of the feature.

**Cycle for each phase**:

1. **task-executor** implements the phase's work items test-first, following the Design Doc and the phase section of the work plan
2. **Escalation check** — if the phase requires design deviations (interface changes, new dependencies, layer violations), execution stops and escalates to the user
3. **quality-fixer** — static checks and the unit tests of the changed files. If anything fails, it fixes the issues automatically. If fixes fail, the phase loops back to task-executor
4. **git commit** — on success, the work is committed (strategy chosen by user: per-phase by default, or per-feature, manual)
5. Move to the next phase; after the feature's last part, the full run, the QA check when the player sees a change, then the completion report

```mermaid
graph LR
    TE[task-executor: one plan phase] --> ESC{Escalation?}
    ESC --> |No| QF[quality-fixer]
    ESC --> |Yes| USER[Escalate to User]
    QF --> |approved| COMMIT[git commit per strategy]
    QF --> |failed| TE
    COMMIT --> NEXT{More phases?}
    NEXT --> |Yes| TE
    NEXT --> |No| FULL[Full run, once per feature]
    FULL --> QA[qa-agent, when the player sees a change]
    QA --> REPORT[Completion Report]
```

---

## Agent Communication Flow

Shows how information flows between game specialist agents during the design phase. Each agent's output feeds into the next, ultimately converging at technical-designer who integrates everything into the Design Doc.

**Information flow**:
- **sr-game-designer** (GDD) sets the vision and the list of mechanics — feeds into mid-game-designer and sr-game-artist
- **mid-game-designer** (Feature Specs) owns how each mechanic works — feeds game-ui-designer and technical-designer
- All specialist outputs converge at **technical-designer**, who produces one Design Doc per part
- Each Design Doc feeds into **gamedev-work-planner** for that part's plan

```mermaid
graph TB
    SGD[sr-game-designer<br/>GDD] --> MGD[mid-game-designer<br/>Feature Specs]
    SGD --> SGA[sr-game-artist<br/>Art Direction]
    MGD --> UI[game-ui-designer<br/>UI/UX Design]

    MGD --> TD[technical-designer<br/>Design Doc]
    SGA --> TD
    UI --> TD

    TD --> WP[gamedev-work-planner<br/>Plan]
```
