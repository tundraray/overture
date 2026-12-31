---
name: testing-principles
description: This skill provides language-agnostic testing principles including test selection, test quality, coverage standards, and test design patterns. Automatically loaded when writing tests, designing test strategies, reviewing test quality, or when the user mentions "test coverage", "unit tests", or "test patterns".
---

# Language-Agnostic Testing Principles

## Test Selection

**A test is written only when all five hold:**

1. **Important defect.** The defect would cost the user: lost or wrong data, money, access or security, or a main scenario that stops working. Write the tests for the costliest defects first.
2. **Unique defect.** It names the concrete bug it catches ("a whitespace-only title is saved"), and no other test — at any level — catches that bug. When two tests would catch the same bug, write only the one at the lower level. Report an existing redundant test.
3. **Lowest sufficient level.** A rule is proven once, at the lowest level that can prove it. A pure rule (validation, mapping, calculation) is one table-driven unit test with all its cases as rows. An integration test proves only what a unit test cannot see: the real database, authorization and ownership, persistence, wiring across components. One integration case is enough to prove that a unit-tested rule is wired in; it does not repeat the rule's variants.
4. **Behaviour, not restatement.** No test asserts a constant's value, an enum's member list, a type's shape, the HTML structure or styles a component renders, or a mock's call count as the outcome.
5. **Our code, not the library's.** Test the project's rule built on a library, not what the library guarantees.

**Named defect.** Every test names in plain words the defect it catches.

**Budget per part.** Integration tests: at most 3, or up to 5 when each extra test names the defect no other test catches. E2E tests: at most 2, only for the journeys whose failure the user would notice first. A test that proves several independent behaviours counts as that many. Table-driven cases are encouraged. Unit tests: at most one per rule, cases as rows. A limit is a ceiling, not a target.

**Slow checks** (performance, simulation, exhaustive comparison) live in a separate script run on demand, not in the regular suite.

Edge cases (boundaries, invalid input, empty collections) are rows of the rule's table, not separate tests. A fix of an important defect gets a test that reproduces it — a new row in an existing test when one already exercises that path.

## Writing and Running Tests

- Write tests together with the code they prove. A constant, schema declaration, module wiring or type gets no test of its own
- Run all tests once, when the whole feature is built. After a failure, fix it and run the failed tests again

## Coverage Standards

Coverage is a map of untested logic, not a target; add a test only when Test Selection passes. A threshold the project's CI enforces is met, never with tests that fail Test Selection.

## Property-Based Testing

For an invariant over a large input space: roundtrips (`decode(encode(x)) === x`), idempotency, ordering or length invariants, boundaries hard to enumerate. Not for UI interaction, rules with known expected outputs, or external APIs; it complements example tests. A property test is unit-level proof and does not count against the integration limit.

## Keep Tests Active

- When a test that existed before the task fails, fix the implementation. When the phase deletes code, delete its test with it. Escalate any other deletion or weakening, even when the test looks wrong. A test this feature added is fixed or removed freely
- No commented-out or skipped tests, no debug code in tests
- No flaky tests: remove timing dependencies, random data and shared state; wait for a condition, never for a fixed time
- When a change can break important existing behaviour that no test covers, write a unit test of that behaviour

## Test Quality Criteria

- **Literal expected values**: hardcoded, worked out independently of the implementation; no loops, conditionals or arithmetic computing the expectation. An expected value equal to a mock's return value unchanged verifies nothing
- **Result-based verification**: assert return values, output or state changes, not internals or private call order; when verifying a mock, check its arguments
- **Meaningful assertions**: every test asserts observable behaviour at least once
- **Mock scope**: in unit tests mock direct external I/O (database, HTTP, file system, time, randomness) at the boundary; internal utilities and business logic run real. Libraries you do not control are wrapped in an adapter and the adapter is mocked. A mock returns what the declared contract of what it replaces returns. An integration test runs the part's own storage for real and mocks only what lies outside the part
