# Authoring Rules

The rules every document author follows, in every plugin.

## Writing for the Reader

Every PRD, UXRD, Design Doc, and ADR — in gamedev also every GDD, Feature Spec, and market analysis — follows these rules.

**The reader follows links.** They know the product and the codebase in general and read without the author or the conversation behind the document; what another document owns they read there. **Lean** means saying fewer things, each one fully, not shorthand.

**Purpose first.** Say why something is there — the problem it answers and what it buys — before what it is: the Snapshot for the document, each Key Decision for itself.

**Order.** A short header (date, links to the neighbouring documents) → **Snapshot** → the body. A UXRD screen file has no Snapshot. An ADR's Status and Decision sections are its header and Snapshot; a changed decision is a new ADR that supersedes it.

**Snapshot.** It fits one screen at the top, so a reader decides from it whether to read on. It opens with **Overview** — a few plain sentences telling what this document decides, as to a colleague: no code names the reader has not met. Then what does not change, the biggest risk, and whether questions are open, with a link to them. A Design Doc and a UXRD follow it with **Key Decisions**, only those another part, the UI or a later change depends on, or that are costly to reverse — in a Design Doc a `KD-n` heading with a paragraph of why and the options a reviewer would raise, in a UXRD a table; the rest of the document cites `KD-n`.

**Current truth only.** The body states what is true now. Who decided, on which date, in which version, or in answer to which review finding belongs to git — not to requirements, acceptance criteria, table cells, or design text. "(user decision 2026-10-28)", "v1.2:", "per review I003" in the body are defects.

**Delete, don't stub.** A section with nothing to say is left out — no "N/A", no "none", no placeholder sentence. Template guidance in `<!-- -->` comments is never copied into the document.

**Short units.** A paragraph holds one idea in a few sentences. A table appears only where the reader compares several rows across the same columns; a cell holds one phrase or short sentence, and reasoning goes under the table or into Key Decisions. A list item is one statement.

**The picture carries the explanation.** A section that describes a structure, a flow, or a state change leads with its diagram, and the text under it says only what the picture cannot: reasons, limits, what is persisted.

**Terms.** A word a reader may not know — a domain term, a technique, an abbreviation — is explained in a few words in the document that introduces it; later documents use it as defined.

**For people first.** A structured record is a table and a rule is a sentence, not a YAML or JSON block (a work plan's frontmatter is metadata); traceability is written once, where the reader meets it ("covers AC-03.1" on a runtime flow).

**One language.** The document is in the project's document language, except section headings, which keep the template's wording because others link to them by anchor.

**Cite, never retell.** A fact, value, decision, or contract is written once, in the document that owns it (`documentation-criteria`, "One fact, one document"). Other places do not repeat it; they point at it by path and ID (`uxrd-cart.md` E-8, `KD-2`) with at most a name of a few words. Never cite by version ("UXRD v1.6") or section number. Each ID is defined in exactly one place. A diagram drawing what another document established is not a restatement.

**Fix what others depend on; leave the rest to the implementer.** A document fixes, with the reason for each, what someone other than the implementer relies on: behaviour a user can observe, what crosses a boundary between parts or systems (API shapes, events, persisted data, shared enums, limits), and decisions that are costly to reverse. What lives inside one part and can change without anyone outside noticing — internal names, file layout, helper structure, local constants, the order of internal steps, the wording of internal messages — is left to the implementer: prose names only what crosses the boundary and the decisions, and an existing internal name appears only on a diagram, in the text under it, or in a Design Doc's Building-block Inventory.

**Write what this document decides, and only what is decided.**
- **Verified or assumed, never guessed.** A claim about how a library, framework, or existing code behaves is either verified — against the installed version, the code, or a spike — or written as an assumption with the check that will settle it in the plan. Internals that do not show at a contract boundary (call order inside a library, exception class names, props of a third-party component, the database lock mode or lock order behind an invariant) are not written at all; the design states the invariant, implementation decides the mechanism.
- **The design's altitude, not the code's.** A contract, schema, or data model is described at the level its consumer and reviewer need: what each operation does, what it returns, which failures the caller handles, what each field means. Storage lengths and sizes no caller observes, full column lists, query conditions, and update guards are code, also when restated as table rows. An exact value a caller or test observes at the contract — a limit, an enum value, a status code, a timeout, a setting's name and default — is written as it is; the work plan points at its section.
- **No references that go stale on their own.** No line numbers into another document or the codebase, no version tags in headers of generated files, no counts of something listed elsewhere ("19 tasks", "3/14"), no status line narrating which versions are pending.
- **Undecided stays an open question.** An acceptance criterion whose outcome is not decided cites the open question and states nothing else — no list of acceptable alternatives, no "guarantee" the design rates as low certainty.

**Size.** Rough targets in characters: PRD or Feature Spec lite 15 000, full 30 000; UXRD screen file 10 000; design-system component spec 6 000; Design Doc 45 000 per part; ADR 10 000. A document well past its target is cut in prose — restated content becomes a citation, detail below the document's altitude goes — never in a diagram.

## Temporary Working Files

Work plans are temporary AI working state, marked `temporary: true` in their frontmatter and excluded by `.gitignore`. Such a file is judged only by consistency with the documentation it cites (PRD or feature spec, UXRD, Design Doc, ADR) — "Writing for the Reader" and diagrams do not apply; once its part is implemented, no later documentation change updates it; and it may be deleted once the feature is implemented.

## Revising a Document

An edit is finished when nothing else in the document still says the old thing.

- **Bounds.** A revision edits only what it was asked to change and the passages that depend on it; every other passage stays byte-for-byte. Sound text is not reworded, and no stylistic pass runs over the document.
- **Dependents.** After an edit, find every place in this document that cites or depends on what changed, and make it agree. Another document changes only when an ID it cites is removed or renamed, or when what it says contradicts the change; such a dependent, found by searching for the ID, is named in the response for the orchestrator to route to its owner, not edited.
- **Cuts.** Removing or merging content leaves no reference pointing at what was removed. Passages that share words but make different claims are not duplicates, and both stay.
- **Self-check scope.** A new document settles every item of the author's Self-Validation while it is composed, before the Write; after the Write the items are a check, not an edit pass. A change to sections, numbering, or IDs checks every item again; a targeted edit checks the items whose subject it touched, plus the dependents check above.

## Document Definitions

### ADR (Architecture Decision Record)

**Includes**: the decision, each real option (at least two) and why it won or lost, the consequences accepted, and principled implementation guidelines (e.g., "Use dependency injection"). **Excludes**: schedule and resource assignments (→Work Plan); detailed procedures and code examples (→Design Doc).

### Design Document

**Purpose**: Describe, for a person reading top to bottom, how the part works and why it is built that way

**Includes**:
- **Existing codebase analysis** (required) as the ground the design stands on: what it changes or removes shows in Key Decisions, what it leaves alone in the Snapshot's "Does not change"
- Key decisions, each with its reason and the options a reviewer would raise — a breaking change to an existing contract, and a data migration, are decisions
- Contract definitions: what crosses the part's boundary; a change to an existing contract as a `diff` of its declaration
- Architecture and runtime flows, as diagrams
- **Acceptance criteria**: plain-sentence criteria only where the design refines one of the PRD's (gamedev: the feature spec's); a criterion that holds as written is not listed
- Scope agreed with the user: what does not change (Snapshot) and the constraints the design meets that the PRD or feature spec does not already state
- **Prerequisite ADRs** (including common ADRs)

**Excludes**:
- Source code — schemas, interfaces, function bodies, snippets of changed files (→written at implementation; contracts state what a caller needs) — other than the `diff` of a changed contract's declaration
- Test code, test-file lists, fixtures, test helpers, mock boundaries (→acceptance-test-generator and the executor)
- Implementation order and approach, integration points and how each is verified, who implements and when (→Work Plan)
- The files to change or remove, browser-check tables (→the executor)

### Work Plan

What a plan holds and how phases and work items are written: `work-planning`, "What a Plan Holds" and "Phase Design". A plan excludes technical rationale (→ADR), restated design decisions and contracts (→Design Doc; the phase cites the section), and files, functions, signatures, implementation steps and test titles (→the executor).
