---
name: typescript-rules-backend
description: This skill provides backend TypeScript development rules including functions-over-classes design, NestJS/TypeORM patterns, layered error handling, streaming, and memory management. Automatically loaded when implementing backend TypeScript services, APIs, or when "NestJS", "backend TypeScript", "API service", "TypeORM", or "server-side TypeScript" are mentioned.
---

# TypeScript Development Rules (Backend)

## Basic Principles

- **Functions Over Classes**: Prefer pure functions and function composition. Use classes only when the framework requires it (NestJS controllers/services, TypeORM entities)
- **Comments**: why, not what; no development history

## Type Safety

**Absolute Rule**: `any` type is completely prohibited.

**`any` Type Alternatives (Priority Order)**
1. **`unknown` Type + Type Guards**: Use for validating external input (API request bodies, environment variables, message queue payloads)
2. **Generics**: When type flexibility is needed across services
3. **Union Types / Intersection Types**: Combinations of multiple types
4. **Type Assertions (Last Resort)**: Only when type is certain and documented

**Type Safety in Backend Implementation**
- **API Request Bodies**: Always receive as `unknown`, validate with Zod/class-validator before processing
- **Environment Variables**: Treat as `unknown`, validate at startup — fail fast on missing required values
- **Database Query Results**: Trust ORM type mappings; validate raw query results
- **Message Queue Payloads**: Treat as `unknown`, validate with schema before processing
- **Configuration Files**: Validate at application startup, not at usage sites

**Type Complexity Management**
- **DTO Design**: Prefer flat DTOs; deep nesting is a signal to split into composition (`coding-principles`: sizes are signals, not limits)
- **Generic Services**: Many type parameters signal a design to reconsider
- **Type Assertions**: Repeated assertions signal a type mismatch to fix at its source

## Coding Conventions

**Function Design**
- **0-2 parameters maximum**: Use object for 3+ parameters

**NestJS Patterns (when using NestJS)**
- **Controllers**: Thin — validate input, call service, return response. No business logic
- **Services**: Business logic lives here. Inject repositories, not raw database connections
- **Guards/Interceptors/Pipes**: Cross-cutting concerns — auth, logging, validation, transformation. Authentication/authorization and rate limiting are guards/middleware, not inline checks in controllers or service logic

**TypeORM Patterns (when using TypeORM)**
- **Migrations**: Always use migrations for schema changes. Never use `synchronize: true` in production
- **Query Builder**: Prefer repository methods. Use QueryBuilder only for complex joins/aggregations
- **Relations**: Define as lazy or eager explicitly. Avoid N+1 queries

**Dependency Injection**
- **Factory Functions**: For non-NestJS modules, use factory functions that accept dependencies as parameters

**Environment Variables**
- **Centralize configuration**: Single config module/service that validates at startup and exports typed config
- **Never access `process.env` directly** in business logic — always go through config layer

## Error Handling

**Absolute Rule**: Error suppression prohibited. Every error is either handled — and logged once, where it is handled — or propagated to the layer that handles it.

**Layered Error Handling (Backend)**

1. **API Layer (Controllers/Middleware)**
   - Catch service errors, map to HTTP status codes
   - Return consistent error response format
   - Log the error here, once, with request context (method, path, user ID)

2. **Service Layer (Business Logic)**
   - Throw domain-specific errors (ValidationError, NotFoundError, ConflictError)
   - Include context in error messages (what was being done, with what data)

3. **Repository Layer (Data Access)**
   - Convert database errors to domain errors
   - Retry a transient failure only where the Design Doc specifies the retry; otherwise propagate it

**No log-and-rethrow**: every layer would log the same error again. Add context and propagate with `{ cause: error }`; the API layer logs it once.

**Custom Error Classes**: an `AppError(message, code, statusCode = 500, options)` base that passes `options.cause` to `Error`; purpose-specific: ValidationError(400), NotFoundError(404), ConflictError(409), ApiError(502).

**Structured Logging**
- Use the project's structured logger — not `console.log`
- Include correlation IDs for request tracing

## Streaming and Memory Management

- Use Node.js streams for files, large database result sets, and bulk operations; prefer `pipeline()` from `stream/promises` over `.pipe()`
- Clean up event listeners in service shutdown hooks (`onModuleDestroy`)
- Set explicit timeouts on all external connections (HTTP, DB, Redis)

## Performance

- **Database queries**: avoid N+1 queries, paginate large result sets
- **Caching**: at the service layer — a shared store when state spans instances, in-memory only for a single instance
