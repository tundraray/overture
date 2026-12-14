---
name: frontend-ai-guide
description: This skill provides frontend-specific technical decision criteria, anti-patterns, and debugging techniques for whoever writes or fixes React/TypeScript code. Automatically loaded when making frontend technical decisions, or when "React anti-pattern", "frontend code smell", or "component quality" are mentioned.
---

# AI Developer Guide - Technical Decision Criteria and Anti-pattern Collection (Frontend)

Adds React specifics to `ai-development-guide`.

## Technical Anti-patterns (Red Flag Patterns)

1. **Type assertions (`as`) to silence the compiler** — use `unknown` and type guards (`typescript-rules`, Type Safety)
2. **Prop drilling through many levels** — use composition, Context, or the project's state management
3. **A component that renders, fetches and decides business rules at once** — split view, data hook and logic
4. **A second date picker, fetch wrapper or hook duplicating an existing one** — search existing components and hooks by domain, responsibility and pattern first (`ai-development-guide`, Pattern 5)

## Fallback Design Principles

An Error Boundary catches rendering errors and shows the fallback UI; hooks decide handling by business requirements, with a fallback only when the Design Doc defines it.

## Debugging Techniques

React DevTools for the component tree, props and state; a minimal reproduction mocks API calls and drops unrelated components.

## Situations Requiring Technical Decisions

- **Performance**: measure with the React DevTools Profiler before memoizing or splitting
- **Granularity**: components express UI patterns; composition over inheritance
