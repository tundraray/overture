# AI-writing tells

Patterns that mark prose as machine-written, coded `R1`–`R25`; a finding cites the code. Most work the same in any language; where a tell is a word list, a Russian document is checked against the Russian list. Scope: narrative prose only (SKILL.md, Applicability).

## 1. Vocabulary tics

**R1**: over-used AI vocabulary.

- **English**: delve, tapestry, realm, landscape (figurative), navigate (figurative), testament to, stands as, plays a pivotal / crucial / key role, underscores, showcase, boasts, holistic, nuanced, multifaceted, ever-evolving, fast-paced, in today's world, seamless, leverage.
- **Russian**: играет ключевую / важную роль, является ключевым, неотъемлемая часть, комплексный подход, бесшовный, всесторонний, в современном мире, на сегодняшний день, данный (as «этот»), осуществляет, обеспечивает (when nothing concrete is provided), позволяет (as a filler verb), представляет собой.

Fancy borrowings are `T5`, marketing adjectives `P2`, intro filler `P1`; their lists are in [sentence-craft.md](sentence-craft.md).

## 2. Structural tells

- **R2 Rule of three**: a triad picked for rhythm: «быстро, надёжно и удобно». Three items the facts supply are a count, not a tell.
- **R3 Synonym cycling**: one thing renamed every sentence: «сервис» → «модуль» → «решение». Pick one name and keep it.
- **R4 Bold-label micro-headers**: "**Performance:** It is fast. **Security:** It is safe." where a sentence or a real table serves better. A term-definition list is not this tell.
- **R5 Dash splice**: an em dash bolting on a clause or aside, or staging a pause: "The cache is warm — and that changes everything." Use a comma, colon, full stop, or parentheses. Allowed: a dash in a table cell, after a bold term in a definition bullet, and the dash Russian grammar requires («Беседа — это список сообщений»).
- **R6 Identical section shape**: every section the same length and structure, as if stamped from one mould.

### Rhetorical scaffolding

- **R7 Antithesis**: an opposition built for cadence that carries no information: «Дело не в скорости, а в доверии».
- **R8 Corrective negation**: asserting by first denying a strawman: «не просто X, а Y». State the claim once, positively.
- **R9 Negative parallelism**: a run of «никаких …, никаких …».
- **R10 Negative anaphora**: consecutive sentences opening with the same negation: «Он не кэширует. Он не повторяет».
- **R11 Repeated frame**: back-to-back sentences built on one syntactic frame. Parallel construction inside one sentence is fine.
- **R12 Parataxis**: a run of short flat clauses: "The job starts. The queue fills. The worker dies." Fix by subordinating one half or folding the fragment into its neighbour.
- **R13 Paragraph pinning**: a paragraph that opens and closes on the same phrase or idea.
- **R14 Throat-clearing opener**: a first sentence that announces the topic: «В данном разделе рассматривается …». Delete it; the heading says it.
- **R15 Summary beat**: a closing sentence that restates the paragraph: «Таким образом, …».
- **R16 Landing sentence**: a short final line placed for effect: «В этом и весь секрет».
- **R17 Stacked nouns**: three or more nouns chained into one modifier, in Russian a genitive chain: «процесс проверки корректности данных запроса пользователя». Unpack it into a verb: «сервис проверяет, что пользователь прислал корректные данные».

Hedges and intensifiers are `P3`, nominalisation `T4`, corporate verbs `T5`, an over-long sentence `T1`.

## 3. Tone tells

- **R18 Sycophancy**: «Отличный вопрос!».
- **R19 Hollow conclusion**: «В заключение, X является мощным инструментом …». Cut it.
- **R20 Undue significance**: «Это важнейший шаг на пути к …».
- **R21 Hedging overload**: «может», «возможно», «в ряде случаев», «как правило» stacked until nothing is asserted.
- **R22 Collaborative filler**: «Давайте рассмотрим», «Разберёмся».

## 4. Tooling leakage

**R23**: the machinery that produced the document shows in its prose: an agent name as the subject, a raw field or mode, a slash command, a reviewer's finding ID. "`requirement-analyzer` returned `scale: large`" → "the feature is large: it changes three containers".

## 5. Written-surface tells

- **R24 Provenance narration**: a phrase about how the document was made rather than about the system: «как было сделано», «восстановлено», «теперь также», «по итогам ревью». Delete it; `documentation-criteria` "Current truth only" says where history goes.
- **R25 Section sign**: a section is cited by the word and its number or heading (`раздел 5`, "Data Model"), never by §.
