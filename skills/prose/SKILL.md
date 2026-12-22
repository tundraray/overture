---
name: prose
description: 'This skill governs how a PRD, UXRD, design system, Design Doc, ADR, GDD, or Feature Spec reads — the whole document read top to bottom as its reader meets it, then its sentences: ASD-STE100 (Simplified Technical English), checkable facts, canonical technical terms in non-English prose, and questions for unclear text. Automatically loaded when drafting a document''s sentences, or when the user asks for an edit with "tighten this", "make this clearer", "reads like a robot", "de-jargon", "канцелярит", "читается как робот", "сделай понятнее", or "AI tells" are mentioned.'
---

# Prose

`documentation-criteria` "Writing for the Reader" decides what a document says and in what order. This skill decides how its sentences read.

## Scope

- **Covers** narrative prose in any document language: the sentences an author drafts, and existing text when the user asks for an edit.
- **Stays as written**: identifiers, diagrams, code, IDs, file paths, quoted text, UI strings owned by a UXRD or design system, labels a template prescribes, passages outside a revision's request (`documentation-criteria`, "Revising a Document").
- **Exempt**: work plans and instruction text in prompts and templates.

## 1. The reader

Before writing, and again when done, read the whole document top to bottom as its reader, who has only the document and its links.

| Document | Reader | Came for |
|---|---|---|
| PRD, Feature Spec, GDD | the user at an approval stop | what we build, and what is left out |
| Market analysis | the user deciding on the game | the gap in the market, and the recommendation |
| UXRD, design system, art direction | a designer, the frontend implementer | what the user sees and does, screen by screen |
| Design Doc | a reviewer, the implementer months later | how the part works and why |
| ADR | an engineer meeting the decision later | what was chosen, against what, and why |

The document is done when the reader gets what they came for in one reading.

## 2. Sentences: ASD-STE100

Prose follows the writing rules of ASD-STE100 (Simplified Technical English) in any document language. Words are the plain, common ones of that language; the STE dictionary is optional.

- One statement per sentence: at most 20 words in an instruction, 25 in a description; in Russian, 20 in both.
- The condition comes before the action.
- Active voice with a named actor: «сервис отклоняет запрос».
- A verb for an action: "deletes the thread". A verbal noun that names a thing or a term of art stays a noun.
- A connecting word ("because", "but", "then") shows how a sentence follows from the previous one.
- One topic per paragraph, at most six sentences; the first sentence states the topic.
- One name per concept, repeated wherever the concept appears.
- Every pronoun points at something named in the same or the previous sentence.

## 3. Content of a sentence

- Every sentence gives the reader a fact, a reason, or a limit about the system.
- A quality is stated as the fact or number that shows it: "answers within 200 ms".
- A claim is stated directly. Uncertainty is an open question (`documentation-criteria`, "Undecided stays an open question").
- A new concept is explained through one the reader already holds.
- The full stop separates statements. A dash follows the lead of a list item or stands where the language's grammar requires it.
- A section is cited by its heading.

### Machine-sounding text

- Do not deny one claim to make another: «не просто X, а Y».
- Do not announce the topic: «В данном разделе рассматривается …». The heading says it.
- Do not close a paragraph or a document with a summary of what it said.
- Do not add items to a list for rhythm.
- Do not name the machinery that produced the document: agents, modes, slash commands, review findings.
- Do not use stock words. English: leverage, robust, seamless, comprehensive, crucial, pivotal, delve, underscore, "plays a key role", "it should be noted". Russian: «играет ключевую роль», «является», «осуществляет», «обеспечивает», «позволяет», «данный», «в рамках», «комплексный», «бесшовный», «надёжный», «стоит отметить», «на сегодняшний день».

## 4. Canonical terms

A term that names a real artifact (identifier, type, function, service, package, enum value, setting, file path, ID, tool or product name) is reproduced character for character in any language. A term that may be canonical is treated as canonical.

- **Non-English prose**: a generic head noun takes the grammatical ending: «в сервисе `ThreadsService`».
- **Explanation**: where `documentation-criteria` "Terms" places it.

## 5. Editing existing text

- The edit covers the smallest span that carries the defect. Clear text stays as it is.
- Meaning, citations, IDs and paths are preserved exactly.
- The edited text is the output. A structural problem (order, a misplaced section, a missing diagram) is reported to the caller.
- Unclear text becomes a specific question: `Data Model ¶2 — "the consumer retries" — which consumer?` The main conversation asks the user; a subagent returns it in its open questions.

## 6. Markup

- A `<placeholder>` is wrapped in backticks.
- A comparison operator is followed by a space: `< 500 ms`.
- Tables, links and lists stay outside code fences.
