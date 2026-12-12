---
name: typescript-rules
description: This skill provides React/TypeScript frontend development rules including type safety, component design, state management, and error handling. Automatically loaded when implementing React components, TypeScript code, frontend features, or when "React component", "TypeScript types", "state management", or "Props design" are mentioned.
---

# TypeScript Development Rules (Frontend)

## Type Safety

**Absolute Rule**: `any` is prohibited.

**Alternatives, in priority order**: `unknown` + type guards → generics → union/intersection types → type assertion (last resort, only when the type is certain). Repeated assertions signal a type mismatch to fix at its source.

**External data is `unknown`** — API responses, localStorage/sessionStorage, URL parameters — and is narrowed with a type guard before it reaches state. Props and state are typed by TypeScript and need no `unknown`. External API types are defined as the API really behaves and converted internally.

**Props Design**: a long props list, mostly optional props, or deeply nested props are signals to split the component, add defaults, or use composition or Context (`coding-principles`: sizes are signals, not limits). Props types are always explicit; components do not depend on global state or context without need.

## Coding Conventions

- **Function components only**; class components are prohibited (exception: Error Boundary). Logic reuse and dependency injection go through custom hooks
- Tests, styles and related files are co-located with the component; structure follows the project's component hierarchy
- State: `useState` locally, Context for tree-wide state, the project's server-state library for API data when it has one; immutable updates (`setUsers(prev => [...prev, newUser])`, never mutate then set)
- 3+ function parameters → one object parameter
- **Environment variables**: `process.env` does not work in the browser; use the build tool's system, which exposes only variables with its public prefix (Vite: `import.meta.env.VITE_*`), read through one configuration module
- **Client-side security**: all frontend code is public. No API keys, tokens or secrets in frontend code or its environment variables — the backend holds them and the frontend calls it. No `.env` in Git; no sensitive information in error messages or logs
- Delete code your change leaves unused and debug `console.log()`; no commented-out code; comments say "why", with no history

## Error Handling

**Absolute Rule**: Error suppression prohibited. Every error is either handled — and logged once, where it is handled — or propagated to the layer that handles it. No unconditional fallback (`catch { return defaultValue }`).

- **Render errors**: not caught locally; an Error Boundary (mandatory) catches them and shows fallback UI
- **Event handlers and async code** are outside any Error Boundary: they catch, log and set the error state themselves; propagating from them leaves an unhandled rejection
- **Layers**: custom hooks propagate domain errors (`AppError` subclasses) as-is; the API layer converts fetch errors to domain errors
- Errors may be expressed as a `Result<T, E>` union for explicit handling
- **Effect race/cleanup**: guard `useEffect` data fetches against out-of-order responses and post-unmount state updates — abort or ignore stale results (`AbortController` or a mounted flag), or use a server-state library that cancels and dedupes. `try-catch` alone does not cover this: a stale response is not an error, so nothing throws and the older result overwrites the newer one.
