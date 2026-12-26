---
name: work-planning
description: 'This skill governs how a work plan is written — what a plan holds, phase design, test placement, the response to the caller, self-validation, and update mode. Automatically loaded when creating or updating a work plan, or when "work plan", "phase breakdown", "phase design", "work items", "test placement", or "plan update" are mentioned.'
---

# Work Planning

What every planner (`work-planner`, `gamedev-work-planner`) does the same way. The plan's sections are the plan template's; the inputs and the phase structure are the agent's own.

## What a Plan Holds

A plan decomposes what must be done into phases and work items, from the PRD and the Design Doc (outcomes, components, contracts, flows). The executor owns the how: locating the code, deciding and writing the implementation. What the documents leave undecided, or state two ways, goes to `openQuestions`.

## The Plan File

Written to `{part}/{plan-name}.md` in the feature folder, with checkboxes for progress tracking.

- **`design` points at `design-{part}.md`**, `part` from the Delivery Parts (PRD; gamedev: feature spec). No approved design → stop and report instead of writing a plan. The one exemption is the simplified plan — small scale, or gamedev Prototype mode at any scale: `design: none`, work items cite the PRD's requirements (the feature spec's acceptance criteria) and the changed component specs, and Patterns is absent.

## Phase Design

The executor gets the plan and a phase number and reads that phase cold; nothing sits between the plan and the code.

1. **Phase size**: one committable outcome that a single executor run finishes. More work means more phases
2. **Work items**: each is one outcome the phase must leave true — a behaviour, capability or state — derived from the Design Doc and stated in its and the PRD's terms, in the order they are done, ending with what it covers: the AC or Design Doc section, and another document's ID when it rests on one. It names no file, function, signature or implementation step; a design decision is cited by its section, not restated
3. **Built-in Quality**: a work item's unit tests are written with it and run in the feature's one full run; the phase's Proof Obligations say which ACs they prove

**Implementation approach**: select it, and divide the work into phases by that approach and the dependencies the Design Doc's components and contracts show.

**Dependencies**: phases run in number order; a phase carries `Depends on` only when it reads an earlier phase's deliverable. Cut the phases so that as many as possible are built at the same time: put the schema, migration, shared types and config that several phases need in an earlier phase. Phases that need no code or deliverable from each other and change different files carry `Parallel with` and run together as one group, numbered next to each other. Each phase leaves the code working and committable.

**Operational verification**: each integration point — where new code joins existing code, from the Design Doc's flows and contracts — gets its verification in the phase that completes it; a phase that completes none has no such section.

## Placing Tests

**Test skeletons** (when provided): read them; `// @category:` classifies, and `// @dependency:` places: `none` → earlier phases; `[component names]` → the phase that completes the last of them; `full-system` → the phase that completes the journey

**Test budget**: when the skeletons exceed the per-part limits, merge them before you place them.

**Test classification**:
- Integration and E2E tests → written in the phase whose code they exercise (E2E: the phase completing its journey). The feature's one full run executes them
- Non-functional checks (performance, latency, frame budget, memory) → final phase, as profiling or measurement scripts run on demand, outside the regular suite
- High-risk or "required" items → earlier phases

**Property-based tests** go in the phase that builds the rule they prove; each names the property that must hold.

**Proof Obligations** (per phase): each entry maps an AC or risk to its proof level (unit / integration / e2e), the skeleton path where one exists, and the regression it turns red on. An AC is proven once; ACs on one rule share one entry. An AC whose failure costs the user little gets no entry.

**Patterns** (when `docs/code-system/` exists): a phase that touches a block in the Building-block Inventory names its pattern path (`reused` / `extended` → `docs/code-system/patterns/{name}.md`; `new` → the Key Decision and pattern path, when one was created).

## Writing

Compose the whole plan, then write it once. A planner spawns no agent.

## Response to Caller

```json
{
  "status": "completed|blocked|escalation_needed",
  "documents": [{"path": "{feature folder}/{part}/{plan-name}.md"}],
  "openQuestions": [
    {"question": "[what is unresolved]", "blocks": "[the decision it blocks]", "owner": "[who resolves it]"}
  ],
  "dependents": [{"path": "[another document this change contradicts]", "change": "[what contradicts it]", "owner": "[its owner agent]"}]
}
```

Return the path even when the run ends in `blocked`.

## Self-Validation [BLOCKING — before output]

Settle each item while composing, before the Write; after the Write they are a check. The planner adds its own items.

- [ ] Every Design Doc item is cited by a work item's "covers", or listed under the Snapshot's "Design items no phase covers" with its reason
- [ ] Every acceptance criterion of the part is covered in one of the part's plans, or listed there with its reason
- [ ] Frontmatter is complete; with more than one plan in the part, `plan: N of M` matches the count
- [ ] Phases and tests follow Phase Design and Placing Tests
- [ ] The plan is not several times longer than the documents it implements
- [ ] The returned `documents[].path` matches the file actually written

## Update Mode

- **Constraint**: change only phases that have open work items. Work that changes a finished phase becomes a new phase. When every phase is finished, write a new plan in the chain
- **Processing**: fold the change into the body as current truth; update the Snapshot when it changed
