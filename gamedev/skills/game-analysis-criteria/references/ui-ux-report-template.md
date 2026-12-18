# UI/UX Analysis: [Game Name]

Generated: [Date]
Analyst: game-ui-designer
Data Source: raw-research.md

<!-- Durations, tap counts, and font sizes are written only when footage or a source shows them. -->

## Onboarding & FTUE

### First Launch Sequence

| Step | Screen/Action | Purpose | Effectiveness (1-5) |
|------|-------------|---------|---------------------|
| 1 | [What the player sees first] | [Branding/Setup/Learning] | [Rating] |

### Tutorial Design

| Aspect | Approach | Assessment |
|--------|---------|-----------|
| Style | [Guided/Contextual/Sandbox/None] | [Effective/Mixed/Poor] |
| Skippable | [Yes/No/After first play] | |
| Information Density | [Overwhelming/Balanced/Sparse] | |
| Failure Handling | [Forgiving/Punishing] | |

### Onboarding Friction Points

| Friction | Severity | When It Occurs | Player Impact |
|----------|----------|----------------|--------------|
| [Friction] | [High/Med/Low] | [Timing] | [Drop-off risk] |

## Navigation Architecture

### Screen Flow Map

<!-- The game's real navigation as a mermaid graph. -->

```mermaid
graph TD
    Main[Main Menu] --> Play[Play]
```

### Navigation Pain Points

1. **[Issue]**: [Description and impact on the flow — including destinations that sit too deep]

## HUD Design

### HUD Elements

| Element | Position | Always Visible | Clarity |
|---------|---------|---------------|---------|
| [Element] | [Where] | [Yes/No/Contextual] | [Clear/Ambiguous] |

### HUD Principles (inferred)

- **Philosophy**: [Minimal/Information-rich/Contextual/Adaptive]
- **Customizable**: [Yes/No/Partially]
- **Colorblind-safe**: [Yes/No/Option available]

## Interaction Patterns

| Platform | Input Method | Notes |
|----------|-------------|-------|
| [Platform] | [Tap/Swipe/Mouse+KB/Controller] | [How well the main actions map to it] |

## Menu & Shop Design

### Menu System

| Menu | Layout | UX Quality |
|------|--------|-----------|
| [Main / Settings / Inventory / Shop] | [List/Grid/Tabs] | [Polished/Adequate/Rough] |

### Shop UX Patterns

| Pattern | Implementation | Ethicality |
|---------|---------------|-----------|
| Pricing | [Direct pricing/Virtual currency/Multiple currencies] | [Transparent/Obfuscated] |
| Urgency | [Timers/Limited stock] | [Honest/Pressuring] |
| Purchase Flow | [Steps to buy] | [Frictionless/Appropriate friction] |

## Information Hierarchy

| Priority | Information | How It's Emphasized |
|----------|-----------|-------------------|
| 1 (Highest) | [Core gameplay info] | [Size/Color/Position/Animation] |
| 2 | [Secondary info] | [Method] |

**Readability**: [How legible HUD, menu, and dialog text is on the smallest supported screen]

## Accessibility

<!-- A row per feature a source confirms present or absent. -->

| Feature | Available | Quality |
|---------|----------|---------|
| [Subtitles / Colorblind mode / Text size / Remapping / Difficulty options / Motion reduction] | [Yes/No] | [What it covers] |

- **Overall**: [Excellent/Good/Basic/Poor/None]
- **Notable strengths**: [What they do well]
- **Notable gaps**: [What's missing]

## Lessons for Our Game

<!-- Observations that transfer to any game. Framing for our game only when /game-analyze passed a project context (game-analysis-criteria, Report Quality Gates); otherwise delete those lines. -->

### UX Patterns to Adopt

1. **[Pattern]**: [What works and why]

### UX Anti-Patterns to Avoid

1. **[Anti-pattern]**: [What fails and why]

### Accessibility Priorities

1. **[Feature]**: [Why it matters]

---
*Data Confidence: [tier most of the report rests on — Verified / Inferred / Estimated / Speculative]*
*Sources: [List sources — gameplay observation, screenshots, reviews, accessibility databases]*
*Cross-references: game-feel-analysis.md, retention-analysis.md*
