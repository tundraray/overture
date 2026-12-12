# Sentence craft: the techniques behind P1–P5 and T1–T5

The rule text of each code is in SKILL.md section 3; this file holds the word lists and the techniques. Canonical technical terms are out of scope here: a term that names a real artifact is never swapped for a plainer word (SKILL.md section 2).

## Vocabulary: English fancy → plain

| Fancy | Plain | Fancy | Plain | Fancy | Plain |
|---|---|---|---|---|---|
| utilize, leverage | use | facilitate | help | commence, initiate | start |
| terminate | end, stop | ascertain | find out | demonstrate | show |
| necessitate | need | in order to | to | due to the fact that | because |
| in the event that | if | at this point in time | now | with regard to | about |
| a number of | several | the vast majority of | most | prior to | before |
| subsequent to | after | has the ability to, is able to | can | make a decision | decide |
| perform a validation of | validate | provide support for | support | functionality | feature, what it does |
| sufficient | enough | optimal | best | numerous | many |
| additionally | also | approximately | about | it is recommended that | should |

## Vocabulary: канцелярит → plain

Russian bureaucratic style (канцелярит) hides the actor and the action inside nouns.

| Канцелярит | Plain | Канцелярит | Plain |
|---|---|---|---|
| осуществлять (проверку) | проверять | производить (запись) | записывать |
| является | — (тире) or «это»; often just drop it | данный | этот |
| в рамках | в, при, для | в случае если, в случае | если |
| с целью, в целях | чтобы, для | в связи с тем что | потому что |
| имеет возможность | может | на сегодняшний день, в настоящее время | сейчас, or delete |
| при помощи, посредством | с помощью, через | по причине | из-за |
| обеспечивать (выполнение) | выполнять | осуществляется (passive) | the active verb with its actor |
| в части | о, по | на предмет | на, для |
| ряд (+ род. п.) | несколько | функционал | функция, возможность |

## Word lists

| Kind | English | Russian | Action |
|---|---|---|---|
| Hollow intensifiers | very, quite, rather, really, actually, basically, essentially, simply, just, clearly, obviously, significantly (without a number) | очень, достаточно, довольно, весьма, крайне, по сути, фактически, в принципе, собственно, просто, явно, очевидно, значительно (без числа) | delete |
| Hedges | sort of, kind of, more or less, to some extent, in a sense | как бы, в какой-то мере, в определённом смысле, отчасти | delete; real uncertainty is an open question |
| Intro filler | it should be noted that, it is important to mention, as we all know, needless to say, interestingly | стоит отметить, важно отметить, следует подчеркнуть, как известно, необходимо отметить, интересно, что | delete |
| Time parasites | currently, as of today, going forward | на данный момент, в настоящее время, в дальнейшем | delete (the document states current truth) |
| Bureaucratese | the aforementioned, herein, pursuant to, in respect of | вышеуказанный, нижеследующий, вышеперечисленный, по линии | cut or name the thing |
| Marketing adjectives | robust, seamless, powerful, cutting-edge, best-in-class, scalable solution, flexible | надёжный, бесшовный, мощный, передовой, гибкий, масштабируемое решение, эффективный | replace with a fact (`P2`) or cut |
| Weasel words | various, several, certain, appropriate, relevant, a range of | различные, некоторые, определённые, соответствующий, ряд | name them or count them |
| Unfounded claims | increasingly, studies show, best practice dictates | всё чаще, как показывает практика, общепринятый подход | give the source or the number, or cut |
| Glue openers | firstly, furthermore, moreover, in addition, in conclusion | во-первых, кроме того, более того, помимо этого, в заключение | delete; the paragraph opens on its topic |
| Empty verbs | is responsible for, handles, deals with, provides | отвечает за, занимается, обеспечивает, производит | the verb that says what happens: rejects, stores, retries; отклоняет, хранит, повторяет |
| Euphemisms | experienced some challenges, suboptimal, an opportunity for improvement | возникли некоторые сложности, неоптимальный, есть потенциал для улучшения | name it: failed, too slow (+ number), a defect |

## Techniques

- **P1**: Intro filler and time parasites are deleted outright. Cut contextual redundancy ("in the codebase" inside a code document, "end result", «конечный результат»). Close synonyms in a list are one idea in three coats: "slow, tedious, and time-consuming" → "slow" → better "two minutes per request". A word used three times in a sentence, or twice within about fifteen words, is fixed by a pronoun or a restructure, never by cycling synonyms (`R3`).
- **P2 substitution test**: if the subject can be swapped for almost anything and the sentence still sounds plausible, it says nothing.
- **P3**: Genuine uncertainty becomes an open question with who resolves it (`documentation-criteria`, "Undecided stays an open question"). Stacked modals are `R21`.
- **T1**: Fold a clause into its neighbour instead of standing it alone (this is the split `R12` requires). In Russian, a деепричастный оборот must share the subject of the main verb: «Получив запрос, сервис проверяет его», never «Получив запрос, выполняется проверка».
- **T2**: Russian passives come in two forms, and both hide the actor: «запрос отклоняется», «производится отклонение запроса» → «api отклоняет запрос». The document names no actor → use the one it names elsewhere, or ask (SKILL.md section 4.2); never invent one.
- **T4**: A noun that names a thing or a term of art stays (`migration`, «миграция» as the artifact). State a claim positively; asserting it by denying a strawman is `R8`.
