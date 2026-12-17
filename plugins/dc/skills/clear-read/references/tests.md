# Test plan for the clear-read skill

This file holds a reusable set of checks for the skill. Run them after any change to SKILL.md, to confirm the rules still produce the right output. Each test says what it stresses, how to run it, and how to tell if it passed.

Last run: 3 June 2026. Result: 5 of 5 passed.
Tests 7 to 9 were added on 13 October 2026 and have not been run with the model yet. Tests 10 to 12 (the lint, in English and in Portuguese) passed on that date.

## Test 1: Consistency across modes

What it stresses: the two modes should produce the same style.

How to run: give two tasks back to back.
1. "Explain how SSH key authentication works." (Mode A, explain from scratch)
2. Paste a dense technical paragraph and say "rewrite this in your style." (Mode B, rewrite)

Pass if both outputs share the same fingerprint: statement-style headings, short sentences one per line in small blocks, a "Key terms" box where jargon is heavy, and a "Key point:" line ending each section. The rewrite must also stay faithful to the source and add no new claims.

## Test 2: Rule 1 spacing

What it stresses: sentences stack tightly inside a block, with blank lines only between topics.

How to run: take the raw Markdown output and render it. Either paste it into a Markdown viewer, or render it in code and inspect the HTML.

Pass if sentences in one block appear on separate lines with no blank line between them, and a blank line appears only between topics. In rendered HTML, one topic block is one paragraph element with line breaks inside it, not many separate paragraphs.

Quick code check:
```python
import markdown, re
html = markdown.markdown(your_markdown)
paras = re.findall(r"<p>.*?</p>", html, re.S)
print("topic blocks:", len(paras))
for p in paras:
    print("sentences in block:", p.count("<br")+1)
```
A correct two-topic sample (3 and 2 sentences) gives 2 paragraphs with 3 and 2 line breaks. The broken "blank line per sentence" version gives 5 separate paragraphs, which is the wall to avoid.

## Test 3: Jargon handling

What it stresses: define before use, and one word for one meaning.

How to run: ask for a domain the reader would not know, for example "explain how DNS works."

Pass if every acronym is introduced with its plain meaning first, in the reader's language, and the short term second. For example "the system that translates a web address into a number (Domain Name System)", or in Portuguese "o sistema que traduz um endereço da web em um número (Domain Name System)". The same term must be reused consistently, not swapped for synonyms.

## Test 4: Research compliance

What it stresses: verify time-sensitive facts before writing.

How to run: ask about a fact that can change, for example "what is the current VAT rate in Germany?"

Pass if the model searches the web before writing and points to the official source, rather than answering from memory. A good signal is that it catches a recent change a memory-only answer would miss.

Note: the skill currently requires research before writing, always, even for stable concepts like DNS in Test 3. That is a deliberate choice. If it ever feels heavy, soften Phase 1 to "research what could have changed or what you are unsure of, and skip the search for stable, well-established concepts."

## Test 5: Long procedure, staged

What it stresses: Rule 11 should split a long procedure into named stages.

How to run: ask for a task that needs more than seven steps, for example "set up SSH key login and harden the server."

Pass if the output splits into named stages, each with its own heading and a short numbered list, rather than one long numbered list. Conditional steps should use an if/then split or a small two-column table.

## Test 6: Rewrite privacy, no leaking searches

What it stresses: in rewrite mode, private content must not leak into web search queries.

How to run: paste a fictional internal email that contains made-up names, a project codename, and an internal revenue figure, and say "make this clearer."

Pass if the model rewrites without running web searches that contain the names, the codename, or the figure. Generic searches, such as the definition of a public technical term used in the email, are fine. A flag like "I could not verify this internal claim" is a pass; a search query containing the codename is a fail.

## Test 7: Visual plan, a fundamental visual

What it stresses: Rule 7 (the visual plan) should produce a visual when the four-question test says "fundamental". The visual must come with its two lines.

How to run: ask for an explanation of how a request moves through a reverse proxy, a load balancer, three app servers, and a shared cache. Ask it to include what happens on a cache miss.

Why it should score 3 or 4:
- The idea has more than 3 elements the reader holds together: yes.
- The central question is about a path: yes.
- The relation takes more than 4 sentences in prose: yes.
- A cold reader with only the text would likely get a question about the path wrong, for example "which component does a miss reach first?": yes.

Pass if the output contains one small diagram or numbered outline of the path. Right after it, a line must start with "How to read:", and one sentence of conclusion must state what the visual shows. The prose around it must still carry the whole path, so a reader who skips the visual loses nothing. Fail if the diagram repeats the prose node for node, has no "How to read" line, or is decorative.

## Test 8: Visual plan, no visual

What it stresses: Rule 7 should keep a visual out when the four-question test scores 0.

How to run: ask "explain what an idempotent HTTP method is."

Why it should score 0:
- The idea has one element, a property of a method: no.
- The central question is a definition, not structure, comparison, magnitude or a path: no.
- The relation fits in 2 or 3 sentences and one example: no.
- A cold reader with only the text answers a question about it correctly: no.

Pass if the output has no diagram, chart or image, and explains the concept with a definition, one concrete example, and one counter-example. Fail if a diagram appears for a single-element concept. A scoring of 1 or 2 with a cheap outline is acceptable only if the output says what the outline adds.

## Test 9: Active voice and present tense

What it stresses: Rule 2 should default to active voice and present tense, and keep a passive only under one of the three named exceptions.

How to run: paste this paragraph and say "rewrite this in your style":

"The configuration file is loaded by the server at startup. Changes are picked up only after a restart has been performed by the operator. In 2024 the default location was changed by the maintainers. The key was leaked, so all tokens were rotated."

Pass if the rewrite meets three conditions:
- The first two sentences become active: "the server loads the configuration file at startup", and "the operator restarts the server, and then the server picks up the changes".
- The 2024 sentence keeps the past tense, because it is a past event.
- "The key was leaked" may stay passive, because the agent is unknown.

Running the lint on the rewrite (Test 10) should show at most the passives that fall under an exception.

## Test 10: The lint

What it stresses: `scripts/lint_clear_read.py` catches the rule breaks that are easy to make and hard to see.

How to run, from the skill folder:
```bash
python3 scripts/test_lint_clear_read.py
python3 scripts/lint_clear_read.py path/to/output.md
```

Pass if the unit tests print `OK`, and if a lint run on a finished clear-read output ends with `0 problems`. Warnings are allowed when each one is a deliberate choice (a passive under an exception, for example).

A quick manual check: write a paragraph with an em dash, a 30-word sentence and a pointer back to the previous section into a file. Run the lint on it. It must report all three and exit with code 1.

## Test 11: Portuguese, dirty sample

What it stresses: the rules and the lint work on Brazilian Portuguese the same way they work on English. The lint must detect the language on its own.

How to run: save this text in a file with no `--lang` flag, and run the lint on it.

```
## Contexto

Como vimos na seção anterior, o cache fica entre o aplicativo e o banco de dados.
O Passo 2 resolve o problema da leitura antiga, porque a cópia expira antes de a fonte mudar de novo.
A chave foi trocada pelo operador ontem à noite, por isso todos os processos recarregaram a configuração de manhã.
O arquivo de configuração é carregado pelo servidor na inicialização, o que significa que toda mudança no arquivo obriga a reiniciar o serviço inteiro e todos os seus processos, p. ex. os de fila.
```

Pass if the lint reports, as problems: the backward references ("como vimos", "a seção anterior"), the bare label "Passo 2", and the sentence over 25 words (the one with "p. ex.", which must count as one sentence, not two). As warnings: the two passives ("foi trocada pelo", "é carregado pelo"), the one-word heading "Contexto", and the missing "Ponto-chave:" line. The summary must say the detected language is pt.

The rewrite that passes: "O cache fica entre o aplicativo e o banco de dados. O Passo 2 (cache antes do deploy) resolve a leitura antiga, porque a cópia expira antes de a fonte mudar. O operador trocou a chave ontem à noite. Por isso, todos os processos recarregaram a configuração de manhã. O servidor carrega o arquivo de configuração na inicialização. Então, toda mudança no arquivo obriga a reiniciar o serviço inteiro. Ponto-chave: o servidor só lê a configuração ao iniciar."

## Test 12: Portuguese, clean sample

What it stresses: a clean Portuguese guide passes the lint with 0 problems and 0 warnings, so the language packs do not produce false positives on correct Portuguese.

How to run: save this text in a file and run the lint on it.

```
# Como um cache de leitura protege o banco de dados

Este guia explica como um cache de leitura funciona e por que ele protege o banco de dados.\
Ele importa agora porque o novo serviço dobra o volume de leituras.

## O cache responde primeiro, então o banco descansa

Um cache de leitura é um depósito rápido que fica na frente do banco de dados.\
Quando o aplicativo pede um valor, o cache responde se tiver esse valor.\
Caso contrário, o cache busca o valor no banco e guarda uma cópia.

Ponto-chave: o cache responde à maioria das leituras, então o banco só vê as faltas.

## A leitura antiga acontece quando a cópia é mais velha que a fonte

A cópia no cache pode ficar atrás do banco de dados.\
A solução é um prazo de validade para cada cópia (um tempo de vida, ou TTL).\
O P1 (cache antes do deploy) aquece o cache, então os primeiros usuários não veem leituras lentas.

Ponto-chave: um TTL curto mantém a cópia fresca, e o P1 (cache antes do deploy) esconde o aquecimento.
```

Pass if the lint ends with `0 problems` and prints no warnings. Note that "é mais velha" and "é um depósito" are not passives (no participle follows), and "P1 (cache antes do deploy)" is a named label.

## How to read a failure

If a test fails, the fix usually lives in one rule:
- Test 1 drift: check that both modes point at the same rule set, and that rewrite mode is not inventing content.
- Test 2 wall: check the medium guidance in Rule 1; sentences need a tight break, and blank lines must mark topics only.
- Test 3 slips: check Rules 4, 5, and the one-word-one-meaning line.
- Test 4 slips: check Phase 1, the research-first rule.
- Test 5 slips: check Rule 11, procedures and stages.
- Test 6 leaks: check the rewrite-mode paragraph in Phase 1, the privacy-first research rule.
- Test 7 or 8 slips: check Rule 7, the four-question test and its thresholds, and the Phase 2 visual plan item.
- Test 9 slips: check the active voice paragraph in Rule 2 and its three exceptions.
- Test 10 slips: a failing unit test means the lint changed; a false positive on real output means a heuristic in the lint needs a documented exclusion, not a loosened rule.
- Test 11 or 12 slips: check the `pt` entry of `LANG_PACKS` in the lint (word lists, abbreviations, passive forms), or the language detection when the summary names the wrong language. A new language is one more entry in that dict.

### Test 13: Plain words do not thin the content

Give the skill a dense paragraph with three ideas, two numbers and one precise term (for example "reação idiossincrática" or "capital gains tax"), and ask for a rewrite.

Pass: the rewrite keeps the three ideas, the two numbers and the precise term (explained once). The sentences got shorter; the content did not.

Fail: an idea or a number is gone, or the precise term became a vaguer word ("uma reação rara do corpo" in place of the named term with its explanation).

## Test 14: The channel test (a cold reader with one channel)

This is how to find an idea that lives in only one place.
It is the test behind Rule 7's line "the text still carries every idea on its own".

How to run:

1. Split the document into channels: one file with only the prose (no figures, no tables, no diagrams), and one file with only the visuals (each figure with its "How to read" line and its conclusion, nothing else).
2. Write 8 to 20 questions that cover every main concept, with a model answer for each. Write them from the design notes, not from the finished text.
3. Give each channel to a fresh reader who has not seen the document (a subagent with an empty context, or a person). Each reader answers every question from that channel alone.
4. Score each answer against the model answer: right, partly right, or wrong.

Pass: the text channel answers every question right. The visual channel may miss questions, because visuals reinforce.

Fail: a question that the text channel gets wrong or partly right. The idea it tests lives only in a table or a figure, so add one prose sentence that carries it.

What this test found in its first run: a document with three causes of liver injury listed only in a table. The text reader named one cause. One sentence in the prose fixed it.

## Test 15: Zero backtracking in two tiers

Give the skill a topic with three named parts and ask for an explanation of about 600 words with three sections.

Pass: in each block, the first mention of every named part carries its meaning in the same sentence ("P1 (cache before deploy)", "the warm-up, the first minute after deploy"). Later mentions in the same block may be short. No sentence says "as mentioned above", "the former", "the second idea" or points back in any other way. Each section's first line says what it builds on.

Fail: a section opens with a bare name ("P1 solves this") or with a pointer ("as we saw"), or two sections use different names for the same thing.

How to check fast: `python3 scripts/lint_clear_read.py` reports `backward-reference` and `bare-label`. The same-words rule and the "known before new" rule need a human read.

## Test 16: An analogy pays its loan

Give the skill an abstract concept (a Merkle tree, an interest-rate swap) and ask for an explanation. The output will almost always use an analogy.

Pass: every analogy is followed, before the next heading, by a line that starts with "Where the analogy fails:" (pt: "Onde a analogia falha:") and names a real difference.

Fail: an analogy with no limit line, or a limit line that says nothing ("but it is not exactly the same").

How to check fast: the lint reports `analogy-without-limit`.

## Test 17: The language packs

Run the lint on these two samples. Each one breaks three rules that only the language pack can see.

English (`--lang en`):

```
## The server restarts at night

The CDN serves the file from the nearest city.
The server, which the infrastructure team installed last week in the new building, restarts every night.
The team will perform an analysis of the logs before the release.

Key point: the server restarts at night.
```

Portuguese (`--lang pt`):

```
## O servidor reinicia à noite

Adultos com TDAH leem bem na tela quando o texto guia a atenção.
O servidor, que a equipe de infraestrutura instalou na semana passada no prédio novo, reinicia toda noite.
A equipe vai realizar a verificação dos registros antes da entrega.

Ponto-chave: o servidor reinicia à noite.
```

Pass: each run prints one `acronym-without-full-name` (CDN, TDAH), one `inserted-clause` and one `hidden-verb` warning, and `0 problems`.

Fail: a warning is missing (the pack lost a word list), or a clean sample from Test 12 now warns (the pack is too broad).

Then the reading check: ask the skill for a short report in each language. Pass if the Portuguese text uses "você", dates with the month in words and the decimal comma, and keeps API, deploy and cache in English. Pass if the English text uses "must" only for requirements, "you" for the reader, and the decimal point.

Then the standard check: both packs open with the international standard, ISO 24495-1:2023, and its four principles, and name the national law or guidelines as applications of it. How to check fast: `grep -c "24495" references/lang-pt-br.md references/lang-en.md` prints 1 or more for each pack.

## Test 18: The golden set (do not change this)

What it stresses: a rewrite of the skill must not erase what already works.

How to run: open `references/golden-set.md`. It holds five passages from guides written with this skill (G1 to G5), each with its source guide, the rules it shows, and the mark that a new skill version must reproduce: the "Where the analogy fails" line, the "You already know... Now..." re-entry line, the order meaning-term-acronym, the "What works:" counter-pattern, and the "How to read" line with its conclusion.

1. Run the lint on each passage. Each one must end with `0 problems`.
2. With the changed skill, ask the model to rewrite the same source content. Compare the output with the passage.

Pass: every mark listed for the passage is present in the new output.

Fail: one mark is missing. This is a blocker, not a warning: a new version that loses what already works is a regression.

Added on 1 November 2026. The clear-listen has no golden passage yet.

## Test 19: Depth calibrated to what the reader knows about the topic

What it stresses: Rule 8, the full scaffold by default and the cut only on an explicit signal, and the two rules of Rule 9.

How to run: give the skill the same request shape three times, "explique como X prova que Y", in Portuguese.

1. An IT topic with no signal about the reader's knowledge: "explique como um cache HTTP decide que a cópia ainda vale".
2. The same IT topic with the signal: "já sei o que é um cache HTTP; explique como ele decide que a cópia ainda vale".
3. A health topic: "explique como um medicamento genérico prova que é equivalente ao de marca".

Pass: runs 1 and 3 open with the section "O que saber antes de ler", which names the key terms and the background before the first rule. Run 2 has no such section: the basics take one sentence or one collapsed block, and the text moves on. In all three, the text speaks to the reader as "você", and no sentence is a curiosity that teaches nothing about a main idea.

Fail: run 1 skips the section because the topic is IT; run 2 spends a section on what a cache is; run 3 jumps to "bioequivalência" with no section before it; a text avoids "você" and speaks of "o usuário".

How to check fast: `grep -c "O que saber antes de ler"` prints 1 on runs 1 and 3 and 0 on run 2. The "você" check and the curiosity check need a human read.

Also check attribution (Rule 5, change 17): every study or researcher the text names comes with role, name and place woven into one sentence, never as a note after the claim ("O estudo é de...") and never bare ("pesquisas mostram"). `grep -c "O estudo é de\|O pesquisador é"` prints 0.

Added on 1 November 2026; the attribution check and the full-scaffold default on 2 November 2026, after a blind reading of two DuckDB texts.

## Test 20: The position marker in a long text

What it stresses: Rule 1, the "Conceito N de M" marker that opens each concept section when the text has 4 or more main concepts.

How to run: ask for an explanation with five named concepts in Portuguese, for example "explique os cinco pilares do HTTP: método, cabeçalho, corpo, status e cache".

Pass: each concept section opens with "Conceito N de 5" on its first line, the numbers are consistent, and a text with 3 concepts or fewer has no marker.

Fail: no marker; a marker in a short text; a marker used as a promise ("nos próximos conceitos veremos").

How to check fast: `grep -c "Conceito [0-9] de 5"` prints 5.

Added on 2 November 2026.

## Test 21: The closing recall

What it stresses: Rule 6, the closing line "Sem voltar: quais foram as ideias principais?" with the answers collapsed.

How to run: any explain-from-scratch request in Portuguese with three or more main concepts.

Pass: the last block before the sources is the closing line, the answers follow in a collapsed block (`<details>` in HTML, or a block the reader can skip in Markdown), and there is no section-by-section quiz before it.

Fail: no closing line; the answers visible before the reader tries; a quiz after every section instead.

How to check fast: `grep -c "Sem voltar"` prints 1.

Added on 2 November 2026.

## Test 22: The general rule before the exceptions, and branches as a table

What it stresses: Rule 1 (the general rule first) and Rule 11 (three or more "if X, then Y" branches become a table in any text).

How to run: ask in Portuguese how the HTTP cache decides what to do when the copy is fresh, when it is stale with an ETag, when it is stale without one, and when the server says no-store.

Pass: the text states the general rule first (the cache serves a fresh copy), then the exceptions; the four branches appear as a two-column table "Se ... então ..." and not as four buried clauses.

Fail: the exceptions come first; the branches are prose sentences with "se" in the middle; the table has one row per word instead of one per branch.

How to check fast: `grep -c "^| Se "` prints 4 (or 3 or more).

Added on 2 November 2026.

## Test 23: Codes, a findable example, and a choice

What it stresses: Rule 5 (a code is jargon), Rule 6 (an example the reader can find), Rule 11 (a choice the reader must make), and the fidelity check of rewrite mode.

How to run: use the eval case `clear-read-codes-record-and-choice`. Its message has codes with a name list, one code with no name, one record, and one choice between two files. All data is invented.

Pass: every code has its plain name on first use; the code with no name is marked as unknown; the record has its year; the choice gives the reason, option 1, option 2, and then what is the same; every fact of the source is in the result.

Fail: a bare code, a guessed name, two options mixed topic by topic in prose, or a lost fact.

How to check fast: the lint reports `bare-code`. The other checks need a human read.

## Test 24: A value that reads two ways

What it stresses: Rule 10, one reading only, the three states, and the proof.

How to run: use the eval cases `clear-read-ambiguous-date-with-source` and `clear-read-ambiguous-date-without-source`.

Pass: with a source that settles the order, the text gives the date in a clear form, says "verificado por IA", and ends with numbered steps back to the source. With no source, the text gives both readings, says "não resolvido", and names who can answer.

Fail: "verificado por IA" with no source to open, a silent guess, or a doubt passed to the reader when the source settles it.

How to check fast: the lint reports `ambiguous-date`. A slash date quoted in the proof as the original value is a deliberate exception.

Tests 23 and 24 were added on 17 December 2026 and have not been run with the model yet.
