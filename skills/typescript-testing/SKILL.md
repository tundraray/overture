---
name: typescript-testing
description: This skill provides frontend testing rules with React Testing Library and MSW on the project's test runner (Vitest or Jest). Automatically loaded when writing frontend tests, reviewing test quality, or when "Vitest", "React Testing Library", "MSW", "component test", or "frontend test coverage" are mentioned.
---

# TypeScript Testing Rules (Frontend)

## Test Framework
- **Test runner**: the project's own (Vitest or Jest); the examples below use Vitest — translate `vi.*` to `jest.*` on Jest
- **React Testing Library** for components, `@testing-library/user-event` for interaction, **MSW** for API mocking

## Where to Concentrate Test Rigor
Shared components, custom hooks and utilities reused across features: cover their public branches, error states and boundary contracts — their regression blast radius is wider. Page-level composition is verified through integration/E2E tests when it depends on several rendered units. Read coverage in that order of payoff: a low number on a high-reuse unit is a finding; on a thin composition wrapper it often is not.

## Test Types and Scope
1. **Unit (React Testing Library)**: external dependencies mocked; one table-driven test per unit with branching logic, cases as rows (`testing-principles`, Test Selection)
2. **Integration (React Testing Library + MSW)**: coordination between components, APIs mocked with MSW, no real database (the backend owns it)
3. **Cross-functional E2E**
   - Verify impact on existing features within the part's E2E limit (`integration-e2e-testing`): one journey that crosses the "High" impact integration points, not one test per point
   - Pattern: existing feature works → enable new feature → existing feature still works, with no change in displayed content. Rendering-time checks run in a separate on-demand script, not in this suite
   - Long-term operation and performance testing are infrastructure responsibilities, not test scope

## Red-Green-Refactor Process (Test-First Development)

**Recommended Principle**: Start each change that adds behaviour with a failing test — behaviour that passes `testing-principles`, Test Selection; a constant, type, or wiring step gets no test of its own

The cycle itself is `testing-principles`, "The RED-GREEN-REFACTOR Cycle".

**NG Cases (Test-first not required)**:
- Pure configuration file changes (vite.config.ts, tailwind.config.js, etc.)
- Documentation-only updates (README, comments, etc.)
- Emergency production incident response (post-incident tests mandatory)

### Test Failure Response Decision Criteria

A failing test that already existed before this task is resolved by fixing the implementation. When the test itself looks wrong — a wrong expected value, a feature that no longer exists — deleting or weakening it is escalated, never done to get green (`testing-principles`, Keep Tests Active). A test written in this task is fixed freely. No `test.skip()` or commented-out tests.

## Conventions
- Tests co-located with the component: `Button/Button.test.tsx`; integration tests `{FeatureName}.integration.test.tsx`
- Test data minimal and limited to what the case verifies; sensitive values always mocked
- Mocks that are simple, stable and duplicated in 3+ places go into common helpers (data builders, `renderWithProviders`); complex or test-specific mocks stay in the test

## Test Granularity: User-Observable Behavior Only
**MUST Test**: Rendered output, user interactions, accessibility, error states
**MUST NOT Test**: Component internal state, implementation details, CSS class names

Query by role and accessible name (`screen.getByRole('button', { name: 'Submit' })`).

## Test Quality Criteria

The criteria are `testing-principles`, "Test Quality Criteria"; these are their React Testing Library forms.

- **Literal Expected Values**: `expect(formatPrice(1000)).toBe('¥1,000')`
- **Result-Based Verification**: assert rendered results (`screen.getByText('Submitted')`) or arguments via `toHaveBeenCalledWith`
- **Meaningful Assertions**: every test has at least one `expect()` on observable behavior
- **Async UI**: Await async UI with `findBy*` rather than asserting immediately after an interaction. `userEvent` methods return promises and must be awaited — an un-awaited interaction produces assertions that race the render.
- **Appropriate Mock Scope**: mock only direct external I/O (API clients); validators, formatters and other internal utilities run for real

## Mock Type Safety Enforcement

```typescript
// ✅ Type-safe MSW handler (MSW v2)
import { http, HttpResponse } from 'msw'
http.get('/api/users/:id', () => HttpResponse.json({ id: '1', name: 'John' } satisfies User))

// Error state: override the handler for one test
server.use(http.get('/api/users/:id', () => new HttpResponse(null, { status: 500 })))
```

MSW v2 replaced v1's `rest` / `res(ctx.json(...))` API. Check the installed major version before writing handlers — v1 syntax fails outright on v2.

Mock props with only the parts needed (`Pick<ButtonProps, 'label' | 'onClick'>`). `as unknown as T` only when absolutely necessary, with the justification in a comment.
