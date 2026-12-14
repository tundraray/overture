---
name: llm-friendly-context
description: Clarifies inputs, outputs, success criteria, decisions, and unresolved conditions so downstream agents can execute without guessing. Use when writing or revising LLM-facing prompts, agent handoffs, or generated instructions.
---

# LLM-Friendly Context

The next agent knows what to read, what to do, what counts as success, and when to stop or escalate. Scope: prompts, handoffs, generated instructions. Documents a person reads follow `documentation-criteria`, "Writing for the Reader".

## Core Rules

1. **Positive, executable instructions**: state what the next agent does; turn quality policies into positive criteria.
2. **Concrete, not vague**: replace subjective terms with observable conditions, paths, commands, schemas, or decision rules (Rewrite Patterns below).
3. **Output shape**: name the required sections, fields, columns, or JSON keys. A handoff includes paths to produced artifacts and the status fields the caller inspects.
4. **Necessary context**: purpose, source artifacts, hard constraints, accepted decisions, unresolved conditions; concrete paths and section hints over module names.
5. **Verifiable steps**: work with 3+ objectives or sequential dependencies is split into ordered steps, each with the evidence that proves it done.
6. **Explicit uncertainty**: missing, contradictory, or unverifiable sources are stated with the required escalation. An unknown business, product, security, or compatibility decision is a blocking item naming the input that resolves it and when the next agent stops rather than guesses.
7. **Proportionate constraints**: add only constraints that reduce ambiguity or preserve a real requirement; a clear simple task stays lightweight.

## Rewrite Patterns

| Ambiguous form | Rewrite as |
|---|---|
| `optional` used as an unresolved choice | Required, omitted, or required only under a named condition |
| Alternatives the next agent must choose between | The selected option, or a deterministic decision rule |
| `as needed` / `if needed` | The triggering condition and required action |
| `per convention` | The file, function, test, or documented convention to follow |
| `related files` | Specific paths, globs, or search hints |
| `existing behavior` | The observable behavior, source file, test, API response, or UI state to preserve |
| `placeholder` | Exact temporary value/behavior, allowed dependencies, and verification expectation |
| `TBD` for required information | A blocking item stating the required input and escalation condition (and owner when known) |
| `appropriate` / `proper` | A measurable criterion or checklist |
