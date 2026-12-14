---
name: type-safety-standards
description: Frontend type safety patterns for React/TypeScript including runtime validation with Zod, discriminated unions, branded types, type guards, and performance optimization. Automatically loaded when implementing API integrations, form handling, state management with strict typing, or when "Zod schema", "type guard", "branded type", "runtime validation", or "discriminated union" are mentioned.
---

# Frontend Type Safety Standards

Type safety patterns; general TypeScript/React rules are `typescript-rules`.

## Runtime Validation

- Validate at trust boundaries: API responses, user input, URL parameters, localStorage, any external source. External data enters as `unknown`
- Derive types from Zod schemas (`z.infer<typeof Schema>`), co-located with the schema — never declared separately
- Never `as`-assert external data; validate it (`safeParse`, or an `asserts value is T` function for reusable checks)
- Switches over a discriminated union end in a `never` exhaustiveness check
- Structurally identical domain identifiers (`UserId`, `WorkspaceId`) are branded types

## Zod Performance

| Validation Frequency     | Schema Complexity    | Strategy                              |
| ------------------------ | -------------------- | ------------------------------------- |
| Once per page load       | Simple (<10 fields)  | Full validation                       |
| Once per page load       | Complex (50+ fields) | `.pick()` for the critical path       |
| Multiple times (list)    | Any                  | `.pick()` or cache results            |
| Real-time (10+ per sec)  | Any                  | Cache + lazy validation               |
| High-frequency (60+/sec: drag, scroll, animation) | Any | Skip Zod, use manual type guards |

- Define schemas at module level, never inside the validating function
- `z.coerce.*` for type conversion, not `refine` + `transform`
- Validate at boundaries only, not again inside the app
