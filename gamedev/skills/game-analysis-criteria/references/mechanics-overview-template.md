# Mechanics Overview: [Game Name]

Generated: [Date]
Analyst: sr-game-designer
Data Source: raw-research.md

## Core Loop

### Primary Loop Diagram

<!-- The game's real core loop. -->

```mermaid
graph LR
    A[Action] --> B[Challenge] --> C[Reward] --> D[Progression] --> A
```

### Loop Characteristics

- **Duration**: [How long one loop takes, as sources show]
- **Variation**: [What changes from loop to loop]
- **Failure penalty**: [What the player loses]
- **What makes it compelling**: [The driver, and how the loop evolves with skill]

## Identified Mechanics

### Mechanics Inventory

<!-- This table drives the per-mechanic deep dive: one row per mechanic that gets its own file. -->

| # | Mechanic Slug | Name | Category | Description |
|---|--------------|------|----------|-------------|
| 1 | `{slug}` | [Name] | Core / Secondary / Meta | [One line] |

**Categories**:
- **Core**: Essential to the primary gameplay loop
- **Secondary**: Enhances core loop, not strictly required
- **Meta**: Progression, economy, social systems outside core loop

### System Interconnection Map

<!-- The real dependencies between the mechanics in the inventory. -->

```mermaid
graph TD
    M1[Mechanic 1] -->|feeds into| M2[Mechanic 2]
```

## Progression Systems

### Progression Layers

| Layer | Type | Pacing | Reset? |
|-------|------|--------|--------|
| [Layer] | Linear / Branching / Cyclical | [Fast/Medium/Slow] | [Yes/No] |

### Unlock Gates

| Gate | Requirement | What It Unlocks | Player Motivation |
|------|------------|----------------|-------------------|
| [Gate] | [Condition] | [Content/Mechanic] | [Why the player pushes through] |

### Power Curve

- **Early game**: [Power level, available mechanics, content access]
- **Mid game**: [Power growth, new systems, complexity ramp]
- **Late game**: [Endgame systems, mastery expression]

## Design Philosophy

### Game Pillars (inferred)

1. **[Pillar]**: [Evidence from mechanics]

### Design Tensions

| Tension | Side A | Side B | How They Resolved It |
|---------|--------|--------|---------------------|
| [Tension] | [e.g., Accessibility] | [e.g., Depth] | [Their approach] |

## Key Findings

### Strengths
1. [What works mechanically, with the evidence]

### Weaknesses
1. [Mechanical pain points and player frustration sources]

### Lessons for Our Game

<!-- Observations that transfer to any game. Framing for our game only when /game-analyze passed a project context (game-analysis-criteria, Report Quality Gates); otherwise delete those lines. -->
1. [Actionable insight]

---
*Data Confidence: [tier most of the report rests on — Verified / Inferred / Estimated / Speculative]*
*Individual mechanic files: mechanics/{mechanic-slug}.md*
