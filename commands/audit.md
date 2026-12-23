---
name: audit
description: Interactive codebase audit to find and remove dead code and suspicious areas
argument-hint: [scope path or keyword]
---

**Command Context**: Interactive dead-code detection and cleanup. You orchestrate code-explorer → user review → cleanup-executor, passing each step only the previous step's JSON.

Load `${CLAUDE_PLUGIN_ROOT}/skills/workflow-orchestration/SKILL.md`.

Target scope: $ARGUMENTS

## Step 1: Scan

```
subagent_type: code-explorer
prompt: query: what in this codebase is unused or dead?; breadth: thorough; scope_hint: [user scope, if any]; exclude: node_modules, dist, build, vendor, .git
```

Returns `findings[]` (`id`, `category`, `name`, `files`, `confidence`, `signals`, `notRuledOut`) and `coverage`. Each finding needs `confidence` and `signals`; areas in `coverage.notSearched` are not "clean". Zero findings → report a clean codebase and exit.

## Step 2: Interactive Review

One finding per AskUserQuestion, highest `confidence` first (up to 3 of the same category and confidence may share a question; never mix categories):

```
Finding: [name] — [category], confidence [confidence]
Files: [files]
Evidence: [signals]
Not ruled out: [notRuledOut, or "nothing"]
```

Options: **Delete**, **Deprecate** (mark, do not delete), **Keep** (in use), **Unsure** (defer). Then show the decisions grouped by these four.

## Step 3: Confirm Cleanup (mandatory stop)

AskUserQuestion: "Ready to proceed: create a safety branch `cleanup/audit-YYYY-MM-DD`, delete [N] files/exports, update imports in [M] consumer files." Options: **proceed**, **abort** (show the decisions and exit), **modify selections** (back to Step 2).

## Step 4: Clean Up

```
subagent_type: cleanup-executor
prompt: Execute safe cleanup of confirmed dead code.
Approved items: [JSON of the "Delete" items]
Project root: [path]
Build command: [detected or user-provided]
Test command: [detected or user-provided]
```

Items marked **Deprecate** → task-executor in Fix Mode with `requiredFixes`: one `{location, issue: "deprecate", fix: "@deprecated <date> <reason>"}` per item.

## Step 5: Report

The branch; tables of removed, not removed (`notRemoved`, with reason), deprecated and deferred items (file, category); build and test status; next step: review and merge the branch.
