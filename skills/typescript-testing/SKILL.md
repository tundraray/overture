---
name: typescript-testing
description: This skill provides frontend testing rules with React Testing Library and MSW on the project's test runner (Vitest or Jest). Automatically loaded when writing frontend tests, reviewing test quality, or when "Vitest", "React Testing Library", "MSW", "component test", or "frontend test coverage" are mentioned.
---

# TypeScript Testing Rules (Frontend)

General rules — Test Selection, TDD, failing tests, quality criteria — are `testing-principles`; this skill adds only their React forms.

## Test Framework
- **Test runner**: the project's own (Vitest or Jest); translate `vi.*` to `jest.*` on Jest
- **React Testing Library** for components, `@testing-library/user-event` for interaction, **MSW** for API mocking

## Where to Concentrate Test Rigor
Shared components, hooks and utilities: cover public branches, error states and boundary contracts — a gap there is a finding; on a thin wrapper it usually is not. Page composition of several units is verified through integration/E2E tests.

## Test Types and Scope
1. **Unit (React Testing Library)**: external dependencies mocked
2. **Integration (React Testing Library + MSW)**: coordination between components, APIs mocked with MSW, no real database
3. **Cross-functional E2E**: within the part's E2E limit (`integration-e2e-testing`), one journey across the "High" impact integration points: existing feature works → enable new feature → existing feature still works with unchanged content

## Conventions
- Tests co-located: `Button/Button.test.tsx`; integration tests `{FeatureName}.integration.test.tsx`
- Sensitive values always mocked; mocks repeated in 3+ places go into common helpers (data builders, `renderWithProviders`)

## Test Granularity: User-Observable Behavior Only
**Test**: rendered output, user interactions, accessibility, error states. **Do not test**: internal state, implementation details, CSS class names. Query by role and accessible name (`screen.getByRole('button', { name: 'Submit' })`).

## Test Quality Criteria
- Assert rendered results (`screen.getByText('Submitted')`) or arguments via `toHaveBeenCalledWith`
- Await async UI with `findBy*`, and await every `userEvent` call — an un-awaited interaction races the render
- Mock only API clients; validators, formatters and other internal utilities run real

## Mock Type Safety Enforcement

```typescript
import { http, HttpResponse } from 'msw'
http.get('/api/users/:id', () => HttpResponse.json({ id: '1', name: 'John' } satisfies User))
server.use(http.get('/api/users/:id', () => new HttpResponse(null, { status: 500 })))  // error state for one test
```

MSW v2 API: check the installed major — v1 syntax (`rest`, `res(ctx.json(...))`) fails on v2. Mock props with `Pick<Props, ...>`; `as unknown as T` only when unavoidable, with the reason in a comment.
