---
name: prose
description: 'This skill governs how a PRD, UXRD, design system, Design Doc, ADR, GDD, or Feature Spec reads — the whole document read top to bottom as its reader meets it, then the sentence-level pass: cutting noise, plain sentences (P1–P5, T1–T5), the R-coded catalogue of AI-writing tells, canonical technical terms in non-English prose, and asking instead of guessing. Automatically loaded when drafting a document''s sentences, or when the user asks for an edit with "tighten this", "make this clearer", "reads like a robot", "de-jargon", "канцелярит", "читается как робот", "сделай понятнее", or "AI tells" are mentioned.'
---

# Prose

`documentation-criteria` "Writing for the Reader" decides what a document says and in what order. This skill decides how it reads: whether a person can read it through and get what they came for, sentence by sentence.

## Applicability

- **Applies to** narrative prose in any document language.
- **Never edited**: tables' identifiers, diagrams, code, IDs, file paths, quoted text, UI strings owned by a UXRD or design system.
- **Exempt**: work plans, instruction text (rules, checklists, gate wording in prompts and templates), and labels a template prescribes.
- **Never a pass over text already written** unless the user asks. An author applies 1.1–1.3 to the sentences it drafts; on a revision, text it was not asked to change stays (`documentation-criteria`, "Revising a Document"). Document review checks meaning, not wording, and does not use this skill.

## 1. The editing pass

The pass starts and ends with the whole document as its reader meets it (1.0); in between, sentences are edited until they clear the exit checks (1.3).

### 1.0 Read it as its reader

Before editing, and again when done, read the whole document top to bottom as its reader: without the conversation that produced it, without the code, in the document's language.

| Document | Reader | Came for |
|---|---|---|
| PRD, Feature Spec, GDD | the user at an approval stop | what we build, and what is left out |
| UXRD, design system | a designer, the frontend implementer | what the user sees and does, screen by screen |
| Design Doc | a reviewer, the implementer months later | how the part works and why |
| ADR | an engineer meeting the decision later | what was chosen, against what, and why |

Mark every place where that reader stalls:

- they must skip a block, or read it twice;
- a name, term, or ID arrives before it is explained (`documentation-criteria` "Terms", "Cite, never retell");
- a table or diagram cannot be read without the prose, or the prose only retells it;
- the same thing is said twice, or two sections disagree;
- they reach the end and cannot say what they came for.

A stall is a finding at its place, citing the `documentation-criteria` rule it breaks; the fix is usually a cut or a move. A structural stall (order, a misplaced section, a missing diagram) is reported per 1.5, not patched in prose.

### 1.1 Cut

- Remove AI tells per [references/ai-tells.md](references/ai-tells.md); every finding names its `R`-code.
- Apply `P1`–`P5` (section 3.1); word lists and techniques are in [references/sentence-craft.md](references/sentence-craft.md).

### 1.2 Unambiguity

- A span the cut left ambiguous or ungrammatical is restated with `T1`–`T5` (section 3.2).
- Every pronoun and demonstrative ("it", "this", «он», «это», «данный») resolves to something named in the same or the previous sentence. No antecedent anywhere → section 4.2.

### 1.3 Exit checks

Counted on the written or edited text; nothing else gates the pass.

- [ ] Every sentence passes `T1`, `T2`, `T5`; every paragraph passes `T3`.
- [ ] No adjective the reader cannot check against a fact in the document (`P2`).
- [ ] Zero surviving `R1`–`R25` tells.
- [ ] Last, on the whole document: the reader from 1.0 reads it top to bottom without a stall and leaves with what they came for.

### 1.4 Edit unit

The rewritten span is the smallest one that carries the defect: a clause, a sentence, or a list row. A defect that crosses sentences (a referent chain, a paragraph's opening, a repeated frame) makes the paragraph the unit.

### 1.5 Output

- The edited text is the output; no defect list unless asked.
- Unclear text goes out as a question (section 4.2). A structural problem (a flow narrated instead of drawn, code threaded through prose, a misplaced section) is reported, never silently fixed.

## 2. Canonical terms

A term that names a real artifact (identifier, type, function, service, package, enum value, setting, file path, section anchor, ID shape such as `AC-03.1`, tool or product name) is reproduced character for character in any language: no translation, transliteration, inflection, re-casing, changed hyphen, expanded acronym, or paraphrase.

- **Non-English prose**: the sentence bends around the term. When grammar needs an inflected form, add a generic head noun that takes the ending: «в сервисе `ThreadsService`», not «в ThreadsService'е».
- **First use**: the term plus a short gloss in the document's language (`documentation-criteria` "Terms"); later mentions use the bare term.
- **Unsure whether canonical**: treat it as canonical. **One name per concept** (`R3`).

## 3. Rule sets

`P1`–`P5` cut what is wrong; `T1`–`T5` shape what survives. When a `T`-rule and the reader's comprehension conflict, keep the clause the reader needs and split the sentence.

### 3.1 P1–P5: cut the noise

| # | Rule |
|---|---|
| **P1** | **Every word tells.** No unnecessary word in a sentence, no unnecessary sentence in a paragraph. Filler, throat-clearing, and contextual redundancy go. |
| **P2** | **Facts, not evaluations.** An adjective the reader cannot verify ("robust", «надёжный») is replaced by the fact that earns it, or deleted. |
| **P3** | **No qualifiers or hedges.** Genuine uncertainty is an open question, never hedging prose. |
| **P4** | **Explain the new through the known.** Anchor an unfamiliar concept to one the reader holds; chain reasoning step by step. |
| **P5** | **Fewest words** that still pass 1.3. |

### 3.2 T1–T5: plain sentences

| # | Rule |
|---|---|
| **T1** | **One assertion per sentence**, about 25 words or fewer (Russian about 20). Over the ceiling → subordinate one half to the other, or fold the fragment into its neighbour; never chop it into flat clauses (`R12`). |
| **T2** | **Active voice, named actor**: «сервис отклоняет запрос», not «запрос отклоняется». |
| **T3** | **One topic per paragraph.** It opens on its topic sentence; the close adds a fact rather than restating the opening (`R15`). |
| **T4** | **Concrete noun, action verb**: "deletes the thread", not "handles thread removal". A verbal noun that names a thing or a term of art stays. |
| **T5** | **Plain words.** A word with a plain equivalent in the vocabulary is replaced by it. Three such words in one sentence → rewrite the sentence. |

## 4. Standing rules

### 4.1 Reproduce what the source states

- Citations, IDs, and paths are copied exactly. A citation that contradicts the surrounding text is raised as a question naming both readings, not corrected on a guess.
- Meaning is preserved exactly: no load-bearing fact is added or dropped.
- A passage already clear and lean is left alone.

### 4.2 Unclear text: ask, don't guess

Triggers: a referent with no antecedent, an undefined term, an unparseable claim, an implied but absent fact ("much faster" with no baseline), a contradiction.

- Ask the specific question: `Data Model ¶2 — "the consumer retries" — which consumer?` In the main conversation ask the user; as a subagent return it in the response's open questions. Never close by guessing.

### 4.3 Where each document leans

PRD, Feature Spec, GDD: puffery (`P2`, `R1`, `R20`) → the observable outcome. UXRD, design system: concrete user-visible behaviour (`T4`). Design Doc, ADR: nominalisations and bureaucratese (`T4`, `T5`), exact terminology (section 2).

### 4.4 Rendering-safe markup

- A `<placeholder>` is wrapped in backticks, or Markdown swallows it.
- A comparison operator gets a space: `< 500 ms`.
- Renderable content (tables, links, lists) is never wrapped in a code fence.
