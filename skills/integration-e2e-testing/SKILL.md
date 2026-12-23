---
name: integration-e2e-testing
description: This skill provides integration and E2E test design principles, test skeleton specification, and review criteria. Automatically loaded when designing integration tests, E2E tests, reviewing test quality, or when "integration test", "E2E test", "end-to-end", "test skeleton", or "acceptance test" are mentioned.
---

# Integration and E2E Testing Principles

## Test Type Definition

| Test Type | Purpose | Written | First Run |
|-----------|---------|---------|-----------|
| Integration | Component interactions, partial system | Alongside the implementation it exercises | The feature's full run, after the last part |
| E2E | Critical user journeys, full system | In the phase that completes the journey | The feature's full run, after the last part |

## Behavior-First Principle

A test covers user-observable behaviour verifiable in an isolated CI run.

- **Include**: data integrity and persistence, user-visible functionality, error handling as the user experiences it
- **Exclude**: real external services (verify the contract), performance metrics, implementation details, UI layout (verify information availability)

## Test Skeleton Specification

### Required Comment Patterns

Each test carries:

```
// Behavior: [Trigger] → [Process] → [Observable Result]
// Catches: [the defect this test catches that no other test catches]
// @category: core-functionality | integration | edge-case | e2e
// @dependency: none | [component names] | full-system
```

The comments hold no document IDs.

## Test File Naming Convention

Integration: `*.int.test.*` or `*.integration.test.*`; E2E: `*.e2e.test.*`; the extension follows the project's test runner.
