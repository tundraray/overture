---
name: typescript-rules
description: This skill provides React/TypeScript frontend development rules including type safety, component design, state management, and error handling. Automatically loaded when implementing React components, TypeScript code, frontend features, or when "React component", "TypeScript types", "state management", or "Props design" are mentioned.
---

# TypeScript Development Rules (Frontend)

## Type Safety

**Absolute Rule**: `any` is prohibited. Alternatives in order: `unknown` + type guards → generics → union/intersection types → type assertion (last resort, only when the type is certain). Repeated assertions signal a type mismatch to fix at its source.

**External data is `unknown`** — API responses, user input, localStorage/sessionStorage, URL parameters — until it is validated once at the boundary, with the project's schema library or a type guard; its type is never asserted. When a schema exists, derive the type from it. External API types match how the API really behaves and are converted internally.

**Domain types**: end a switch over a discriminated union in a `never` check. Brand identifiers that share a structure.

**Props**: always explicitly typed. A long, mostly optional or deeply nested props list signals a split, defaults, composition or Context. When props pass through components that do not use them, use composition, Context or the project's state management. Components do not depend on global state or context without need.

## Coding Conventions

- **Function components only**; class components only for an Error Boundary. Logic reuse and dependency injection go through custom hooks. When a component renders, fetches and decides business rules, split the view, the data hook and the logic
- State: `useState` locally, Context for tree-wide state, the project's server-state library for API data when it has one; updates are immutable (`setUsers(prev => [...prev, newUser])`)
- **Environment variables**: `process.env` does not work in the browser; use the build tool's public-prefixed variables (Vite: `import.meta.env.VITE_*`) through one configuration module
- **Client-side security**: all frontend code is public — no API keys, tokens or secrets in it or its environment variables; the backend holds them
- Run the project's own scripts with the package manager that `packageManager` in package.json names

## Error Handling

- **Render errors**: an Error Boundary (mandatory) catches them and shows fallback UI
- **Event handlers and async code** are outside any Error Boundary: they catch, log and set error state themselves
- **Layers**: custom hooks propagate domain errors (`AppError` subclasses) as-is; the API layer converts fetch errors to domain errors. A `Result<T, E>` union may express errors explicitly
- **Effect race/cleanup**: guard `useEffect` fetches against out-of-order responses and post-unmount updates — `AbortController`, a mounted flag, or a server-state library that cancels and dedupes. `try-catch` does not cover this: a stale response throws nothing and overwrites the newer result
