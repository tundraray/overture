---
name: setup-context
description: Inject project-specific context into project-context skill SKILL.md
argument-hint: (no arguments - interactive setup)
---

**Command Context**: Collect project-specific context and write it into the project's `.claude/skills/project-context/SKILL.md`. Technology choices belong to other skills.

## 1. Current State

```bash
cat .claude/skills/project-context/SKILL.md 2>/dev/null
cat package.json 2>/dev/null | grep -E '"name":|"description":'
ls -la src/ 2>/dev/null | head -10
```

- Absent, or contains `<!-- configured: false -->` → fresh setup (rounds 1-3)
- Otherwise → show the current context and ask: **overwrite** (rounds 1-3) or **update** (ask which sections, change only those)

## 2. Collect in Three Rounds

One AskUserQuestion round at a time, never all at once.

**Round 1 — project essence**
1. What problem does it solve? (e.g. "manual time tracking is inefficient")
2. Who is it for? (e.g. "50-member sales team")
3. In what situations is it used? (e.g. "month-end aggregation")

**Round 2 — domain constraints**
1. Up to 3 critical business constraints (e.g. "7-year audit log retention", "HIPAA compliance")
2. Performance requirements, if any (e.g. "API response under 200ms")
3. External integrations, if any (e.g. "Salesforce API", "designs live in a Figma file, read through the Figma MCP")
4. Who could attack it, what must be protected, and which risks do you accept?

**Round 3 — development context**
1. Team: individual, or team of how many?
2. Phase: prototype / production development / in operation
3. Conventions already established (e.g. "hexagonal architecture", "monorepo with Turborepo")

## 3. Write SKILL.md

Content rules: essential information only; measurable and verifiable criteria ("quickly" → "within 5 seconds") with numbers, conditions and examples; "do this" phrasing. Include objectives, users, business constraints, team, phase. Exclude the tech stack, the architecture (`code-system`) and implementation principles (`coding-principles`).

```markdown
---
name: project-context
description: [Project-specific description]
---

<!-- configured: true -->

# Project Context

## Project Overview

- **Problem being solved**: [Specific challenge with measurable impact]
- **Target users**: [Include number and attributes]
- **Usage scenarios**: [Specific situations with frequency]

## Development Structure

- **Team composition**: [Number and roles]
- **Development phase**: [Current stage]
- **Established conventions**: [Key patterns already in use]

## Business Constraints

1. [Measurable constraint with specific threshold]
2. [Verifiable requirement with acceptance criteria]

## Threat Model

- **Attackers**: [who, and what access they start with]
- **Protected**: [data and actions]
- **Accepted risks**: [attacker and harm the user chose not to defend against, or none]

## Performance Requirements

- [Specific metric with target value]

## External Integrations

- [System name]: [Integration type and purpose]
- [Design source — design origin, design system, guidelines, or visual verification environment]: [access method: MCP server, public URL, or file path] — [location]
```

Before saving check: no `[brackets]` left; every constraint measurable and verifiable; no tech stack; the description would tell this project apart from any other.

## 4. Update skills-index.yaml

Set `typical-use` in the `project-context` entry of the project-local `.claude/skills/task-analyzer/references/skills-index.yaml` to match the project. If the file does not exist, run `/sync-skills` first; never edit the template bundled with the plugin.

## 5. Running the Project

When the project has no `verify` or `run-*` skill, tell the user that `/run-skill-generator` records how to start it, and that agents read that skill before they open the application.
