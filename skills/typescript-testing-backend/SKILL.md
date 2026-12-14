---
name: typescript-testing-backend
description: This skill provides backend testing rules on the project's test runner (Vitest or Jest), real DB/API integration patterns, and service-level testing conventions. Automatically loaded when writing backend tests, reviewing test quality, or when "backend test", "service test", "API test", "integration test", "database test", or "backend test coverage" are mentioned.
---

# TypeScript Testing Rules (Backend)

General rules — Test Selection, TDD, coverage, failing tests, quality criteria, property tests — are `testing-principles`; this skill adds only what the backend changes.

## Test Framework

- **Test runner**: the project's own (Vitest or Jest; a NestJS project defaults to Jest)
- **Supertest** for HTTP endpoints; **fast-check** for property tests

## Basic Testing Policy

### Where to concentrate test rigor

- **Services and utils**: most reuse and branching; a gap here is almost always a real finding
- **Guards, interceptors, pipes**: a defect reaches every route that uses them
- **Controllers**: thin; verify contract shape and error mapping
- **Repositories**: custom query methods, through integration tests; generated CRUD rarely repays a test

### Test Types and Scope

1. **Unit**: mock DB, external APIs and message queues at the boundary; internal validators, formatters and mappers run real
2. **Integration**: a real test database of the engine production runs, real HTTP through Supertest; mock only third-party services

## Test Implementation Conventions

Follow the project's existing layout. When none exists: tests next to the module (`__tests__/`), `{module}.{layer}.test.ts` (e.g. `users.service.test.ts`), integration tests `{feature}.integration.test.ts`. Sensitive values (API keys, credentials) are always mocked.

## Database Testing

- Run migrations before the suite; clean data between tests (truncate or transaction rollback)
- Each test seeds only the minimum it verifies and never depends on another test's data; unique identifiers prevent collisions in parallel runs
- **Transaction rollback** must run on the connection the code under test uses: `BEGIN` through a pooled `dataSource.query` isolates nothing. Hand the code the transaction's own manager (a `QueryRunner`'s `manager`, rolled back and released in `afterEach`), or truncate instead
