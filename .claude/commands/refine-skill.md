---
name: refine-skill
description: Implement a user's skill change request with the smallest correct change
argument-hint: <change request for skill>
---

Change request: $ARGUMENTS

## Required Skills

Before executing, load `skills/skill-optimization/SKILL.md`. Its "Rules" govern every text you propose.

## Execution Flow

### 1. Understand the Request

Find the intent behind the request. When the skill or the change is not clear, ask the user:

```
1. Which skill to modify?
2. Which change: add a rule, clarify a rule, or delete a rule?
3. What should an agent do differently after the change?
```

### 2. Read the Current State

Find the skill in `skills/` or `gamedev/skills/`. When several match, confirm the target with the user. When none matches, show the list of skills.

Read the whole skill, and search the other skills and agents for the same rule. When another skill or agent owns the rule, propose the change there.

### 3. Write the Proposal

1. Write the smallest change that gives the requested behaviour. Prefer deleting or loosening a rule to adding one.
2. When the change contradicts another rule, change one of the two so that they agree.
3. Check the changed text against `skill-optimization`, "Assessment Checklist", and fix what fails.
4. Compare with the current text. When a deletion loses a stop, a status or a gate, restore it.

### 4. Get Approval **[Stop]**

Show the change as a diff, with one sentence that says what an agent will do differently. When the request replaces most of the skill, propose phases. Wait for the user's approval.

### 5. Implementation

1. Apply the approved change.
2. When a heading changed, update the skill's `sections` in `skills/task-analyzer/references/skills-index.yaml` and every file that cites the heading.
3. Verify with `git diff`.
