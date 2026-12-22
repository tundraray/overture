---
name: testing-principles
description: This skill provides language-agnostic testing principles including TDD, test quality, coverage standards, and test design patterns. Automatically loaded when writing tests, designing test strategies, reviewing test quality, or when the user mentions "TDD", "test coverage", "unit tests", or "test patterns".
---

# Language-Agnostic Testing Principles

## Test Selection

**A test is written only when all four hold:**

1. **Unique defect.** It names the concrete bug it catches ("a whitespace-only title is saved"), and no other test — at any level — catches that bug. When two tests catch the same bug, keep the one at the lower level and delete the other.
2. **Lowest sufficient level.** A rule is proven once, at the lowest level that can prove it. A pure rule (validation, mapping, calculation) is one table-driven unit test with all its cases as rows. An integration test proves only what a unit test cannot see: the real database, authorization and ownership, persistence, wiring across components. One integration case is enough to prove that a unit-tested rule is wired in; it does not repeat the rule's variants.
3. **Behaviour, not restatement.** No test asserts a constant's value, an enum's member list, a type's shape, or a mock's call count as the outcome.
4. **Our code, not the library's.** Do not test that zod trims, that the ORM saves a row, that the framework returns its default error body. Test the project's rule built on top of them — once.

**Traceability.** Every test links to an acceptance criterion or a named risk (in its title or a one-line comment). A test that links to neither and names no unique defect is deleted.

**Budget per part.** Integration tests: at most 3, or up to 5 when each extra test names the defect no other test catches. E2E tests: at most 2, only for the journeys whose failure the user would notice first. Table-driven cases are encouraged. Unit tests: one per unit with branching logic, cases as rows. A plan that needs more states which defect each extra test catches that the budget's tests do not.

**Timing-sensitive checks** (latency, throughput) live in a separate script run on demand, not in the regular suite.

Edge cases (boundaries, invalid input, empty collections) are rows of the rule's table, not separate tests. Every bug fix gets a test that reproduces it — a new row in an existing test when one already exercises that path.

## Test-Driven Development (TDD)

TDD applies to behaviour that passes Test Selection; a constant, schema declaration, module wiring or type gets no test of its own. Test-first is not required for pure configuration changes, documentation-only changes, or an emergency incident fix (its test follows right after).

### The RED-GREEN-REFACTOR Cycle

1. **RED**: write the test and see it fail for the right reason
2. **GREEN**: write the minimal code that passes it
3. **REFACTOR**: improve the structure with the tests passing
4. **VERIFY**: run the tests you wrote and the unit test files of the modules you touched; integration and e2e files are written, not run. A passing run is not repeated until the code changes

## Coverage Standards

Coverage is a map of untested logic, not a target; add a test only when Test Selection passes. A threshold the project's CI enforces is met, never with tests that fail Test Selection.

## Property-Based Testing

For an invariant over a large input space: roundtrips (`decode(encode(x)) === x`), idempotency, ordering or length invariants, boundaries hard to enumerate. Not for UI interaction, rules with known expected outputs, or external APIs; it complements example tests. A property test is unit-level proof and does not count against the integration limit.

## Keep Tests Active

- A failing test that existed before the task is resolved by fixing the implementation; deleting or weakening it — even when it looks wrong — is escalated, never done to get green. A test written in this task is fixed freely
- No commented-out or skipped tests, no debug code in tests
- No flaky tests: remove timing dependencies, random data and shared state
- Characterization tests before refactoring untested code that needs a safety net

## Test Quality Criteria

- **Literal expected values**: hardcoded, worked out independently of the implementation; no loops, conditionals or arithmetic computing the expectation. An expected value equal to a mock's return value unchanged verifies nothing
- **Result-based verification**: assert return values, output or state changes, not internals or private call order; when verifying a mock, check its arguments
- **Meaningful assertions**: every test asserts observable behaviour at least once
- **Mock scope**: in unit tests mock direct external I/O (database, HTTP, file system, time, randomness) at the boundary; internal utilities and business logic run real. Libraries you do not control are wrapped in an adapter and the adapter is mocked. Integration tests use the real database
