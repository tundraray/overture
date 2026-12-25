# [Screen Name]

<!--
Later documents cite a row by its ID: KD-n, E-n, S-n, OQ-n.
-->

| Date | PRD (gamedev: feature spec) |
|---|---|
| YYYY-MM-DD | [prd.md](./prd.md) |

[Two or three plain sentences: what the user sees first and does on this screen, and what collapses on a narrow one.]

## Key Decisions

| ID | Decision | Why |
|---|---|---|
| KD-1 | [what was decided] | [the user need it answers] |

## Layout

```
+------------------------------------------+
|  Header / Navigation                     |
+------------------------------------------+
|  [Main Content Area]                     |
|  +----------------+  +----------------+  |
|  |   Element 1    |  |   Element 2    |  |
|  +----------------+  +----------------+  |
+------------------------------------------+
|  Footer / Actions                        |
+------------------------------------------+
```

## Elements

<!-- Component: its design-system spec, marked reused, extended or new. -->

| ID | Element | Component | Text | Behaviour |
|---|---|---|---|---|
| E-1 | [Send button] | [button.md](../../design-system/components/button.md) — reused | [Send] | [what it does here] |

## States

| ID | State | What shows | AC |
|---|---|---|---|
| S-1 | Loading | [which elements show which state] | [AC ids] |
| S-2 | Empty | [what renders, its text, the action offered] | [AC ids] |
| S-3 | Error | [what renders, its text, the recovery] | [AC ids] |

## Flow

**Implements:** [UC and AC ids from the PRD (gamedev: AC ids from the feature spec)]

```mermaid
---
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
flowchart TD
    A[Start] --> B[Step 1]
    B --> C{Decision Point}
    C -->|Option A| D[Action A]
    C -->|Option B| E[Action B]
    D --> F[End State]
    E --> F
```

## Open Questions

- **OQ-1**: [Question] It affects [what]. [Who] resolves it.

---

# UXRD: [Feature Name]

<!-- `uxrd.md`, when there are several screens. -->

| Screen | File |
|---|---|
| [Screen name] | [uxrd-{screen}.md](./uxrd-{screen}.md) |

## Flow between screens

[A flow diagram of the path across screens]
