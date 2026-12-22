---
name: mermaid-diagrams
description: This skill governs how Mermaid diagrams in PRD, UXRD, Design Doc, and ADR documents are drawn and checked — rendering target, redraw test, four-colour palette, optional path animation, C1–C4 levels, runtime flow diagrams, syntax to avoid, and the render check script. Automatically loaded when creating, revising, or reviewing a document that contains Mermaid diagrams, or when "mermaid", "diagram", "схема", "C1-C4", "C4 model", "sequence diagram", "data flow diagram", or "redraw test" are mentioned.
---

# Mermaid Diagrams

**In scope**: every Mermaid block in a document produced by the overture flow. The C1–C4 levels and runtime flows apply to the Design Doc and are specified in [references/c4-levels.md](references/c4-levels.md).

## 1. Rendering target

- **Mermaid 11.x** in a browser Markdown viewer; no Mermaid 12-only syntax. The render check pins **11.16.1** (section 8); a diagram that fails it is broken.
- Verified on 11.16.1: expanded shapes `id@{ shape: cyl, label: "…" }`, edge IDs `A e1@--> B` with `class e1 …`, sequence `box`, typed participants `X@{ "type": "database" }`, `rect`, `autonumber`, `activate` / `deactivate`, `alt` / `else`, `Note over A,B`.
- Unsure whether a feature renders → render it alone in a scratchpad probe `.md` and look at the PNG; unverified syntax stays out.

## 2. Diagram first

- **Diagrams restate established facts** (code, PRD, the document's own tables), and every identifier is verified there before it is drawn. Invent no step, edge, or participant; a leg nobody has described is an open question.
- **One `> **Why** — …` callout per diagram at most.** No legends for colours, shapes, or animation.

## 3. Redraw test

A diagram can be redrawn from memory at a whiteboard in two minutes and still say the same thing.

- **Node budget.** A C-level diagram keeps its level's budget in `references/c4-levels.md`; any other flowchart ≤ 10 nodes. Over the limit → split into two diagrams (write side / read side), never shrink the font.
- **Label length.** A node is a name plus at most one short role line (`threads<br/>owns the thread list`); fields, paths, method names, and sentences go into tables or prose. Edge labels are 1–4 domain words.
- **No step codes** (`W1`, `S3`) on edges or in prose. When order matters, the step number sits in the node: `1 · ThreadsController`.
- **Single flow direction**, the main path straight, side effects off to the side. Declare nodes in main-path order; invisible links (`a ~~~ b`) fix the order when needed.
- **Sequential calls are a numbered chain**, never a star (it reads as parallel branches).
- **One question, one diagram.** Pictures that answer the same question are one diagram, within the node budget. Two independent entry points (an event that writes, a request that reads) stay separate, each drawn with the shared store.
- **Shapes carry meaning only:** box = service or component, cylinder `[( )]` = store, stadium `([ ])` = external system or person, diamond = decision, stadium with `▶` = entry.

## 4. Palette and frontmatter

Four colours, the same meaning on screen and on a whiteboard:

| Colour | Node | Edge | Meaning |
|---|---|---|---|
| black | fill `#eef1f5`, stroke `#4b5563` | `#6b7280` 1.5px | exists, unchanged |
| red | fill `#fde8e8`, stroke `#dc2626` | write path: base `#f4a5a5` 2px, lit `#991b1b` 6px | node changed; edge writes |
| blue | — | read path: base `#9ec1f7` 2px, lit `#1d4ed8` 6px | edge reads |
| green | fill `#e6f4ea`, stroke `#16a34a` | — | node new |

- **Change is shown by node colour only**, never `[NEW]` / `[MODIFY]` text. No fifth colour: a risk or decision path is a dashed black edge with a label.
- Every diagram carries the `config:` block below; only a flowchart sets `curve`. Its nodes take the classes below.

```mermaid
---
title: "C2 · Containers — threads"
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: "#eef1f5"
    primaryBorderColor: "#4b5563"
    primaryTextColor: "#1a1a1a"
    lineColor: "#6b7280"
  flowchart:
    curve: step
---
flowchart LR
    entry(["▶ user opens the chat"]) --> web["web<br/>chat shell"]
    web e1@-->|"list threads"| api["api<br/>threads"]
    api e2@-->|"read threads"| db[("Postgres")]
    classDef entry fill:#ffffff,stroke:#1f2937,stroke-width:1.5px,color:#1a1a1a
    classDef changed fill:#fde8e8,stroke:#dc2626,stroke-width:2px,color:#1a1a1a
    classDef new fill:#e6f4ea,stroke:#16a34a,stroke-width:2px,color:#1a1a1a
    classDef unchanged fill:#eef1f5,stroke:#4b5563,stroke-width:1.5px,color:#1a1a1a
    classDef read stroke:#9ec1f7,stroke-width:2px
    class entry entry
    class web changed
    class api new
    class db unchanged
    class e1,e2 read
```

## 5. Path animation

Optional. When you animate a diagram, read [references/path-animation.md](references/path-animation.md) first.

## 6. Runtime flow diagrams

- **The sequence diagram is the flow.** Each runtime flow has a **Starts when** line and its diagram.
- **One message per step.** Every `alt` / `else` branch ends with its own return; no return follows the `end`.
- **Row state as a note.** Row state reads best as `Note over Writer,Store: …` rather than a reply from the store (`DB-->>Service`). Declare the store as `participant DB@{ "type": "database" } as Postgres`.
- **One journey shape per document** (client → api → store, note, api → client); a flow that never reaches the store (a validation rejection, a cache hit) ends where its behaviour ends.
- **Platform participants in a `box`**; an external system's message goes before a coloured `rect`, never inside it.

## 7. Do not use

The first two rows break the render; the rest are style.

| Don't | Why |
|---|---|
| actor menus `link X: label @ url` | crash 11.16.1 on typed participants |
| `;` or `#` inside sequence messages or notes | parse error / comment |
| a subgraph with its own `direction` that outside arrows target; `A --> subgraphId` | arrows land on the frame border; attach to a node inside |
| `fontFamily` / `fontSize` in `themeVariables` | no custom fonts |
| `sequence: mirrorActors: false` | lifelines look cut off |
| links in diagrams (`click … href`, `<a href>`, `[x](y)` in labels) | dead in the sandbox or plain text |
| tooling or delivery as nodes (`pnpm build`, a migration run, a deploy, a team) | diagrams draw the running system; delivery is in the work plan |
| UML `classDiagram` for C4; ASCII box art | fails the redraw test / not rendered (an ASCII sketch of the interface is the one exception) |
| C4 type tags in labels (`[Container]`, `[Person]`) | the level is in the title |

## 8. Render check

`${CLAUDE_PLUGIN_ROOT}/skills/mermaid-diagrams/scripts/check-mermaid.mjs`:

```
node check-mermaid.mjs <doc.md> <outdir>
```

- `<outdir>` is in the session scratchpad, never in the repository. First use installs `@mermaid-js/mermaid-cli` (Mermaid 11.16.1) into `<outdir>/../mmdc` (needs `npm` and network once).
- It renders every Mermaid block to SVG and PNG and fails on a block that does not render or an actor menu. It prints each sequence message's `data-id`.
- Everything else it reports is a warning and does not fail the run.

**Run it once the diagrams are written**, and look at the PNG of at least one C-level diagram and one runtime flow. When it cannot run, say so in the response; never report diagrams as checked when they were not.

## 9. Revisions

A revision that changes a diagram re-runs the render check.
