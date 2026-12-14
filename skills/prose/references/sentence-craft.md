# Sentence craft: the techniques behind P1–P5 and T1–T5

Rule text: SKILL.md section 3. A canonical term is never swapped for a plainer word (SKILL.md section 2).

## Vocabulary: English fancy → plain

utilize, leverage → use · facilitate → help · commence, initiate → start · terminate → end · ascertain → find out · demonstrate → show · necessitate → need · in order to → to · due to the fact that → because · in the event that → if · with regard to → about · a number of → several · prior to → before · subsequent to → after · is able to → can · make a decision → decide · perform a validation of → validate · functionality → feature · sufficient → enough · optimal → best · numerous → many · additionally → also · it is recommended that → should

## Vocabulary: канцелярит → plain

осуществлять (проверку) → проверять · производить (запись) → записывать · является → тире, «это», or drop it · данный → этот · в рамках → в, при, для · в случае (если) → если · с целью, в целях → чтобы, для · в связи с тем что → потому что · имеет возможность → может · на сегодняшний день, в настоящее время → сейчас, or delete · посредством → через, с помощью · по причине → из-за · обеспечивать (выполнение) → выполнять · осуществляется (passive) → the active verb with its actor · в части → о, по · на предмет → на, для · ряд → несколько · функционал → функция

## Word lists

| Kind | English | Russian | Action |
|---|---|---|---|
| Intensifiers, hedges, intro filler, glue openers, time parasites | very, quite, really, basically, just, clearly, sort of, more or less, it should be noted that, needless to say, furthermore, moreover, in conclusion, currently, going forward | очень, достаточно, весьма, по сути, фактически, просто, очевидно, как бы, в какой-то мере, стоит отметить, следует подчеркнуть, как известно, кроме того, более того, в заключение, на данный момент, в дальнейшем | delete; real uncertainty is an open question |
| Intensifier without a number | significantly | значительно | give the number or delete |
| Bureaucratese | the aforementioned, herein, pursuant to | вышеуказанный, нижеследующий, по линии | cut or name the thing |
| Marketing adjectives | robust, seamless, powerful, cutting-edge, flexible, scalable solution | надёжный, бесшовный, мощный, передовой, гибкий, эффективный | replace with a fact (`P2`) or cut |
| Weasel words | various, certain, appropriate, relevant, a range of | различные, некоторые, определённые, соответствующий | name them or count them |
| Unfounded claims | increasingly, studies show, best practice dictates | всё чаще, как показывает практика, общепринятый подход | give the source or the number, or cut |
| Empty verbs | is responsible for, handles, deals with, provides | отвечает за, занимается, обеспечивает, производит | the verb that says what happens: отклоняет, хранит, повторяет |
| Euphemisms | experienced some challenges, suboptimal | возникли некоторые сложности, неоптимальный | name it: failed, too slow (+ number), a defect |

## Techniques

- **P1**: Delete intro filler, time parasites, and contextual redundancy («конечный результат», "in the codebase" inside a code document). Close synonyms in a list are one idea: "slow, tedious, and time-consuming" → "two minutes per request". A word repeated within about fifteen words is fixed by a pronoun or a restructure, never by synonyms (`R3`).
- **P2 substitution test**: if the subject can be swapped for almost anything and the sentence still sounds plausible, it says nothing.
- **P3**: Genuine uncertainty becomes an open question with who resolves it (`documentation-criteria`, "Undecided stays an open question").
- **T1**: In Russian, a деепричастный оборот shares the subject of the main verb: «Получив запрос, сервис проверяет его», never «Получив запрос, выполняется проверка».
- **T2**: Both Russian passive forms hide the actor («запрос отклоняется», «производится отклонение»). No actor named in the document → use the one it names elsewhere, or ask (SKILL.md section 4.2); never invent one.
