---
name: backlog-tecnico
description: "Template de item de backlog verificável (par Gap × Verificação), escala de prioridade P1–P4, filtro de observabilidade e critério de pronto por tipo de item — gestão de backlog em projeto técnico longo, com várias sessões e colaboradores. Carregar ANTES de gerar, atualizar ou fechar um backlog, ou antes de aceitar um relatório de auditoria externa como escopo."
---

# Backlog técnico verificável

Revisado em: 2026-11-30

Método extraído de um projeto técnico longo (documento numerado e aplicações de referência) que atravessou dezenas de sessões com agentes e pessoas diferentes. As duas falhas de processo mais caras observadas: **status congelado** — o item descreve corretamente o dia em que foi escrito, mas a linha "pendente" nunca é revisitada, e meses depois boa parte do backlog já foi implementada sem que ninguém perceba — e **achado de revisor externo tratado como escopo fechado** — um relatório de auditoria externa foi implementado por inteiro antes de alguém verificar que o diagnóstico apontava o sintoma, não a causa. Um caso bastou para a regra: conferir na fonte custava minutos, refazer custou o checklist todo.

**Escopo negativo:** esta skill cobre *como estruturar e manter* um backlog. O consumo de um achado externo está em `calibracao-revisor-externo`, a transição de sessão em `handoff-de-projeto` e as convenções de prosa/equação em `redacao-tecnica`; carregue as irmãs em vez de reescrevê-las.

## 1. Use quando / Não use quando

- **Use quando** for levantar o backlog de um projeto que já tem artefato e comando de verificação.
- **Use quando** for atualizar ou fechar itens depois de implementar, para não deixar status congelado.
- **Use quando** um relatório de auditoria externa chegar e a decisão for transformá-lo em itens executáveis.
- **Não use** para decidir arquitetura ou escolha difícil de reverter — isso é `adr-ptbr`, carregada antes.
- **Não use** como changelog: o backlog lista o que está aberto e o que fechou com verificação, não a história do projeto.
- **Não use** para julgar o achado externo em si; calibre a fonte primeiro, depois registre o que sobreviveu à verificação.

## 2. Entradas / pré-requisitos

- O artefato e o **comando que o mede** (suíte, build, contagem de páginas/itens) executáveis agora.
- O backlog existente com o estado atual, lido do arquivo — não o resumo da sessão anterior.
- A escala de prioridade do projeto e quem é dono das decisões de escopo.
- Se faltar o comando de verificação de um item, ele entra como **bloqueado por instrumentação**, com justificativa; não como executável.
- Baseline da suíte/contagem **antes** de mexer, para separar regressão pré-existente da introduzida agora.

## 3. Princípios gerais

1. **Verificar antes de listar.** Nenhum item entra por lembrança de um registro anterior — toda lacuna vem de comando/execução/leitura feita na data em que o item é escrito. Reler um relatório antigo com pressa e assumir que o estado ainda vale é a causa nº 1 de status congelado.
2. **Criticidade ≠ ordem de descoberta.** Priorize pelo que bloqueia ou degrada o consumo do artefato (quem lê o documento seguinte, quem usa o código depois), não pela ordem em que o item apareceu.
3. **Item sem verificação não é item.** Cada um traz o comando/passo que confirma que ainda está aberto — para a próxima sessão reverificar em segundos, sem reler todo o histórico.
4. **Fechar o item no arquivo de origem.** Ao implementar, atualize o status *no backlog em que o item nasceu* — nunca só num changelog geral que ninguém vai reabrir.
5. **Separar item executável de decisão em aberto.** "Implementar se possível"/"avaliar viabilidade" não é item de backlog — ou se decide com quem pode decidir, ou vai para uma lista de escopo separada.
6. **Não reabrir o que está encerrado por decisão explícita.** Se algo foi recusado com justificativa registrada, reabrir sem que a pessoa responsável levante o assunto é desperdício.
7. **Item de revisor externo nasce calibrado, não copiado.** Antes de abrir o item, passe o achado por `calibracao-revisor-externo` — fonte primária, causa e extensão. Aqui só entra o que sobreviveu à verificação, com Gap próprio.

## 4. Critério de prioridade (adapte a escala, mantenha o critério)

- **P1 — bloqueia** o uso/leitura/build de algo que depende disso.
- **P2 — degrada** de forma visível, mas não impede o uso.
- **P3 — acabamento/didática** — melhora real, não urgente.
- **P4 — cosmético ou decisão de quem é dono do projeto.**

**Conformidade precede conteúdo, quando ambos estão no backlog:** defeitos de convenção/estilo entram antes de conteúdo novo — corrigir o mesmo defeito duas vezes (uma manualmente, outra ao adicionar conteúdo em cima) é desperdício evitável.

## 5. Filtro de observabilidade (antes de prometer item de código/dado)

Antes de promover "implementar X" a item executável, pergunte:

> **Existe canal de medição/dado real para o que este item introduz?**

Se não existe, o item é **bloqueado por instrumentação/dado** e vai para uma lista de escopo com justificativa, não para o backlog ativo. Nunca implementar algo "para constar" que não pode ser verificado contra nada real.

## 6. Classificação do item e critério de pronto

| Tipo | Critério de pronto |
|---|---|
| **Lógica/física nova** | função isolada e testável; parâmetro não fechado marcado como assumido/estimado; teste de sanidade direcional (o resultado se move na direção esperada quando a entrada muda) |
| **Algoritmo com aprendizado** | resíduo/métrica conferida contra um caso conhecido **antes** de treinar/otimizar; tolerância calibrada por execução real, não por teoria; validado em mais de uma semente/condição inicial |
| **Identificação de parâmetro** | sensibilidade ao parâmetro verificada em mais de um ponto de operação antes de escrever o teste — um parâmetro pode ser observável num regime e não noutro |
| **Interface/UI** | testado de ponta a ponta (não só a lógica isolada) + verificação visual quando há mudança visual |
| **Paridade entre implementações** (duas linguagens do mesmo sistema) | suíte de ambas passando + concordância numérica verificada |
| **Infraestrutura** | ambiente reconstruído do zero funciona; dependência nova testada com a suíte completa depois |

## 7. Ordem de execução de um item

1. Rodar a suíte/baseline **antes** de mexer, para não confundir regressão pré-existente com regressão introduzida agora.
2. Implementar com o diff mínimo e focado — limpeza oportunista não pedida vira ruído de revisão e risco de regressão silenciosa.
3. Rodar a suíte/verificação completa, não só o teste novo.
4. Atualizar o status no arquivo de origem do item (regra 4 da seção 3).
5. Registrar a decisão no changelog do projeto, se a convenção pedir — nunca reescrever entradas antigas, só acrescentar.
6. Respeitar a regra de autorização do projeto para commit/push — não presumir consentimento implícito.

## 8. Rotina barata de fim de sessão

- Rodar as varreduras/checagens aplicáveis ao que foi editado nesta sessão.
- Comparar contagens-chave (linhas, casos de teste, páginas) contra o baseline anterior — qualquer piora é regressão até provado o contrário.
- Atualizar o status nos arquivos de origem dos itens tocados (não só num resumo de sessão).
- Deixar o estado do repositório limpo ou explicitamente explicado — nada commitado/enviado sem autorização, se essa for a regra do projeto.

## 9. Template de item

```markdown
### <ID> — <título curto>
- **Onde é exigido/consumido:** <arquivo:linha / módulo / capítulo> — o ponto onde o problema
  aparece para quem usa o artefato, não onde ele nasceu.
- **Gap (evidência de hoje):** <comando> → <resultado>. Ex.: `grep -c "X" <arquivo>` → 0.
- **Ação:** o que entra, em que ponto, respeitando as convenções do projeto.
- **Verificação:** <comando/passo> que confirma que o item foi resolvido.
- **Prioridade:** <P1–P4> — justificativa em uma linha.
- **Status:** pendente | em andamento | implementado (<data>, <referência>).
```

A diferença entre item bom e mau é o par **"Gap (evidência)" × "Verificação"**: um prova que o item existe hoje, o outro que deixou de existir amanhã. Sem os dois, é intenção, não item de backlog.

Ao fechar o item, retire a linha de **Gap** — ela só prova que o item está aberto — e mantenha a **Verificação** com a saída que o fechou. É isso que faz a contagem do checklist bater com a de itens abertos.

## 10. Anti-padrões — o que já custou tempo

1. **Item sem comando de verificação.** É impossível reconferir depois sem reler todo o histórico, e o item vira opinião.
2. **Item cujo Gap é a frase do revisor.** A verificação fica escrita para o sintoma apontado, não para a causa: o item não fecha e a causa continua aberta. Achado ainda cru vai para `calibracao-revisor-externo`, não para o backlog.
3. **Implementar primeiro e verificar o achado depois.** A ordem inversa é sempre mais barata; aqui o retrabalho é garantido.
4. **Reabrir item encerrado por decisão deliberada.** Desperdiça a decisão já tomada e queima a confiança no registro.
5. **Duplicar item já listado como pendência conhecida.** Duas linhas para o mesmo gap divergem e ninguém sabe qual fechar.
6. **"Implementar se possível"/"avaliar viabilidade" sem decisão.** Vira status congelado na sessão seguinte, agora com dono errado.
7. **Inserir conteúdo no meio de sequência numerada.** A renumeração quebra IDs e referências em cascata.
8. **Reescrever entradas antigas do changelog.** O registro cronológico deixa de ser prova; se é cronológico, sempre acrescentar.
9. **Declarar pronto sem rodar a verificação do próprio item.** O item fecha no papel e reabre na próxima sessão.

## 11. Antes de declarar pronto

1. Todo item aberto tem **Gap (evidência de hoje)** com comando executado nesta sessão: `grep -cE '^- \*\*Gap \(evidência de hoje\):\*\*' <backlog>` é igual a `grep -cE '^- \*\*Status:\*\* (pendente|em andamento)' <backlog>`.
2. Nenhum item indeciso sobrou no backlog ativo: `grep -nE 'se possível|avaliar viabilidade|verificar depois' <backlog>` sai vazio.
3. Todo item fechado traz data e referência: `grep -nE 'Status:.*implementado' <backlog>` mostra data/referência em cada linha.
4. Baseline e verificação completa rodados depois da mudança, com a saída dos dois comandos no registro — não só "testei".
5. `git status --porcelain` mostra o arquivo de backlog alterado — o fechamento foi no arquivo de origem, não só no resumo de sessão.
6. Nenhum caminho absoluto no backlog: `grep -nE '(^|[^[:alnum:]])/(home|Users)/' <backlog>` sai vazio.
7. Nenhum commit/push sem pedido explícito: `git log -1` continua no mesmo commit do início da sessão se não houve autorização.
8. A contagem-chave (itens abertos, testes, páginas) foi comparada ao baseline; qualquer piora está explicada ou é regressão aberta.

> Skills irmãs, em ordem de carregamento: `calibracao-revisor-externo` (antes de transformar um achado em item), `adr-ptbr` (decisão difícil de reverter), `redacao-tecnica` (backlog sobre documento) e `handoff-de-projeto` (transição de sessão).
