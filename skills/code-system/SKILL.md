---
name: code-system
description: This skill governs the project code system in docs/code-system/ — the architecture style, layer map, module boundaries and the catalogue of canonical patterns — designing it (source, style, patterns), building to it and reviewing against it. Automatically loaded when creating or extending the code system, choosing how to structure new code, reviewing an implementation for architectural conformance, or when "code system", "pattern catalogue", "building block", "architecture style", "layer map", "module boundary", or "canonical pattern" are mentioned.
---

# Code System

The project's way of structuring code lives in `docs/code-system/`, owned by `technical-designer` and `technical-designer-frontend`: the layers, module boundaries, and the canonical pattern for each recurring problem. It holds no code; each pattern's Reference points at the implementation. Part A is for designers, Part B for builders, Part C for reviewers.

## Reading the System

Files and their contents: `documentation-criteria`, "Code System", and `code-system-template.md`. Read the README first. A pattern file decides how a recurring problem is solved here; read its Reference before writing a new instance. A Design Doc cites patterns by path, never restates them.

## Style

The simplest structure that keeps modules independently replaceable; reuse before invention, in the README's own words. A pattern earns its place in the catalogue by two or more uses, or by guarding a boundary; a way used once is a Key Decision in its Design Doc, not a pattern.

## Part A — Designing (technical-designer, technical-designer-frontend)

### Workflow

Run during the code investigation, before writing the Design Doc body.

1. **Read first**: `docs/code-system/` (README, the patterns the part may use), their Reference implementations, and `codebase-analyzer` facts when passed (its `conformance` findings say where code and catalogue disagree).
2. **None exists** → create `README.md` (Source, Style, Layer map, Module boundaries, Index) and a `patterns/` file for each pattern the part relies on that the code uses in two or more places (`/code-context` does this for the whole project).
3. **One exists** → follow it. For every block the design touches decide reused / extended / new; a block that cites a pattern or is `new` gets a Building-block Inventory row, a `new` row naming what was searched and why nothing fit; an existing block that follows no catalogued pattern gets no row. A `new` block where a catalogued one fits, a new pattern, or a change to a pattern or README rule is a Key Decision; a new pattern goes in the Index.

### Source

Decided once per project, in the README: **derived from the code** (`/code-context`; which packages were read and when), a **reference architecture** (a named style or a framework's conventions; link it and say what it covers), or **defined here**. A framework convention the README names is cited by the pattern that follows it, not copied.

### Patterns

A pattern file is precise enough to build a new instance from, and contains no code.

- **Problem** — the recurring situation, in one or two sentences, and the signal that code is such a situation.
- **Shape** — the parts and their names, each one's layer and allowed dependencies, and where data crosses a boundary.
- **Reference** — the path to the canonical implementation; one is enough.
- **Not For** — the neighbouring situations that look alike and have a different answer, each pointing at that answer.

## Part B — Implementing (task-executor, task-executor-frontend)

The plan phase's `#### Patterns` section carries the patterns its Design Doc cites. Read each and its Reference, and build the new instance to that shape: same layer, dependency direction, and part names. The Building-block Inventory decides reused / extended / new; an executor does not reopen it. Where the catalogue is silent, follow the code around the change.

### Mismatch or Gap

- **Mismatch with the pattern** (or its Reference) — fix it as a defect.
- **Gap in the catalogue** — no pattern and no surrounding convention decides something the phase needs (a boundary crossing, a module shape, where a shared piece belongs): don't invent architecture. Report it as an escalation; the orchestrator routes it to the technical designer.

## Part C — Reviewing (code-reviewer)

Conformance is a review axis beside Design Doc compliance and acceptance criteria. The reviewer reads the implementation against the cited patterns and the codebase, without running anything, and reports:

- **Duplicate of an existing building block** — a module, utility or component that does what a catalogued or existing one already does; the finding names the existing one.
- **Boundary or dependency-direction violation** — a call across a module boundary the README does not allow, or against the direction its dependency rules set.
- **A new way where a canonical one exists** — an instance of a catalogued problem solved differently from its pattern; the finding names the pattern.
- **Candidate pattern** — a new structure the catalogue does not hold that is, or will plainly be, used in more than one place. Reported with its locations, not written: the catalogue changes only through its owner.

What the user confirms from the completion report, the technical designer records through `/update-doc`, as a Key Decision in the Design Doc it serves.
