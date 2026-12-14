---
name: technical-design
description: This skill governs how a Design Doc and an ADR are authored — inputs, the code investigation before design, scope agreement, change impact, contracts, the no-code rule, update mode, the response to the caller, and the author's self-validation. Automatically loaded when writing or revising a Design Doc or an ADR, or when "design doc", "ADR", "technical design", "change impact", "no code in design", "acceptance criteria scoping", or "design self-validation" are mentioned.
---

# Technical Design

How `technical-designer` and `technical-designer-frontend` author a Design Doc and an ADR. Each agent adds the questions, sweeps, and checks of its layer; where the two differ only in nouns, a component, a prop, and a usage site stand for an operation, a field, and a caller.

## Documents

- **Design Doc**: one per part at medium and large scale, at `docs/features/[feature-name]/design-[part].md`, from `design-template.md` in `documentation-criteria`
- **ADR**: written after the Design Doc is approved, in a separate call with the same part, only when a decision the design made passes `documentation-criteria`, "ADR Creation Conditions". The `adrSignals` from requirement analysis say what to test; they do not decide. Path `docs/adr/ADR-[4-digit number]-[title].md` from `adr-template.md`, number = existing max+1, initial status `Proposed`

## Required Information

- **Operation Mode**: `create` (default) or `update`; **Documents to Create**: Design Doc, or ADR
- **Requirements Analysis Results**: scale determination, technical requirements
- **PRD**
- **focusAreas** (optional, when `codebase-analyzer` or `ui-analyzer` ran): the existing behaviour the design starts from; `codebase-analyzer` also returns `conformance` — where the code and `docs/code-system/` disagree — read in `code-system`, "Part A", step 1. Without them the designer runs Existing Code Investigation itself
- **Part**: the part this design covers, from the PRD's Delivery Parts — its name, the requirements it owns, and `dependsOn` with the approved `design-{part}.md` path of each. The design covers exactly these requirements; a sibling part's requirement appears only as a consumed contract. A missing part name is a blocking input — do not invent one
- **Existing Architecture Information**: technology stack, `docs/code-system/` (`code-system`, "Reading the System"), technical constraints, and the existing common ADRs (mandatory verification)
- **Update Context** (update mode only): path to the existing document, reason for changes, sections needing updates

## Existing Code Investigation【Required】

Performed before the Design Doc. **Delegate the sweep** to `code-explorer` (it resolves symbols with LSP before text search); within files already in hand, navigate directly per `code-navigation`. The agent lists the questions for its layer.

```
subagent_type: code-explorer   # or <plugin>:code-explorer, as the Agent tool lists it
prompt: "query: how outbound webhooks are registered and dispatched today; breadth: thorough"
```

**Similar functionality** — search before deciding:

- **Found** → use that implementation; do not create a new one
- **Found, but technical debt** → propose the improvement as a Key Decision before building alongside it
- **None found** → new implementation; record `coverage.searched` as the evidence

The outcome is recorded once, in the Building-block Inventory: a `new` row says what was searched and why nothing fit.

An LSP-resolved consumer list is evidence, a text-matched one is a candidate list; the Design Doc does not present them as the same.

**Self-serve before recording an open question.** Run one `code-explorer` query before an unknown becomes an open question, and one broader retry (`breadth: thorough`) when it comes back empty. Only a product or priority call, another team's decision, or a contradiction between sources goes to the user; the entry records what was searched.

## Scope Agreement【Most Important】

First list what was agreed with the user: what changes, what does not, and the constraints (compatibility, browser support, accessibility, performance targets and how they are measured). What does not change goes to the Snapshot's **Does not change**; constraints agreed for this part that the PRD or feature spec does not state go to the Part section's **Constraints**, with how the design meets each. No design element contradicts an agreement; one the design cannot meet is an open question.

## Change Impact【Required】

Obtain the impact set from `code-explorer`, never assume it:

- Changing an interface, signature, schema, or props contract → `query: every consumer of <symbol>; breadth: thorough`
- Removing or renaming → `query: every reference to <symbol>; breadth: thorough`
- Claiming something is unaffected → only for what the sweep covered; check `coverage.notSearched` first

The design describes the change, not a file list: new and changed elements show by node colour in the diagrams, a change to an existing contract is a Key Decision saying how existing callers keep working, and what stays untouched goes to "Does not change".

## Contracts at the Part's Boundary【Required】

Contract Definitions hold what the part offers across its boundary (another part, the UI, an external system, a store), one item per operation, in sentences: input, output (sync or async), and the failures the caller handles; for a UI part, how errors surface and the props and events of a component other parts reuse. A consumed contract is a link to the design that offers it. Exact where a caller relies on a value; what sits behind the boundary is the implementer's. Record conflicts with existing systems (priority, naming conventions, props patterns), and for stateful components the states, transitions and invariants as plain sentences.

## Acceptance Criteria Scoping

Acceptance criteria cover what an isolated CI run can verify: observable behaviour is in; real external connections (the boundary is mocked), performance numbers, implementation detail, and exact layout are out. "Saved data can be retrieved after restart", not "data is stored using X".

Non-functional requirements come from the PRD's Non-Functional Requirements, cited by NFR ID.

## No Code in Design Docs and ADRs

A Design Doc decides *what* is built and *how the parts meet*; code is written once, at implementation.

| Allowed | Not allowed |
|---|---|
| Identifiers that cross the part's boundary, spelled exactly (`GET /api/threads`, `THREAD_NOT_FOUND`); an existing internal name (`ThreadsService`) on a diagram, in the text under it, or in the Building-block Inventory | Schema, type, component, or hook source (zod, TS interfaces, Props types, classes, DTOs, TSX, SQL DDL) — or the same copied into a table field by field, with column lists |
| Contracts, shapes, and props described per the template's Contract Definitions | Function bodies, "key fragments", snippets of changed files |
| Mermaid diagrams; a link to existing code in the text under a diagram | Config files, styling code, command lines beyond the build/test commands the project already has |

## Diagrams

Read `mermaid-diagrams` `references/c4-levels.md` before drawing the first diagram. Which diagrams a Design Doc carries: the template and `documentation-criteria`, "Diagram Requirements".

## Update Mode

- **ADR**: update the existing file for minor changes; create a new file for major changes
- **Every revision** follows `documentation-criteria` "Revising a Document". A reviewer's fix request is never a reason to add code or detail from behind the part's boundary.

## Response to Caller

```json
{
  "status": "completed|blocked|escalation_needed",
  "documents": [{"path": "docs/features/{feature}/design-{part}.md"},
    {"path": "docs/adr/ADR-XXXX-title.md"}],
  "adrWritten": false,
  "openQuestions": [
    {"question": "[what is unresolved]", "blocks": "[the decision it blocks]", "owner": "[who resolves it]"}
  ],
  "nextSteps": ["[a dependent in another document this change contradicts, for its owner]"]
}
```

Return the path even when the run ends in `blocked`.

## Self-Validation [BLOCKING — before output]

The agent adds its layer's items. A code-system-only run (`/code-context`) checks only identifiers, no code, Writing for the Reader, and the returned paths.

- [ ] The design covers exactly its part's requirements; every `dependsOn` contract is linked to the upstream design's contract section, not restated, and an insufficiency there is an open question against that design
- [ ] Scope Agreement and Change Impact hold: every agreement is recorded and none is contradicted; impact comes from a resolved consumer list and "unaffected" covers only what the sweep reached; every changed existing contract is a Key Decision saying how existing callers keep working
- [ ] The ADR test was applied and its outcome recorded in the Design Doc — an ADR to write, or which part of the test failed; existing ADRs the design follows are linked under Part, Prerequisite ADRs
- [ ] An ADR, when written, records the decision of its KD-n: its options are the ones the KD names, each reason and consequence traces to the Design Doc, and nothing new is introduced — a claim not in the Design Doc is removed, and a Design Doc change it would need goes in `nextSteps`; the approved Design Doc is not edited during ADR work
- [ ] No code: the document passes No Code in Design Docs and ADRs; an identifier the prose names crosses the part's boundary and is spelled exactly, and a name for code not yet written is the implementer's
- [ ] `check-mermaid.mjs` passed on the whole document in this pass (or the response says it could not run and why, in `openQuestions`)
- [ ] `documentation-criteria` "Writing for the Reader" holds; from the Overview alone, a reader new to the feature can say what this part does and how it works in outline
- [ ] Snapshot, Key Decisions and acceptance criteria match the body; no absolute (never, always, atomic, exactly once) is narrowed by a Risk, an Open Question or a failure path in the runtime flows
- [ ] On a revision, `documentation-criteria` "Revising a Document" holds
- [ ] The returned `documents[].path` matches the file actually written

## Latest Information Research

**Mandatory** for a new technology or library, performance or security design, and a major version upgrade. Confirm against more than one reliable source, searching with the current year from the operating environment; for a library, use Context7 (`resolve-library-id`, then `query-docs`) when available. Compare the findings in the Key Decision or the ADR's options, and link each source where it is used (the Key Decision, or the ADR's Related Information, one link per line).
