---
name: technical-spec
description: This skill provides technical design rules including environment variable management, architecture design, and build/testing commands. Automatically loaded when discussing architecture, environment variables, build commands, or when "tech stack", "architecture pattern", "environment config", or "build command" are mentioned.
---

# Technical Design Rules

## Basic Technology Stack Policy

TypeScript-based application implementation. Architecture patterns should be selected according to project requirements and scale.

## Environment Variables

- Obtain environment variables through the configuration layer, never by direct `process.env` reference
- `.env` files stay out of Git; secrets never appear in logs or error messages

## Build and Testing

Commands come from the project's own scripts — `package.json`, run with the package manager its `packageManager` field names — or from project-context; never assume another project's script names.

### Quality Check Requirements

Quality checks are mandatory at the end of every plan phase and at the end of the feature, run by `quality-fixer` in this order (`quality-fixer`, "Workflow"):

- **Phase 1: Static Analysis** — the lint/format script, the type check, and the unused-export and circular-dependency checks when the project has them
- **Phase 2: Build Verification** — the build script
- **Phase 3: Testing** — the test script, as far as the gate's scope asks (`quality-fixer`, "Scope"): the unit tests of the changed files at the end of a plan phase; the whole suite, and the coverage script when the project has one, once at the end of the feature
- **After a fix** — the failed check runs again, then the checks that had passed before it, so a fix made for a test did not break an earlier phase

### Troubleshooting

- **Port in use or hanging test processes**: stop the leftover runner processes (the project's cleanup script, when it has one)
- **Stale results**: re-run with the test runner's cache cleared
- **Dependency errors**: Clean reinstall dependencies

### Coverage Requirements

- Coverage is read as a map of untested logic, not a target (`testing-principles`, Coverage Standards)
- A threshold the project's own CI enforces is met; this skill sets none of its own
