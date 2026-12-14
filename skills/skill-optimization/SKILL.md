---
name: skill-optimization
description: Optimization patterns and grading system for skill quality assessment. Automatically loaded when creating new skills, evaluating skill quality, reviewing skill content, or when "skill optimization", "skill quality", "BP pattern", "skill grading", or "skill assessment" are mentioned.
---

# Skill Optimization

## BP Patterns (Best Practice Patterns)

**P1 Critical** — must be fixed before the skill is usable:
- **BP-1 Negative-to-Positive**: prohibitions become actionable instructions.
- **BP-2 Vague-to-Specific**: ambiguous guidance becomes measurable criteria.
- **BP-3 Output Format**: a skill used by an agent that produces structured output defines the format.

**P2 High** — fix for production quality:
- **BP-4 Organized**: general principles before specific patterns, consistent heading hierarchy.
- **BP-5 Context**: when and why a rule applies, not only what it is.
- **BP-6 Decomposed**: complex multi-part rules split into independently applicable items.

**P3 Enhancement**:
- **BP-7 Unbiased Examples**: examples cover failure paths, not only the happy path.
- **BP-8 Escalation Criteria**: when the agent stops and escalates instead of continuing.

## Editing Principles

The writing rules for any LLM-facing instruction are `llm-friendly-context`, "Core Rules". For a skill in particular:

1. **Context Efficiency**: every sentence carries meaning; the skill is self-contained within its scope.
2. **One Owner per Rule**: a rule lives in one skill; others cite it ("See [skill-name] skill '[section]'"), never copy it.
3. **One Domain per Skill**.
4. **Measurability**: every criterion answers "Is this rule followed? Yes/No" from the code or document.
5. **Scope and Assumptions**: the first paragraph states what is in scope and what follows another skill instead.
6. **Importance Order**: the constraints that change behaviour most come first; examples and edge cases last.

## Grading System

- **A — Production Ready**: all P1 resolved, 80%+ of P2 addressed, no unmeasurable criteria.
- **B — Usable with Gaps**: all P1 resolved, 1–2 P2 gaps.
- **C — Requires Revision**: a P1 pattern remains; agents cannot use it reliably.

## Assessment Checklist

Check each BP pattern above, then:

- [ ] Frontmatter has a name and a description naming the situations and phrases that should load it
- [ ] H2 for sections, H3 for subsections
- [ ] No content duplicated from other skills
- [ ] Listed in skills-index.yaml with tags covering its search terms, and a `sections` list matching its actual headings
