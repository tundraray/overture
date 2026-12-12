---
name: typescript-testing-backend
description: This skill provides backend testing rules on the project's test runner (Vitest or Jest), real DB/API integration patterns, and service-level testing conventions. Automatically loaded when writing backend tests, reviewing test quality, or when "backend test", "service test", "API test", "integration test", "database test", or "backend test coverage" are mentioned.
---

# TypeScript Testing Rules (Backend)

## Test Framework

- **Test runner**: the project's own (Vitest or Jest; a NestJS project defaults to Jest)
- **Supertest**: For HTTP endpoint testing
- **fast-check**: For property-based testing

## Basic Testing Policy

- **Coverage**: Assert the named acceptance result, public branch, or failure state on critical paths and high-reuse units. Treat coverage as a signal for finding untested areas, not as a target. Any enforced numeric threshold is the project's CI/coverage config, not a goal in itself.

### Where to concentrate test rigor

Read coverage reports as a map of where to look first, in roughly this order of payoff:

- **Services (business logic)** and **Utils/Helpers** — highest reuse, most branch logic; a gap here is almost always a real finding
- **Guards/Interceptors/Pipes** — cross-cutting, so a defect reaches every route that uses them
- **Controllers (API layer)** — thin by design; verify contract shape and error mapping rather than chasing a number
- **Repositories (data access)** — concentrate on custom query methods; generated CRUD rarely repays unit tests and is better served by integration tests

### Test Types and Scope

1. **Unit Tests**: mock external dependencies (DB, APIs, message queues) at the boundary, never internal functions; internal validators, formatters, mappers run real. One table-driven test per unit with branching logic, cases as rows (`testing-principles`, Test Selection)
2. **Integration Tests**: a real database test instance of the engine production runs (`testing-principles`, Test Selection), real HTTP through Supertest; mock only truly external services (third-party APIs)
3. **Property-Based Tests (fast-check)**: when to write one is `testing-principles`, "Property-Based Testing"

## Test-First

Start each change that adds behaviour with a failing test — behaviour that passes `testing-principles`, Test Selection; a constant, type, or wiring step gets no test of its own. The cycle itself is `testing-principles`, "The RED-GREEN-REFACTOR Cycle".

**Test-first not required**:
- Pure configuration file changes (nest-cli.json, ormconfig.ts, etc.)
- Documentation-only updates
- Emergency production incident response (post-incident tests mandatory)

### Test Failure Response

A failing test that already existed before this task is resolved by fixing the implementation. When the test itself looks wrong — a wrong expected value, a feature that no longer exists — deleting or weakening it is escalated, never done to get green (`testing-principles`, Keep Tests Active). A test written in this task is fixed freely. No `test.skip()` or commented-out tests.

## Test Implementation Conventions

Follow the project's existing test layout. When none exists: tests sit next to the module they cover (`__tests__/`), unit and integration tests told apart by file name.

- Test files: `{module}.{layer}.test.ts` (e.g., `users.service.test.ts`)
- Integration test files: `{feature}.integration.test.ts`
- Always mock sensitive information (API keys, credentials)

## Database Testing

- Run migrations before the test suite; clean data between tests (truncate or transaction rollback)
- Each test creates its own data and seeds only the minimum it verifies; never depend on data created by another test
- Use unique identifiers to prevent collision in parallel runs

**Transaction rollback**: the transaction must run on the same connection the code under test uses. `BEGIN` sent through a pooled `dataSource.query` lands on an arbitrary connection and isolates nothing; hand the code under test the transaction's own manager (a `QueryRunner`'s `manager`, rolled back and released in `afterEach`), or clean up by truncation instead.
