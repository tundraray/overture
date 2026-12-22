---
name: create-skill
description: Create a new skill through guided interactive dialog with quality review
argument-hint: <skill topic or domain>
---

**Command Context**: Skill creation (Knowledge Collection → Composition → Quality Review → Approval). You run the dialog, write the skill and assess it yourself.

**First Action**: Register Steps 0-7 to TodoWrite before any execution.

## Required Skills

Before executing, load `skills/skill-optimization/SKILL.md`.

Skill topic: $ARGUMENTS

## Execution Flow

### Step 0: Pre-flight Check

Compare the topic with the skill names in `skills/` and `gamedev/skills/` and with the tags in `skills/task-analyzer/references/skills-index.yaml`. When a skill already has the name or covers the topic, ask the user for another name or for confirmation to extend that skill.

### Step 1: Round 1 — Domain and Purpose **[Stop]**

Ask user using AskUserQuestion:

```
1. **What problem does this skill solve?** (What decisions will agents make better with this skill?)
2. **Target agents**: Which agents should load this skill?
3. **Primary use cases**: In which situations does this skill apply?
4. **Scope boundaries**: What is explicitly OUT of scope?
```

Wait for user response before proceeding.

### Step 2: Round 2 — Content **[Stop]**

Based on Round 1 answers, ask user:

```
1. **Sections** (proposed based on your input): [section]: [description]
   Any additions or changes?
2. **Rules**: What must an agent do that it does not do by default, and when?
3. **Output format**: Does this skill define an output format for agents? If so, describe the structure.
```

Wait for user response before proceeding.

### Step 3: Round 3 — Integration and Escalation **[Stop]**

```
1. **Neighbouring skills**: Which existing skills own rules close to this domain? (The new skill will not repeat them)
2. **Escalation**: When should agents stop instead of following this skill?
3. **Tags for discovery**: Which words should select this skill in skills-index.yaml?
```

Wait for user response before proceeding.

### Step 4: Compose Skill Content

Write the skill by `skill-optimization`, "Rules". Start with frontmatter (name, and a description naming the situations and phrases that should load it), then one paragraph that states the scope. When only some readers need a topic, move it to a file in `references/`.

### Step 5: Quality Review **[Stop]**

Check the skill against `skill-optimization`, "Assessment Checklist". Fix each failed item that the text can fix. Present the result:

```
## Skill Quality Assessment

- [checklist item]: [Pass/Fail] — [details]
```

### Step 6: User Approval **[Stop]**

Present for final approval:
- the full SKILL.md content
- the proposed skills-index.yaml entry
- the plugins that will register the skill and the agents that will load it

Wait for user approval or revision requests.

### Step 7: Write and Register

1. Write `skills/[skill-name]/SKILL.md`
2. Add the entry to `skills/task-analyzer/references/skills-index.yaml`
3. For each approved plugin, add the skill to its `.claude-plugin/plugin.json` and create the symlink in its `skills/`
4. Add the skill to `skills:` of the approved agents

**Output**: "Skill created at skills/[skill-name]/SKILL.md and registered in [plugins]."
