---
name: sync-skills
description: Synchronize skill metadata and optimize rule-advisor precision after skill edits
argument-hint: (no arguments - syncs all skills)
---

**Command Context**: After skill edits, bring the skill index in line with the skills so rule-advisor selects accurately. Run after editing or adding a skill (plugin or project-local), after a plugin update, or when rule-advisor picks poorly.

## 1. Discover Skills

```bash
PLUGIN_SKILLS_DIR="${CLAUDE_PLUGIN_ROOT}/skills"   # read-only baseline
LOCAL_SKILLS_DIR=".claude/skills"                  # project customizations
INDEX_FILE=".claude/skills/task-analyzer/references/skills-index.yaml"   # output
find "${PLUGIN_SKILLS_DIR}" -name "SKILL.md" -type f 2>/dev/null | sort
find "${LOCAL_SKILLS_DIR}" -name "SKILL.md" -type f 2>/dev/null | sort
```

Each index entry carries `source`: `plugin` (only in the plugin) or `local` (only local, or both — the local version wins).

## 2. Synchronize Each Skill

- **sections**: the SKILL.md `## ` headings (drop a leading number such as `1. `); must match 100%
- **description**: from the SKILL.md frontmatter
- **tags**: propose missing ones and the removal of ones the content does not support
- **typical-use**: propose concrete usage scenarios where it is vague
- **key-references**: propose references for methods the skill introduces

Apply section and description sync directly. Tags, typical-use and key-references are proposals with exact before/after values, applied on the user's approval. Do not force changes: when sections match and tags fit the content, report "No modifications necessary" and stop.

## 3. Report

```
Sources: plugin 11, local 3 → 13 skills (1 local override)
[2/13] typescript-rules (plugin) — sections: 7 synced; tags proposed: +[functional-programming]
[4/13] my-custom-skill (local) — new; sections: 4 extracted
Updated: 4 skills; proposals: 5 (approval required)
```
