# Path Animation

- **The path is continuous**: request and response legs are both drawn (client → api → store → api → client).
- **Order**: all write steps first, then all read steps; node step numbers follow it.
- **Contrast**: base edges pale and thin, the lit step dark and thick; width alone is not enough.

## Flowcharts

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

## Sequence diagrams

Target each message line by its SVG `class="messageLine0|1"` and `data-id="iN"` from `themeCSS`:

```
.messageLine0[data-id='i3'],.messageLine1[data-id='i3']{animation:lit_s2 7.2s linear 1.2s infinite}
```

Notes, rects, and activations consume IDs, so take message IDs from the check script's printout (SKILL.md section 8); an edit that adds or removes a message shifts them. Off: `#37474f` 2px; lit: `#991b1b` write, `#1d4ed8` read.
