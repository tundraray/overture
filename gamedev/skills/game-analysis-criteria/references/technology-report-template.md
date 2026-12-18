# Technology Analysis: [Game Name]

Generated: [Date]
Analyst: mechanics-developer
Data Source: raw-research.md, source-code/ (if available)

<!-- Versions, draw calls, memory, bandwidth, and tick rates are written only when a source or the source code states them. -->

## Technology Stack

### Engine & Framework

<!-- A row per component a source identifies. -->

| Component | Technology | Confidence |
|-----------|-----------|------------|
| Game Engine | [Engine] | [Tier] |
| Language | [Language] | [Tier] |
| [Rendering / Physics / Audio / Networking / UI] | [Technology] | [Tier] |

### Third-Party Integrations

| Service | Purpose |
|---------|---------|
| [Service] | [Analytics/Ads/IAP/Social] |

### Platform Support

| Platform | Native/Ported | Reported Performance |
|----------|--------------|---------------------|
| [Platform] | [Native/Port] | [Good/Acceptable/Poor — per reviews] |

## Architecture Analysis

<!-- Only with source code, a developer talk, or a postmortem behind it; otherwise delete this section. -->

### Module Structure

[The modules and how they depend on each other — a tree or a mermaid diagram of the real structure]

### Design Patterns Identified

| Pattern | Where Used | Purpose | Effectiveness |
|---------|-----------|---------|---------------|
| [Pattern] | [Systems] | [Why it is there] | [Good/Problematic] |

## Performance Characteristics

| Aspect | What Sources Report | Assessment |
|--------|--------------------|-----------|
| Frame rate | [Target and whether it holds, per platform] | |
| Loading | [Load times, streaming approach] | |
| Install size | [Size] | |
| Stability | [Crashes, known technical issues] | |

### Network (if multiplayer)

| Aspect | Implementation | Quality |
|--------|---------------|---------|
| Sync Model | [Client-Server/P2P/Authoritative] | [Reliability] |
| Lag Compensation | [Rollback/Interpolation/None] | [Feel] |

## Technical Differentiators

### Innovations

1. **[Innovation]**: [What makes it technically unique]
   - Implementation: [How it is achieved]
   - Impact: [What it enables for gameplay]

### Technical Debt Observations

| Area | Issue | Severity | Evidence |
|------|-------|----------|---------|
| [Area] | [Description] | Low/Med/High | [How we know] |

## Lessons for Our Game

<!-- Observations that transfer to any game. Framing for our game only when /game-analyze passed a project context (game-analysis-criteria, Report Quality Gates); otherwise delete those lines. -->

### Technology Choices to Consider

1. **[Choice]**: [Why and tradeoffs]

### Performance Patterns to Adopt

1. **[Pattern]**: [How it improves performance]

### Mistakes to Avoid

1. **[Mistake]**: [What went wrong and why]

---
*Data Confidence: [tier most of the report rests on — Verified / Inferred / Estimated / Speculative]*
*Sources: [List sources — Steam page, GitHub repo, developer talks, tool analysis]*
*Cross-references: mechanics/overview.md, game-feel-analysis.md*
