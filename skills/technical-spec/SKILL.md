---
name: technical-spec
description: This skill provides technical design rules including environment variable management, architecture design, and build/testing commands. Automatically loaded when discussing architecture, environment variables, build commands, or when "tech stack", "architecture pattern", "environment config", or "build command" are mentioned.
---

# Technical Design Rules

## Basic Technology Stack Policy

TypeScript; architecture fits the project's requirements and scale.

## Environment Variables

- Read environment variables through the configuration layer, never by direct `process.env` reference
- `.env` files stay out of Git; secrets never appear in logs or error messages

## Build and Testing

Commands come from the project's own scripts — `package.json`, run with the package manager its `packageManager` field names — or from project-context; never assume another project's script names. Quality checks run at the end of every plan phase and once per feature, in the order and scope of `quality-fixer` ("Workflow", "Scope"). Coverage follows `testing-principles`, Coverage Standards.
