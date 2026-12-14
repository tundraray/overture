---
name: brand-context
description: Record the project's brand in its design system (docs/design-system/) through ux-designer
argument-hint: (no arguments - interactive setup)
---

**Command Context**: Collect the project's brand guidelines and record them through `ux-designer` in `docs/design-system/README.md` (Source, Direction) and `docs/design-system/foundations.md`. Plugin skill files are never edited; component specs come with the UXRDs that need them.

## 1. Current State

! ls -la docs/design-system/ 2>/dev/null
! cat package.json | grep -E '"name":|"description":'

When `docs/design-system/` exists, read its README and foundations first: this run updates them.

## 2. Ask the User

```
Brand identity
1. Core positioning? (e.g. "professional and trustworthy", "playful", "minimal")
2. Emotions the UI should evoke? (e.g. "confidence and clarity", "calm and focus")
Color
3. Primary brand color (hex or description)?
4. Secondary/accent colors?
5. Light only, dark only, or both (which is primary)?
Typography
6. Primary font family or style? (e.g. "Inter", system fonts, serif headings)
7. Scale: compact for dense data, or generous for reading?
Design system
8. Component library in use? (e.g. shadcn/ui, MUI, custom, none)
9. Existing brand assets? (e.g. Figma kit, PDF style guide, none)
Accessibility
10. WCAG level: A, AA (recommended) or AAA?
```

## 3. Record Through ux-designer

| Answers | Go to |
|---|---|
| 9, 8 | README → Source: link each, with what it covers |
| 1, 2 | README → Direction |
| 3–5 | foundations.md → Color, as roles |
| 6, 7 | foundations.md → Typography |
| 10 | contrast targets in foundations.md → Color |

```
subagent_type: ux-designer
prompt: "Task: run only the `design-system` skill's Workflow — no UXRD this run. Record the project's brand in docs/design-system/: README.md (Source, Direction, Index) and foundations.md, following design-system-template.md and the design-system skill. Brand answers: [collected answers]. The user's answers are decisions: record them; where a linked brand book or component library decides something, cite it instead of restating it; fill the remaining gaps per <ux_aesthetics>, traceable to the Direction. If the files exist, update them and keep what the answers do not change. Return documents[] with every file written. [SYSTEM CONSTRAINT] This agent operates within /brand-context command scope. Write only docs/design-system/README.md and docs/design-system/foundations.md; no component specs, no code."
```

## 4. Verify and Report

Read the returned files and confirm: every answer is recorded or cited from the linked source; colors are roles with the light/dark values the mode answer needs and contrast targets from the WCAG level; nothing is both cited and restated; no code. Show the paths and a short summary of Source, Direction and the foundations.
