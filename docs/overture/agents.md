# Overture Agents

## Shared Agents (Available in All Plugins)

These agents work the same way whether you're building a REST API or a React app:

| Agent | What It Does |
|-------|--------------|
| **requirement-analyzer** | Figures out how complex your task is and picks the right workflow |
| **expert-analyst** | Multi-perspective analysis from expert viewpoint (Security, Architecture, Performance, etc.) -- spawned in parallel |
| **work-planner** | Breaks a design doc into plan phases, each a list of outcomes sized for one commit |
| **code-reviewer** | Checks your code against design docs to make sure nothing's missing |
| **document-reviewer** | Reviews one document for contradictions and gaps |
| **design-sync** | Verifies consistency across multiple Design Docs and detects conflicts |
| **cleanup-executor** | Safely removes confirmed dead code with git branch backup and build verification |
| **investigator** | Collects evidence, enumerates hypotheses, builds evidence matrix for problem diagnosis |
| **verifier** | Validates investigation results using ACH and Devil's Advocate methods |
| **solver** | Generates solutions with tradeoff analysis and implementation steps |
| **scope-discoverer** | Discovers PRD/Design Doc targets from codebase for reverse engineering |
| **code-verifier** | Validates consistency between documentation and code implementation |

## Backend-Specific Agents (backend-overture)

| Agent | What It Does |
|-------|--------------|
| **prd-creator** | Writes product requirement docs for complex features |
| **technical-designer** | Plans architecture and tech stack decisions |
| **acceptance-test-generator** | Creates E2E and integration test scaffolds from requirements |
| **integration-test-reviewer** | Reviews integration/E2E tests for skeleton compliance and quality |
| **codebase-analyzer** | Read-only fact gathering before design — reads the affected code and what calls it, emits only the focus areas the designer must address |
| **code-explorer** | Read-only code search — where something is and what touches it, or an undirected sweep for unused code across 7 categories; resolves symbols with LSP before text search |
| **task-executor** | Implements one plan phase per run — finds the code and decides the how — test-first, running only the unit tests of what it touches |
| **quality-fixer** | Static checks and the changed code's unit tests at each phase end, the full suite once per feature - and fixes what fails |
| **rule-advisor** | Picks the best coding rules for your current task |

## Frontend-Specific Agents (frontend-overture)

| Agent | What It Does |
|-------|--------------|
| **prd-creator** | Writes product requirement docs for complex features |
| **technical-designer-frontend** | Plans React component architecture and state management |
| **ux-designer** | Creates UX Requirement Documentation (UXRD) with interaction patterns and accessibility specs |
| **ui-analyzer** | Read-only UI fact gathering before design — the existing UI facts the design must respect as focus areas, plus external design-resource fetch |
| **task-executor-frontend** | Implements React components with Testing Library |
| **quality-fixer-frontend** | Handles React-specific tests, TypeScript checks, and builds, on the same cadence as quality-fixer |
| **rule-advisor** | Picks the best coding rules for your current task |
| **design-sync** | Verifies consistency across multiple Design Docs and detects conflicts |

## Game Development Agents (gamedev-overture)

| Agent | What It Does |
|-------|--------------|
| **sr-game-designer** | Owns game vision, creates GDD (pillars, core loop, list of mechanics) |
| **mid-game-designer** | One living feature spec per mechanic: acceptance criteria, balancing parameters |
| **mechanics-developer** | Analyses an external game's mechanics and technology in `/game-analyze` |
| **data-scientist** | Analyses an external game's retention and monetization in `/game-analyze` |
| **game-feel-developer** | Analyses an external game's feel and polish in `/game-analyze` |
| **market-analyst** | Market analysis, competitor research, Go/No-Go recommendations |
| **producer-agent** | Project config, team selection, resource planning, timeline |
| **sr-game-artist** | Art direction, style guide, color palette, reference sheets |
| **technical-artist** | Analyses an external game's art pipeline and rendering |
| **game-ui-designer** | Game UI/UX: HUD, menus, interaction patterns, accessibility |
| **qa-agent** | Plays the feature after the feature run and checks it against its documents and the design system |
| **gamedev-work-planner** | Work plan with phases grouped by stage (Core Mechanics → Game Feel → Art → UI → QA); a stage the part does not touch is absent |

> **Note**: gamedev-overture replaces `prd-creator` with `market-analyst` + `sr-game-designer`, `ux-designer` with `game-ui-designer`, and `work-planner` with `gamedev-work-planner`.
