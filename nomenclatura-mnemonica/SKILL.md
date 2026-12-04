---
name: nomenclatura-mnemonica
description: Matriz de candidatos a nome (critério → candidato → nota → observação) mais ficha de decisão datada — processo de nomear repositório, ferramenta, protocolo ou organização de projeto. Carregar ANTES de batizar um projeto novo, ou antes de decidir renomear algo que já está publicado.
---

# Nomenclatura mnemônica de projeto

Revisado em: 2026-11-29

Proveniência: documento de nomenclatura de um projeto de biblioteca aberta, escrito depois de abandonar um nome descritivo — composto, com travessão, que não cabia em SMS nem sobrevivia a ser ditado ao telefone. Esta skill fica com o processo: critérios, matriz, desempate e registro. A decisão particular registrada naquele documento é um caso de aplicação, não recomendação. Não cobre registro de marca (decisão jurídica) nem divulgação do nome; quando existir a skill de registro de decisões do acervo, a ficha daqui é a entrada dela.

## 1. Use quando / Não use quando

- **Use quando** você vai criar repositório, biblioteca, CLI, protocolo ou organização e o nome ainda é uma palavra solta na conversa.
- **Use quando** o nome atual já circula e você precisa decidir se renomeia — o custo da troca é uma conta desta skill.
- **Não use quando** o nome é imposto de fora (cliente, órgão, padrão da indústria): só a parte de artefatos internos se aplica.
- **Não use quando** a dúvida é o nome de arquivo, variável ou função em código existente — convenção de código resolve, e troca por gosto suja `git blame`.
- **Não use quando** a pergunta é "qual marca registrar": isso é decisão jurídica; esta skill só elimina candidato com colisão evidente.

## 2. Entradas / pré-requisitos

- Uma frase sobre o que o projeto faz, escrita **sem nome próprio**. Sem ela todo candidato parece bom.
- A lista de idiomas em que o nome precisa funcionar. Mínimo português e inglês; some os idiomas em que o projeto publica.
- Onde o nome vai aparecer: domínio, handle de repositório, comando de terminal, nome de pacote.
- A decisão prévia de adotar um nome novo. Esta skill decide **qual** nome, não **se** vale renomear — e as duas perguntas misturadas contaminam as duas.
- Se faltar a lista de idiomas, adote português + inglês e escreva a suposição na ficha.

## 3. Os cinco critérios — filtro declarado, não gosto

- **Brevidade: até 6 caracteres, uma ou duas sílabas, sem acento.** Cabe em SMS, em comando e em adesivo; o nome descritivo abandonado na origem falhava justamente no SMS e no telefone.
- **Memorabilidade: remete a conceito que a pessoa já tem na cabeça.** Referência prévia não precisa ser ensinada — o nome vira o atalho para o projeto.
- **Replicabilidade: ditável ao telefone, escrevível à mão, reconhecível apesar de erro de ortografia.** O nome circula por canais que você não controla; se não sobrevive ao erro de quem digita, a busca não chega a você.
- **Atemporalidade: não é moda, não é nome de pessoa, não é marca registrada.** Nome de moda envelhece em cinco anos; nome de pessoa cria constrangimento a cada fork, doação ou homenagem.
- **Universalidade: não é específico de uma cultura e não apropria nada.** Nome que só funciona no idioma de origem exige legenda em toda apresentação — e a legenda não é memorável.
- **Nota por critério, nunca nota única de conjunto.** Nota única esconde qual critério decidiu e não se reaproveita na decisão seguinte.

## 4. Nome de projeto ≠ nome de artefato interno

- **A raiz é curta e mnemônica; cada artefato interno carrega a raiz como prefixo e o papel como sufixo** — `<raiz>-core`, `<raiz>-protocol`, `<raiz>-node`, `<raiz>-<adaptador>`.
- **Assim um único nome memorável cobre o ecossistema inteiro.** Sem prefixo comum, cada componente ganha apelido próprio e o projeto passa a ter tantos nomes quantos artefatos.
- **Acento, hífen e caixa ficam no artefato, nunca na raiz.** A raiz precisa sobreviver ao teclado sem acento e à grafia em maiúsculas sem virar outra palavra.
- **Versão e hash não fazem parte do nome.** `<raiz>_<versao>_<hash-curto>` é identificador de arquivo; o nome é o que vem antes do primeiro separador.
- **Declare a regra de descendente por escrito: quem é parte do ecossistema usa a raiz; quem diverge do protocolo recebe nome novo.** Sem essa linha, qualquer fork se apresenta como se fosse o projeto original e o nome deixa de indicar linhagem.

## 5. Matriz antes da decisão

- **Todo candidato entra na mesma matriz, com as mesmas linhas de critério.** Candidato analisado em prosa separada não é comparável: no documento de origem os sete candidatos foram descritos um a um e a escolha saiu numa justificativa escrita só para o vencedor, sem que os perdedores fossem lidos com as mesmas perguntas.
- **A coluna de observação guarda o motivo da nota, inclusive a objeção que você decidiu não acatar.** É o que permite revisitar a decisão depois sem refazer a análise.
- **Se um critério pesa mais, escreva o peso antes de somar.** Total sem peso declarado é média de coisas incomparáveis.
- **Objeção fatal elimina antes da soma — não rebaixa a nota.** Marca registrada na classe de uso, palavra ofensiva em idioma-alvo ou domínio tomado tiram o candidato da lista; média alta não torna um nome utilizável.
- **Mínimo de três candidatos, um deles "chato de propósito"** — palavra comum, sem carga simbólica. O chato costuma ganhar em universalidade justamente por não ter história a explicar.
- **Candidato sem nota nos cinco critérios não entra na soma.** Célula vazia lida como zero distorce a média a favor de quem você já queria.

## 6. Desempate declarado antes; custo de renomear depois

- **Escreva o critério de desempate antes de ver as notas.** Empate entre dois candidatos é o caso comum; sem regra prévia o desempate cai no gosto e a matriz vira decoração.
- **O desempate é regra de domínio, não preferência:** "vence o que funciona no idioma com mais falantes entre os públicos-alvo", "vence o que já tem domínio livre", "vence o mais curto".
- **Some o custo de renomear antes de decidir renomear.** Conte o que já carrega o nome: URL publicada, obra que cita o nome, pacote instalado por terceiro, apresentação gravada.
- **O custo cresce por quatro canais, e todos são sociais:** link que quebra, citação em trabalho de terceiro, hábito de quem já fala o nome e apelido que nasceu sozinho.
- **Apelido é dado, não ruído: se as pessoas já abreviaram o nome, o apelido é o nome real.** Não é o nome oficial que circula na boca dos outros, e a matriz deveria estar avaliando o apelido.
- **Uma troca por decisão; decisão recorrente sobre o nome destrói a memorabilidade que ela tenta comprar.** Cada revisão reinicia o aprendizado de quem já sabia.

## 7. Decisão registrada com data e motivo

- **Toda decisão termina em ficha com data, nome, motivo em uma frase e os rejeitados com o motivo da rejeição.** Sem isso, em seis meses alguém reabre a discussão com os mesmos argumentos e sem os dados.
- **O motivo é a razão de domínio, não o sentimento:** "venceu em universalidade no critério 5", não "soou melhor".
- **A ficha guarda o que ficou fora:** eliminado por marca, por som ruim em outro idioma, por domínio ocupado. O eliminado é o que impede a conversa de voltar.
- **Se houver votação, ela ocorre entre os dois primeiros da matriz, com as notas à vista.** Votação antes da matriz escolhe quem falou primeiro.

## 8. Template

```markdown
## Matriz de candidatos — <projeto, sem nome>

Pesos declarados antes das notas (soma 10): Brevidade <n> · Memorabilidade <n> · Replicabilidade <n> · Atemporalidade <n> · Universalidade <n>
Desempate declarado antes das notas: <regra de domínio, ex.: vence o que se pronuncia igual em português e inglês>

| Critério (o que se mede) | <candidato A> | <candidato B> | <candidato C> |
|---|---|---|---|
| Brevidade — letras, sílabas, acento | <nota> — <observação> | <nota> — <observação> | <nota> — <observação> |
| Memorabilidade — conceito conhecido | <nota> — <observação> | ... | ... |
| Replicabilidade — fala, mão, erro de ortografia | <nota> — <observação> | ... | ... |
| Atemporalidade — moda, nome de pessoa, marca | <nota> — <observação> | ... | ... |
| Universalidade — cultura, idioma, apropriação | <nota> — <observação> | ... | ... |
| **Total ponderado** | <soma> | <soma> | <soma> |

Eliminados antes da soma (objeção fatal, não nota baixa):
- <candidato> — <marca registrada na classe X / ofensa em <idioma> / domínio ocupado>

## Ficha de decisão

Nome: <raiz>
Data: <AAAA-MM-DD>
Tipo: <repositório | ferramenta | protocolo | organização>
Motivo (uma frase, com o critério vencedor): <...>
Desempate aplicado: <regra declarada> → <candidato>
Candidatos rejeitados e por quê: <candidato> (<motivo>) · <candidato> (<motivo>)
Artefatos internos derivados: <raiz>-core · <raiz>-protocol · <raiz>-<adaptador>
Custo de renomear depois: <URLs, pacotes, citações, apelidos que já carregam o nome atual>
Revisar em: <AAAA-MM-DD ou gatilho: "quando o nome aparecer em citação externa">
```

## 9. Anti-padrões — o que já custou tempo

1. **Nome que só faz sentido em português.** No documento de origem, um candidato de 6 letras ficou em 7/10 por "difícil em inglês" e ainda assim foi listado entre os universalmente pronunciáveis — quem ouve em outro idioma não repete o nome, e a apresentação passa a precisar de legenda.
2. **Escolher por gosto e escrever a justificativa depois.** A justificativa nasce pronta para o vencedor e nenhum critério pode ser reusado na decisão seguinte; é o que acontece quando a matriz não é preenchida antes.
3. **Decidir sem checar colisão de marca, domínio e handle.** Dois candidatos foram descartados apenas como "genéricos" e a checagem de marca apareceu só na etapa de validação, depois da escolha feita — se houvesse colisão, o nome já estaria no README.
4. **Nome comprido ou descritivo apresentado como mnemônico.** Nome com travessão, acento ou mais de 6 caracteres não cabe em SMS e não sobrevive a ser ditado; foi exatamente o defeito que motivou a troca na origem.
5. **Deixar artefato interno sem a raiz do projeto.** Cada componente ganha apelido próprio e o ecossistema passa a ser conhecido por vários nomes que ninguém liga entre si.
6. **Renomear sem contar o que já está publicado.** Link quebrado, citação órfã e apelido antigo sobrevivem à renomeação e voltam como dúvida sobre qual é o nome oficial.
7. **Sigla montada para caber no nome já escolhido.** O acrônimo obriga a explicar a frase inteira em toda apresentação; o que a pessoa lembra é a palavra, nunca a expansão.

## 10. Antes de declarar pronto

1. Brevidade: `printf '%s' <raiz> | wc -m` devolve até 6; `printf '%s' <raiz> | grep -c '[^a-z]'` devolve 0 (sem acento, hífen ou maiúscula).
2. Domínio: `for d in <raiz>.com <raiz>.org <raiz>.dev; do printf '%s ' "$d"; curl -s -o /dev/null -w '%{http_code}\n' "https://$d"; done` — 200/301/302 indica ocupado; confirme no registrador antes de tratar como livre.
3. Handle: `curl -s -o /dev/null -w '%{http_code}\n' https://github.com/<raiz>` — 404 livre, 200 colisão com projeto existente.
4. Marca: busque `<raiz>` no INPI (Brasil) e no USPTO (EUA) nas classes do seu uso e anote número do processo e data da consulta na ficha; colisão em classe relevante elimina o candidato.
5. Soletração: dite o nome por telefone a duas pessoas que não o conhecem, uma delas não falante de português, e peça que escrevam; passa só se as duas escreverem a grafia oficial.
6. Matriz completa: nenhuma célula de nota vazia nas cinco linhas de critério e todo candidato listado tem total.
7. Desempate: `grep -n 'Desempate' <matriz>.md` devolve linha que aparece no arquivo **antes** das notas.
8. Data: `grep -n 'Data:' <ficha>.md` mostra a data de hoje (`date +%F`), não a do rascunho.
9. Artefatos internos: `printf '%s\n' <artefato...> | grep -vc '^<raiz>-'` devolve 0.
10. Renomeação: `grep -rn '<nome-antigo>' . --exclude-dir=.git` lista o que ainda carrega o nome velho; a lista entra na ficha como pendência.

## 11. Exemplo aplicado

Caso do documento-fonte: escolher nome para uma biblioteca aberta entre sete candidatos. Abaixo, três deles — rotulados A, B, C, com o nome real omitido — e as notas e observações registradas; os outros ficaram em 6,5 (semeador — 9 letras, difícil em inglês), 7 (semear — no limite de brevidade, difícil fora do português), 7 (semeia — português-cêntrico), 6 (fonte — genérico), 6,5 (nexo — abstrato, podia colidir com marca). **O vencedor ali é dado do caso, não recomendação desta skill.**

```markdown
## Matriz de candidatos — biblioteca aberta (nome descritivo abandonado)

Pesos: <ausentes na fonte — a soma foi feita sem peso declarado>
Desempate: <ausente — declarado só depois, no texto da justificativa>

| Critério | **A** | **B** | **C** |
|---|---|---|---|
| Brevidade — letras, sílabas, acento | 5 letras, sem acento | 6 letras, no limite | 4 letras, sem acento |
| Memorabilidade — conceito conhecido | referência conhecida por qualquer pessoa | verbo do português, imagem de jardim | caixa/baú, referência conhecida |
| Replicabilidade — fala, mão, erro | pronunciável em português e inglês | fácil em português, difícil em inglês | fácil, mas genérico |
| Atemporalidade — moda, pessoa, marca | referência histórica, não é marca | ação contínua, não é marca | referência antiga, não é marca |
| Universalidade — cultura, idioma | mitologia conhecida em várias culturas | português-cêntrico | universal, porém genérico |
| **Total registrado** | 8,5/10 | 7/10 | 6,5/10 |

Eliminados antes da soma: nenhum — o documento não checou marca nem domínio de candidato algum.
```

```markdown
## Ficha de decisão

Nome: **A** — «referência mitológica» (registro do caso; esta skill não o recomenda a outro projeto)
Data: <ausente na fonte — é o campo a preencher no dia da decisão>
Tipo: biblioteca e protocolo
Motivo: referência conhecida em vários idiomas venceu memorabilidade e universalidade com 8,5/10
Desempate aplicado: <não declarado antes das notas; a nota final já separava>
Candidatos rejeitados: semeador (9 letras, difícil em inglês) · semeia (português-cêntrico) · semear (limite de brevidade) · arca (genérico) · fonte (genérico) · nexo (abstrato, risco de marca)
Artefatos internos derivados: <raiz>-core · <raiz>-protocol · <raiz>-node · <raiz>-<adaptador>
Custo de renomear depois: <não levantado na fonte>
Revisar em: quando o nome aparecer em citação externa
```

O caso deixou em branco exatamente o que as seções acima cobrem: pesos declarados, desempate anterior às notas, checagem de marca e de domínio, data e custo da troca. Preencher esses campos é a diferença entre escolher um nome e conseguir defendê-lo depois.
