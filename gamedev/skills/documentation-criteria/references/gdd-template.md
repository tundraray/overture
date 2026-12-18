# [Game Title] — Game Design Document

<!--
Follow `documentation-criteria`, "Writing for the Reader": header and Snapshot first, current truth only, delete what does not apply.
Text inside these comments is guidance for the author; it is not copied into the document.
-->

**Date**: YYYY-MM-DD · **Engine**: [engine] · **Platform**: [target platforms] · **Mode**: [Full Development / Design Only / Prototype]

## Snapshot

**Overview.** [three to five plain sentences — what the game is, who it is for, what the player does minute to minute, and why that is fun]

- **Biggest risk**: [one line]
- **Open questions**: [a link to Open Questions]

## Core Concept

<!-- The central idea and its hook — what makes it different from the games it will be compared with. -->

[One paragraph]

## Design Pillars

1. **[Pillar name]**: [the design decisions this pillar settles, in a sentence]
2. **[Pillar name]**: [...]

## Player Experience Goals

- **Target emotion**: [what the player should feel while playing]
- **Core fantasy**: [who the player gets to be]
- **Key moments**: [the experiences the player should remember]

## Gameplay Overview

<!-- The loop diagram comes first; the text under it adds only what the picture cannot show. -->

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
graph LR
    act[Player acts] --> reward[Reward]
    reward --> grow[Upgrade or unlock]
    grow --> act
```

- **Core loop**: [what the player does over and over]
- **Meta loop**: [the longer-term goals and unlocks that bring the player back]
- **Victory conditions**: [how the player wins or succeeds]

### Mechanics

<!-- The list only. How a mechanic works is in its spec. -->

- **[Mechanic]**: [a phrase] — [spec path]

## Look and Sound

<!-- The direction in a few lines. The art direction document owns the detail and the UXRD owns the screens. -->

- **Visual style**: [the overall look, in a phrase, with its references]
- **Audio**: [music mood and how sound gives the player feedback]

## Success Metrics

<!-- This document owns the game-wide targets. A target not decided yet is an open question (OQ-n). -->

- **Player engagement**: [session length, retention]
- **Technical performance**: [frame rate, load time, crash rate on the target platforms]
- **Business goals**: [downloads, revenue]

## Open Questions
<!-- Delete the section when none are open. -->
- **OQ-1**: [Question] — [who decides, what it blocks]
