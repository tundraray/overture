---
name: task-analyzer
description: This skill should be used when the user asks to "analyze this task", "determine task complexity", "select skills for task", "estimate work scale", or needs guidance on metacognitive task analysis. Returns the task's type and scale and the selected skills with their index metadata.
---

# Task Analyzer

## Skills Index

Read the project-local index `.claude/skills/task-analyzer/references/skills-index.yaml` (built by `/sync-skills` from the bundled default **[skills-index.yaml](${CLAUDE_PLUGIN_ROOT}/skills/task-analyzer/references/skills-index.yaml)**). Match task keywords against `tags`; check relevance against `typical-use`.

## Task Analysis Process

### 1. Understand Task Essence

Record the fundamental purpose behind the surface request (`essence`).

### 2. Estimate Task Scale

The scale is the **highest** level any axis triggers; file count alone never decides it.

| Axis | Small | Medium | Large |
|------|-------|--------|-------|
| Estimated files | 1-2 | 3-5 | 6+ |
| Observable outcomes | One behavior | Multiple related behaviors | Multiple independently verifiable outcomes |
| Contracts/data (`contracts`) | No public contract or persisted-data change | Backward-compatible contract change | Breaking contract, schema migration, or persisted-data migration |
| Boundaries | One local module/component | Multiple modules in one layer | Cross-layer, cross-service, or external-system boundary |
| Decision risk (`decisionRisk`) | Existing pattern applies directly | One bounded technical decision; complex logic (3+ interacting state variables, 5+ coordinated async operations) or a new pattern | Architecture, security, compliance, or irreversible operational decision |

Record the axis that set the scale in `scaleRationale.decidingAxis`. A file count inflated only by mechanical generated-file updates may be discounted when repository evidence shows one behavior and one verification path — record that evidence.

An axis that cannot be assessed is `unknown`; take the highest scale the observed evidence supports. When an unknown could raise the scale **and** change the required workflow, stop and ask for the exact evidence or user decision — assuming the lower scale skips required documents.

### 3. Identify Task Type

Type (what it covers) → key skills:

- implementation (new code or user-visible behavior) → coding-principles, testing-principles
- fix (defect or regression) → ai-development-guide, testing-principles
- refactoring (behavior-preserving structure change) → coding-principles, ai-development-guide
- design (architecture or contract decisions) → documentation-criteria, implementation-approach
- quality (testing, review, verification) → testing-principles, integration-e2e-testing
- documentation (PRD, ADR, Design Doc, UXRD, plan, instructions) → documentation-criteria
- investigation (evidence without implementation) → project-context + the domain skill
- migration (data, schema, API, dependency or runtime transition) → implementation-approach, documentation-criteria
- operations (environment, deployment, runtime) → technical-spec + the domain skill
- security (security design or review) → security-checks + the implementation-domain skill
- skill (skill creation, prompt review, skill metadata) → skill-optimization, llm-friendly-context

When several apply, the primary type owns the requested outcome; list the rest in `secondaryTypes`. When the requested outcome is ambiguous, record the exact decision needed rather than guessing.

### 4. Tag-Based Skill Matching

Match tags extracted from the task against the index. Also include `typescript-rules` and `typescript-testing` for frontend work, `integration-e2e-testing` for API/integration work. Every selected skill must exist in the index, with a reason tied to this task and its `sections` copied from the index, not invented.

## Output Format

```yaml
taskAnalysis:
  essence: <string>
  type: <implementation|fix|refactoring|design|quality|documentation|investigation|migration|operations|security|skill>
  secondaryTypes: [<type>, ...]
  scale: <small|medium|large>
  estimatedFiles: <number>
  scaleRationale:
    decidingAxis: <files|outcomes|contracts|boundaries|decisionRisk>
    evidence: <string>
  tags: [<string>, ...]

selectedSkills:
  - skill: <skill-name>
    priority: <high|medium|low>
    reason: <string>
    sections: [...]  # all sections from the index; choose among them after reading the SKILL.md
```

## Metacognitive Question Design

Generate 3-5 questions focused by task type:

- implementation: design validity, edge cases, performance
- fix: root cause (5 Whys), impact scope, regression test
- refactoring: current problems, target state, phased plan
- design: requirement clarity, extensibility, trade-offs
- quality: coverage gaps, what a passing suite would still miss
- documentation: audience, decisions the reader must make, staleness risk
- investigation: what evidence settles the question, what falsifies the leading hypothesis
- migration: rollback path, dual-running window, data-loss and ordering risk
- operations: blast radius, observability during the change, recovery
- security: trust boundaries, input sources, what an attacker gains from each failure
- skill: project-specific or general knowledge, what triggers it at runtime
