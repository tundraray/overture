---
name: code-navigation
description: This skill governs how to locate code — using LSP for anything that follows a symbol through the codebase, and text search only to reach a first anchor or where no symbol exists. Automatically loaded when finding where a symbol is defined, finding usages or call sites, assessing rename impact, or when "navigate", "find usages", "call sites", "references", "where is X defined", or "impact of renaming" are mentioned.
---

# Code Navigation

## Load LSP First

`LSP` is a deferred tool. When the task touches code, make `ToolSearch` with `select:LSP` the first tool call of the run, before any search or read (skip when `LSP` is already in the tool list). If `ToolSearch` is unavailable or returns nothing, use text search and say so in the result.

## The Rule

**Text search reaches a first anchor. LSP follows the symbol from there.**

Grep also returns comments, strings and same-named symbols and misses aliased imports; `findReferences` returns exactly the uses the compiler resolves. Every LSP operation needs a 1-based `filePath`, `line`, `character`, so a lookup from a bare name starts with one Grep or Glob:

```
1. Anchor      Grep "class OrderService"  →  src/orders/service.ts:42
2. Traverse    LSP findReferences at 42:7 →  every resolved use
```

## Tool by Question

| Question | Tool / operation |
|----------|------------------|
| Where is it defined? | LSP `goToDefinition` |
| What uses it; what breaks on rename or change? | LSP `findReferences`, then read each site |
| Who calls it / what does it call? | LSP `prepareCallHierarchy` → `incomingCalls` / `outgoingCalls` |
| What implements this interface? | LSP `goToImplementation` |
| Its type or doc? | LSP `hover` |
| What is declared in this file? | LSP `documentSymbol` |
| A symbol named roughly X? | LSP `workspaceSymbol` with a non-empty `query`, any file of the language as position |
| Files matching a name pattern | Glob |
| A literal string, config key, template variable, log format, TODO | Grep |

Before you change, rename or delete an exported symbol, run `findReferences` on it, tests included.

## When LSP Gives Nothing

When an operation returns an error, try it once more. Then use text search for that symbol only, and go back to LSP for the next one.

Text search answers a symbol question only for a reason recorded with the finding: LSP returned nothing or only the declaration for a symbol that has uses (`"findReferences returned 0 for OrderService at service.ts:42"`), no server for the file type, an operation error (its text), or `LSP` not loadable.

A text result on a symbol question is a **candidate set, not an answer**: read each hit and discard comments, strings and same-named symbols from other modules. Report counts with their source — "7 call sites (findReferences)" and "23 matches (grep)" are different claims.

## Delegating a Wide Search

For agents other than `code-explorer`: when a lookup exceeds the agent's own scope — every caller across the repository, all consumers of a contract, files outside the paths handed to it — spawn `code-explorer` instead of sweeping:

```
subagent_type: code-explorer   # or <plugin>:code-explorer, as the Agent tool lists it
prompt: "query: <what to locate>; breadth: focused|medium|thorough"
```

When you use its result, keep LSP results apart from text matches (`resolvedBy`, `confidence`). Spawn only `code-explorer`; other agents route through the orchestrator.

## Escalation

When your next action depends on the answer, stop with your response's own blocking status and report what was found if:

- no LSP server covers a file type central to the task and the answer needs resolution text cannot give (e.g. rename impact in that language)
- LSP and text search disagree on whether a symbol is used and the difference changes the action — report both counts
- a symbol resolves into generated or vendored code, so the real definition lives in a generator or upstream package
