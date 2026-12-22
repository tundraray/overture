---
name: ai-development-guide
description: This skill provides technical decision criteria, anti-pattern detection, and debugging techniques for whoever writes or fixes code. Automatically loaded when making technical decisions, detecting code smells, tracing a failure to its root cause, or when patterns like "code smell", "anti-pattern", "technical debt", or "root cause" are mentioned.
---

# AI Developer Guide - Technical Decision Criteria and Anti-pattern Collection

## Technical Anti-patterns (Red Flag Patterns)

Stop and reconsider the design on any of these:

1. Similar code written a third time (Rule of Three)
2. Several responsibilities in one file, or the same content defined in several files
3. A change made without checking its dependencies
4. Code disabled with comments
5. Error suppression, or bypassing type systems, validation or contracts to silence an error
6. A "make it work for now" patch or a symptomatic fix that leaves the root cause
7. Building on a technology behaviour assumed, not verified

## Fail-Fast Fallback Design Principles

- No unconditional fallbacks: never return a default value on error; failures stay visible, and a re-thrown error keeps the original as `cause`
- A fallback exists only when the Design Doc approves it with a business reason, logs the error with full context, and its activation is monitored
- The infrastructure layer throws upward and makes no business decisions; the application layer decides per business requirements
- Log an error once, where it is finally handled

**Design review triggers**: a 3rd error handler in one feature; several or nested error-handling blocks in one function; a handler that returns a default without logging.

## Rule of Three - Criteria for Code Duplication

1st occurrence: inline. 2nd: note it. 3rd: extract. Extract business logic, algorithms, validation rules and code likely to change together; leave accidental matches, code likely to diverge, and simple test helpers. Extract an abstraction only after the 3rd concrete use (YAGNI).

## Common Failure Patterns and Avoidance Methods

1. **Error fix chain**: name the root cause (5 Whys) before fixing; a surface fix causes new errors
2. **Circumventing correctness guarantees**: use static types, runtime validation, contracts, assertions; a property test for a clear invariant
3. **Implementation without tests**: start each behaviour change with a failing test
4. **Ignoring technical uncertainty**: an unverified behaviour ("the docs say it works") is an assumption — prove it with minimal verification code before building on it

### Pattern 5: Insufficient Existing Code Investigation
**Avoidance**: before implementing, search for similar functionality by domain, responsibility and configuration pattern. Found → reuse or extend it, even when imperfect; reuse that needs a contract change → escalate as `design_compliance_violation`; none → implement following the existing design. At design time these decisions go into the Design Doc's Key Decisions.

## Debugging Techniques

Read the error's first line and the first stack frame in your code; ask 5 Whys until the root cause is named; isolate with a minimal reproduction (remove unrelated parts, mock external dependencies).

## Situations Requiring Technical Decisions

- **Performance vs readability**: readability unless a measured bottleneck exists

## Implementation Completeness Assurance

### Impact Before Change
Before changing code whose callers are unknown, resolve its consumers. The change stays inside the phase's part. A consumer in another part, or a change to an exported signature, shared type, schema or route consumed outside this part that the Design Doc (at `design: none`, the PRD) does not state, is an escalation (`out_of_scope_file`), not a silent edit.

### Finished Change
A change is finished when everything in the part that depends on it is updated, integration and E2E tests included. When you replace code, delete the old code unless the design keeps it.

### Comments
A comment says in one short line what the code does. Reasons, history and document IDs stay in the documents. A suppressed check is the one place that states its reason.

### Clean Workspace
Work in the folder you were given. When your work ends, stop every process you started and remove every temporary file or copy you made that your response does not name.

### Unused and Broken Code
Within the code the phase changes, code this work leaves unused is deleted, and code that does not work is fixed or replaced rather than patched around. Unused or broken code outside it is reported, not touched.
