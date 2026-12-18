# Mechanic Analysis: [Mechanic Name]

Game: [Game Name]
Generated: [Date]
Analyst: mechanics-developer
Category: Core / Secondary / Meta

<!-- Formulas, values, and timings are written only when a wiki, datamine, developer source, or the source code gives them; a reconstructed formula says it is one. -->

## Overview

**One-line description**: [What this mechanic does in the game]

**Role in core loop**: [How it fits into the primary gameplay cycle]

**Player motivation**: [Why players engage with it — mastery, reward, expression, social]

## States & Transitions

### State Machine Diagram

<!-- The mechanic's real states. -->

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Active: trigger_condition
```

### State Definitions

| State | Description | Duration | Player Can... | Player Cannot... |
|-------|-------------|----------|---------------|-----------------|
| [State] | [Description] | [Duration/Condition] | [Allowed actions] | [Restricted actions] |

### Trigger Conditions

| Transition | From → To | Trigger | Conditions |
|-----------|----------|---------|------------|
| [Name] | [State A → State B] | [Input/Event] | [Prerequisites] |

## Math & Formulas

### Core Calculations

```
[Formula name]:
  [formula, with each term's source]
```

### Scaling and Balancing

| Parameter or Level | Value | Purpose |
|--------------------|-------|---------|
| [Param] | [Value or range] | [What it controls, how it grows] |

### Economy Integration

- **Resources consumed**: [What this mechanic costs the player]
- **Resources produced**: [What it gives the player]
- **Net flow**: [Sink / Source / Neutral]

## Player Interaction

**Input → feedback → outcome**: [What the player does, the immediate response, the state change, and the long-term consequence]

**Skill expression**: [What a skilled player does differently — timing windows, combos, planning]

## Edge Cases & Exploits

| Case or Strategy | Description | How the Game Handles It |
|------------------|-------------|------------------------|
| [Edge case / exploit / soft-lock] | [What happens] | [Clamped, patched, accepted] |

## Retention Impact

- **How it brings players back**: [The mechanism — appointment, mastery, collection — with the evidence]
- **Pressure patterns**: [Variable reward, loss aversion, FOMO, social pressure, sunk cost — those that apply, and how]
- **Habit loop**: [Cue → routine → reward → investment]

## Source Code Patterns (if available)

- **Pattern used**: [State machine, ECS component, observer, strategy]
- **Location and key classes**: [Paths and responsibilities]
- **Observations**: [Modularity, testability, performance, extensibility — what the code shows]

## Lessons for Our Game

<!-- Observations that transfer to any game. Framing for our game only when /game-analyze passed a project context (game-analysis-criteria, Report Quality Gates); otherwise delete those lines. -->

### What to Emulate

1. **[Aspect]**: [Why it works and how to adapt it]

### What to Avoid

1. **[Aspect]**: [Why it fails and what to do instead]

### Adaptation Ideas

1. **[Idea]**: [How to take this mechanic's strength and apply it differently]

---
*Data Confidence: [tier most of the report rests on — Verified / Inferred / Estimated / Speculative]*
*Sources: [List key sources for this mechanic's analysis]*
*Cross-references: [Links to related reports — retention, game-feel, technology]*
