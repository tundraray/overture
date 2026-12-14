---
name: mermaid-diagrams
description: This skill governs how Mermaid diagrams in PRD, UXRD, Design Doc, and ADR documents are drawn, animated, and checked — rendering target, redraw test, four-colour palette, path animation, C1–C4 levels, runtime flow diagrams, syntax to avoid, and the render check script. Automatically loaded when creating, revising, or reviewing a document that contains Mermaid diagrams, or when "mermaid", "diagram", "схема", "C1-C4", "C4 model", "sequence diagram", "data flow diagram", or "redraw test" are mentioned.
---

# Mermaid Diagrams

**In scope**: every Mermaid block in a document produced by the overture flow. The C1–C4 levels and runtime flows apply to the Design Doc and are specified in [references/c4-levels.md](references/c4-levels.md).

## 1. Rendering target

- **Mermaid 11.x** in a browser Markdown viewer; no Mermaid 12-only syntax. The render check pins **11.16.1** (section 8); a diagram that fails it is broken.
- Verified on 11.16.1: expanded shapes `id@{ shape: cyl, label: "…" }`, edge IDs `A e1@--> B` with `class e1 …`, sequence `box`, typed participants `X@{ "type": "database" }`, `rect`, `autonumber`, `activate` / `deactivate`, `alt` / `else`, `Note over A,B`.
- Unsure whether a feature renders → render it alone in a scratchpad probe `.md` and look at the PNG; unverified syntax stays out.

## 2. Diagram first

- **Lead with the visual.** A section describing a structure, flow, or state change opens with its diagram; a sentence that only retells it is deleted.
- **Diagrams restate established facts** (code, PRD, the document's own tables), and every identifier is verified there before it is drawn. Invent no step, edge, or participant; a leg nobody has described is an open question.
- **One `> **Why** — …` callout per diagram at most.** No legends for colours, shapes, or animation. A line under a diagram says something the diagram cannot.

## 3. Redraw test

A diagram can be redrawn from memory at a whiteboard in two minutes and still say the same thing.

- **Node budget.** A C-level diagram keeps its level's budget in `references/c4-levels.md`; any other flowchart ≤ 10 nodes. Over the limit → split into two diagrams (write side / read side), never shrink the font.
- **Label length.** A node is a name plus at most one short role line (`threads<br/>owns the thread list`); fields, paths, method names, and sentences go into tables or prose. Edge labels are 1–4 domain words.
- **No step codes** (`W1`, `S3`) on edges or in prose. When order matters, the step number sits in the node: `1 · ThreadsController`.
- **Single flow direction**, the main path straight, side effects off to the side. Declare nodes in main-path order; invisible links (`a ~~~ b`) fix the order when needed.
- **Sequential calls are a numbered chain**, never a star (it reads as parallel branches).
- **Shared points make one diagram.** Pictures that share a node are one diagram, vertical when long. Pictures that share nothing stay separate, and so do two independent entry points (an event that writes, a request that reads), each drawn with the shared store.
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
- Every diagram of a document carries the **same frontmatter `config:` block** (`theme: base`, `look: classic`, the black `themeVariables` above, `primaryTextColor: "#1a1a1a"`); a flowchart also sets `curve: step`. Node classes: `entry` (white fill, stroke `#1f2937`), `changed`, `new`, `unchanged` per the table. The example in section 5 shows the full block.

## 5. Path animation

**Mandatory** on every flowchart that shows a path (C1–C4, data flows) and every runtime flow diagram, drawn in the same pass; skipped only on a diagram with no path (hierarchy, state machine, Gantt, dependency graph).

- **The path is continuous**: request and response legs are both drawn (client → api → store → api → client).
- **Order**: all write steps first, then all read steps; node step numbers follow it.
- **Contrast**: base edges pale and thin, the lit step dark and thick; width alone is not enough.

### Flowcharts

1. Give every path edge an ID: `web e1@-->|"list threads"| api`.
2. In frontmatter `themeCSS`, define keyframes **scoped to this diagram** (names are page-global): `lit_<id>` for write, `litr_<id>` for read.
3. N path steps, stride 1.2 s, cycle N × 1.2 s: lit `0%..(90/N)%`, off from `(100/N)%` with **explicit** base values (an empty off step is dropped and the edge fades).
4. One `classDef` per step: base colour + animation + delay `(k−1) × 1.2s`, applied with `class e1 w1`.
5. No `@{ animation: … }` on those edges; it fights the path animation.

```mermaid
---
title: "C2 · Containers — threads read path"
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
  themeCSS: |
    @keyframes litr_c2{0%,22.5%{stroke:#1d4ed8;stroke-width:6px}25%,100%{stroke:#9ec1f7;stroke-width:2px}}
---
flowchart LR
    entry(["▶ user opens the chat"])
    web["1 · web<br/>chat shell"]
    api["2 · api<br/>threads"]
    db[("Postgres")]
    entry --> web
    web e1@-->|"list threads"| api
    api e2@-->|"read threads"| db
    db e3@-->|"rows"| api
    api e4@-->|"thread page"| web
    classDef r1 stroke:#9ec1f7,stroke-width:2px,animation:litr_c2 4.8s linear 0s infinite
    classDef r2 stroke:#9ec1f7,stroke-width:2px,animation:litr_c2 4.8s linear 1.2s infinite
    classDef r3 stroke:#9ec1f7,stroke-width:2px,animation:litr_c2 4.8s linear 2.4s infinite
    classDef r4 stroke:#9ec1f7,stroke-width:2px,animation:litr_c2 4.8s linear 3.6s infinite
    classDef entry fill:#ffffff,stroke:#1f2937,stroke-width:1.5px,color:#1a1a1a
    classDef changed fill:#fde8e8,stroke:#dc2626,stroke-width:2px,color:#1a1a1a
    classDef unchanged fill:#eef1f5,stroke:#4b5563,stroke-width:1.5px,color:#1a1a1a
    class entry entry
    class web,api changed
    class db unchanged
    class e1 r1
    class e2 r2
    class e3 r3
    class e4 r4
```

### Sequence diagrams

Target each message line by its SVG `class="messageLine0|1"` and `data-id="iN"` from `themeCSS`:

```
.messageLine0[data-id='i3'],.messageLine1[data-id='i3']{animation:lit_s2 7.2s linear 1.2s infinite}
```

Notes, rects, and activations consume IDs, so take message IDs from the check script's printout (section 8). Off: `#37474f` 2px; lit: `#991b1b` write, `#1d4ed8` read.

## 6. Runtime flow diagrams

- **The sequence diagram is the flow.** Each runtime flow has a **Starts when** line and its diagram; text under it says only what the picture cannot (what is persisted, a failure no contract states).
- **One message per step.** Every `alt` / `else` branch ends with its own return; no return follows the `end`.
- **A store never replies.** Row state is a `Note over Writer,Store: …`, not `DB-->>Service`. Declare the store as `participant DB@{ "type": "database" } as Postgres`, so the render check sees it.
- **One journey shape per document** (client → api → store, note, api → client); a flow that never reaches the store (a validation rejection, a cache hit) ends where its behaviour ends. A reply without a request is a defect.
- **Platform participants in a `box`**; an external system's message goes before a coloured `rect`, never inside it.

## 7. Do not use

| Don't | Why |
|---|---|
| `fontFamily` / `fontSize` in `themeVariables` | no custom fonts |
| `sequence: mirrorActors: false` | lifelines look cut off |
| actor menus `link X: label @ url` | crash 11.16.1 on typed participants |
| links in diagrams (`click … href`, `<a href>`, `[x](y)` in labels) | dead in the sandbox or plain text; put a hidden code path under the diagram as a relative Markdown link |
| `;` or `#` inside sequence messages or notes | parse error / comment |
| tooling or delivery as nodes (`pnpm build`, a migration run, a deploy, a team) | diagrams draw the running system; delivery is in the work plan |
| a subgraph with its own `direction` that outside arrows target; `A --> subgraphId` | arrows land on the frame border; attach to a node inside |
| UML `classDiagram` for C4; ASCII box art | fails the redraw test / not rendered (a UXRD wireframe sketch is the one ASCII exception) |
| C4 type tags in labels (`[Container]`, `[Person]`) | the level is in the title |

`flowchart RL` mirrors a data-flow diagram so a system keeps its side across levels.

## 8. Render check

`${CLAUDE_PLUGIN_ROOT}/skills/mermaid-diagrams/scripts/check-mermaid.mjs`:

```
node check-mermaid.mjs <doc.md> <outdir>
```

- `<outdir>` is in the session scratchpad, never in the repository. First use installs `@mermaid-js/mermaid-cli` (Mermaid 11.16.1) into `<outdir>/../mmdc` (needs `npm` and network once).
- It renders every Mermaid block to SVG and PNG and fails on a syntax error, a section 7 violation, a path flowchart without scoped keyframes and animated path edges, and in sequence diagrams on a message without an animation rule, a rule hitting no message, non-increasing delays, a reply with no request, or a message sent by a store. It prints each message's `data-id`.
- It warns (does not fail) on a flowchart over its node budget, a node label over two lines, an edge label over four words, and runtime flows with different journey shapes.

**Run it before declaring a document done**, and look at the PNG of at least one C-level diagram and one runtime flow. When it cannot run, say so in the response; never report diagrams as checked when they were not.

## 9. Revisions

A revision re-runs the render check on the whole document: a renamed component changes every diagram it appears in.
