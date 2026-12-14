---
name: implementation-approach
description: This skill provides implementation strategy selection framework (vertical, horizontal, hybrid), verification levels, and integration point definitions. Automatically loaded when planning implementation strategy, selecting development approach, defining verification criteria, or when "vertical slice", "horizontal slice", "verification level", or "implementation strategy" are mentioned.
---

# Implementation Strategy Selection Framework

## Before Selecting

Read the existing implementation and its patterns first. Name the risks of the change and how each is controlled (phased migration, parallel operation, rollback), and the binding constraints.

## Implementation Approach Decision

- **Vertical slice** (feature-driven): all layers, one feature at a time. When features are loosely coupled and each is usable by end users. Verified by end-user value per feature.
- **Horizontal slice** (foundation-driven): layer by layer. When several features depend on a common foundation that must be stable first. Verified by integrated operation once the foundation is complete.
- **Hybrid**: per phase. When requirements are unclear or a prototype moves to full implementation. Verified per phase at the fitting level below.

The work plan's Overview records the approach, its reason and the order in one line.

## Verification Level Definitions

Each phase's completion is verified at the highest level that applies (L1 > L2 > L3):

- **L1: Functional Operation Verification** — works as an end-user feature (e.g. search runs)
- **L2: Test Operation Verification** — the unit tests proving the phase's obligations pass (those files, not the suite)
- **L3: Build Success Verification** — the phase gate's static checks pass (run by quality-fixer, not the executor)

## Integration Point Definitions

The integration point is reached when: the feature switches from old to new (strangler); users can use the feature (vertical); all layers are ready and E2E tests pass (horizontal); each phase's own goal is met (hybrid).
