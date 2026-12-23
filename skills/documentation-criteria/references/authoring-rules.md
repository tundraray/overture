# Authoring Rules

Every document author follows these rules, in every plugin.

## Writing for the Reader

These rules apply to every PRD, UXRD, Design Doc, and ADR. In gamedev they also apply to every GDD, Feature Spec, and market analysis.

**The reader follows links.** The reader knows the product and the codebase in general. The reader has only the document, without its author or the conversation behind it. If another document owns a fact, the reader reads it there. Say fewer things, and say each one fully. Do not write shorthand.

**Purpose first.** Say why a thing is there before you say what it is. Name the problem it answers and what it buys. Do this in the Snapshot for the document, and in each Key Decision for that decision.

**Order.** Write a short header first: the date and links to the neighbouring documents. Then write the **Snapshot**, then the body. A UXRD screen file has no Snapshot. In an ADR, the Status and Decision sections are the header and the Snapshot. If a decision changes, write a new ADR that supersedes the old one.

**Snapshot.** Keep it to one screen at the top. The reader decides from it whether to read on.

1. Open with the **Overview**: a few plain sentences that tell a colleague what this document decides. Do not use code names that the reader has not met.
2. Say what does not change.
3. Name the biggest risk.
4. Say whether questions are open, and link to them.
5. In a Design Doc and a UXRD, add **Key Decisions**.

A Key Decision is one that another part, the UI, or a later change depends on, or one that is costly to reverse. In a Design Doc, give each a `KD-n` heading, the reason, and the options a reviewer would raise. In a UXRD, write them as a table.

**Current truth only.** State what is true now. Git holds who decided, the date, the version, and the review finding. Do not write "(user decision 2026-10-28)", "v1.2:", or "per review I003" in the body.

**Delete, don't stub.** If a section has nothing to say, delete it. Do not write "N/A", "none", or a placeholder sentence. Do not copy the template guidance in `<!-- -->` comments into the document.

**Short units.** Put one idea in a paragraph. Use a table only when the reader compares several rows across the same columns. Keep the text in a cell short. Put the reasoning under the table or in Key Decisions.

**The picture carries the explanation.** If a section describes a structure, a flow, or a state change, start it with a diagram. Under the diagram, write only what it cannot show: reasons, limits, what is persisted.

**Terms.** A domain term, a technique, or an abbreviation can be unknown to the reader. The document that introduces it explains it in a few words. Later documents use it as defined.

**For people first.** Write a structured record as a table and a rule as a sentence. Do not write them as YAML or JSON blocks. The frontmatter of a work plan is metadata and stays. Write traceability once, where the reader meets it ("covers AC-03.1" on a runtime flow).

**One language.** Write the document in the document language of the project. Keep section headings in the template's wording, because other documents link to them by anchor.

**Cite, never retell.** Write a fact, value, decision, or contract once, in the document that owns it (`documentation-criteria`, "One fact, one document"). In other places, cite it by path and ID (`uxrd-cart.md` E-8, `KD-2`). You can add a name of a few words. In prose, cite only when the reader must open the other place to understand the text. Do not cite by version or section number. Define each ID in one place only. A diagram can draw what another document established.

**Fix what others depend on; leave the rest to the implementer.** Fix what a person other than the implementer relies on, and give the reason for each:

- behaviour that a user can observe;
- what crosses a boundary between parts or systems: API shapes, events, persisted data, shared enums, limits;
- decisions that are costly to reverse.

Leave to the implementer what can change inside one part without anyone outside noticing. Examples are internal names, file layout, helper structure, local constants, the order of internal steps, and the wording of internal messages. In prose, name only the decisions and what crosses the boundary. An existing internal name can appear only on a diagram, in the text under it, or in the Building-block Inventory of a Design Doc.

**Write what this document decides, and only what is decided.**

- **Verified or assumed, never guessed.** Verify each claim about how a library, framework, or existing code behaves. Use the installed version, the code, or a spike. If you cannot verify it, write it as an assumption and name the check in the plan that will settle it. Do not write internals that do not show at a contract boundary. Examples are call order inside a library, exception class names, props of a third-party component, and the database lock mode or lock order. State the invariant; the implementation decides the mechanism.
- **The design's altitude, not the code's.** Describe a contract, schema, or data model at the level its consumer and reviewer need. Say what each operation does, what it returns, which failures the caller handles, and what each field means. Do not write storage lengths and sizes that no caller observes, full column lists, query conditions, or update guards, in table rows either. If a caller or test observes a value at the contract, write the exact value. Examples are a limit, an enum value, a status code, a timeout, and the name and default of a setting. The work plan points at the section that holds it.
- **No references that go stale on their own.** Do not write line numbers into another document or the codebase. Do not write version tags in the headers of generated files. Do not count things listed elsewhere ("19 tasks", "3/14"). Do not write a status line about pending versions.
- **Undecided stays an open question.** If the outcome of an acceptance criterion is not decided, cite the open question and state nothing else. Do not list acceptable alternatives. Do not write a "guarantee" that the design rates as low certainty.

**Size.** These are rough targets in characters.

| Document | Target |
|---|---|
| PRD or Feature Spec, lite | 15 000 |
| PRD or Feature Spec, full | 30 000 |
| UXRD screen file | 10 000 |
| Design-system component spec | 6 000 |
| Design Doc, per part | 45 000 |
| ADR | 10 000 |

If a document is well past its target, cut the prose and keep the diagrams. Replace restated content with a citation. Delete detail below the document's altitude.

## Temporary Working Files

A work plan is temporary AI working state. Its frontmatter has `temporary: true`, and `.gitignore` excludes it.

- Judge it only by consistency with the documents it cites: PRD or feature spec, UXRD, Design Doc, ADR. "Writing for the Reader" and the diagram rules do not apply.
- After its part is implemented, do not update it for a later documentation change.
- After the feature is implemented, it can be deleted.

## Revising a Document

An edit is finished when nothing else in the document still says the old thing.

- **Bounds.** Edit only what you were asked to change and the passages that depend on it. Keep every other passage byte-for-byte. Do not reword sound text, and do not run a stylistic pass over the document.
- **Dependents.** After an edit, find every place in this document that cites or depends on the change, and make it agree. Another document must change only if you removed or renamed an ID it cites, or if its text contradicts the change. Search for the ID to find such a document. Do not edit it. Name it in the response, and the orchestrator sends it to its owner.
- **Cuts.** When you remove or merge content, leave no reference to what you removed. If two passages share words but make different claims, keep both.
- **Self-check scope.** For a new document, settle every item of your Self-Validation before the Write. After the Write, the items are a check, not an edit pass. If you change sections, numbering, or IDs, check every item again. After a targeted edit, check the items it touched and the dependents.

## Document Definitions

### ADR (Architecture Decision Record)

**Includes**:
- the decision
- at least two real options, and why each won or lost
- the consequences accepted
- principled implementation guidelines (e.g., "Use dependency injection")

**Excludes**:
- schedule and resource assignments (→Work Plan)
- detailed procedures and code examples (→Design Doc)

### Design Document

**Purpose**: Tell a person who reads top to bottom how the part works and why it is built that way

**Includes**:
- **Existing codebase analysis** (required), as the ground the design stands on. Key Decisions show what the design changes or removes. "Does not change" in the Snapshot shows what it leaves alone.
- Key decisions, each with its reason and the options a reviewer would raise. A breaking change to an existing contract is a decision. A data migration is a decision.
- Contract definitions: what crosses the part's boundary. Write a change to an existing contract as a `diff` of its declaration.
- Architecture and runtime flows, as diagrams
- **Acceptance criteria**: plain sentences, only where the design refines a criterion of the PRD (gamedev: of the feature spec). Do not list a criterion that holds as written.
- Scope agreed with the user: what does not change (Snapshot), and the constraints that the PRD or feature spec does not state
- **Prerequisite ADRs** (including common ADRs)

**Excludes**:
- Source code: schemas, interfaces, function bodies, snippets of changed files (→written at implementation). The `diff` of a changed contract's declaration is the only code.
- Test code, test-file lists, fixtures, test helpers, mock boundaries (→acceptance-test-generator and the executor)
- Implementation order and approach, integration points and how each is verified, who implements and when (→Work Plan)
- The files to change or remove, browser-check tables (→the executor)

### Work Plan

`work-planning`, "What a Plan Holds" and "Phase Design", says what a plan holds and how to write phases and work items.

**Excludes**:
- technical rationale (→ADR)
- restated design decisions and contracts (→Design Doc; the phase cites the section)
- files, functions, signatures, implementation steps and test titles (→the executor)
