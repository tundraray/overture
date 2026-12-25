# [Feature Name] Design Document — [part-name]

<!-- Guidance for the author sits in comments like this one; every section follows "Writing for the Reader" in documentation-criteria. -->

**Date:** YYYY-MM-DD · **PRD:** [prd.md](./prd.md) · **UXRD:** [uxrd-{screen}.md](./uxrd-{screen}.md) or none · **Depends on:** [`design-[part].md#contract-definitions`] or nothing

## Snapshot

<!-- Answers: what is this, why is it needed, and what could go wrong? -->

**Overview.** [Three to five plain sentences: what this part adds or changes, and how it works in outline. The user problem is the PRD's and is not retold here. No code names the reader has not met.]

- **Does not change**: [the one or two behaviours, components or data a reader would otherwise assume this part changes]
- **Left to the implementer**: [what this design does not decide, in one line]
- **Biggest risk**: [one line]
- **Open questions**: [a link to Open Questions]

### Key Decisions

<!-- Answers: why is it built this way and not another? Only decisions another part, the UI or a later change depends on, or that are costly to reverse — an internal choice the code shows is not one. The heading states the decision. -->

#### KD-1: [what was decided, in one sentence]

[Why: the problem it settles and what it buys, in words a newcomer follows — the reason, not the mechanism behind it. Then the options a reviewer would raise, by name, and why each lost — a sentence or two each.]

## Terms

<!-- When applicable: the document leans on five or more words a reader may not know that the PRD and the upstream designs do not already define. -->

- **[word]** — [what it means in this design, in a few plain words]

## Part

<!-- When applicable: the design follows an ADR, or a constraint was agreed that the PRD or feature spec does not state. Answers: what must the design respect? What it leaves alone is the Snapshot's "Does not change". -->

- **Prerequisite ADRs**: [a link to each existing ADR this design follows]

**Constraints**

<!-- Only agreements not already stated in the PRD or feature spec. -->

- [each constraint agreed for this part — parallel operation, backward compatibility, performance measurement — in a sentence. Then how the design meets it. The project's standing rules are not repeated here]

## Building-block Inventory

<!-- Answers: which blocks of this part follow a catalogued pattern, and which are new? A row only for a block that cites a code-system pattern or is `new`. Present when docs/code-system/ exists. -->

Follows the [code system](../../code-system/README.md).

| Building block | Pattern | Status | Note |
|---|---|---|---|
| [OrderService] | [service-module.md](../../code-system/patterns/service-module.md) | reused | — |
| [PaymentGateway client] | [outbound-adapter.md](../../code-system/patterns/outbound-adapter.md) | extended | [what was added — a method, a port] |
| [Refund scheduler] | [new pattern — KD-2](../../code-system/patterns/scheduled-job.md) | new | [what was searched in the catalogue and the code, and why nothing fit] |

## Acceptance Criteria

<!-- When applicable: the design refines a criterion. Answers: what must be true when this part is done, beyond the PRD? Only design-level refinements (DC-n) of the PRD criteria this part covers, each holding only what the PRD criterion does not say; a requirement whose criteria hold as written gets no subsection and is not listed. -->

### [Requirement ID]: [short name]

- **DC-1**: Given [state], when [action], then [what the user observes] ([ID of the criterion it refines])

## Design

### Architecture (C1–C4)

<!-- Answers: how does it work? Delete the subsection of a level not drawn. -->

#### C1 · Context

#### C2 · Containers

#### C3 · Components: [container]

#### C4 · Code flow: [scope]

### Runtime Flows

<!-- Answers: what happens, step by step, when the system runs? Each acceptance criterion that crosses a container boundary, or has a failure path that changes state, is delivered by a flow. -->

#### Flow 1: [name]

**Starts when:** [user action / request / event / schedule], for [the IDs of the criteria this flow delivers]

[`sequenceDiagram`]

[Only what the diagram cannot show: what is persisted, who sees a failure no contract states, and what resumes when the flow stops between two steps that change state.]

### Contract Definitions

<!-- Answers: what can a caller — another part, the UI, an external system — rely on? Only what this part offers: a contract it consumes is the link under Depends on. Exact where a value crosses that boundary; nothing about what sits behind it. A changed existing contract is a `diff` of its declaration. -->

- **[route / method / event name]** — [what it does for the caller, naming its input, in a sentence]. Returns [result, by name]. [Each failure the caller handles, and what it sees.]

**[Shape name]**

<!-- When applicable: a shape another part or the UI uses. -->

- `[field]` — [what it is for the caller; optional or nullable when it is; its limit or allowed values when a caller relies on them]

**Error handling**

<!-- When applicable: errors several operations share. -->

- `[ERROR_CODE]` — [status code, when it happens, what the caller sees]

**Runtime settings**

<!-- When applicable: settings an operator sets. -->

- `[SETTING_NAME]` — default `[value]`; [what it changes]

### Data Model

<!-- When applicable: the part adds or changes persistent stores. -->

[What is stored, how the stores relate, and which rule each store enforces.]

### State Transitions and Invariants

<!-- When applicable: an entity moves through states. -->

[`stateDiagram-v2`]

**Invariants**

1. [a rule that holds in every state, in a sentence]

## Security Considerations

<!-- When applicable: the part adds an entry point, takes external input or handles sensitive data. Answers: who could misuse it, and what protects against that? Keep only the lines that apply. -->

- **Authentication & Authorization**: [what protects new entry points and resource access]
- **Input Validation**: [where external input enters and how it is validated]
- **Sensitive Data Handling**: [what needs protection; what may appear in logs and error responses]

## Risks and Mitigation

<!-- When applicable: a risk beyond the Snapshot's Biggest risk. Answers: what could go wrong, and what reduces it? -->

- **[Risk, in a sentence]** — [impact and how likely, in a few words]. [How the design reduces it.]

## Open Questions

<!-- When applicable. Answers: what is not decided yet? -->

- **OQ-1**: [The question, in a sentence] It blocks [which decision]. [Who] resolves it.
