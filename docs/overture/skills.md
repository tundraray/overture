# Overture Skills

Skills are knowledge modules that agents load automatically when relevant.

## backend-overture

| Skill | Description |
|-------|-------------|
| **ai-development-guide** | AI-assisted development patterns and anti-patterns |
| **coding-principles** | Code quality standards with expert reasoning calibration |
| **documentation-criteria** | PRD/ADR/Design Doc templates and criteria |
| **expert-analysis-guide** | Multi-expert parallel analysis framework |
| **implementation-approach** | Design decisions and trade-offs |
| **integration-e2e-testing** | Integration and E2E test patterns |
| **code-system** | Project code system in `docs/code-system/`: style, layers, pattern catalogue (seeded via `/code-context`) |
| **project-context** | Project-specific context (customizable via `/setup-context`) |
| **workflow-orchestration** | Agent coordination rules |
| **task-analyzer** | Task complexity analysis |
| **testing-principles** | Test selection, coverage, test patterns |

## frontend-overture

All skills from backend-overture (except integration-e2e-testing) plus:

| Skill | Description |
|-------|-------------|
| **design-system** | Design and implement the project design system in `docs/design-system/` (brand via `/brand-context`) |
| **typescript-rules** | TypeScript best practices for React |
| **typescript-testing** | React Testing Library patterns |

## gamedev-overture

All shared skills from backend-overture (except typescript-rules-backend, typescript-testing-backend) plus:

| Skill | Description |
|-------|-------------|
| **workflow-gamedev** | Gamedev-specific agent coordination with 4 flows, scenario detection, development modes |
| **documentation-criteria** | Extended with GDD, feature spec and market analysis templates |
| **design-system** | Design system: foundations, component specs, tokens, visual verification |
