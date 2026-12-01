---
name: norma-processo-com-evidencia
description: Como escrever ou auditar uma norma de processo com requisitos identificados e evidência de conformidade — separação entre definição e execução, trilhas em vez de trilhos, versionamento com efeito nos casos em andamento, e templates de ficha de processo, ficha de caso, ata de gate e checklist de auditoria. Carregar ANTES de publicar ou revisar um processo, ou antes de transformar um checklist solto em norma auditável.
---

# Norma de processo com evidência

Revisado em: 2026-11-30

Um processo descrito em prosa não é auditável — é intenção. O que o transforma em norma é uma decisão de forma: **cada requisito tem um identificador e uma evidência de conformidade**, e é a evidência que o auditor verifica. Requisito sem evidência verificável não entra na norma.

**Escopo negativo:** esta skill trata de *definição e auditoria de processo*. Ela não define o conteúdo técnico de nenhuma fase, nem substitui as ferramentas de gestão usadas para operá-lo.

## 1. Use quando / Não use quando

- **Use quando** for definir, publicar ou revisar um processo que produz entrega com artefato e ponto de decisão — ou quando alguém apresentar um checklist como se fosse o processo, e for preciso transformá-lo em norma.
- **Não use** para tarefa pessoal sem artefato e sem gate: o custo da norma não se paga.
- **Não use** para cronograma de projeto: norma é regra permanente, cronograma é plano datado.

## 2. Entradas / pré-requisitos

- As **fases** reais e o que entra e sai de cada uma.
- Os **artefatos** que já existem hoje — inclusive os informais.
- Os **pontos de decisão** ("pode seguir" ou "não pode") e **quem decide** × **quem executa** em cada um — se for a mesma pessoa, é achado, não detalhe.

## 3. Duas camadas, dois donos

O erro estrutural mais comum é misturar as duas num documento só.

| | **Norma de processo** | **Norma de gerência** |
|---|---|---|
| Responde | Como o trabalho **deve** ser feito | Como o caso **está** andando |
| Objeto | Fase, atividade, artefato, gate | Caso, atribuição, prazo, exceção |
| Dono | Dono do processo | Gestor de fluxo |
| Mutabilidade | Imutável após publicar — muda por versão | Livre dentro das regras da versão |

**Princípio estruturante:** a definição é versionada; a execução referencia a versão. **Caso em andamento não muda de régua no meio do jogo** — a exceção de MINOR/PATCH está declarada na §6.

## 4. Trilhas, não trilhos

O processo não é um caminho único de onde sair é pecado. É trilha: caminho recomendado, com passagens alternativas declaradas. **O que não pode variar é a evidência e a decisão — não a ordem dos passos.**

| Pode variar | Não pode variar |
|---|---|
| Ordem das atividades **dentro** da fase | Gate da fase e a decisão registrada nele |
| Atividades em paralelo sem dependência de artefato | Evidência do artefato obrigatório |
| Quem executa (papel → pessoa) | Segregação: executor ≠ aprovador do gate |
| Prazo e prioridade, dentro da capacidade | Versão **MAJOR** aplicada ao caso; MINOR/PATCH seguem a §6 |

**Trilhas mínimas:** padrão (caso comum) · rápida (baixo risco, fases condensadas, gate único com justificativa) · complexa (alto risco, evidência reforçada) · regulada (parecer legal anexado ao gate).

**Cinco regras:** a trilha é escolhida e registrada **na abertura**, não descoberta depois · mudar de trilha exige registro com motivo · trilha rápida dispensa etapas, **nunca** evidência ou decisão · desvio é permitido e registrado · desvio recorrente (3+ no trimestre) abre revisão do processo — o problema é o padrão, não a pessoa.

## 5. Requisitos e evidência

| ID | Requisito | Evidência de conformidade |
|---|---|---|
| **R-01** | Processo tem nome, objetivo, escopo (inclusive **o que não serve**) e dono | Ficha do processo publicada |
| **R-02** | Versão publicada é imutável, datada e com hash | Registro de versão: autor, data e hash do arquivo |
| **R-03** | Toda fase tem critério de entrada e saída verificáveis | Condição objetiva: "existe artefato X aprovado por Y" |
| **R-04** | Toda atividade tem **papel** responsável, não pessoa | Campo `papel`; pessoa só na instância |
| **R-05** | Todo artefato obrigatório tem formato, critério de aceite e evidência | Ficha do artefato |
| **R-06** | Todo gate tem critérios verificáveis e decisões possíveis | Ficha do gate |
| **R-07** | O aprovador do gate **não pode ser** o executor da fase | Validação de segregação |
| **R-08** | Correção em versão publicada nunca edita: gera nova versão | Histórico imutável |
| **R-09** | Mudança de gate, fase ou artefato obrigatório exige versão MAJOR e plano de transição | Registro de versão + plano |
| **R-10** | Existe trilha padrão e ao menos uma alternativa com condição objetiva de uso; nenhuma dispensa gate, evidência ou segregação | Ficha da trilha |

| ID | Requisito de gerência | Evidência |
|---|---|---|
| **G-01** | Todo caso tem dono e versão de processo desde a abertura | Campos preenchidos |
| **G-02** | Nenhuma atividade conclui sem artefato e aceite registrado | Registro de aceite com autor e data |
| **G-03** | Nenhum gate é cruzado sem decisão registrada (autor, data, justificativa) | Registro de decisão |
| **G-04** | Todo bloqueio tem motivo categorizado, dono e prazo; vencido, escala do dono do caso ao dono do processo e, na semana seguinte (5 dias úteis, gatilho da cadência semanal), a quem aprovou a ficha — o único com autoridade para mudar prazo ou escopo | Registro de exceção + log de escalonamento com destinatário e data |
| **G-05** | Entrada em fase obedece a critério **e** capacidade (WIP), não a data | Registro com verificação de WIP |
| **G-06** | Mudança **MAJOR** não altera caso em andamento; MINOR/PATCH seguem a exceção da §6 | Caso mantém a versão original; migração MINOR com autor, data e motivo |
| **G-07** | Todo indicador tem dono, fórmula, fonte e período | Ficha do indicador |
| **G-08** | Indicador que só sobe e nunca cai é revisado (contraprova obrigatória) | Registro de revisão |
| **G-09** | Desvio de trilha é lido como sinal sobre o processo, não falha da pessoa | Ata mensal |

## 6. Versionamento e efeito nos casos

**Exceção declarada:** a regra "caso não muda de régua no meio do jogo" vale para **MAJOR** — migrar caso aberto para versão que muda exigência invalida a evidência já produzida contra a anterior (anti-padrão 3). MINOR e PATCH têm efeito na tabela abaixo, e é esta coluna que executor e auditor leem.

| Tipo | O que muda | Efeito nos casos em andamento |
|---|---|---|
| **MAJOR** | Gate, fase, artefato obrigatório | Permanecem na versão anterior até concluir |
| **MINOR** | Atividade opcional, artefato não obrigatório | Podem migrar por decisão registrada do dono do processo, com autor, data e motivo — não é automático |
| **PATCH** | Texto, prazo, responsável | Aplicação imediata, sem mudança de exigência — logo, sem nova evidência |

## 7. Não conformidades e cadência

| Não conformidade | Gravidade |
|---|---|
| Versão editada depois de publicada | **Crítica** |
| Atividade concluída sem evidência · gate sem decisão · executor aprovando o próprio gate | **Crítica** |
| Checklist definido em código, fora da norma · gate sem aprovador distinto | **Alta** |
| Artefato sem critério de aceite · fase sem limite de WIP e sem justificativa | **Média** |

Crítica bloqueia publicação; as demais geram plano com prazo e responsável.

**Cadência com pauta fixa e dono da reunião:** diária 15 min, com quem executa, só bloqueios (G-04) · semanal 45 min, com o dono do processo, fluxo e WIP (G-05) · mensal 60 min, com quem audita, qualidade e retrabalho · trimestral 90 min, com quem aprovou a ficha, o padrão ainda faz sentido? Cada uma com **saída registrada**; a duração é teto de pauta, não meta — 15 min comporta bloqueio, não relatório de status, e pauta que estoura o teto é assunto de outra cadência.

## 8. Preenchimento

**Regra de ouro: se um campo não é usado em nenhuma decisão, indicador ou gate, ele não deve existir no formulário. Campo morto é burocracia.**

- O formulário nasce do processo e mostra **só a atividade atual** — nunca 60 campos de uma vez.
- O que o sistema já sabe vem preenchido e **marcado como herdado**; a pessoa confirma — dado existente não se pergunta duas vezes.
- Obrigatório é só o que a norma exige; o resto fica colapsado e opcional.
- "Preencher depois" cria **pendência com dono e prazo** — não fica escondido em rascunho.
- Evidência em **um clique**, com autor, data e hash automáticos.

## 9. Templates

**Ficha de processo**

```markdown
PROCESSO: <nome>   VERSÃO: <x.y.z>   VIGÊNCIA: <data>   STATUS: rascunho | publicado
DONO: <papel>   APROVADO POR: <nome> em <data>
OBJETIVO: <resultado esperado em uma frase>
ESCOPO: serve para <...>; NÃO serve para <...>
TRILHAS   | Trilha | Condição de uso | O que muda | Gates mantidos |
FASES     | # | Fase | Critério de entrada | Critério de saída | WIP |
ATIVIDADES| Atividade | Tipo | Papel | Saída | Critério de aceite | SLA |
ARTEFATOS | Artefato | Atividade | Obrigatório | Formato | Evidência | Retenção |
GATE      | Critérios | Evidências mínimas | Aprovador | Decisões possíveis |
```

**Ficha de caso**

```markdown
CASO: <código>   PROCESSO: <nome> v<x.y.z>   TRILHA: <escolhida na abertura>
DONO: <pessoa>   PRAZO: <data>   FASE ATUAL: <nome>   ESTADO: ativo | bloqueado | em gate
DESVIOS  | Data | De → Para | Motivo | Autor |
BLOQUEIOS| Motivo (categoria) | Dono da resolução | Prazo | Escalonado para |
```

**Ata de gate**

```markdown
GATE: <fase> — CASO: <código> — VERSÃO: <x.y.z>
APROVADOR: <nome/papel>   EXECUTOR DA FASE: <nome — distinto>
CRITÉRIOS | Critério | Atendido | Evidência |
DECISÃO: [ ] GO   [ ] NO-GO   [ ] GO condicional
JUSTIFICATIVA: <obrigatória>   CONDIÇÕES: <o que, quem, até quando>
```

**Checklist de auditoria** — deriva dos IDs da §5, não é lista paralela
```markdown
AUDITORIA: <processo> v<x.y.z>   AUDITOR: <papel, distinto do dono>   DATA: <data>   VEREDITO: [ ] conforme   [ ] conforme com plano   [ ] não conforme — <ID, gravidade, dono, prazo>
[ ] R-01 ficha   [ ] R-02 autor+data+hash   [ ] R-03 entrada/saída objetivas   [ ] R-04 papel   [ ] R-05 artefato+aceite   [ ] R-06 gate   [ ] R-07 aprovador≠executor   [ ] R-08 versão nova   [ ] R-09 MAJOR+plano   [ ] R-10 trilha
[ ] G-01 dono+versão   [ ] G-02 aceite   [ ] G-03 decisão   [ ] G-04 escalonamento   [ ] G-05 WIP   [ ] G-06 versão MAJOR   [ ] G-07 indicador+fonte   [ ] G-08 contraprova   [ ] G-09 desvio na ata
```

## 10. Anti-padrões — o que já custou tempo

1. **Norma em prosa com requisito sem evidência.** Sem identificador e evidência, ninguém audita — cada leitor entende uma regra diferente, e o requisito vira opinião com número na frente.
2. **Executor aprovando o próprio gate.** O gate deixa de existir; o que sobra é carimbo.
3. **Editar a versão publicada.** Derruba a rastreabilidade de todos os casos que a referenciam.
4. **Trilha que dispensa evidência.** "Rápida" vira "sem prova", e o processo perde a função.
5. **Campo que ninguém usa.** Burocracia que ensina o time a preencher sem pensar.
6. **Indicador sem dono ou desvio tratado como falha da pessoa.** O número vira decorativo — e o que só sobe é o primeiro sinal; o desvio deixa de ser registrado e o processo para de aprender.

## 11. Antes de declarar pronto

1. Cada requisito tem **ID** e **evidência de conformidade** verificável; o checklist de auditoria da §9 deriva deles e é o único usado — não existe lista paralela.
2. As duas camadas estão separadas, com **donos diferentes** declarados; o escopo diz explicitamente para o que o processo **não** serve.
3. Toda fase tem critério de entrada e saída com condição objetiva, e existe ao menos uma trilha alternativa com condição de uso que **não** dispensa gate, evidência ou segregação.
4. O versionamento MAJOR/MINOR/PATCH tem efeito declarado nos casos em andamento; a lista de não conformidades tem gravidade e a cadência tem pauta, dono e saída registrada.
5. Nenhum campo do formulário aparece em zero decisões, indicadores ou gates.

> Skill irmã: `backlog-tecnico` — carregue junto quando a não conformidade precisar virar item com par Gap/Verificação e prazo; aqui ela fica registrada, não vira observação em ata.
