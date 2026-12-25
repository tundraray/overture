---
name: ai-development-guide
description: This skill provides technical decision criteria, anti-pattern detection, and debugging techniques for whoever writes or fixes code. Automatically loaded when making technical decisions, detecting code smells, tracing a failure to its root cause, or when patterns like "code smell", "anti-pattern", "technical debt", or "root cause" are mentioned.
---

# AI Developer Guide - Technical Decision Criteria and Anti-pattern Collection

## Technical Anti-patterns (Red Flag Patterns)

Stop and reconsider the design on any of these:

1. The same logic written a second time
2. Several responsibilities in one file, or the same content defined in several files
3. A change made without checking its dependencies
4. Code disabled with comments
5. Error suppression, or bypassing type systems, validation or contracts to silence an error
6. A "make it work for now" patch or a symptomatic fix that leaves the root cause
7. Building on a technology behaviour that no minimal check has proved

## Fail-Fast Fallback Design Principles

- No unconditional fallbacks: never return a default value on error; failures stay visible, and a re-thrown error keeps the original as `cause`
- A fallback exists only when the Design Doc approves it with a business reason, logs the error with full context, and its activation is monitored
- The infrastructure layer throws upward and makes no business decisions; the application layer decides per business requirements
- Log an error once, where it is finally handled

**Design review triggers**: a 3rd error handler in one feature; several or nested error-handling blocks in one function; a handler that returns a default without logging.

## Code Duplication

Before implementing, search for similar functionality by domain and responsibility, and reuse or extend it. On the second occurrence of the same logic, reuse or extract it when both places change for the same reason. Leave code that only looks alike.

## Debugging Techniques

Name the root cause before fixing. Isolate it with a minimal reproduction. Undo a fix that did not help before you try the next one.

## Situations Requiring Technical Decisions

- **Performance vs readability**: readability unless a measured bottleneck exists

## Implementation Completeness Assurance

### Impact Before Change
Before changing code whose callers are unknown, resolve its consumers.

### Finished Change
A change is finished when everything in the part that depends on it is updated, integration and E2E tests included. When you replace code, delete the old code unless the design keeps it. Never make a check pass by loosening its configuration; when the change itself calls for a looser setting, name it and the reason in your response. Never branch on the test environment in production code. Report that something cannot be done only after you tried it, with the error it gave.

### Comments
A comment says in one short line what the code does. Reasons, history and document IDs stay in the documents. A suppressed check is the one place that states its reason.

### Clean Workspace
Work in the folder you were given. When your work ends, stop every process you started and remove every temporary file or copy you made that your response does not name. Undo your own work by editing it; run no git command that discards or moves uncommitted changes.

### Running the Application
Before you start the application, read the project's `verify` or `run-*` skill: the `.claude/skills/` nearest the changed files first, then the root one. Take the start steps, the test account and the checks from it. When there is none, use the README and the manifests. Before you write, delete or send through the application, check where the data goes; when it can change production data or reach a real person, do not do it and say so. While you check a change there, a console error or failed request the change causes is a defect. When the change saves data, read it back after a reload.

### Unused and Broken Code
Within the code the phase changes, code this work leaves unused is deleted, and code that does not work is fixed or replaced rather than patched around. Unused code and unrelated defects outside it are reported, not touched.
