---
name: design-system
description: This skill governs the project design system in docs/design-system/ — designing it (source, direction, foundations, component specs) and implementing it (tokens, every specified state, fonts for the product's script, visual verification in a real browser). Automatically loaded when creating or extending a design system, implementing or styling UI components, checking UI visually, or when "design system", "design tokens", "foundations", "component spec", "brand", "theme", "dark mode", "typography", "visual verification", or "screenshot" are mentioned.
---

# Design System

The project's visual language lives in `docs/design-system/`, owned by `ux-designer` (gamedev: `game-ui-designer`), with no code. Part A is for designers, Part B for whoever builds UI from it.

## Reading the System

Read the README first. A brand book or external system named as Source decides what it covers; the files fill only its gaps. A UXRD links component specs, never restates them.

## Part A — Designing (ux-designer; gamedev: game-ui-designer)

### Workflow

Run before writing the UXRD body.

1. **Read first**: `docs/design-system/` (README, foundations, specs of components the feature may use), the source its README cites, and `ui-analyzer` facts when passed.
2. **None exists** → create `README.md` (Source, Direction), `foundations.md`, and a spec per component the feature needs (gamedev source: usually `docs/art/` or the GDD).
3. **One exists** → follow it. For each component the feature uses, decide reused / extended / new, searching the design system, the existing screens and the project's UI library before choosing `new`. Write extended and new specs into `docs/design-system/components/` and add new ones to the README index. A change to an existing foundation or component is a Key Decision in the UXRD.

### Source

Decided once per project, in the README: a **brand book** (foundations cite its sections), an **external design system** (link and version; cite its components and tokens), or **defined here**. Cite, never copy values. With mixed sources, the "Covers" column says which source decides what.

When the user gives a mockup or a prototype of the screen, it is a requirement. Record its path in the UXRD or the README, follow it, and return each difference as an open question.

### Direction

One phrase of character ("calm, dense tool for long sessions") and two or three references, each with what it lends. With no brand it follows the existing screens. With no screens it is a deliberate choice, governed by `<ux_aesthetics>` in `ux-designer` (gamedev: "Direction When Nothing Decides It" in `game-ui-designer`). Every foundation traces back to it.

### Foundations

- **Typography** — a scale with few sizes; the family and its fallback, covering the product's scripts.
- **Color** — roles, not palettes: surface, text, muted, border, accent, danger (success and warning when used), each with a light and a dark value when themed. Contrast follows the WCAG level the PRD (gamedev: feature spec) sets (AA: 4.5:1 body text, 3:1 large text and UI parts), checked per text/surface pair in both modes.
- **Spacing & density** — one base unit, a short scale, where compact and comfortable density apply, the minimum touch target.
- **Shape & elevation** — radius, border, and shadow per element class.
- **Motion** — a character and a duration per kind; what replaces movement under reduced motion.
- **Iconography** — one set, its size and stroke, and when an icon needs a visible label.
- **All screens** — what every screen shares: breakpoints and accessibility.

### Components

A spec is precise enough to build without guessing, and contains no code.

- **Anatomy** — the named parts in visual order.
- **Variants & sizes** — when to use each, and what differs.
- **States** — every reachable state (default, hover, focus, active, disabled, loading, empty, error, partial), each with how it looks (foundation roles, not raw values) and how it behaves. No reachable state left undecided.
- **Content rules** — length, casing, truncation, tone.
- **Accessibility** — role, accessible name, keyboard, focus movement.

## Part B — Implementing (frontend designer, executor, quality-fixer)

- **technical-designer-frontend** — the Design Doc states where tokens live, how theming switches, and which specs the part builds; it cites the specs, never redesigns them.
- **task-executor-frontend** — builds to the specs and verifies visually before reporting done.
- **quality-fixer-frontend** — runs visual verification beside the tests at the end of a plan phase, and beside tests and build at the end of the feature.

### Foundations Become Tokens

Each foundation becomes a token (CSS custom properties, a theme config, or the external system's theming) named after its role in `foundations.md`, so a spec row maps to one token. Components use tokens only; a hardcoded color, size, font, or duration is a defect.

### Verify the Token Chain Resolves

A token can be defined and still not apply: a variable references itself or an undefined name, the font is never loaded or registered under another name, a theme layer overrides the token, or the dark-mode selector never matches. Check computed values in the browser (body text, a button, a surface), not only the source.

### States, Accessibility, Motion

- Implement every state in the spec's States table, loading, empty, error, and partial included.
- Accessibility as specified, plus a visible focus ring and the contrast foundations set.
- Motion as specified, honouring `prefers-reduced-motion` with the replacement foundations name.

### Language and Fonts

UI text is in the product's language as the UXRD defines it, not placeholder English. Load the font subsets that script needs (e.g. `cyrillic` alongside `latin`). Check long words and translated labels against the spec's truncation rules.

### Visual Verification

After implementing or fixing UI:

1. Open each changed screen in a real browser (Playwright MCP or equivalent) at each width the design system names, in light and dark when themed.
2. Compare it with the recorded mockup or prototype, the component specs and the UXRD screens: typography, color roles, spacing, and each state (trigger hover, focus, loading, empty, error).
3. Confirm the computed font family and key colors come from the tokens.
4. Keep a screenshot per screen and width; give the paths in your response.

Use an isolated browser session. When a page needs sign-in, sign in with the project's test account. A screen that cannot be opened is reported with the reason, as not verified; it does not block.

### Mismatch or Gap

- **Mismatch with the spec** — fix it as a defect.
- **Gap in the spec** — the spec does not decide something you need (a state, a size, a breakpoint behaviour): don't invent design. Report it (executor: `escalation_needed` with `design_compliance_violation`; quality-fixer: `blocked`); the orchestrator routes it to `ux-designer`.
