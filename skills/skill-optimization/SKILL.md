---
name: skill-optimization
description: Optimization patterns and grading system for skill quality assessment. Automatically loaded when creating new skills, evaluating skill quality, reviewing skill content, or when "skill optimization", "skill quality", "BP pattern", "skill grading", or "skill assessment" are mentioned.
---

# Skill Optimization

## BP Patterns (Best Practice Patterns)

### P1 Critical — Must fix before skill is usable

**BP-1: Negative-to-Positive Rewriting**

Convert prohibitions into actionable instructions. Agents follow positive directives more reliably than avoiding negatives.

**BP-2: Vague-to-Specific Conversion**

Replace ambiguous guidance with measurable criteria.

**BP-3: Missing Output Format Specification**

Every skill used by an agent that produces structured output MUST define the expected format.

### P2 High — Should fix for production-quality skills

**BP-4: Unstructured-to-Organized**

Content should flow from general principles to specific patterns. Use consistent heading hierarchy.

**BP-5: Missing Context Provision**

State when and why a rule applies, not just what the rule is.

**BP-6: Complex-to-Decomposed**

Break complex multi-part rules into discrete, independently applicable items.

### P3 Enhancement — Nice to have for polish

**BP-7: Biased Examples**

Provide examples that cover both success and failure paths, not just happy paths.

**BP-8: Missing Escalation Criteria**

Define when the agent should stop and escalate to the user instead of continuing.

## Editing Principles

The writing rules for any LLM-facing instruction are `llm-friendly-context`, "Core Rules". For a skill in particular:

1. **Context Efficiency**: every sentence carries meaning; a skill is self-contained within its scope.
2. **One Owner per Rule**: a rule lives in exactly one skill; others cite it — "See [skill-name] skill '[section]'" — never copy it.
3. **One Domain per Skill**: related rules are grouped; one skill covers one coherent domain.
4. **Measurability**: every criterion is checkable — "Is this rule followed? Yes/No" is answerable from the code or document.
5. **Explicit Assumptions**: what the skill applies to, and what follows another skill instead, is stated, not assumed.
6. **Importance Order**: the constraints that change behaviour most come first; examples and edge cases last.
7. **Scope Boundaries**: the first paragraph states what is in scope and what is not.

## Grading System

### A Grade — Production Ready
- All P1 patterns (BP-1, BP-2, BP-3) resolved
- 80%+ of P2 patterns (BP-4, BP-5, BP-6) addressed
- Output format clearly specified
- No ambiguous or unmeasurable criteria

### B Grade — Usable with Gaps
- All P1 patterns resolved
- Some P2 gaps remain (1-2 unaddressed)
- Core content is clear and actionable
- Minor structural improvements possible

### C Grade — Requires Revision
- P1 patterns remaining (negative rules, vague criteria, or missing output format)
- Significant restructuring needed
- Cannot be reliably used by agents in current state

## Assessment Checklist

When evaluating a skill, check each item:

### Structure
- [ ] Frontmatter has name and a description that names the situations and phrases that should load it
- [ ] Content flows general → specific
- [ ] Consistent heading hierarchy (H2 for sections, H3 for subsections)
- [ ] Scope clearly stated in opening paragraph

### Content Quality
- [ ] No negative-only rules (BP-1)
- [ ] All criteria are specific and measurable (BP-2)
- [ ] Output format defined if agent produces structured output (BP-3)
- [ ] Organized by topic, not chronologically (BP-4)
- [ ] Context provided for when/why rules apply (BP-5)
- [ ] Complex rules decomposed into discrete items (BP-6)

### Completeness
- [ ] Both success and failure examples included (BP-7)
- [ ] Escalation criteria defined (BP-8)
- [ ] No content duplicated from other skills

### Integration
- [ ] Referenced in skills-index.yaml with accurate tags
- [ ] Tags cover all relevant search terms
- [ ] `sections` list matches the skill's actual section headings
