---
name: coding-principles
description: This skill provides language-agnostic coding principles for maintainability, readability, and quality. Automatically loaded when implementing features, refactoring code, reviewing code quality, or when the user mentions "clean code", "best practices", "code quality", or "maintainability".
---

# Language-Agnostic Coding Principles

## Size Signals

Sizes are signals to look again, not limits: past one, consider a split; keep the code as it is when splitting would make it harder to read.

- **Parameters**: 3 or more → group related ones into an object
- **Function length**: over ~50 lines
- **Nesting**: beyond 3 levels → early returns or extraction
- **File length**: over ~500 lines, or more than one primary responsibility

## Code Hygiene

- Delete code your change leaves unused; never comment code out (version control keeps it)
- Comments explain "why" and known limitations; no history, no restating the code
- Remove debug statements before committing
- Errors are handled or propagated with context, never swallowed; fail fast (`ai-development-guide`, Fail-Fast Fallback Design Principles)

## Security Principles

- Secrets live in environment variables or secret managers, never in code or commits
- Validate all external input; use parameterized queries
- Never log passwords, tokens or PII — mask or exclude them
- Least privilege; secure random generators for security-critical values; sensitive data encrypted at rest and in transit
