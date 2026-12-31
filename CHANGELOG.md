# Changelog

All notable changes to this marketplace are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the plugins adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versions below are the marketplace version; affected plugin versions are noted
per entry.

## [0.21.41] — 2026-12-31

`test-auditor` reviews the tests of every part. Affects `backend-overture` 0.18.43,
`frontend-overture` 0.18.43, `fullstack-overture` 0.18.43, `gamedev-overture` 0.20.39.

- **`test-auditor` runs at every scale** when the part has test files, and in `/review`, `/front-review` and `/add-integration-tests`. It ran only at large scale before.
- **Excess new tests are removed.** Findings on tests the feature added go to the fix cycle. Findings on existing tests go to the report for the user to decide.
- **The per-part test budget is checked**, and a test that proves several independent behaviours counts as that many.
- **Tests that assert a component's HTML structure or styles** fail Test Selection.

## [0.21.40] — 2026-12-26

Tests run once, at the end of the feature; phases are built in parallel by default. Affects
`backend-overture` 0.18.42, `frontend-overture` 0.18.42, `fullstack-overture` 0.18.42,
`gamedev-overture` 0.20.38.

- **No test runs during the build.** Executors write tests with the code and do not run them; the phase gate is static checks only. The feature run executes every test for the first time.
- **The test-first cycle is removed** from the executors and `testing-principles`, and so is the `test_environment_not_ready` escalation.
- **Integration and e2e tests are reviewed once per part**, with the other verifiers after its last phase, not after each phase. The executors' `requiresTestReview` field is removed.
- **Parallel phases are the default.** The planner cuts phases to be built at the same time and moves what they share into an earlier phase. A project limit on concurrent test runs does not put a group back in order.
- **Tests are chosen by importance.** Test Selection opens with a new rule: the defect would cost the user data, money, access or a main scenario. Limits are ceilings, not targets, and a unit with branching logic no longer gets a test for that alone. `test-auditor` drops tests that fail the rule.
- **`scope: change`** in `quality-fixer` and `quality-fixer-frontend`: static checks and the unit tests of the changed files, for `/review`, `/front-review` and a direct change, which have no feature run.

## [0.21.39] — 2026-12-25

Lighter Design Doc and PRD templates. Affects `backend-overture` 0.18.41,
`frontend-overture` 0.18.41, `fullstack-overture` 0.18.41, `gamedev-overture` 0.20.37.

- **Design Doc sections written only when they apply**: Part, Acceptance Criteria, Security Considerations, Risks and Mitigation.
- **PRD sections written only when they apply**: Background, Non-Functional Requirements.
- **The Design Doc Snapshot** names what is left to the implementer.
- **A work plan** is not several times longer than the documents it implements.

## [0.21.38] — 2026-12-25

Small rules for designs, tests and reports. Affects `backend-overture` 0.18.40,
`frontend-overture` 0.18.40, `fullstack-overture` 0.18.40, `gamedev-overture` 0.20.36.

- **A runtime flow** says who sees a failure no contract states, and what resumes when the flow stops between two steps that change state.
- **A UXRD screen** opens with what the user sees first and what collapses on a narrow screen.
- **`document-reviewer`** reports a contract or stored element of a Design Doc that no requirement of the part needs.
- **Tests** wait for a condition, never for a fixed time, and a mock returns what the declared contract of what it replaces returns.
- **"Cannot be done"** is reported only after a try, with the error it gave.

## [0.21.37] — 2026-12-25

`/diagnose` stops after the diagnosis. Affects `backend-overture` 0.18.39,
`frontend-overture` 0.18.39, `fullstack-overture` 0.18.39, `gamedev-overture` 0.20.35.

- **`/diagnose` shows the diagnosis before any solution.** After the verifier, the user sees the causes, the confidence, what is affected and where the same pattern repeats, and chooses: derive solutions, investigate further, or leave it. `solver` runs only when solutions are asked for.
- **One question in place of three.** The design-reconsideration choice and the choice to keep investigating are options of this stop.

## [0.21.36] — 2026-12-24

Results are proven on what really runs, and a diagnosis can end in a fix. Affects
`backend-overture` 0.18.38, `frontend-overture` 0.18.38, `fullstack-overture` 0.18.38,
`gamedev-overture` 0.20.34.

- **`/diagnose` leads to the fix.** When the user asks for it, the chosen solution goes through `/implement`. `investigator` reproduces the problem when the failing test or the application can run.
- **Checks in the running application** treat a console error or failed request the change causes as a defect and read saved data back after a reload. Executors, quality-fixers, `investigator` and `qa-agent` write, delete or send nothing that can change production data or reach a real person.
- **Constraints reach the build.** Executors read the constraints of the Design Doc and the PRD in every phase, and `code-reviewer` checks the code against them. `/review` and `/front-review` offer the fix for any unfulfilled item.
- **Choices an executor made** where the documents are silent, and the user would notice, are in the completion report.
- **Existing behaviour is protected.** An executor writes a unit test for behaviour a change can break and no test covers, before the change.
- **A fix that did not help is undone** before the next one is tried. Production code never branches on the test environment, on the backend too.
- **The check after a fix** also reads the callers of what the fix changed.
- **Pull request and merge.** The pull request text is the completion report without its security findings. A branch is merged only when checks ran on its last commit and passed.
- **A finished plan given by path** to `/build` or `/front-build` leads to the next open plan of its part, or to the verification when none is open.
- **`requirement-analyzer`** says when the project already does what the request asks.
- **A design names what a revert does not undo** as its biggest risk, and `document-reviewer` checks the existing behaviour a decision rests on.
- **`ux-designer`** makes a daily work tool calm and dense and keeps the expressive style for pages that persuade.
- **`/design`, `/front-design`, `/reverse-engineer`, `/front-reverse-design` and `/game-analyze`** reload their skills after the conversation is compacted.

## [0.21.35] — 2026-12-24

Safer defaults during the build, and fewer silent decisions before an approval. Affects
`backend-overture` 0.18.37, `frontend-overture` 0.18.37, `fullstack-overture` 0.18.37,
`gamedev-overture` 0.20.33.

- **No commit to the default branch unasked.** The build, a direct change and `/add-integration-tests` work on a feature branch when the session is on the default branch.
- **Uncommitted work is kept.** Executors and quality-fixers run no git command that discards or moves uncommitted changes.
- **A check's configuration is never loosened to pass.** A looser setting the change itself calls for is named with its reason, in the completion report too.
- **`quality-fixer`** treats an error as caused by the change when the cause is unclear.
- **Autonomous request** takes a step that leaves the machine or cannot be undone only when the user named it.
- **Open questions come before the review.** The orchestrator asks the user the author's `openQuestions` that are theirs to answer and sends each answer to the owner of the document it changes. An autonomous request leaves them in the documents and lists them in the completion report.
- **Nothing the user asked for is left out silently.** `prd-creator` and `mid-game-designer` return it as an open question with its cost.
- **A finding whose fix would change what the user asked for** goes to the stop instead of the owner.

## [0.21.34] — 2026-12-24

The task is talked through before it is built, and the result comes with proof. Affects
`backend-overture` 0.18.36, `frontend-overture` 0.18.36, `fullstack-overture` 0.18.36,
`gamedev-overture` 0.20.32.

- **Requirement stop is a conversation.** `requirement-analyzer` returns how it understood the task and what it assumed. The orchestrator retells it, asks one question at a time, sends each answer verbatim to the same analyzer run, and asks the user to confirm the understanding.
- **The user's words are kept.** The PRD's author gets the request, answers and corrections verbatim, and the PRD and the feature spec quote the request in the Snapshot.
- **The completion report opens with the request**: what the user asked, what they have now and what proves it. It lists the checks that ran and the criteria no test proves.
- **`quality-fixer`** returns the files it changed and every check with its result, and `blocked` when a check the project has cannot run.
- **`quality-fixer` fixes what the change broke.** It leaves an error the change did not cause, unless it keeps the build or a check from running, and names it in `checks`. It approves a sound test run that does not cover the change.
- **`code-reviewer`** returns what proves each acceptance criterion and checks the work items the plan marks as done.
- **Execution starts from a clean working tree.** Code changed by the feature's full run is reviewed.
- **`work-planning`** checks that the plans of a part cover each of its acceptance criteria; the plan stop shows what a plan leaves uncovered.
- **One queue of questions.** `requirement-analyzer` returns no `confidence` and no `scopeDependencies`; `/implement`, `/design`, `/front-design` and `/uxdoc` ask nothing before the analysis.
- **A project without a test runner** passes through the executor and the quality gate.
- **Direct change** also looks for the tests that state the current behaviour.
- **Commits are complete.** A part's first commit takes its documents; `/add-integration-tests` commits the code the executor fixed.
- **`/review` and `/front-review`** check again the files the fix created.
- **`/build` and `/front-build`** end with the completion report of `workflow-execution`.

## [0.21.33] — 2026-12-24

`/implement` makes a small exact change directly. Affects `backend-overture` 0.18.35,
`frontend-overture` 0.18.35, `fullstack-overture` 0.18.35, `gamedev-overture` 0.20.31.

- **Direct change.** When the request leaves nothing to decide, the edit fits in one message and changes no contract, stored data, access rule or documented requirement, `/implement` shows the edit, makes it after one approval and gates it with `quality-fixer`. No PRD and no plan.
- **Flow continuation** looks only at documents and plans for the current request.

## [0.21.32] — 2026-12-24

Instructions for working on this repository. No plugin content changes.

- **`CLAUDE.md` explains how to write a plugin, an agent, a command and a skill**, how to link shared files, and how to validate the result.
- **`CLAUDE.md` matches the repository**: ten plugins, four of them built from shared files, and the agents that define their own `status` values.
- **`AGENTS.md`** gives Codex the same instructions.
- **`/create-skill`** starts without registering its steps in a task list.

## [0.21.31] — 2026-12-24

Agents check their work in the running project, look for bugs, and know the threat model. Affects
`backend-overture` 0.18.34, `frontend-overture` 0.18.34, `fullstack-overture` 0.18.34, `gamedev-overture` 0.20.30.

- **`/setup-context` writes to `.claude/skills/project-context/`**, the copy that agents load.
- **Threat model.** `/setup-context` asks who could attack, what is protected and which risks are accepted; `security-reviewer` judges by it.
- **`code-reviewer` looks for bugs**, also those no document mentions, and reports no function length or nesting. An executor returns a finding the code disproves in `disproved` instead of fixing it, and the verifier checks that again.
- **Checks in the running project.** Executors and quality-fixers take the start steps and the test account from the project's `verify` or `run-*` skill; Operational Verification runs against the running application or service.
- **`/diagnose` reads logs, errors and metrics** through the tools the session has, and reports the sources it could not reach.
- **No quotas in `/diagnose`**: only plausible hypotheses and solutions worth choosing between.
- **`/game-analyze`** gives the five analyses one prompt; agents read the research file themselves.
- **`/implement`, `/build` and `/front-build` reload their skills** after the conversation is compacted.
- **LSP first.** Agents that work on code load `LSP` with their first tool call and run `findReferences` before they change an exported symbol. `investigator`, `cleanup-executor`, `code-verifier`, `security-reviewer` and `scope-discoverer` load `code-navigation`.

## [0.21.30] — 2026-12-23

General rules from two weeks of project sessions. Affects `backend-overture` 0.18.33,
`frontend-overture` 0.18.33, `fullstack-overture` 0.18.33, `gamedev-overture` 0.20.29.

- **Comments say what the code does; tests name the defect they catch.** Neither carries document IDs. Test skeletons drop the AC and complexity lines.
- **A replaced thing is deleted.** Compatibility, recovery and limits are designed only when a requirement asks for them.
- **A change is finished when everything that depends on it is updated**, and an agent cleans up what it started or created.
- **The user's sample is a requirement**; existing screens and the project's UI library come before a new component.
- **An executor opens a visible change as the user does**, in gamedev too. Sign-in uses the project's test account.
- **The user chooses once how the feature ends**: commits, a pull request, or a merge after CI.
- **The orchestrator answers first and in plain words**, and asks its questions before autonomous work. An independent part may be designed during the build of another; its approval waits for the completion report.
- **A UXRD is written when what the user can do on a screen changes.** A change of look updates the component specs.
- **`acProof` covers the PRD criteria too and goes to the planner.**
- **Contradictions between skills, agents and commands are settled.** A requirement change restarts the flow only when it changes the scale or the parts list. A built part changes through a new plan. A missing skeleton comment or a page nobody can sign in to does not stop a build; any `defense_gap` returns `needs_revision`.
- **Response fields:** authors return `dependents` (was `nextSteps`), technical designers `adrDecisions` (was `adrWritten`), cleanup-executor `notRemoved` (was `revertedItems`), quality-fixer-frontend `notVerified`.
- **Shared logic is extracted on its second occurrence**, when both copies change for the same reason.
- **Acceptance criteria use Given/When/Then** in the PRD, the feature spec and the Design Doc.
- **`/design` and `/front-design`** design only the parts whose dependencies are built.
- **gamedev:** `qa-agent` checks the running game after the feature run; Prototype approves the GDD and the feature spec together; the code system template and the backend TypeScript skills ship with the plugin.
- **`skill-optimization`, `/create-skill` and `/refine-skill`** follow the prompt text rules.
- **Removed skills:** `technical-spec`, `llm-friendly-context`, `frontend-ai-guide`, `type-safety-standards`. The rules worth keeping are in `typescript-rules`, `typescript-rules-backend` and `skill-optimization`.
- **Shorter prompts.** Text that repeated its owner or the model's default behaviour is removed, and rules for a single case became general rules. The Mermaid path animation is in its own reference file.
- **Quality gates:** a type error is never silenced, and a screen that does not open is a defect unless nobody can sign in to it. The feature run gets the check commands of every part and repeats after `qa-agent` fixes. `/review` runs again every verifier whose findings were fixed.
- **A plan in progress** may change the phases that still have open work items.
- **A `lite` PRD** holds the Snapshot, the requirements with acceptance criteria, Delivery Parts and Open Questions; another section appears only when a requirement needs it.
- **A step whose agent the plugin does not ship** names the plugin that does and stops.
- **`technical-artist` is removed**, and six agents no longer load skills they do not use.
- **Messages to the user** open with what changes for them, and a needed decision ends the message as one question with a recommendation.
- **Slow checks of any kind run on demand.**

## [0.21.29] — 2026-12-23

A skill stands alone. Affects `backend-overture` 0.18.32, `frontend-overture` 0.18.32,
`fullstack-overture` 0.18.32, `gamedev-overture` 0.20.28.

- **No skill refers to another skill**, except the `workflow-*` skills and `task-analyzer`, which route the work. An agent combines skills through `skills:`.
- **The per-part limits for integration and E2E tests live in `testing-principles`, "Test Selection".** Executors and planners load that skill.
- **Designers and planners carry the links between their skills**, in "Document Rules" and "Plan Rules".
- **`prd-creator`, `ux-designer` and `document-reviewer` cite only skills they load.**
- **`/create-skill` and `/refine-skill` keep a skill standalone.**

## [0.21.28] — 2026-12-23

Documents follow ISO 24495-1, and prompt rules follow EARS. Affects `backend-overture` 0.18.31,
`frontend-overture` 0.18.31, `fullstack-overture` 0.18.31, `gamedev-overture` 0.20.27.

- **`prose` names ISO 24495-1 (Plain language) as the document standard**, in any document language.
- **`prose` is one file of short rules.** The `P`, `T` and `R` codes, and the word lists are removed; the catalogue of AI-writing tells is one short section.
- **`authoring-rules.md` is written in short, direct instructions.** The rule names are the same. Prose cites another place only when the reader must open it.
- **Templates and `authoring-rules.md` agree with it**: slots that packed several statements into one sentence are split, a Key Decision may take several paragraphs, a list item may hold several sentences.
- **Gamedev: `market-analyst` and `sr-game-artist` load `prose`.**
- **`CLAUDE.md`: a prompt rule is abstract and in the EARS form, and a skill stands alone.**

## [0.21.27] — 2026-12-18

Gamedev documents live beside the mechanic's spec. Affects `backend-overture` 0.18.30,
`frontend-overture` 0.18.30, `fullstack-overture` 0.18.30, `gamedev-overture` 0.20.26.

- **Gamedev: a mechanic's Design Docs, work plans and UXRD sit in `docs/mechanics/{mechanic}/`**, beside its spec.
- **Shared files say "the feature folder"**; each plugin's Storage Locations says where it is. Other plugins keep `docs/features/{feature}/`.
- **The document guard covers `docs/mechanics/` and `docs/ui/`.**
- **A UXRD is one file per screen**, `uxrd-{screen}.md`. What all screens share is written once, in the design system's "All screens". Gamedev keeps game-wide screens in `docs/ui/`.
- **Gamedev: the analytics step, the Analytics plan stage and the analytics template are removed.** `data-scientist` stays for `/game-analyze`, which is unchanged.
- **Plugin docs describe the current gamedev flow.**
- **`CLAUDE.md`: prompt rules are short, plain sentences.**

## [0.21.26] — 2026-12-18

Gamedev spec location and a shorter product phase. Affects `backend-overture` 0.18.29,
`frontend-overture` 0.18.29, `fullstack-overture` 0.18.29, `gamedev-overture` 0.20.25.

- **Gamedev feature specs live at `docs/mechanics/{mechanic}/{mechanic}-spec.md`.** Every command, skill and agent that names the path uses it.
- **The gamedev product phase no longer runs `mechanics-developer`, `game-feel-developer` or `technical-artist`.** Their documents had no storage location; the agents stay for implementation and `/game-analyze`.

## [0.21.25] — 2026-12-18

Simpler document rules and fewer revision rounds. Affects `backend-overture` 0.18.28,
`frontend-overture` 0.18.28, `fullstack-overture` 0.18.28, `gamedev-overture` 0.20.24.

- **A clean approval is a normal review outcome.** `document-reviewer` Gate 0 checks only that required sections exist. An issue is `critical` when someone would build the wrong thing from the document; only `critical` gives `needs_revision`.
- **The reviewer checks meaning, not the author's counts.** `authoring-rules.md` addresses authors; its numeric limits are gone and the size limit is a rough target.
- **Each fact is written once.** "Cite, never retell" in `authoring-rules.md` is one short statement. The reviewer reports a copy only when it contradicts its source.
- **No code in a Design Doc except the diff of a changed contract.** A code location is named only when the design cannot be built without it.
- **Template, author and reviewer no longer disagree.** Removed: the reviewer's "design is approved" check, "verified — with how", the term-inconsistency row in `design-sync`. The Building-block Inventory rule reads the same in `code-system`, the Design Doc template and the reviewer. Gamedev templates no longer ask for content another document owns or that can only be guessed: the GDD loses Market Position and its UI, Technical and Analytics stubs and opens with a loop diagram; the Feature Spec loses Priority, event fields and Error Conditions, and User Stories are optional.
- **Diagram animation is optional and taste checks warn.** `check-mermaid.mjs` fails only on a block that does not render or an actor link menu. It runs after diagrams are written or changed.
- **A plan phase has no Contracts block.** A work item's covers names what it rests on, and the executor reads those sections.
- **Gamedev prompts are trimmed.** `gamedev-work-planner` drops per-stage owners, content lists and completion criteria; a stage the part does not touch is absent. `producer-agent`, `data-scientist`, `qa-agent`, `technical-artist`, `mechanics-developer`, `game-feel-developer`, `sr-game-artist`, `market-analyst` and `game-researcher` lose role-play, code templates and engine-specific tips, and each returns the JSON reply; `/implement` reads `findings.recommendation` at the Go/No-Go stop. Analysis templates lose rows no source can fill.
- **Gamedev: a feature spec is one per mechanic and lives on.** A feature that changes a mechanic edits its spec; the GDD lists mechanics and no longer describes them; a Design Doc and a work plan are not updated after the build; gamedev templates drop Update History.
- **Documents carry no Update History, version or status field.** History lives in git. Removed from `authoring-rules.md`, the PRD, UXRD, Design Doc, GDD and feature-spec templates, `prd-creator`, `ux-designer` and the "Accept as is" option of the Revision Loop.
- **A section with nothing to say is left out.** No "none" stubs; the reviewer requires only each document's core sections.
- **Root `CLAUDE.md` drops the directory tree, agent categories and command reference**, which the repository itself shows.

## [0.21.24] — 2026-12-14

Shorter prompts and a cheaper workflow. Affects `backend-overture` 0.18.27,
`frontend-overture` 0.18.27, `fullstack-overture` 0.18.27, `gamedev-overture`
0.20.23.

### Changed

- **One review and one fix round per document.** `approved_with_conditions` gets one owner pass on sonnet with no re-review; `needs_revision` gets one owner pass and one re-review scoped to the changes; `deferred` findings never start a fix round.
- **design-sync runs only when another Design Doc of the feature shares a contract with the part.** A single-part feature skips it.
- **Fact gathering is conditional.** `codebase-analyzer` and `ui-analyzer` run at large scale or for a part spanning several packages (`ui-analyzer` also when project-context lists an external design source); otherwise the designer investigates the code itself. `expert-analyst` runs only at large scale.
- **Post-implementation verification runs `code-reviewer` alone by default.** It reports acceptance criteria, contracts, drift (with `architectural:` drift for candidate patterns) and code-system conformance. `security-reviewer` runs only when the change touches authentication, permissions, external input, secrets, crypto or queries built from input; `test-auditor` only at large scale or on request. `code-verifier` checks documents against existing code only (`/reverse-engineer`, `/update-doc`, `/front-reverse-design`).
- **`/review` and `/front-review` gate their fixes with a `phase`-scope quality run** on the changed files.
- **`/update-doc` runs `code-verifier` only when the changed Design Doc text names code**, design-sync only when a changed contract is shared, and wording fixes on sonnet.
- **Agents return only what the orchestrator acts on**: status, paths, findings with locations. Prose summaries, next-steps lists, echoed inputs and unread scores are gone.
- **Prompts, skills and commands are about a third shorter.** History wording is removed, each rule lives in one skill and is cited elsewhere, and commands reference the workflow skills instead of restating them.

## [0.21.20] — 2026-11-27

The work plan says what must be done; the executor owns the how; the PRD, UXRD
and Design Doc drop detail that has no reader downstream. Affects
`backend-overture` 0.18.23, `frontend-overture` 0.18.23, `fullstack-overture`
0.18.23, `gamedev-overture` 0.20.19.

### Changed

- **A plan decomposes the work; it carries no technical detail.** `work-planner` and `gamedev-work-planner` build the phases from the PRD and the Design Doc and no longer read the codebase. A work item is one outcome the phase must leave true — a behaviour, capability or state — stated in the documents' terms and citing the AC or Design Doc section it covers; it names no file, function, signature or implementation step. A phase is one committable outcome that a single executor run finishes, and Work Items is the only section every phase has. Proof Obligations map each AC to its proof level (unit / integration / e2e) and, where a test skeleton exists, its path — no test titles.
- **The executor finds the code.** `task-executor` and `task-executor-frontend` locate the code, decide the implementation, spawn `code-explorer` when the search is wide, and record a `Files changed:` list under the phase's Investigation Notes. `out_of_scope_file` now means the phase needs a change to another part's code, or to an exported signature, shared type, schema or route that code outside this part consumes and the Design Doc (at `design: none`, the PRD) does not state.
- **`document-reviewer` checks a plan against the documents only.** Gate 0 requires Work Items in every phase; the definitions in `authoring-rules.md` and the note in `technical-design` no longer assign the list of files to the plan.
- **PRD, UXRD and Design Doc are trimmed to what someone other than the implementer depends on.** The reference project's documents ran over their size targets, and much of the length either had no downstream consumer or pinned internal detail that changes during implementation. The templates lose the slots for that detail; authors and `document-reviewer` follow.
- **PRD.** A functional requirement's body is one sentence and its observable rules live in its ACs. Non-Functional Requirements list only thresholds no AC states, and "none beyond project defaults" is valid at any depth. Success Criteria is present only when the feature has a measurable outcome, and `document-reviewer` checks it only when the section is present; Constraints and Risks is "when applicable" at either depth. Terms holds only words the feature coins or uses in a special sense; there is one use case per user goal. `prd-creator` states each instruction once: its "When PRD is Needed" and "Best Practices" sections are collapsed to what the template and `documentation-criteria` do not already say.
- **UXRD.** Text under a screen states placement, behaviour and states — variants, tokens, sizes and durations stay in the design system. Text under a flow diagram says only what the diagram cannot show; Alternative Flows holds path branches and is present only when one exists. Under Accessibility, the focus item covers only the focus moves no component spec decides; Announcements and Reduced motion are unchanged. The Component Inventory lists only this UXRD's own screens' components.
- **Design Doc.** Prose names what crosses the part's boundary and the decisions; an existing internal name appears on a diagram, in the text under it, or in the Building-block Inventory, and a Key Decision states the decision and its reason, not the mechanism. The Inventory has rows only for blocks that cite a code-system pattern or are `new`, and the reuse search is recorded in its `new` rows only, where `code-reviewer`'s reuse check now reads it. A part that consumes another part's contract links to it and lists only what it offers itself — a UI part's contracts no longer list the calls it makes to another part; Constraints holds only what was agreed for this part; Security Considerations may be one line when the part adds no entry point. Key Decisions own "why this technology"; an ADR restates its Key Decision. Files to change or remove, test-file lists and browser-check tables are the executor's.
- **`design-sync` compares contracts, terms and dependencies**, not component names, across Design Docs.
- **The design system's Spacing & density foundation names the minimum touch target.** The 44×44 px rule left `ux-designer` with its "Best Practices" list; the size is now a foundation the project decides.

### Removed

- **The Design Doc's Test Strategy use-case list**, and the reviewer's Gate 0 check for it.
- **`document-reviewer`'s full-depth-only PRD Gate 0 items** (NFR target values, non-empty Constraints and Risks), so `depth` no longer affects the PRD's Gate 0; its "Additional checks" block and the `feasibility` issue category. The PRD `Depth` header stays.
- **The UXRD's "Target level" accessibility line** (the PRD's NFR owns the WCAG level) and the Notes column of Content and Microcopy.
- **Generic lists**: "Best Practices" and "When UXRD is Needed" in `ux-designer`, the "Include…" list in `/uxdoc`, and "Existing interface", "Responsibilities" and "Design Principles" in `technical-design`.
- **`Target Files` and `Investigation Targets` plan sections**, and with them the `target_files_missing` and `investigation_target_not_found` escalations.
- **`details.allowed_list`** from the `out_of_scope_file` escalation.
- **`code_paths`** from the `/update-doc` `code-verifier` call.
- **The file count in the phase size.**

## [0.21.19] — 2026-11-20

The plan phase becomes the unit of execution, and test runs follow it; prompts
and templates are trimmed to what agents act on and readers use. Affects
`backend-overture` 0.18.22, `frontend-overture` 0.18.22, `fullstack-overture`
0.18.22, `gamedev-overture` 0.20.18, `strategy-overture` 0.20.6.

### Changed

- **Documents fix what others depend on.** In the reference project about 60–70% of PRD and Design Doc revisions changed internal names, mechanisms or a fact repeated across sections. `authoring-rules.md` now states three rules once: say why before what; a section with a diagram leads with it and the text adds only what the picture cannot show; a document fixes observable behaviour, what crosses a boundary and costly-to-reverse decisions, and leaves internals to the implementer. Authors, `document-reviewer`, the executors, `code-verifier` and `code-reviewer` follow it: the reviewer does not ask for detail below that line, the executor escalates a missing or contradictory contract and decides the rest by the project's patterns, and the verifiers do not report what the document leaves open.
- **The plan cites the design; it does not copy it.** A phase's `#### Contracts` holds pointer lines to the Design Doc sections whose values must be reproduced exactly, to a binding ADR section, and — for a UI phase — to UXRD items and design-system specs. The executor reads the cited section and checks against it at its Exit Gate. Reference Contract Values, ADR Bindings, Connection Map, Verification Strategy, Risks, Scope Boundary, Completion Condition and the plan's Update History are gone; `plan: N of M`, `depends-on`, the QA phase and Operational Verification are written only when they apply. The simplified plan is the same template without the design-dependent parts.
- **Design Doc, ADR, PRD and UXRD templates lose what nothing read.** The Fact Disposition appendix, duplicate Part fields and stale header fields are removed; ADR rationale and options are one section; Should Have, Could Have and Undetermined Items appear only with content. Diagrams and the C1–C4 levels are unchanged.
- **Replies carry what the caller acts on.** Unused response fields are dropped from executors, quality-fixers, reviewers and authors; analyzers report the facts a design must account for instead of an inventory; `document-reviewer` reports only `critical` and `important` findings; `test-auditor` reports only tests to merge, drop or move. Agents that cannot write files return findings, which the orchestrator forwards as returned; the fix cycle forwards only the finding types that are fixes.
- **`code-navigation` makes LSP reachable.** LSP is a deferred tool, and agents that never loaded it fell back to text search. The skill now opens with loading it and says what to do when it is unavailable or returns only the declaration.
- **The quality check sequence lives in the quality-fixers.** It was in `ai-development-guide` and `frontend-ai-guide`, which executors preload, so executors ran lint, format and build themselves.
- **Executor file scope.** An edit outside Target Files is made when the file sits in a directory that holds a Target File (or is its test file) and no exported signature, schema, route or shared type changes; it goes into `filesModified` and the phase's Investigation Notes so the gate and the verifiers see it. Anything else is `out_of_scope_file`.
- **Fewer repeat runs.** A verifier is re-run only on non-mechanical fix locations. A revision gets a draft check only when it alters a requirement, a decision or a contract; the approval stop states the draft-check verdict.
- **Plan resolution and routing.** A plan is found by its unticked work items; the `status` field is gone. A part's "Cut along" selects the backend or frontend executor pair. `/build` and `/front-build` started on their own ask plan approval and commit strategy in one question.
- **The medium gamedev flow stops for GDD approval**, as its other modes already did.

- **The plan phase is the unit of execution.** A plan phase was split into task files before anything ran, so the same work was described twice and every task paid for its own executor run and gate. The work plan now carries the detail: `work-planner` and `gamedev-work-planner` write each phase with its target files, investigation targets, contracts, work items and proof obligations, sized to what one executor run finishes and one commit holds. `task-executor` and `task-executor-frontend` take a plan path and a phase number, implement the whole phase and tick its work items in the plan. Execution starts right after the plan's batch approval. In gamedev the six game phases are stages, each holding one or more plan phases.
- **Unit tests of what changed at a phase end; one full run per feature.** A full suite at every commit and phase end re-ran the same tests many times over one feature. The executor works test-first (TDD) and runs only the unit tests of the units it touches, plus one typecheck of the touched package; it writes the phase's integration and e2e test files without running them. `quality-fixer` and `quality-fixer-frontend` take a `scope` from the orchestrator: `phase` (every plan phase end — static checks plus the unit test files of the changed files, from the executor's `filesModified` and `testsAdded`) and `feature` (once, after the last part's post-implementation verification and before its Final Cleanup — the whole unit suite, integration, e2e, coverage). The verification fix cycle uses `phase` scope with the files the fix changed. `/build` and `/front-build` on a part that is not the last end without the feature run and say so in the completion report. `workflow-execution` holds the cadence ("The Feature Run").
- **Commit strategies are `per-phase` (default), `per-feature` and `manual`.** A commit falls between phases; under `per-feature` the single commit follows the feature run.

### Removed

- **`task-decomposer`, task files and the task template.** The plan's phases carry the work items, so there is no decomposition step, no task directory beside the plan, and no `per-task` commit strategy. Research deliverables live in `docs/features/{feature}/{part}/analysis/`.
- **The "6+ files changed in a single task" auto-stop trigger.** A file outside the phase's Target Files is already covered by the file-scope rule and the `out_of_scope_file` escalation.
- **Instructions no agent acted on.** TodoWrite registration, manual skill-file loading, date retrieval, unused MCP sections, `code-explorer` fan-out and checklists that restated an agent's own steps; preloaded skills an agent's body never used.

## [0.21.3] — 2026-10-28

Parts become a product decision and a PRD is written at every scale, with a
full consistency pass over the workflow skills, agents, and commands. Affects
`backend-overture` 0.18.6, `frontend-overture` 0.18.6, `fullstack-overture`
0.18.6, `gamedev-overture` 0.20.2.

### Changed

- **A PRD at every scale, and parts decided in it before any design.** The by-feature layout already had parts (`design-{part}.md`, `{part}/`), but nothing decided them: the split happened implicitly when a designer picked a filename, and the contract between the halves was then invented inside one of them. Medium-scale work also had no document saying *what* was agreed — the requirement analysis lived in conversation.

  Both are fixed by the same move: `prd-creator` now writes a PRD for every change, at a **depth** set by scale — `full` at large, `lite` at medium and small (Overview, Functional Requirements with MoSCoW and acceptance criteria, Non-Functional Requirements only where the feature sets one, Delivery Parts, Success Criteria, Undetermined Items). The PRD's new **Delivery Parts** section is the parts list: `requirement-analyzer` proposes `parts[]`, `prd-creator` refines it, the user confirms it at PRD approval, and every later handoff carries `{name, covers, cutAlong, dependsOn}` per part. `cutAlong` is what routes a part to `technical-designer-frontend` and `ui-analyzer` or to the backend pair.

  A part is a slice of *what* is built, cut along a real seam — a layer (`api`, `web`), a domain (`billing`, `notifications`), a release unit (`migration`, `core`) — never a schedule step: foundation / core / integration are work-plan phases, and the PRD's "no phases" rule now says exactly that. Every Must Have requirement belongs to exactly one part, `dependsOn` is acyclic, and one part is the common case. `document-reviewer` checks coverage, dependencies, and names on the PRD, and part scope on each Design Doc.

  The phases loop over the list. `workflow-technical` designs **every part before any is planned**, in dependency order, one Design Doc approval stop per part, with `design-sync` checking the `dependsOn` designs first; a downstream design consumes an upstream contract as written and sends an insufficiency back through the upstream revision loop rather than redefining it. `workflow-execution` then plans and builds **one part at a time**: one plan, one batch approval, one build, one Final Cleanup per part, commit strategy asked once; `acceptance-test-generator` runs per part and names its files `[feature]-[part].*`. Small scale produces a lite PRD and a simplified plan with `design: none` whose traceability points at the PRD. A change to the parts list is a PRD change; a part whose plan is `completed` is frozen; the orchestrator never adds, merges, or renames a part. `/implement`, `/design`, `/front-design`, `/create-plan`, `/front-plan`, `/build` and `/front-build` carry the loop. On the gamedev path the **feature spec** written by `mid-game-designer` plays the PRD's role: it is written at every scale at the same two depths, carries the Delivery Parts section, and gets its own approval stop; the GDD stays at project level and does not carry parts.

- **Consistency audit of the workflow skills, agents, and commands.** A fresh-context review of 28 files against each other found 49 contradictions, gaps, and drifts; all are resolved in this release. The ones that changed behavior:

  - `requirement-analyzer` now actually produces what every phase gate reads: `scaleRationale.decidingAxis` from the five-axis `task-analyzer` assessment (the agent previously said "file count as highest priority criterion" while the skills said file count never decides), a top-level `status`, `summary` and `nextSteps`, and `adrSignals[]` in place of a pre-design `adr.required` verdict — an ADR is never decided before the design exists.
  - `document-reviewer`'s Gate 0 now names the template headings it checks, so a template-compliant document passes by construction; the PRD template gained Should Have / Could Have / Won't Have, user journey and scope boundary diagram placeholders; the plan template gained its two diagrams; the design template gained the sections both designers already required (Applicable Standards, Integration Point Map, Code Inspection Evidence subsections, Data Representation Decision, Field Propagation Map, and a frontend block). The reviewer also covers `UXRD` and `WorkPlan` doc types, checks plan frontmatter, returns a top-level `status` and `revision_agent` in every mode, and uses one severity vocabulary.
  - `design-sync` lost its legacy markdown output block, spells `revision_agent` like everyone else, and is called only for what it does — explicit conflicts between Design Docs; PRD and UXRD traceability is `document-reviewer`'s check.
  - Plan `status` flips are now owned: `work-planner` in `update` mode activates a plan after batch approval and completes it in Final Cleanup, instead of an orchestrator that is forbidden to edit documents. `work-planner` no longer deletes plans; `hooks/document-guard.mjs` no longer lets executors edit Design Docs, which have no progress section.
  - `/design` and `/front-design` run the full per-part sequence they claimed to follow (fact gathering, design-sync, ADR stop, skeletons) and load `workflow-product`, so they can pass the technical entry gate at large scale; `/front-plan` reviews its plan; `/create-plan` looks for existing skeletons before offering to generate them; `/build` and `/front-build` ask the commit strategy once per feature and report the next part. `workflow-technical`'s entry gate accepts the gamedev path's GDD and feature spec in place of a PRD, and `workflow-gamedev` confirms the parts split at its Feature Spec approval stop.
  - `/implement` reads `scopeDependencies` in the shape `requirement-analyzer` emits (`impact: {if_yes, if_no}` with a top-level `confidence`), not the numeric-confidence shape it had invented.

### Added

- **The ownership hook now guards `Agent`/`Task` calls too.** `hooks/document-guard.mjs` denies a document owner spawning a *different* document owner. The Write/Edit guard only sees who is knocking right now, so an owner blocked from a file it does not own could spawn that file's owner and have it write on the caller's behalf — the write then passes as a legitimate owner match. A cross-owner handoff goes back to the orchestrator, which delegates explicitly. Self-spawn and spawning a non-owning helper (`code-explorer`) pass; the main conversation is untouched.

- **Reviewers are cold readers, and a second `needs_revision` is the user's call.** `workflow-orchestration` now states what a reviewer call carries — the artifact's path, its `doc_type`/`mode`, and on a re-review the prior `issues` verbatim — and what it never carries: the author's summary, another reviewer's findings, the orchestrator's opinion, or a `SendMessage` resume. A reviewer told what changed and why reviews the explanation instead of the document. The revision loop is also defined once there: a second `needs_revision` on the same artifact stops the loop and goes to the user as *revise again / accept with the rationale recorded in the document / abort*; the orchestrator never accepts a finding on its own authority. `workflow-product`, `workflow-technical` and `workflow-execution` point at the shared rule instead of each carrying a "maximum 2 iterations" of their own.

- **Every document author can delegate codebase research.** `prd-creator`, `ux-designer` and `requirement-analyzer` searched the code with Grep by hand while the designers and the planner already delegated to `code-explorer`; the agent that decides *scale* was tracing callers by text match. All three now carry a "Delegating a Wide Search" block with the questions they ask and what each answer feeds, and `resolvedBy` flows into the PRD's Confidence Gating (LSP-resolved → Verified, text match → Inferred). The designers, the planner and `prd-creator` also gain a **self-serve before escalating** rule: one `code-explorer` query and one broader retry before an unknown becomes an open question — a fact discoverable in the code is answered, not deferred.

- **Nesting is named and bounded.** `workflow-orchestration` records how plugin agents are addressed (`<plugin>:<agent>`, with the bare name as the examples' shorthand and "not found" as a reason to retry namespaced, never a result) and that the chain orchestrator → owner → `code-explorer` → fan-out children sits exactly at the platform's default depth limit. `code-explorer` now treats a withheld `Agent` tool as a mode switch — it searches its directions serially and records `fanout: serial` — instead of failing at the limit. Every spawn example in `agents/` carries the namespaced alternative.

## [0.21.2] — 2026-07-26

Backport of patterns from the upstream `ai-coding-project-boilerplate` framework,
plus removal of the sequential-thinking MCP. Affects `backend-overture` 0.18.5,
`frontend-overture` 0.18.5, `fullstack-overture` 0.18.5, `gamedev-overture`
0.20.1, `strategy-overture` 0.20.2.

### Changed

- **Explicit gates between phases.** Each phase now opens with an Entry Gate and closes with an Exit Gate, both `[BLOCKING]`, matching the `Exit Gate [BLOCKING]` convention already used by `task-executor`. Every handoff is checked from both sides: the producing phase confirms it produced the payload, the consuming phase confirms it arrived. Checking once from one side is how a missing artifact gets noticed three steps later, by which point it is already encoded in a design or in committed code.

  Each exit gate carries a **handoff payload table** listing concrete paths rather than a summary — a PRD path or an explicit "not required at this scale", never silence. A gate failure stops the flow and names the unmet item and the phase that produces it; substituting a plausible assumption for a missing input is explicitly not allowed. Gates are distinct from stop points: a stop point asks the user to decide, a gate checks that work is complete, and a phase can pass every stop point while still failing its exit gate.

- **The ADR now follows the Design Doc, and is rare.** Which decisions are genuinely architecture-binding is only visible once the design exists; writing the ADR first meant committing before understanding. The design now surfaces the decision and the ADR extracts it, so it outlives the feature that produced it.

  The trigger conditions were also replaced. The old list — nested contracts three levels deep, a function used in three places, three states, five async calls, any library introduction — fired on almost every change, and a decision log written for every change stops being read. An ADR now requires all three of: costly to reverse, binding beyond this feature, and taken against real alternatives. Fail any one and the reasoning belongs in the Design Doc, whose Minimal Surface Alternatives section already records what was compared and why.

- **Planning moved from the technical phase to execution.** `workflow-technical` now ends at Design Doc approval; `workflow-execution` owns work plan creation, plan review, commit-strategy selection, batch approval, and task decomposition before entering the loop. A plan is a schedule for doing the work rather than a statement of what the work is, and batch approval — the authority boundary — gates the plan, so both belong with execution. This also moves the one remaining domain difference (the planner agent) out of the technical phase, leaving it identical for every domain. Decomposition runs after batch approval: it produces working state rather than a document under review, and re-decomposing is cheap where re-approving is not.

- **Workflow split into phases, and gamedev brought back onto the shared technical phase.** `workflow-orchestration` now holds only the mechanics every phase needs — agent invocation, response contracts, delegation boundary, conflict precedence, file ownership, TodoWrite. The flows moved into `workflow-product` (requirements → PRD → UXRD) and `workflow-technical` (fact gathering → Design Doc → conditional ADR → test skeletons), with `workflow-execution` continuing to own the autonomous loop.

  Comparing gamedev against the shared guide showed its technical half had not diverged by design — it had fallen behind. It lacked `codebase-analyzer` and therefore had no `focusAreas` to fill the Fact Disposition Table it already contained, and it was missing the ADR review stop, the expert-analyst step, the work plan review, `code-verifier` in post-implementation verification, the 2-cycle fix cap, and Final Cleanup. Only three of seventeen sections matched the shared guide verbatim, and four more matched at 88-91%, which is drift rather than specialization. The one genuine difference was the planner agent.

  `workflow-technical` is therefore parameterized by planner (`work-planner` or `gamedev-work-planner`) and used unchanged by both, and `workflow-gamedev` keeps only what is actually game-specific: scenario detection, development modes, the game agent roster, and the design disciplines preceding technical design. It shrank from 651 to 135 lines and now loads the shared mechanics it previously duplicated.

- **Workflow skills renamed to one scheme.** `subagents-orchestration-guide` → `workflow-orchestration`, `subagents-gamedev-orchestration` → `workflow-gamedev`, and the new execution skill → `workflow-execution`. The old names disagreed on word order and on whether to carry a `-guide` suffix; the new ones share a prefix and follow the repository's existing base/variant convention (`typescript-rules` / `typescript-rules-backend`).

- **Autonomous execution extracted into a new `workflow-execution` skill.** `workflow-orchestration` had grown to 616 lines covering two different concerns: which subagent runs when (coordination, up to the batch-approval gate) and how the loop behaves once no one is asked for permission (execution). The second half now lives in `workflow-execution` — entry conditions, commit strategies, the per-task cycle, post-implementation verification, final cleanup, auto-stop triggers, and the error-fixing protocol — leaving the guide at 418 lines. This also corrects a structural defect: commit strategy, the task cycle, and post-implementation verification were nested under "Metacognitive TodoWrite Integration", which has nothing to do with any of them. `gamedev`'s orchestration override carried a duplicate of the same content and now points at the shared skill too.

- **Documents are now grouped by feature instead of by document type.** Everything a feature produces lives under one directory, so the whole record of a change is readable in one place. ADRs stay global — a decision usually outlives and spans features.

  ```
  docs/
  ├── adr/ADR-0007-token-storage.md
  └── features/{feature}/
      ├── prd.md
      ├── uxrd.md
      ├── design-{part}.md
      └── {part}/
          ├── {plan-name}.md
          └── {plan-name}/
              ├── _overview.md
              ├── task-01.md
              └── analysis/
  ```

  A **part** is one independently designable slice of a feature, always present even when there is only one, so every agent resolves paths with a single glob. One design per part: when a change needs materially different designs, those are separate parts rather than two documents in one. PRD and UXRD stay at feature level; the split into parts is recorded in the PRD's Delivery Parts section (see the parts entry above).

  A part may hold several plans (a first pass and a hardening pass, say). Each plan file pairs with a directory of the same name holding its decomposition, so two plans never contend for one task directory.

- **Work plans now carry frontmatter** (`feature`, `part`, `design`, `plan: N of M`, `status`, `depends-on`) as the single source of truth for plan sequencing — how many plans a part expects, which one runs now, and in what order. There is no separate index file to drift out of sync with the directory. Ambiguous states (two active plans, a file count disagreeing with `M`, a dangling `depends-on`) are escalated rather than guessed, since each silently produces work against the wrong plan.

- **Layer routing no longer reads a filename.** Design docs were `*-backend-design.md` / `*-frontend-design.md`; they are now the layer-neutral `design-{part}.md`. `/build`, `/front-build`, and `/update-doc` determine the layer from the design's content and the part name, and require a positive same-layer signal before proceeding rather than inferring from the absence of the other layer's markers.

- **`validate-plugins.mjs` gained a feature-layout check** covering part/design pairing, plan frontmatter, `N of M` agreement with the file count, and `depends-on` and `design` resolution. It skips in repositories with no `docs/features/` — this marketplace has none, but consuming projects can run the same script.

### Removed

- `sequential-thinking` MCP server from all plugins: dropped from every `.mcp.json`, from plugin descriptions, and from the agent prompts that referenced it (`task-executor`, `task-executor-frontend`, `ux-designer`, and the four strategy agents). `strategy/.mcp.json` is removed entirely, having held no other server.
- **`/create-skill` and `/refine-skill` no longer ship in the plugins.** Skill authoring is meta-work on this marketplace, not a capability a consuming project needs, and it is already covered by the separate `plugin-dev` plugin. Both commands moved to this repository's `.claude/commands/`. `/sync-skills` is unaffected and still ships. If you relied on these commands from an Overture plugin, install `plugin-dev` or copy them into your own project's `.claude/commands/`.
- **`codebase-scanner` merged into `code-explorer`.** Both were read-only searchers running the same underlying operation — *does anything reference this?* — one asked for a named target, the other repeatedly across everything it enumerated. `code-explorer` now infers which it was asked for: a query naming a target is directed, a query asking what exists is a sweep. There is no mode parameter, because the question already says.

  The sweep keeps all seven categories and gains what the scanner lacked: verdicts rest on resolved references rather than name matches, and each names what was ruled out (alias imports, re-export barrels, reflection, framework auto-registration, cross-package consumption) versus what could not be (dynamic `import()`, which resolves neither way and is therefore recorded as unknown rather than as absence). Only `high` confidence is a removal recommendation; `medium` and `low` are questions for a human, and `cleanup-executor` now states that explicitly.

  Model is `sonnet` for the merged agent: the sweep's heuristic categories need the judgment, and directed lookups pay for it. `/audit` now invokes `code-explorer` as a sweep.

- **`ui-spec-designer` agent removed** from `frontend-overture`, `fullstack-overture`, and `gamedev-overture`. It was invoked by no command and no orchestration flow, wrote to a document type (`docs/ui-spec/`) with no template in this repository, and was absent from the agent documentation. Its role is covered by `ux-designer` (authors the UXRD) plus the new `ui-analyzer` (gathers the UI facts). References to "UI Spec" in the build layer-detection markers and `task-executor-frontend` are normalized to UXRD.
- **`skills/skills-index.yaml` deleted.** It was an orphan — registered in no `plugin.json`, symlinked into no plugin, and therefore never delivered to any consumer, while having drifted to a different schema than the copy that does ship. Its four missing entries (`expert-analysis-guide`, `security-checks`, `skill-optimization`, `type-safety-standards`) were merged into the shipped index at `skills/task-analyzer/references/skills-index.yaml`, which now matches the skills on disk exactly. `setup-context` pointed at the dead file and now points at the project-local path `/sync-skills` generates.

### Fixed

- **`codebase-scanner` determined "unused" by grepping for a name.** Its Unused Exports, Orphan Files, and Dead Routes categories, and its import-graph step, all matched text — which misses `import { X as Y }` and every use through the alias, so a live export is reported dead. This agent feeds `cleanup-executor`, making a false positive a deletion rather than a wrong number. The categories now resolve references, delegating repository-wide sweeps to `code-explorer`, and a text-resolved finding is marked low confidence and named a candidate.

  The agent had also become self-contradictory: it received the `code-navigation` skill and a delegation block while its own method section still said to use Grep. Fixed rather than layered.

- `typescript-testing`: removed citations of ADR-0002, which does not exist in this repository
- `typescript-testing`: migrated MSW v1 syntax (`rest` / `res(ctx.json)`) to v2 (`http` / `HttpResponse.json`); the v1 API was removed upstream, so agents following the skill generated code against a deleted API
- `typescript-testing`: replaced `fireEvent` with `userEvent` and `findBy*` async queries
- `typescript-testing`, `typescript-testing-backend`: coverage thresholds were stated as mandates (70%/80%/60%), which is wrong for projects whose CI differs and contradicted the coverage-as-signal principle stated in the same files
- `update-doc`: frontend Design Docs and ADRs were always routed to `technical-designer`; now layer-detected and routed to `technical-designer-frontend`
- `build`, `front-build`: work-plan auto-resolution had no layer check, so a frontend build could silently consume a backend plan
- `skills/rule-editing-guide` was registered in no `plugin.json` despite being referenced by `create-skill` and `refine-skill`, so it could never load
- `backend/skills/typescript-rules-backend`, `backend/skills/typescript-testing-backend`, and `create-plan.md` in three plugins were file copies rather than symlinks, silently blocking propagation of shared-file edits

### Added

- **Document ownership is now enforced by a hook, not only documented.** `hooks/document-guard.mjs` runs on every `Write`/`Edit`/`MultiEdit` and reads `agent_type` from the PreToolUse input, so the File Ownership table becomes a gate rather than guidance. A Design Doc rewritten by an executor mid-task is, after the fact, indistinguishable from one the designer wrote.

  Access has two levels rather than one, because a single owner-only rule would break the flow: `task-executor` legitimately updates progress checkboxes in the work plan and Design Doc it does not own. Owners may `Write` and `Edit`; progress updaters may `Edit` only. The distinction is load-bearing — a `Write` replaces the file, which is authorship, while an `Edit` is the surgical change a checkbox needs.

  A call with no `agent_type` — the main conversation — is answered with `ask`, not `deny`. The orchestrator is not supposed to write documents directly, but a person editing their own repository is not a policy violation; `ask` makes the rule visible without blocking manual work. The guard fails open on unparseable input: one that can wedge a session is worse than none.

  **Name matching is the guard's single point of failure**, so it is deliberately forgiving in one direction. Transcript evidence shows a plugin agent (`claude-code-guide`) reported by bare name with no plugin prefix, while the documentation allows a plugin-scoped `my-plugin:agent` form — the guard compares on the bare, lowercased name and accepts both. More importantly, an `agent_type` the table has never heard of returns `ask` rather than `deny`: an unrecognised name is far more likely a labelling shape the table does not list than an actual violation, and denying there would block the legitimate owner. A name that *is* in the table but owns a different document is denied confidently. The observed value is quoted in the reason, so a mismatch is diagnosable rather than mysterious.

  Two behaviours needed for this are undocumented — whether explicitly listing components in `plugin.json` disables hook auto-discovery, and how `${CLAUDE_PLUGIN_ROOT}` resolves when `hooks/` is a symlink. Rather than rely on inference, the manifests declare `"hooks": "./hooks/hooks.json"` explicitly and the command uses exec form (`node` plus `args`), which invokes no shell. **Hooks load at session start, so the guard is inactive until Claude Code is restarted.**

- **Every agent now returns a JSON response, and every agent has a blocking self-check.** An audit of all 42 agents against the conventions CLAUDE.md states found both rules widely unmet.

  The JSON rule was itself wrong for document-producing agents, and they had quietly opted out: `prd-creator`, `technical-designer`, `work-planner` and others wrote a file and returned nothing structured at all. That breaks the orchestrator in two places — its revision loops key on `status`, its handoffs key on a document path. CLAUDE.md now defines two response shapes rather than one, both mandatory: findings-returning agents carry `findings`, document-producing agents carry `documents[].path`. The document goes to disk; the response carries its path, never its contents.

  Self-Validation `[BLOCKING]` went from 13 agents to all 29 shared ones (`task-executor` and `task-executor-frontend` satisfy it through their Exit Gate). Each checklist is written against that agent's own output contract — a copied generic list asserts nothing. They encode the failure specific to each role: a scanner calling an export dead without considering reflection or cross-package use, a cleanup agent removing on balance of probability, a test generator emitting skeletons that pass on day one, a design-sync reporting "no conflicts" over documents it never compared.

- **Corrected: subagents can spawn subagents.** `workflow-orchestration` stated "Subagents cannot directly call other subagents", which is wrong. Claude Code supports nesting up to three layers below the main conversation by default, configurable via `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`. A second fact had gone unnoticed: agents here declare only `disallowedTools:`, so they **inherit** `Agent` unless it is explicitly denied — every agent already had the capability, unaudited.

  The orchestration skill now states only what is orchestration: that nesting exists, that which agents use it is declared per agent, and that siblings still cannot coordinate — a result reaches a peer only by returning to whoever spawned them, so sequencing stays the orchestrator's regardless. Who spawns what lives in each agent's own definition.

- **`code-explorer` fans out.** It may spawn copies of itself to search 2-4 disjoint directions in parallel, at `medium` or `thorough` breadth. Children run `focused` with `fanout: false`, so the platform depth cap is never what ends a search — by the time a cap fires, invocations have already gone into a decomposition nobody chose. Results merge by de-duplicating on `path` + `line` before summing counts, since summing raw child counts double-counts shared hits and yields a usage count larger than the number of usages. Runs on `haiku`.

- **Targeted delegation instructions** in `code-verifier`, `technical-designer(-frontend)`, `work-planner`, and `gamedev-work-planner`, tied to what each actually produces: existence and absence claims for the verifier (an absence claim needs the widest sweep, since one missed usage falsifies it), and Target Files per task for the planners — a path missing there blocks the executor mid-task under its File Scope Constraint. The other 14 code-touching agents carry the generic form.

  For the designers the search is about **fit before impact**. A design is a proposal for how new work joins existing work; written without looking it describes a system that does not exist — correct in isolation, wrong at every seam. The required Existing Code Investigation step now leads with integration questions (where comparable functionality lives and how it is wired in, what must know about a new unit for it to run, what conventions the layer follows, whether an abstraction exists to extend) before the impact questions. "No existing abstraction fits" is treated as a claim whose evidence is the sweep's `coverage.searched`; without it a second way of doing the same thing enters the codebase by default rather than by decision.

  This replaced rather than supplemented the step's previous Glob-then-Grep instructions, which would otherwise have contradicted the new guidance in the same agent.

- **Every code-touching agent now navigates LSP-first.** All 18 agents that read or write code load `code-navigation` — the 6 that previously carried ad-hoc LSP bullet lists plus 12 that had no guidance at all (`technical-designer`, `code-verifier`, `verifier`, `quality-fixer`, `codebase-analyzer`, `ui-analyzer`, and the rest).

  Subagents cannot invoke subagents, so an agent cannot call `code-explorer` itself. Where an agent needs a sweep wider than its own scope, the orchestration guide documents the framework-native alternative: the orchestrator pre-runs `code-explorer` and passes its JSON in as an `exploration` input — the JSON rather than a summary, since rewriting it drops the `resolvedBy` and `confidence` fields and a receiving agent that cannot tell an LSP-resolved reference from a grep match treats both as facts.

- **`code-explorer` agent**: a read-only search agent that answers where code is and what touches it. Modelled on a broad fan-out explorer: it takes a `breadth` parameter (`focused` / `medium` / `thorough`) and returns locations, counts, and minimum excerpts rather than file contents — loading the searched files into the caller's context is the cost the delegation exists to avoid.

  It applies `code-navigation`: anchor with text search, then resolve with LSP. Its output separates `lsp` from `text` resolution in the counts, because seven resolved references and seven grep matches are different claims. Every text-resolved hit on a symbol question must carry a recorded reason why LSP could not resolve it, and `coverage.notSearched` is required at anything below `thorough` breadth — an unsearched area reported as "nothing found" is a false negative.

  Registered as a proactive delegation target: the orchestration guide now routes *where is X*, *what uses X*, and any change whose blast radius is not established to it. A boundary table separates it from `codebase-analyzer` (pre-design facts), `scope-discoverer` (unit boundaries), and `codebase-scanner` (dead code).

- **`code-navigation` skill**: chooses between semantic and textual lookup. Text search reaches a first anchor — every LSP operation needs a `file:line:character` position, so a lookup starting from a bare name has to get one — and LSP does everything after it. Falling back to text search on a symbol question requires a reason that can be named and recorded; "grep is faster" is explicitly not one. Grep matching a class name returns comments, log strings, and same-named symbols from other modules while missing every use through an import alias, which is why it is wrong for rename-impact and call-site questions specifically.

  This also removes duplication: six agents (`task-executor`, `code-reviewer`, `investigator`, `scope-discoverer`, `security-reviewer`, `solver`) each carried their own "LSP MCP (if available)" bullet list with no shared source. Each now references the skill and keeps only its agent-specific instruction — where the finding goes in that agent's output contract.

- **Post-implementation verification**: `code-verifier` and `security-reviewer` now run in parallel after all tasks complete, with unified `requiredFixes[]` normalization and a 2-cycle fix cap. Quality was previously checked per-task only, so Design Doc drift and whole-changeset security posture were never verified.
- **Consumed Task Set and Final Cleanup**: runs are scoped to the task files they own and delete them after commit; `docs/plans/tasks/` previously accumulated stale files
- **`task-executor` hardening**: File Scope Constraint, Fix Mode, Core Mechanism Preservation Check, Adjacent Case Sweep, Binding Decision and Reference Contract checks with a blocking Exit Gate, Reference Representativeness file-count rule, and an escalation contract table covering 9 types
- **`Self-Validation [BLOCKING]`** sections in `code-reviewer`, `code-verifier`, `document-reviewer`, `verifier`, `investigator`, `scope-discoverer`, `solver`, `rule-advisor`
- **Test-substance assessment** in `code-reviewer`, `quality-fixer`, `quality-fixer-frontend`, and the task executors: a green run with no substantive assertion is no longer creditable as coverage
- **Document templates**: Fact Disposition Table, Minimal Surface Alternatives, Verification Strategy, and Test Boundaries in the design template; Design-to-Plan Traceability, Reference Contract Values, Failure Mode Checklist, ADR Bindings, and Connection Map in the plan template; Binding Decisions, Change Category, Proof Obligations, and Investigation Targets in the task template; AC Traceability and Existing Component Reuse Map in the UXRD template
- **Risk-based scale routing**: `task-analyzer` evaluates five axes (files, observable outcomes, contracts/data, boundaries, decision risk) and reports `scaleRationale.decidingAxis`; scale no longer keys off file count alone
- **`llm-friendly-context` skill**: clarity rules for LLM-facing prompts, handoffs, and generated artifacts
- **`codebase-analyzer` and `ui-analyzer` agents**: read-only pre-design fact gathering producing `fact_id`-anchored focus areas; `ui-analyzer` records per-resource `fetch_status` so assumed facts stay distinguishable from fetched ones
- **Work-plan review**: `create-plan` runs `document-reviewer` on the plan with a revision loop before user approval
- **Orchestration guide**: delegation boundary (what vs how), decision precedence for conflicting subagent outputs, and an explicit orchestrator tool allowlist
- **`scripts/validate-plugins.mjs` and CI**: deterministic checks for registration, symlink resolution, frontmatter validity, and paired version bumps; a check that inspects zero items fails rather than reporting green
