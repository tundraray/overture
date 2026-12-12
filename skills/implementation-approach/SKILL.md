---
name: implementation-approach
description: This skill provides implementation strategy selection framework (vertical, horizontal, hybrid), verification levels, and integration point definitions. Automatically loaded when planning implementation strategy, selecting development approach, defining verification criteria, or when "vertical slice", "horizontal slice", "verification level", or "implementation strategy" are mentioned.
---

# Implementation Strategy Selection Framework

## Before Selecting

Read the existing implementation first: its true responsibility, what is business essence versus technical constraint, its implicit preconditions. Look for patterns already in the codebase before inventing one. Name the technical, operational and project risks of applying the change and how each is controlled (phased migration, parallel operation, rollback), and the constraints that bind (libraries, deadlines, compatibility). Known patterns (Strangler, Facade, Adapter; feature-, foundation- or risk-driven order) are starting points; combine them as the project needs.

## Implementation Approach Decision

### Vertical Slice (Feature-driven)
Implement across all layers one feature at a time. **When**: low inter-feature dependencies, output usable by end users, changes needed across all layers. **Verified by**: end-user value at each feature's completion.

### Horizontal Slice (Foundation-driven)
Build layer by layer. **When**: foundation stability matters, several features depend on a common foundation, layer-by-layer verification is effective. **Verified by**: integrated operation once all foundation layers are complete.

### Hybrid
Combine per phase. **When**: requirements are unclear, the approach must change per phase, or a prototype moves to full implementation. **Verified by**: the L1/L2/L3 level that fits each phase's goal.

The decision is recorded as one line in the work plan's Overview (the approach and its reason), together with the implementation order.

## Verification Level Definitions

Priority for completion verification of each phase:

- **L1: Functional Operation Verification** - Operates as end-user feature (e.g., search executable)
- **L2: Test Operation Verification** - The unit tests that prove the phase's obligations pass, new or existing — those test files, not the suite
- **L3: Build Success Verification** - The phase gate's static checks pass (typecheck runs in quality-fixer, not in the executor)

**Priority**: L1 > L2 > L3 in order of verifiability importance

## Integration Point Definitions

- **Strangler-based**: When switching between old and new systems for each feature
- **Feature-driven**: When users can actually use the feature
- **Foundation-driven**: When all architecture layers are ready and E2E tests pass
- **Hybrid**: When individual goals defined for each phase are achieved
