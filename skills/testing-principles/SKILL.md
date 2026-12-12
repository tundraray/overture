---
name: testing-principles
description: This skill provides language-agnostic testing principles including TDD, test quality, coverage standards, and test design patterns. Automatically loaded when writing tests, designing test strategies, reviewing test quality, or when the user mentions "TDD", "test coverage", "unit tests", or "test patterns".
---

# Language-Agnostic Testing Principles

## Test Selection

A test is code that has to be read, run, and kept in step with every change. It earns that cost only when it catches a defect nothing else catches. More tests on the same behaviour do not add safety; they add places to update and noise when one change breaks five tests at once.

**A test is written only when all four hold:**

1. **Unique defect.** It names the concrete bug it catches ("a whitespace-only title is saved"), and no other test — at any level — catches that bug. When two tests catch the same bug, keep the one at the lower level and delete the other.
2. **Lowest sufficient level.** A rule is proven once, at the lowest level that can prove it. A pure rule (validation, mapping, calculation) is one table-driven unit test with all its cases as rows. An integration test proves only what a unit test cannot see: the real database, authorization and ownership, persistence, wiring across components. One integration case is enough to prove that a unit-tested rule is wired in; it does not repeat the rule's variants.
3. **Behaviour, not restatement.** No test asserts a constant's value, an enum's member list, a type's shape, or a mock's call count as the outcome. These pass by construction and fail only when the code is edited on purpose.
4. **Our code, not the library's.** Do not test that zod trims, that the ORM saves a row, that the framework returns its default error body. Test the project's rule built on top of them — once.

**Traceability.** Every test links to an acceptance criterion or a named risk (in its title or a one-line comment). A test that links to neither and names no unique defect is deleted.

**Budget per part.** Integration and E2E tests: the per-part limits in `integration-e2e-testing` (Test Type Definition and Limits), table-driven cases encouraged; E2E only for the journeys whose failure the user would notice first. Unit tests: one per unit with branching logic, cases as rows. A plan that needs more states which defect each extra test catches that the budget's tests do not.

**Timing-sensitive checks** (latency, throughput) do not run in the regular suite: they live in a separate script run on demand, so a slow machine does not turn the suite red.

Edge cases (boundaries, invalid input, empty collections) that pass Test Selection are rows of the rule's table, not separate tests. Every bug fix gets a test that reproduces it — a new row in an existing test when one already exercises that path.

## Test-Driven Development (TDD)

TDD applies to behaviour that passes Test Selection. A step that adds no behaviour of its own — a constant, a schema declaration, module wiring, a type — gets no test of its own; the behaviour that uses it is tested where it is observable.

### The RED-GREEN-REFACTOR Cycle

1. **RED**: Write the test first and see it fail for the right reason
2. **GREEN**: Write the minimal code that passes it
3. **REFACTOR**: Improve the structure with the tests passing
4. **VERIFY**: Ensure the affected tests still pass
   - Run the tests you wrote and the unit test files of the modules you touched; integration and e2e files are written, not run
   - The phase gate runs the unit tests of what changed and the feature run runs everything; neither is a step of this cycle
   - A passing run is not repeated until the code changes again

## Coverage Standards

- Coverage is a map, not a target: read the report for untested branches in logic that matters, and add a test only when Test Selection passes for it
- This skill sets no percentage: a percentage is reached most cheaply with tautological tests. A threshold the project's own CI enforces is met, never with tests that fail Test Selection
- Critical paths and business rules are covered; boilerplate, wiring, and declarations are not chased

## Property-Based Testing

Use a property test for an invariant over a large input space: roundtrips (`decode(encode(x)) === x`), idempotency, ordering or length invariants, boundaries hard to enumerate by hand. Not for UI interaction, business rules with known expected outputs, or external APIs. Property tests complement example-based tests; they do not replace them.

## Keep Tests Active

- A failing existing test is resolved by fixing the implementation; deleting or weakening an existing test is escalated, never done to get green
- No commented-out or skipped tests: fix them, or escalate their removal
- No flaky tests: remove timing dependencies, random data and shared state until the test is deterministic
- Add characterization tests before refactoring untested code — where a refactor needs a safety net, not to raise a percentage

## Test Quality Criteria

### Literal Expected Values

- Use hardcoded literal values in assertions, calculated independently from the implementation
- No logic in tests (tests shouldn't need tests): the expected value is never recomputed in the test with loops, conditionals or arithmetic
- If the expected value equals the mock's return value unchanged, the test verifies nothing (no transformation occurred)

### Result-Based Verification

- Assert on return values, output data, or system state changes — observable behaviour, not internal variables or private call order
- For mock verification, check that correct arguments were passed

### Meaningful Assertions

- Every test includes at least one assertion that validates observable behaviour; a test without one always passes

### Appropriate Mock Scope

- Mock direct external I/O in unit tests: databases, HTTP clients, file systems, time, randomness. An integration test uses the real database (Test Selection)
- Use real implementations for internal utilities and business logic; over-mocking verifies wiring instead of behaviour
- Mock at boundaries, not internally
- Don't mock external libraries/frameworks you don't control; wrap them in an adapter and mock the adapter

## Before Commit

- ✓ The unit tests of what changed pass
- ✓ No tests skipped or commented
- ✓ No debug code left in tests
- ✓ Every test passes Test Selection: a unique defect, the lowest sufficient level, no tautology, no library behaviour
