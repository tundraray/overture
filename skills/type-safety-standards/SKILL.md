---
name: type-safety-standards
description: Frontend type safety patterns for React/TypeScript including runtime validation with Zod, discriminated unions, branded types, type guards, and performance optimization. Automatically loaded when implementing API integrations, form handling, state management with strict typing, or when "Zod schema", "type guard", "branded type", "runtime validation", or "discriminated union" are mentioned.
---

# Frontend Type Safety Standards

> **Scope**: This skill covers type safety *patterns and techniques*. For general TypeScript/React rules (component design, state management, error handling), see `typescript-rules`.

## Runtime Validation

- Validate at trust boundaries: API responses, user input, URL parameters, localStorage, and any external data source. External data enters as `unknown`.
- Derive TypeScript types from Zod schemas (`z.infer<typeof Schema>`) and co-locate schema and type — never declare the type separately.
- Never `as`-assert external data to a type; validate it (`safeParse`, or an `asserts value is T` function for reusable checks).
- Switches over a discriminated union end in a `never` exhaustiveness check.
- Domain identifiers that are structurally identical (`UserId`, `WorkspaceId`) are branded types.

## Zod Performance

| Validation Frequency     | Schema Complexity    | Strategy                              |
| ------------------------ | -------------------- | ------------------------------------- |
| Once per page load       | Simple (<10 fields)  | Full validation                       |
| Once per page load       | Complex (50+ fields) | Use `.pick()` for critical path       |
| Multiple times (list)    | Any                  | Use `.pick()` or cache results        |
| Real-time (10+ per sec)  | Any                  | Cache + lazy validation               |
| High-frequency (60+/sec: drag, scroll, animation) | Any | Skip Zod, use manual type guards |

- Define schemas at module level, never inside the function that validates.
- Use `z.coerce.*` for type conversion instead of `refine` + `transform`.
- Validate at boundaries only, not again inside the app.
