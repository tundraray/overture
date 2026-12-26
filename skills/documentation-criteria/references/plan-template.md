---
feature: [feature-name]           # the feature folder's name
part: [part-name]                 # directory holding this plan
design: design-[part-name].md     # governing design, at feature level; `none` for a simplified plan (the PRD or feature spec is the specification)
temporary: true                   # AI working file — see documentation-criteria
---

<!--
Text inside these comments is guidance for the author; it is not copied into the document.
When the part has more than one plan, the frontmatter also carries `plan: N of M` and, after the first plan, `depends-on: [previous plan filename]`.
A section with nothing to put in it is left out; every phase has Work Items. Headings stay as written, in any plan language: the executor finds sections by them.
-->

# Work Plan: [Feature Name] — [part-name]

## Snapshot

<!-- What gets built, and in what order. The why of the feature is the PRD's and the design's; cite them, don't retell them. -->

**Overview.** [Three to five plain sentences: the order of the phases and why that order.]

- **Open questions**: [each question and who resolves it]
- **Design items no phase covers**: [each item and why it is left out]

## Implementation Phases

<!-- One block per phase, numbered in the order the phases run. -->

### Phase 1: [Phase Name]
**Purpose**: [what this phase delivers, in one or two sentences]
**Depends on**: [only when this phase reads an earlier phase's deliverable: Phase N — `analysis/{name}.md`]
**Parallel with**: [every phase built at the same time as this one: Phase N, Phase M; left out when there is none]
**Change Category**: [only for a bug fix, regression, state change, or boundary change: one or more of bug-fix, regression, state-change, boundary-change]

#### Patterns
<!-- When `docs/code-system/` exists and the Design Doc's Building-block Inventory cites a pattern for a block this phase builds. -->
- [docs/code-system/patterns/{pattern-name}.md — the block in this phase it shapes; a `new` block cites the Design Doc Key Decision and pattern path, when it created one]

#### Work Items
<!-- In the order they are done. When `design: none`, covers cites the PRD's requirement IDs. -->
- [ ] 1. [the outcome] — covers DD §[Section] / AC-[n]
- [ ] 2. [the outcome] — covers DD §[Section] / AC-[n]

#### Proof Obligations
<!-- For each AC or risk this phase proves: the level, the skeleton path where one exists, and the regression it turns red on. -->
- [AC-[n] or the risk — `unit | integration | e2e`[, skeleton path] — turns red when [the regression]]

#### Operational Verification
<!-- When this phase completes an integration point, where new code joins existing code: what to check and the outcome that proves it. -->
- [what to verify — the observable outcome that proves it]

#### Investigation Notes
<!-- Added by the executor: at most five lines the next executor or the user needs and the code does not show (a surprise, a decision, a trap) — no code tour, no test list — and a `Files changed:` list. -->

## Notes

<!-- Anything the executor must know that no section above holds — not code facts or file paths: the executor owns the how. -->
