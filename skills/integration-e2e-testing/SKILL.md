---
name: integration-e2e-testing
description: This skill provides integration and E2E test design principles, test skeleton specification, and review criteria. Automatically loaded when designing integration tests, E2E tests, reviewing test quality, or when "integration test", "E2E test", "end-to-end", "test skeleton", or "acceptance test" are mentioned.
---

# Integration and E2E Testing Principles

## Test Type Definition and Limits

| Test Type | Purpose | Limit per Part | Written | First Run |
|-----------|---------|----------------|---------|-----------|
| Integration | Component interactions, partial system | MAX 3; up to 5 only when each extra test names the defect no other test catches | Alongside the implementation it exercises | The feature's full run, after the last part |
| E2E | Critical user journeys, full system | MAX 1-2 | In the phase that completes the journey | The feature's full run, after the last part |

## Behavior-First Principle

A test covers user-observable behaviour verifiable in an isolated CI run.

- **Include**: business logic (calculations, state transitions, data transformations), data integrity and persistence, user-visible functionality, error handling as the user experiences it
- **Exclude**: real external services (verify the contract), performance metrics, implementation details, UI layout (verify information availability)

## Test Skeleton Specification

### Required Comment Patterns

Each test carries:

```
// AC: [Original acceptance criteria text]
// Behavior: [Trigger] → [Process] → [Observable Result]
// Catches: [the defect this test catches that no other test catches]
// @category: core-functionality | integration | edge-case | e2e
// @dependency: none | [component names] | full-system
// @complexity: low | medium | high
```

Optionally, when verification points need listing: `// Verification items:` followed by one `// - [item]` line each.

## Criterion Shape Mapping

| The criterion describes | Test Type | Generation Approach |
|--------------|-----------|---------------------|
| An event ("when a user …") | Event-driven | Trigger event → verify outcome |
| A state ("while the thread is streaming …") | State condition | Setup state → verify behavior |
| A condition ("if the credentials are wrong …") | Branch coverage | Both condition paths verified |
| Plain behaviour | Basic functionality | Direct invocation → verify result |

## Test File Naming Convention

Integration: `*.int.test.*` or `*.integration.test.*`; E2E: `*.e2e.test.*`; the extension follows the project's test runner.

## Review Criteria

### Skeleton and Implementation Consistency

| Check | Failure Condition |
|-------|-------------------|
| Behavior Verification | No assertion for the skeleton's "observable result" |
| Verification Item Coverage | Listed items not all covered by assertions |
| Mock Boundary | Internal components mocked in an integration test |

### Implementation Quality

| Check | Failure Condition |
|-------|-------------------|
| AAA Structure | Arrange/Act/Assert separation unclear |
| Independence | State shared between tests, order dependency |
| Reproducibility | Date/random dependency, varying results |
| Readability | Test name doesn't match what it verifies |

## Property-Based Testing

Defined in `testing-principles`, "Property-Based Testing"; a property test is unit-level proof and does not count against the integration budget.
