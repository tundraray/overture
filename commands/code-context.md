---
name: code-context
description: Record the project's architecture style and canonical patterns in its code system (docs/code-system/) through technical-designer
argument-hint: (no arguments - reads the codebase)
---

**Command Context**: Read the codebase and record its structure through `codebase-analyzer` and the technical designer in `docs/code-system/README.md` (Source, Style, Layer Map, Module Boundaries, Index) and `docs/code-system/patterns/*.md`. Plugin skill files are never edited; patterns a feature introduces come with its Design Doc.

## 1. Current State

! ls -la docs/code-system/ docs/code-system/patterns/ 2>/dev/null
! cat package.json | grep -E '"name":|"workspaces":'
! ls -d apps/* packages/* src 2>/dev/null

When `docs/code-system/` exists, read its README and patterns first: this run updates them.

Designer by what the codebase holds: frontend-only → `technical-designer-frontend`; backend or general → `technical-designer`; fullstack → both, backend first, each writing its own side's layers, boundaries and patterns into the same README.

## 2. Facts

```
subagent_type: codebase-analyzer
prompt: "Task: gather architecture facts for the project code system — the whole codebase, not a feature. Report: the layers as the code has them and the direction calls take between them; module or package boundaries, what each owns and how it is exposed; structures that recur in two or more places (how a handler reaches a service, how a service reaches data, how errors cross a boundary, how a module is registered) with the path of the implementation that embodies each; and, when docs/code-system/ exists, `conformance` against it. Facts with file:line, no proposals. [SYSTEM CONSTRAINT] This agent operates within /code-context command scope. Read only; write nothing."
```

## 3. Record

| Facts | Go to |
|---|---|
| packages read, date, reference architecture or framework convention followed | README → Source |
| layers and call direction | README → Layer Map |
| boundaries, what each owns and exposes | README → Module Boundaries |
| each recurring structure and its canonical path | `patterns/{name}.md` (Problem, Shape, Reference, Not For), listed in README → Index |

```
subagent_type: technical-designer   # technical-designer-frontend for the frontend layer
prompt: "Part: code-system. Task: run only the `code-system` skill's Part A Workflow — no Design Doc this run. Record the project's architecture in docs/code-system/: README.md (Source, Style, Layer Map, Module Boundaries, Index) and one patterns/{name}.md per structure the code already uses in two or more places, following code-system-template.md and the code-system skill. Facts: [codebase-analyzer JSON]. The facts are the source: record what the code does, cite a framework convention instead of restating it, and write the Style in the project's own words from what the layers and boundaries show. A pattern used once is not recorded. No code in any file. If the files exist, update them and keep what the facts do not change. Return documents[] with every file written. [SYSTEM CONSTRAINT] This agent operates within /code-context command scope. Write only under docs/code-system/; no Design Doc, no ADR."
```

## 4. Verify and Report

Read the returned files and confirm: every recurring structure in the facts has a pattern file or was dropped as used once; every Reference path exists; nothing is both cited and restated; no code. Show the paths and a short summary of Source, Style, the layers and the pattern index. Revisions go back through the designer in update mode.
