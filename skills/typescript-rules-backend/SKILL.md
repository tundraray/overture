---
name: typescript-rules-backend
description: This skill provides backend TypeScript development rules including functions-over-classes design, NestJS/TypeORM patterns, layered error handling, streaming, and memory management. Automatically loaded when implementing backend TypeScript services, APIs, or when "NestJS", "backend TypeScript", "API service", "TypeORM", or "server-side TypeScript" are mentioned.
---

# TypeScript Development Rules (Backend)

General code and error rules are `coding-principles` and `ai-development-guide` (Fail-Fast Fallback Design Principles); this skill adds what the backend changes.

## Basic Principles

- **Functions over classes**: pure functions and composition; classes only where the framework requires them (NestJS controllers/services, TypeORM entities). Non-NestJS modules take dependencies through factory function parameters

## Type Safety

**Absolute Rule**: `any` is prohibited. Alternatives in order: `unknown` + type guards → generics → union/intersection types → type assertion (last resort, only when the type is certain and documented). Repeated assertions signal a type mismatch to fix at its source.

- Request bodies and message-queue payloads arrive as `unknown` and are validated (Zod/class-validator) before processing
- Environment variables and configuration are validated once at startup into a typed config module — fail fast on missing values; business logic never reads `process.env`
- ORM result types are trusted; raw query results are validated
- Deeply nested DTOs or generic services with many type parameters signal a design to reconsider

## Coding Conventions

**NestJS**: thin controllers (validate, call service, return); business logic in services, which inject repositories, not raw connections; auth, rate limiting, logging and transformation in guards, interceptors, pipes or middleware.

**TypeORM**: schema changes only through migrations, never `synchronize: true` in production; repository methods first, QueryBuilder for complex joins/aggregations; relations explicitly lazy or eager, no N+1 queries.

## Error Handling

1. **API layer** (controllers/middleware): maps service errors to HTTP status codes in one consistent error format, and logs the error once with request context (method, path, user ID, correlation ID) through the project's structured logger
2. **Service layer**: throws domain errors (ValidationError, NotFoundError, ConflictError) with context: what was being done, with what data
3. **Repository layer**: converts database errors to domain errors; retries a transient failure only where the Design Doc specifies it

No log-and-rethrow: add context and propagate with `{ cause: error }`. Error classes extend an `AppError(message, code, statusCode = 500, options)` base that passes `options.cause` to `Error`: ValidationError(400), NotFoundError(404), ConflictError(409), ApiError(502).

## Streaming and Memory Management

- Streams for files, large result sets and bulk operations, through `pipeline()` from `stream/promises`; large result sets are paginated
- Event listeners are removed in shutdown hooks (`onModuleDestroy`); every external connection (HTTP, DB, Redis) has an explicit timeout
- Cache at the service layer: a shared store when state spans instances
