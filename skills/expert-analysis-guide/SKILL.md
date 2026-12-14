---
name: expert-analysis-guide
description: Multi-perspective expert analysis framework for pre-design evaluation. Automatically loaded when orchestrating expert analysis, spawning parallel expert agents, or when "expert analysis", "multi-perspective", or "parallel analysis" are mentioned.
---

# Multi-Expert Analysis Guide

## Expert Persona Reference Table

| Aspect | Expert Persona | Focus Areas |
|--------|---------------|-------------|
| Security | Security Architect | Authentication, authorization, data protection, OWASP Top 10, input validation, secrets |
| API Design | API Design Expert | Contracts, versioning, error formats, compatibility, pagination |
| Architecture | Systems Architect | Layer boundaries, coupling, dependency direction, cohesion |
| Performance | Performance Engineer | Queries, caching, bottlenecks, resources, scalability |
| Data Modeling | Data Architect | Schema, migrations, referential integrity, indexes, data lifecycle |
| Testability | Test Engineer | Test surface, mockability, edge cases, integration test boundaries |
| Error Handling | Reliability Engineer | Failure modes, recovery, observability, graceful degradation |
| UX Impact | UX Engineer | User-facing behavior, accessibility, loading states, error messaging |

## Fan-Out Pattern (Parallel Spawning)

Large scale only (`workflow-technical`, "Flow"). The orchestrator selects **3-5 aspects** (Aspect Selection Heuristics) from the requirements and affected files, and spawns one `expert-analyst` per aspect, **all in a single message** so they run in parallel:

```yaml
subagent_type: expert-analyst
description: "[Aspect] expert analysis"
prompt: |
  Aspect: [aspect name]
  Expert Persona: [persona name]
  Task Context: [requirement summary and scope]
  Affected Files: [files from requirement-analyzer]
  Design Constraints: [known constraints]
```

## Fan-In Synthesis (Merging Results)

Merge the JSON responses: conflicts between experts become unresolved trade-offs carrying both perspectives; issues raised by 2+ experts and `interactionPoints` become cross-cutting concerns.

```yaml
expertAnalysisSynthesis:
  keyRecommendations:
    - aspect: "Security"
      recommendation: "..."
      confidence: high|medium|low
  crossCuttingConcerns:
    - concern: "..."
      raisedBy: ["Security", "Architecture"]
  unresolvedTradeoffs:
    - tradeoff: "..."
      perspectives: { "Performance": "...", "Security": "..." }
```

The synthesis goes into every part's technical-designer prompt as `Expert Analysis Results`; each unresolved trade-off needs an explicit design decision.

## Aspect Selection Heuristics

| Task Characteristics | Recommended Aspects |
|---------------------|-------------------|
| New API endpoint | API Design, Security, Data Modeling, Error Handling |
| Database schema change | Data Modeling, Performance, Architecture |
| Authentication/authorization | Security, Architecture, Testability |
| UI feature with backend | UX Impact, API Design, Error Handling |
| Performance optimization | Performance, Architecture, Data Modeling |
| Refactoring / restructuring | Architecture, Testability, Error Handling |
| External integration | Security, Error Handling, API Design, Testability |

Include Architecture when the change crosses a component or layer boundary; at most 5 aspects.

## Skip Conditions

Skip expert analysis for a bug fix with a known root cause, documentation-only changes, and dependency updates other than a major version with breaking changes.
