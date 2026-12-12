---
name: ai-development-guide
description: This skill provides technical decision criteria, anti-pattern detection, and debugging techniques for whoever writes or fixes code. Automatically loaded when making technical decisions, detecting code smells, tracing a failure to its root cause, or when patterns like "code smell", "anti-pattern", "technical debt", or "root cause" are mentioned.
---

# AI Developer Guide - Technical Decision Criteria and Anti-pattern Collection

## Technical Anti-patterns (Red Flag Patterns)

Immediately stop and reconsider design when detecting the following patterns:

1. Writing similar code 3 or more times (Rule of Three)
2. Multiple responsibilities mixed in a single file
3. Defining the same content in multiple files
4. Making changes without checking dependencies
5. Disabling code with comments
6. Error suppression
7. Bypassing safety mechanisms (type systems, validation, contracts)

Also: "make it work for now" patches, symptomatic fixes that leave the root cause, and building on uncertain technology assumed to work.

## Fail-Fast Fallback Design Principles

- **Prohibit unconditional fallbacks**: do not return default values on errors; failures stay visible, and re-thrown errors keep the original as cause
- **Fallbacks only with explicit Design Doc approval**, with the business justification stated, the error logged with full context, and the fallback's activation monitored
- **Infrastructure layer** always throws upward and makes no business decisions; **application layer** makes business-driven error decisions and implements fallbacks only when requirements specify them
- Log an error once, where it is finally handled

**Review triggers** (require design review): a 3rd error handler in the same feature; several or nested error handling blocks in one function; a handler that returns a default value without logging.

## Rule of Three - Criteria for Code Duplication

1st occurrence: inline. 2nd: note the pattern. 3rd: commonalize.

Commonalize business logic, complex algorithms, validation rules and areas likely to need bulk changes. Do not commonalize accidental matches, code likely to evolve in different directions, cases where readability drops, or simple test helpers.

## Common Failure Patterns and Avoidance Methods

### Pattern 1: Error Fix Chain
Fixing one error causes new ones because the fix was surface-level. **Avoidance**: identify the root cause (5 Whys) before fixing.

### Pattern 2: Circumventing Correctness Guarantees
Bypassing type systems, validation or contracts to silence an error. **Avoidance**: use the language's safety mechanisms (static checking, runtime validation, contracts, assertions); for clear invariants, consider a property test.

### Pattern 3: Implementation Without Sufficient Testing
**Avoidance**: Start each behaviour change with a failing test (`testing-principles`, Test Selection)

### Pattern 4: Ignoring Technical Uncertainty
Assuming "it should work according to official documentation" without investigation. **Avoidance**: Treat a behaviour you have not verified as an assumption — state it, and prove it with minimal verification code before building on it

### Pattern 5: Insufficient Existing Code Investigation
**Symptom**: Duplicate implementations, architecture inconsistency, integration failures
**Avoidance Methods**:
- Before implementation, always search for similar functionality (using domain, responsibility, configuration patterns as keywords)
- Similar functionality found → Use that implementation (do not create new implementation)
- Similar functionality cannot be reused or extended without changing a contract → escalate as `design_compliance_violation`; otherwise reuse or extend it, even when it is imperfect
- No similar functionality exists → Implement new functionality following existing design philosophy
- At design time these decisions are recorded in the Design Doc's Key Decisions

## Debugging Techniques

- Read the first line of the error and the first line of the stack trace that is your code
- 5 Whys until the root cause, not the symptom, is named
- Isolate with a minimal reproduction: remove unrelated parts, mock external dependencies

## Situations Requiring Technical Decisions

- **Abstraction**: extract after the 3rd concrete implementation; implement only what is needed now (YAGNI)
- **Performance vs readability**: readability unless a measured bottleneck exists; an optimization carries a comment saying why

## Implementation Completeness Assurance

### Impact Before Change
Before changing code whose callers are unknown, resolve its consumers per `code-navigation`. The change stays inside the phase's part. A consumer in another part, or a change to an exported signature, shared type, schema or route that code outside this part consumes and the Design Doc (at `design: none`, the PRD) does not state, is an escalation (`out_of_scope_file`), not a silent edit.

### Unused and Broken Code
Within the code the phase changes, code this work leaves unused is deleted (Git preserves it), and code that does not work is fixed or replaced rather than patched around. Unused or broken code outside it is reported, not touched.
