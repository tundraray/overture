---
name: skill-optimization
description: Rules for writing a skill and a checklist for assessing one. Automatically loaded when creating new skills, evaluating skill quality, reviewing skill content, or when "skill optimization", "skill quality", "skill review", or "skill assessment" are mentioned.
---

# Skill Optimization

A skill holds rules for an agent. It is not a tutorial.

## Rules

1. Write a rule in the EARS form: "When X, do Y". If the rule always applies, write "Do Y".
2. Write an abstract rule. It covers a class of cases, not one incident.
3. Write only what changes the default behaviour of the model.
4. Use one name for one concept.
5. State the rule itself, in short plain sentences. Do not add examples, exceptions, or pairs of a bad form and its replacement.
6. Give each rule one owner. Do not copy a rule of another skill or refer to another skill; an agent combines skills. Only a skill that routes work names other skills.
7. Cover one domain per skill.
8. State only current behaviour.
9. Make the trigger and the action clear enough that two readers do the same.
10. When a skill sets an output, define its format.
11. When a reader must stop, say when and with which status. When a decision is unknown, name the input that resolves it.

## Assessment Checklist

- [ ] The description names the situations and phrases that load the skill
- [ ] At least one agent or command loads the skill
- [ ] Every rule in the skill holds to every rule above
- [ ] The skill is in the skills index, with tags that cover its search terms and `sections` that match its headings
