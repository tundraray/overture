---
name: technical-design
description: This skill governs how a Design Doc and an ADR are authored — inputs, the code investigation before design, scope agreement, change impact, contracts, the code rule, update mode, the response to the caller, and the author's self-validation. Automatically loaded when writing or revising a Design Doc or an ADR, or when "design doc", "ADR", "technical design", "change impact", "no code in design", "acceptance criteria scoping", or "design self-validation" are mentioned.
---

# Technical Design

How `technical-designer` and `technical-designer-frontend` author a Design Doc and an ADR. Each agent adds the questions, sweeps, and checks of its layer; where the two differ only in nouns, a component, a prop, and a usage site stand for an operation, a field, and a caller.

## Documents

- **Design Doc**: one per part at medium and large scale, as `design-[part].md` in the feature folder
- **ADR**: written after the Design Doc is approved, in a separate call with the same part, only when a decision the design made passes the ADR test. The `adrSignals` from requirement analysis say what to test; they do not decide. Path `docs/adr/ADR-[4-digit number]-[title].md`, number = existing max+1, initial status `Proposed`. After the user approves the ADR, its author sets the status to `Accepted`

## Required Information

- **Operation Mode**: `create` (default) or `update`; **Documents to Create**: Design Doc, or ADR
- **Requirements Analysis Results**: scale determination, technical requirements
- **PRD**
- **UXRD**: when created
- **Expert synthesis** (optional): each unresolved trade-off in it needs a Key Decision
- **focusAreas** (optional, when `codebase-analyzer` or `ui-analyzer` ran): the existing behaviour the design starts from; `codebase-analyzer` also returns `conformance` — where the code and `docs/code-system/` disagree. Without them the designer runs Existing Code Investigation itself
- **Part**: the part this design covers, from the PRD's Delivery Parts — its name, the requirements it owns, and `dependsOn` with the approved `design-{part}.md` path of each. The design covers exactly these requirements; a sibling part's requirement appears only as a consumed contract. A missing part name is a blocking input — do not invent one
- **Existing Architecture Information**: technology stack, `docs/code-system/`, technical constraints, and the existing common ADRs (mandatory verification)
- **Update Context** (update mode only): path to the existing document, reason for changes, sections needing updates

## Existing Code Investigation【Required】

Performed before the Design Doc. **Delegate the sweep** to `code-explorer` (it resolves symbols with LSP before text search); within files already in hand, navigate directly. The agent lists the questions for its layer.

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

First list what was agreed with the user: what changes, what does not, and the constraints (compatibility, performance targets and how they are measured). What does not change goes to the Snapshot's **Does not change**; constraints agreed for this part that the PRD or feature spec does not state go to the Part section's **Constraints**, with how the design meets each. No design element contradicts an agreement; one the design cannot meet is an open question.

## Change Impact【Required】

Obtain the impact set from `code-explorer`, never assume it:

- Changing an interface, signature, schema, or props contract → `query: every consumer of <symbol>; breadth: thorough`
- Removing or renaming → `query: every reference to <symbol>; breadth: thorough`
- Claiming something is unaffected → only for what the sweep covered; check `coverage.notSearched` first

The design describes the change, not a file list: new and changed elements show by node colour in the diagrams, a change to an existing contract is a Key Decision that names the callers that change with it, and what stays untouched goes to "Does not change". Design compatibility, recovery or a limit only when a requirement asks for it. When the part does something a revert does not undo, the Snapshot's **Biggest risk** names it.

## Contracts at the Part's Boundary【Required】

Contract Definitions hold what the part offers across its boundary (another part, the UI, an external system, a store), one item per operation, in sentences: input, output (sync or async), and the failures the caller handles; for a UI part, how errors surface and the props and events of a component other parts reuse. A consumed contract is a link to the design that offers it. Exact where a caller relies on a value; what sits behind the boundary is the implementer's. Record conflicts with existing systems (priority, naming conventions, props patterns).

## Acceptance Criteria Scoping

Acceptance criteria cover what an isolated CI run can verify: observable behaviour is in; real external connections (the boundary is mocked), implementation detail, and exact layout are out.

Non-functional requirements come from the PRD (gamedev: the feature spec), cited by NFR ID.

## Code in Design Docs and ADRs

No code in a Design Doc or ADR, except a `diff` of a contract the design changes. A code location is named only when the design cannot be built without it. Mermaid is not code.

## Update Mode

- **ADR**: when the decision stays the same, edit the file; when the decision changes, write a new ADR that supersedes it
- A reviewer's fix request is never a reason to add code or detail from behind the part's boundary.

## Response to Caller

```json
{
  "status": "completed|blocked|escalation_needed",
  "documents": [{"path": "{feature folder}/design-{part}.md"},
    {"path": "docs/adr/ADR-XXXX-title.md"}],
  "adrDecisions": ["KD-2"],
  "openQuestions": [
    {"question": "[what is unresolved]", "blocks": "[the decision it blocks]", "owner": "[who resolves it]"}
  ],
  "dependents": [{"path": "[another document this change contradicts]", "change": "[what contradicts it]", "owner": "[its owner agent]"}]
}
```

`adrDecisions` lists the Key Decisions that pass the ADR test, `[]` when none does.

Return the path even when the run ends in `blocked`.

## Self-Validation [BLOCKING — before output]

The agent adds its layer's items. A code-system-only run (`/code-context`) checks only identifiers, code, and the returned paths.

- [ ] The design covers exactly its part's requirements; every `dependsOn` contract is linked to the upstream design's contract section, not restated, and an insufficiency there is an open question against that design
- [ ] Scope Agreement and Change Impact hold: every agreement is recorded and none is contradicted; impact comes from a resolved consumer list and "unaffected" covers only what the sweep reached; every changed existing contract is a Key Decision that names the callers that change with it
- [ ] The ADR test was applied to every Key Decision, and `adrDecisions` names those that pass; existing ADRs the design follows are linked under Part, Prerequisite ADRs
- [ ] An ADR, when written, records the decision of its KD-n: its options are the ones the KD names, each reason and consequence traces to the Design Doc, and nothing new is introduced — a claim not in the Design Doc is removed, and a Design Doc change it would need goes in `dependents`; the approved Design Doc is not edited during ADR work
- [ ] Code: the document passes Code in Design Docs and ADRs; an identifier the prose names crosses the part's boundary and is spelled exactly, and a name for code not yet written is the implementer's
- [ ] From the Overview alone, a reader new to the feature can say what this part does and how it works in outline
- [ ] Snapshot, Key Decisions and acceptance criteria match the body; no absolute (never, always, atomic, exactly once) is narrowed by a Risk, an Open Question or a failure path in the runtime flows
- [ ] The returned `documents[].path` matches the file actually written

## Latest Information Research

**Mandatory** for a new technology or library, performance or security design, and a major version upgrade. Confirm against more than one reliable source, searching with the current year from the operating environment; for a library, use Context7 (`resolve-library-id`, then `query-docs`) when available. Compare the findings in the Key Decision or the ADR's options, and link each source where it is used (the Key Decision, or the ADR's Related Information, one link per line).
