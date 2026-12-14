---
name: work-planning
description: 'This skill governs how a work plan is written — what a plan holds, frontmatter rules within a part, phase design, test placement, the response to the caller, self-validation, and update mode. Automatically loaded when creating or updating a work plan, or when "work plan", "phase breakdown", "phase design", "work items", "test placement", "plan frontmatter", or "plan: N of M" are mentioned.'
---

# Work Planning

What every planner (`work-planner`, `gamedev-work-planner`) does the same way. The plan's sections are the plan template's (`documentation-criteria`); the inputs and the phase structure are the agent's own.

## What a Plan Holds

A plan decomposes what must be done into phases and work items, from the PRD and the Design Doc (outcomes, components, contracts, flows). The executor owns the how: locating the code, deciding and writing the implementation. What the documents leave undecided, or state two ways, goes to `openQuestions`.

## The Plan File

Written to `docs/features/{feature}/{part}/{plan-name}.md`, with checkboxes for progress tracking; frontmatter per `documentation-criteria`, "Plans within a part".

- **`plan: N of M` and `depends-on` only when the part has more than one plan.** Then every plan in the part gets `plan: N of M` and each after the first its `depends-on`, which fixes the order (never filename sort).
- **`design` points at `design-{part}.md`**, `part` from the Delivery Parts (PRD; gamedev: feature spec). No approved design → stop and report instead of writing a plan. The one exemption is the simplified plan — small scale, or gamedev Prototype mode at any scale: `design: none`, work items cite the PRD's requirements (the feature spec's acceptance criteria), and the parts that cite a design (Patterns, Contracts) are absent — except that a phase that builds UI keeps Contracts with only the UXRD and design-system pointer line.

## Phase Design

The executor gets the plan and a phase number and reads that phase cold; nothing sits between the plan and the code.

1. **Phase size**: one committable outcome that a single executor run finishes. More work means more phases
2. **Work items**: each is one outcome the phase must leave true — a behaviour, capability or state — derived from the Design Doc and stated in its and the PRD's terms, in the order they are done, ending with the AC or Design Doc section it covers. It names no file, function, signature or implementation step; a design decision is cited by its section, not restated
3. **Built-in Quality**: a work item's unit tests are written test-first with it; the phase's Proof Obligations say which ACs they prove
4. **Contracts**: a phase points at what binds beyond its work items' covers — the Design Doc sections whose exact values it must reproduce (naming the kind of value), and an ADR section when one binds it. A phase that builds UI also points at the UXRD screens, screen states, element and microcopy IDs it builds and the design-system component spec it must reproduce. The value stays at its owner

**Phase completion — 3 elements**:
1. **Implementation Complete**: Code functions
2. **Quality Complete**: Unit tests written test-first and passing
3. **Integration Complete**: Coordination with other components verified

**Implementation approach**: select it per `implementation-approach`, and divide the work into phases by that approach and the dependencies the Design Doc's components and contracts show.

**Dependencies**: phases run in number order; a phase carries `Depends on` only when it reads an earlier phase's deliverable. Phases that can be built at the same time carry `Parallel with` and run together as one group, numbered next to each other; a phase joins only when it needs no code or deliverable from another phase in the group, changes different modules, and shares no schema, migration, shared type or config file with them — when unsure, leave it out. Each phase leaves the code working and committable.

**Operational verification**: each integration point — where new code joins existing code, from the Design Doc's flows and contracts — gets its verification in the phase that completes it; a phase that completes none has no such section.

## Placing Tests

**Test skeletons** (when provided): read them; `// @category:` classifies, and `// @dependency:` places: `none` → earlier phases; `[component name]` → the phase after that component; `full-system` → the phase that completes the journey

**Test budget (per part)** — apply `testing-principles` Test Selection first:
- Every AC maps to exactly one proving test at the lowest sufficient level; ACs on one rule share one table-driven test
- Integration and E2E counts stay within `integration-e2e-testing`'s per-part limits; an over-budget skeleton set is merged before placement, and each extra test states the defect only it catches
- No phase carries a test another phase's test already proves — it cites it

**Test classification**:
- Setup items (mocks, measurement tools, helpers) → Phase 1
- Integration and E2E tests → written in the phase whose code they exercise (E2E: the phase completing its journey). No phase runs them; the feature's one full run does
- Non-functional checks (performance, latency, frame budget, memory) → final phase, as profiling or measurement scripts run on demand, outside the regular suite
- High-risk or "required" items → earlier phases

**Property-based tests** named by the Design Doc or acceptance-test-generator get dedicated work items in the phase of the related integration tests, never the final phase; each names the property that must hold.

**Proof Obligations** (per phase): each entry maps an AC or risk to its proof level (unit / integration / e2e), the skeleton path where one exists, and the regression it turns red on. An AC is proven once; ACs on one rule share one entry.

**Patterns** (when `docs/code-system/` exists): a phase that touches a block in the Building-block Inventory names its pattern path (`reused` / `extended` → `docs/code-system/patterns/{name}.md`; `new` → the Key Decision and pattern path, when one was created).

## Writing

Compose the whole plan, then write it once. A planner spawns no agent.

## Response to Caller

```json
{
  "status": "completed|blocked|escalation_needed",
  "documents": [{"path": "docs/features/{feature}/{part}/{plan-name}.md"}],
  "openQuestions": [
    {"question": "[what is unresolved]", "blocks": "[the decision it blocks]", "owner": "[who resolves it]"}
  ],
  "nextSteps": ["[a dependent in another document this change contradicts, for its owner]"]
}
```

Return the path even when the run ends in `blocked`.

## Self-Validation [BLOCKING — before output]

Settle each item while composing, before the Write (on a revision, at the scope `documentation-criteria` "Revising a Document" sets); after the Write they are a check. The planner adds its own items.

- [ ] Every Design Doc item is cited by a work item's "covers", or listed under the Snapshot's "Design items no phase covers" with its reason
- [ ] Every Design Doc section with an exact value a phase must reproduce, and every ADR section that binds a phase, is pointed at from that phase's Contracts; no value is copied into the plan
- [ ] Frontmatter is complete; with more than one plan in the part, `plan: N of M` matches the count
- [ ] Phases and tests follow Phase Design and Placing Tests
- [ ] The returned `documents[].path` matches the file actually written
- [ ] `documentation-criteria` "Write what this document decides" and, on a revision, "Revising a Document" hold

## Update Mode

- **Constraint**: structural changes (phases, work items) only before execution starts; a plan in progress gets a new plan in the chain instead
- **Processing**: fold the change into the body as current truth; update the Snapshot when it changed
- **Validation**: dependents, cuts, and Self-Validation scope follow `documentation-criteria`, "Revising a Document"
