---
name: modelo-skill
description: Molde de autoria para escrever ou revisar uma SKILL deste acervo — frontmatter com gatilho, seções numeradas, template literal, anti-padrões e checklist executável. Carregar ANTES de criar uma skill nova, ou antes de converter um documento existente em SKILL.md.
---

# Como escrever uma skill deste acervo

Extraído de quatro skills já em uso em um projeto de documentação técnica (67–175 linhas), que são homogêneas por desenho. Esta skill é o molde; o conteúdo vem do documento-fonte que você está convertendo.

**Escopo negativo:** esta skill define *formato e critério de qualidade*. Ela não define domínio — o domínio vem da fonte. Não copie o texto do documento-fonte inteiro: extraia a regra acionável.

## 1. Invocação — a `description` é o gatilho

- **Só dois campos no frontmatter: `name` e `description`.** Qualquer host lê esses dois; campo extra é risco de incompatibilidade.
- **`name` = nome da pasta, kebab-case, em português.** `redacao-tecnica`, não `TechnicalWriting`.
- **A descrição nomeia o artefato, não o assunto.** "template de item com par Gap/Verificação", "checklist", "matriz" — o leitor sabe o que vai receber.
- **Termine sempre com a regra de invocação, em imperativo e com "ANTES" em maiúsculas:** `Carregar ANTES de <ação típica>, ou antes de <ação vizinha que também exige>.` Duas ações concretas. Isso substitui um campo `when_to_use`.
- **Se quiser datar, use `Revisado em: AAAA-MM-DD` como primeiro parágrafo do corpo** — nunca no frontmatter.

## 2. Tamanho e granularidade

- **Uma skill = uma faceta.** Intervalo saudável: **67–175 linhas**. Acima disso, divida.
- **O tamanho é o sinal de que há dois públicos.** Se a skill tem uma seção que serve a quem escreve e outra a quem revisa, são duas skills.
- **Publicar exige despersonalizar o incidente, não removê-lo.** Corte o nome do arquivo e o número da página; mantenha a falha. Regra sem o porquê é opinião; regra com caminho absoluto é inútil fora do projeto.

## 3. Corpo — ordem das seções

1. **H1 com o nome do método**, em português, sem o nome do projeto. "Gestão de backlog verificável", não "Backlog do Sistema X".
2. **Parágrafo de proveniência + escopo negativo.** De onde vieram as regras, qual falha real as motivou, e **o que a skill não contém** e onde está o resto.
3. **"Use quando / Não use quando"** *(lacuna do molde original — incluir)*. Permite ao agente decidir sem reler a `description`.
4. **"Entradas / pré-requisitos"** *(lacuna do molde original — incluir)*. O que precisa existir antes de aplicar.
5. **Seções numeradas e imperativas**, 4 a 7 facetas. Bullets, regra em negrito, razão em seguida.
6. **Template literal** — bloco de código com o formato a preencher, não descrição do formato.
7. **Anti-padrões numerados**, cada um com a consequência concreta.
8. **"Antes de declarar pronto"** — checklist executável: comando ou observável.
9. **Exemplo aplicado** — o template preenchido de verdade.
10. **Fronteira de permissão**, quando existir ("nada de commit sem pedido explícito").

## 4. Composição entre skills

- **Cite a irmã pelo nome e diga quando carregá-la junto:** "o checklist de compilação está em `qa-compilacao-latex` — carregue junto".
- **Nunca reescreva o conteúdo da irmã.** Aponte. Foi esse mecanismo que impediu a biblioteca de inflar.

## 5. Template

```markdown
---
name: <kebab-case, igual ao nome da pasta>
description: <o que a skill ENTREGA como artefato: template/checklist/matriz/regra>
  — <domínio em uma linha>. Carregar ANTES de <ação típica>, ou antes de
  <ação vizinha que também exige>.
---

# <Nome do método, em português, sem o nome do projeto>

Revisado em: <AAAA-MM-DD>

<2–4 linhas: de onde vêm estas regras e qual falha real as motivou. Declarar o
escopo negativo: "o histórico de por que cada regra existe está em <registro>;
esta skill traz só a regra em forma acionável". Apontar as skills irmãs que
devem ser carregadas junto e em que ordem.>

## 1. Use quando / Não use quando

- **Use quando** <situação concreta>.
- **Não use quando** <situação vizinha que parece igual mas não é> — nesse caso, <o que usar>.

## 2. Entradas / pré-requisitos

- <arquivo, comando ou decisão que precisa existir antes>.
- Se faltar <entrada>, <o que fazer: pedir, medir, parar>.

## 3. <Faceta A — substantivo concreto: Equações, Template de item, Compilação>

- **<Regra em uma frase.>** — <razão, de preferência o incidente que a motivou>.
- <Regra com limiar numérico ou comando inline em `crase`.>

## 4. <Faceta B>

...

## N. Template

```<linguagem>
<template literal, com placeholders <assim>>
```

## N+1. Anti-padrões — o que já custou tempo

1. <padrão de falha> — <consequência concreta>.
2. ...

## N+2. Antes de declarar pronto

1. <ação executável: comando ou observável>.
2. <ação executável>.
```

## 6. Exemplo aplicado (trecho real, já despersonalizado)

```markdown
## 2. Compilação

- **Referencie equações sempre por `\eqref{}`, nunca por número fixo.**
  Número escrito à mão quebra quando a ordem muda — já causou overfull hbox
  por falta de ponto de quebra de linha.
- **Log de compilação limpo não garante que a página renderiza bem.**
  O log esteve limpo em todas as versões da capa; o defeito só aparecia no
  render. Por isso o checklist termina em `pdftoppm`, não em "sem warnings".

## 4. Antes de declarar pronto

1. Rode a compilação e confirme **zero** overfull hbox acima de 5 pt.
2. Rode `pdftoppm -png -r 110 <arquivo>.pdf pagina` e abra as páginas alteradas.
3. Confira que nenhuma equação é citada por número fixo: `grep -n 'Equação~[0-9]' *.tex` deve sair vazio.
```

## 7. Anti-padrões — o que já custou tempo

1. **Importar log encerrado como se fosse regra.** Um registro de coisa já resolvida congela o problema como se fosse atual. Filtro: *esta regra ainda precisa ser obedecida amanhã?*
2. **Skill escrita como ensaio.** Sem template literal, sem anti-padrões e sem checklist executável, não é skill — é texto solto.
3. **Reescrever o conteúdo da skill irmã.** Infla a biblioteca e cria duas versões da mesma regra que divergem.
4. **`description` que nomeia o tema em vez do artefato.** "Sobre LaTeX" não diz o que o agente recebe; "checklist de compilação e verificação de render" diz.
5. **Checklist com "revise com atenção".** Não é executável. Todo item precisa ser comando ou observável.
6. **Cortar o incidente ao publicar.** A falha é o que dá autoridade à regra. Corte o caminho, não o caso.
7. **Passar de 175 linhas sem dividir.** O tamanho denuncia dois públicos.

## 8. Antes de declarar pronto

1. Frontmatter tem **exatamente** `name` e `description`.
2. `name` é igual ao nome da pasta e está em kebab-case.
3. A `description` termina em `Carregar ANTES de …, ou antes de …` com duas ações concretas.
4. Existem as seções **"Use quando / Não use quando"** e **"Entradas / pré-requisitos"**.
5. Há pelo menos **um template literal** (bloco de código), não descrição de template.
6. Há pelo menos **três anti-padrões**, cada um com consequência concreta.
7. O checklist final tem só itens executáveis (comando ou observável) — nenhum "revise".
8. Toda regra carrega o porquê; nenhuma afirmação ficou sem origem.
9. Nenhum caminho absoluto, nome de arquivo do projeto-fonte ou dado confidencial sobrou no texto.
10. As skills irmãs estão nomeadas com a ordem de carregamento; nenhuma foi reescrita.
11. Prova de que funciona: **dê a skill a um agente com uma tarefa real** e veja se ele erra menos do que sem ela.
