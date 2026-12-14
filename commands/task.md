---
name: task
description: Execute tasks following appropriate rules with rule-advisor metacognition
argument-hint: <task description>
---

# Task Execution with Metacognitive Analysis

Task: $ARGUMENTS

1. **rule-advisor first** (required): analyse the task and select rules for it; give the current situation and prerequisites.
2. **Use its JSON**:
   - `metaCognitiveGuidance.taskEssence` — work on the real purpose, not the surface request (a proper solution, not a quick fix)
   - `selectedRules` — read each section and apply its procedures
   - `metaCognitiveGuidance.pastFailures` and `warningPatterns` — guard against each, throughout
   - `metaCognitiveGuidance.firstStep` — start with it
3. **TodoWrite**: the first item is "Confirm skill constraints", the last "Verify skill fidelity"; the items reflect the task essence, start with `firstStep`, and are shaped around the warning patterns.
4. **Execute** following the selected rules and the todo list.
