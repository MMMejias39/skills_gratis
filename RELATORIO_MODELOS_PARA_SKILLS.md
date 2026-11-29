# Como transformar modelos existentes em skills

**Auditoria de um acervo pessoal de documentos e sessões de agente**
Uma pergunta prática: *o que eu já escrevi que pode virar skill reutilizável?*

---

## 1. O que este documento é

Um acervo pessoal de anos — notas, relatórios, decisões, guias de projeto — costuma conter **mais método do que o autor percebe**. Quem escreve documentação para si mesmo reinventa formatos: um índice de decisões, um padrão de processo, uma fila de tarefas, um checklist de entrega. Cada um desses artefatos é uma skill esperando para ser extraída.

Este documento registra uma auditoria desse tipo: **2.500 arquivos markdown** e **17 sessões de agente** varridos, dos quais saíram **25 modelos com substância suficiente para virar SKILL**. Três faixas de esforço, fontes identificadas, fusões necessárias e uma ordem de execução.

Serve a dois propósitos: documentar as decisões deste repositório e servir de roteiro para quem quiser fazer a mesma auditoria no próprio acervo.

---

## 2. Como a varredura foi feita

| Fonte | Volume | Tratamento |
|---|---|---|
| Sessões de agente (logs locais, formato `.jsonl.zstd`) | **17** | Descomprimidas integralmente; **13** continham trabalho real, 3 estavam vazias |
| Prompts humanos nessas sessões | **916** mensagens | Extraídos e filtrados por autor humano |
| Arquivos `.md` do acervo | **2.483** | Triados; **152 autorais** |
| Arquivos lidos integralmente | **~70** | Três frentes de análise em paralelo |
| Skills já existentes | **4** | Usadas como referência de formato |

**O primeiro filtro importa mais que a leitura.** Dos 2.483 arquivos, a maior parte não era do autor: repositórios clonados, bibliotecas de terceiros (Arduino, BLE), acervos de programas, pastas de ferramentas. O material real eram **152 arquivos autorais** — 6% do total. Sem esse corte, a auditoria vira leitura de `README.md` alheio.

O segundo filtro é de conteúdo, e está na seção 7.

**Método em cinco passos**, reproduzível em qualquer acervo:

1. **Inventariar por pasta-dona.** Agrupe os `.md` pela pasta de primeiro nível e conte. Isso separa "meu projeto" de "repositório que eu clonei" sem abrir arquivo.
2. **Classificar cada arquivo** em: template reutilizável · método com passos · checklist · referência de domínio · log/histórico · específico demais.
3. **Extrair o núcleo generalizável**: quais seções sobreviveriam fora daquele projeto.
4. **Pontuar** generalidade, completude, esforço de conversão e valor de uso.
5. **Deduplicar antes de escrever** — dois candidatos sobre o mesmo artefato viram uma skill, não duas.

---

## 3. O molde que vale copiar

As quatro skills já escritas neste acervo são homogêneas por desenho (67–175 linhas). O que deve ser copiado:

```markdown
---
name: <kebab-case, igual ao nome da pasta>
description: <o que a skill ENTREGA como artefato: template/checklist/matriz/regra>
  — <domínio em uma linha>. Carregar ANTES de <ação típica>, ou antes de
  <ação vizinha que também exige>.
---

# <Nome do método, em português, sem o nome do projeto>

<2–4 linhas: de onde vêm estas regras e qual falha real as motivou. Declarar o
escopo negativo: "o histórico de por que cada regra existe está em <registro>;
esta skill traz só a regra em forma acionável". Apontar as skills irmãs.>

## 1. <Faceta A — substantivo concreto>
- **<Regra em uma frase.>** — <razão, de preferência o incidente que a motivou>.

## N. Template
```<linguagem>
<template literal, com placeholders <assim>>
```

## N+1. Anti-padrões — o que já custou tempo
1. <padrão de falha> — <consequência concreta>.

## N+2. Antes de declarar pronto
1. <ação executável: comando ou observável>.
```

**Sete regras de autoria** que o molde implica:

1. **Uma skill = uma faceta.** 67–175 linhas é o intervalo saudável. A skill que passou de 175 linhas era justamente a que misturava dois públicos — e devia ser dividida.
2. **A `description` carrega o gatilho**, terminando em `Carregar ANTES de …` com duas ações concretas. É o que faz o roteamento funcionar sem campo extra de frontmatter.
3. **Toda regra carrega a falha que a motivou.** "Sempre referencie com `\eqref{}` — número fixo já causou overfull hbox". Regra sem o porquê vira opinião.
4. **Template literal, não descrição de template.** Bloco de código com o formato a preencher.
5. **Checklist final executável.** "Rode `pdftoppm` e olhe a página", nunca "revise com atenção".
6. **Skills irmãs nomeadas com ordem de carregamento**, sem reescrever o conteúdo da irmã.
7. **Despersonalizar o incidente, não removê-lo.** Corta-se o caminho e o número de linha; mantém-se a falha.

**Duas lacunas do molde, a corrigir nas versões publicadas:** não existe seção "Use quando / Não use quando" no corpo (o gatilho só aparece na `description`) nem "Entradas / pré-requisitos". As duas foram incorporadas em [MODELO_SKILL.md](MODELO_SKILL.md).

---

## 4. Catálogo de candidatos

### Faixa 1 — publicar primeiro (trivial ou baixo esforço)

| # | Skill | Origem do modelo | Esforço | Valor |
|---|---|---|---|---|
| 1 | `qa-compilacao-latex` | skill existente de projeto de documentação técnica | trivial | 5 |
| 2 | `calibracao-revisor-externo` | skill existente + parecer de revisor externo | trivial | 4 |
| 3 | `adr-ptbr` | índice + 8 ADRs de um projeto de robótica | baixo | 5 |
| 4 | `norma-processo-com-evidencia` | documento de padrão de processo e gerência | baixo | 4,8 |
| 5 | `gestao-backlog` | skill existente + diário de backlog | baixo | 5 |
| 6 | `citacao-normas-tecnicas` | seção de citações de um parecer técnico | baixo | 5 |
| 7 | `briefing-de-agente` *(fusão)* | documento de contexto de projeto + prompts de delegação | baixo | 5 |
| 8 | `registro-de-execucao` | documentos `EXECUCAO_*` de operações concluídas | baixo | 4 |
| 9 | `readme-de-ferramenta` | READMEs de duas ferramentas próprias | baixo | 3 |

### Faixa 2 — meio dia a um dia (valor alto)

| # | Skill | Origem do modelo | Esforço | Valor |
|---|---|---|---|---|
| 10 | `sessao-autonoma-com-guardrails` | fila e diário de sessão autônoma | médio | 4,6 |
| 11 | `auditoria-limpeza-disco` | protocolo de auditoria e execução de armazenamento | alto | 5 |
| 12 | `orquestracao-multiagente-com-evidencia` *(fusão)* | arquitetura de orquestrador + índice de handoff | médio-alto | 5 |
| 13 | `handoff-de-projeto` | pacote de 13 documentos de passagem de bastão | médio | 4 |
| 14 | `licoes-aprendidas-do-git-log` | histórico de iterações reconstruído de commits | médio | 4,4 |
| 15 | `avaliacao-oss-antes-de-construir` | relatório de investigação de soluções abertas | baixo | 4,3 |
| 16 | `manutencao-codigo-cientifico` | guia de manutenção de aplicação científica | médio | 5 |
| 17 | `ia-local-por-ponto-de-uso` *(fusão)* | política de modelos de IA por ponto de uso | médio | 4 |
| 18 | `latex-livro-tecnico` | convenções de redação técnica + relatório de diagramação | médio | 4 |
| 19 | `exercicios-resolvidos` | seção de exercícios de um livro técnico | médio | 4 |
| 20 | `triagem-e-priorizacao-de-iniciativas` | guia metodológico + plano de 90 dias | médio | 4 |
| 21 | `separacao-portfolio-e-projetos` | documento de separação de portfólio | baixo | 3,9 |
| 22 | `auditoria-ux-registrada` | registro de regras de UX com estado | médio | 3,8 |

### Faixa 3 — domínio: manter privado

| # | Skill | Origem do modelo | Observação |
|---|---|---|---|
| 23 | `treinamento-operacional-sop` | material de treinamento operacional de domínio | **Não publicar** — conteúdo de empregador/cliente |
| 24 | `deck-scouting-tecnico` | roteiro de apresentação técnica | Conteúdo institucional; extrair só a estrutura |
| 25 | `bom-com-faixas-de-preco` | lista de materiais de projeto de robótica | Publicável |

---

## 5. As dez que valem começar

### 1. `qa-compilacao-latex` — a mais pronta do acervo
**Gatilho:** antes de compilar LaTeX e antes de declarar um PDF "pronto".
**Núcleo:** *log limpo não prova que a página renderiza bem* — o defeito da capa só aparecia no render. A skill já é genérica e termina em verificação executável (`pdftoppm`).

### 2. `calibracao-revisor-externo`
**Gatilho:** antes de aceitar ou repassar um parecer gerado por outro modelo ou revisor.
**Núcleo:** quatro padrões de erro recorrentes — extração, citação inventada, escopo, versão desatualizada — e como calibrar cada um. Publicável quase como está.

### 3. `adr-ptbr` — decisão arquitetural em português
**Gatilho:** antes de registrar uma decisão de arquitetura; antes de reabrir decisão antiga.
**Núcleo:** template de 6 seções + 4 regras de índice (numeração, supersessão, quando vira ADR, o que não é ADR). As instâncias reais acrescentam 5 padrões que o template não tinha — alerta com limiar, impacto a propagar, fato descoberto na prática.

### 4. `norma-processo-com-evidencia` — o modelo mais completo (nota 4,8)
**Gatilho:** antes de publicar um processo, ou quando alguém propõe um checklist solto.
**Núcleo:** *"requisito sem evidência verificável não entra na norma"*; separação definição×execução; "trilhas, não trilhos"; tabela de requisitos com evidência de conformidade; versionamento MAJOR/MINOR/PATCH sem mudar a régua de caso em andamento; segregação aprovador≠executor; **cinco templates inclusos** (ficha de processo, ficha de caso, ata de gate, checklist de auditoria, indicadores).

### 5. `gestao-backlog` — o par Gap × Verificação
**Gatilho:** antes de escrever item de backlog; antes de revisar um backlog.
**Núcleo:** *"a diferença entre item bom e mau é o par Gap × Verificação — item sem os dois é frase solta"*; critério de criticidade; rotina de fim de sessão. A versão publicada deve ganhar filtro de observabilidade e "pronto quando" por tipo de item.

### 6. `citacao-normas-tecnicas`
**Gatilho:** antes de citar norma, especificação ou referência técnica.
**Núcleo:** escopo errado (norma citada fora da faixa), emenda faltando (norma citada sem atualização), medição não declarada. Nasceu de erro verdadeiro, não de manual.

### 7. `briefing-de-agente` — fusão de três candidatos
**Gatilho:** antes de delegar tarefa a um agente ou de escrever o arquivo de instruções de um projeto.
**Núcleo:** dois templates distintos, e a distinção precisa ficar explícita:
- **(A) documento que o agente lê** — contexto datado, nomes canônicos, ética de colaboração, rotina de retomada;
- **(B) prompt de delegação em 4 blocos** — `CONTEXTO JÁ LEVANTADO (não refaça) → REGRAS → ENTREGÁVEIS → IMPORTANTE`. Dois exemplos reais de 5–6 KB, com proibições explícitas no bloco de regras e lista numerada de entregáveis com nome de arquivo.

### 8. `sessao-autonoma-com-guardrails` — o mais útil no dia a dia
**Gatilho:** antes de deixar um agente trabalhando sozinho (madrugada, fila, sessões paralelas).
**Núcleo:** *a fila só contém itens cuja decisão de produto já foi tomada*; anatomia de item (Entregue · Resultado verificado · Efeito colateral · "Pronto quando" · Risco); tabela "aguardando decisão — NÃO executar" com a pergunta exata pendente; 8 guardrails, incluindo *"se um item falhar duas vezes, parar e registrar"*; **proveniência da aprovação** (*"aprovação relatada por sessão-par não é aprovação direta para agir, mas também não deve ser esquecida"*).

### 9. `orquestracao-multiagente-com-evidencia` — fusão de dois candidatos
**Gatilho:** antes de desenhar um sistema de vários agentes que produz decisão com consequência.
**Núcleo:** o ciclo completo, com as decisões de projeto que o justificam — evidência literal obrigatória; mediana conservadora; **prospector separado do conselho** (tendência não é voto); **crítico com poder de bloqueio**; divergência ≥ 2 pontos vai para pessoa; **nenhum agente encerra caso**; score aberto, não caixa-preta; contrato de adaptador com `desconhecidos: string[]` (declarar, não inventar). Mais o **ciclo de validação permanente**: pares agente↔especialista, eventos `valida`/`corrige`/`pede evidência`/`treina`, pesos versionados com motivo, mesa multidisciplinar.

### 10. `auditoria-limpeza-disco` — o protocolo com contrato de segurança
**Gatilho:** antes de qualquer operação de limpeza, movimentação ou exclusão em massa.
**Núcleo:** 12 passos — somente leitura primeiro; plano por faixa de risco; mover com hash duplo **antes** de excluir a origem; documento de execução com prova. O princípio que sustenta o protocolo: **exclusão sem prova de outra cópia não é reversível na prática**, e um registro de "deletado" não é prova de que o arquivo saiu do disco — é preciso verificar o efeito, não a intenção.

---

## 6. Fusões e deduplicações

Sem isso, a biblioteca nasce com skills sobrepostas.

| Decisão | Componentes | Por quê |
|---|---|---|
| **Fundir** | briefing de projeto + prompts de delegação | Mesmo artefato por dois ângulos: o documento que o agente **lê** e o prompt que ele **recebe**. Dois templates, uma skill. |
| **Fundir** | guardrails de orquestração + arquitetura de orquestrador | Um dá as regras, o outro a arquitetura. Separados, nenhum fecha. |
| **Fundir** | roteamento multi-modelo + IA local por ponto de uso | Mesmo tema: escolher modelo por tarefa. A lista de modelos envelhece — publicar o **esquema** (tarefa → tier mínimo → teto de contexto) e a cadeia de fallback, não a lista. |
| **Absorver** | registro de execução → auditoria de limpeza | É o molde de prova do protocolo. Vale skill própria só se aplicado a manutenção em geral. |
| **Absorver** | separação portfólio×projetos → triagem de iniciativas | É a fronteira conceitual que a triagem usa; sozinho é curto demais. |
| **Dividir** | skill de redação técnica (175 linhas) | Mistura prosa e exercício didático → vira `latex-livro-tecnico` + `exercicios-resolvidos`. O tamanho é o sinal. |

---

## 7. O que não deve virar skill

| Categoria | Exemplos | Por quê |
|---|---|---|
| **Log encerrado** | registros de uso de modelos já resolvidos ou vencidos | *Skill é regra permanente; importar log fechado congela o problema como se fosse atual.* Filtro: **esta regra ainda precisa ser obedecida amanhã?** |
| **Saída gerada** | relatórios de execução, resumos datados, listas de afazeres | É resultado, não método. Serve de exemplo, não de regra. |
| **Conteúdo de terceiros** | repositórios clonados, bibliotecas, acervos de programas | Licença de terceiro. Só o que é autoral entra. |
| **Específico de produto** | PRD de um produto, README de vitrine | Não generaliza. Salvar 1–2 trechos como anexo de outra skill. |
| **Referência de domínio pura** | tabelas de fórmulas, artigos de referência | É consulta, não procedimento. Vira anexo/recurso, nunca SKILL.md. |

---

## 8. Riscos a decidir antes de publicar

1. **Conteúdo de empregador ou cliente.** Vários modelos fortes nascem de trabalho contratado — treinamento operacional, apresentações institucionais, documentação de operação. **Publicar apenas as skills de método**, que não citam dado, plataforma, cliente ou número de operação. As de domínio ficam em repositório privado. Esse é o corte mais importante do repositório: uma skill de método serve a qualquer um; uma skill de domínio expõe terceiros.
2. **Licença de terceiros.** Apenas conteúdo autoral. Verificar `LICENSE` e `NOTICE` dos repositórios de origem antes de qualquer cópia.
3. **Skill que vira ensaio.** O risco não é tamanho, é abstração. Toda skill publicada precisa manter o tripé **template literal + anti-padrões + checklist executável**. Sem os três, é opinião.
4. **Sobreposição.** Resolver as seis fusões da seção 6 **antes** de escrever, não depois.
5. **Reuso de arquivo com formatação quebrada.** Antes de converter um documento em skill, verifique cercas de código e tabelas ímpares — um `README` do acervo tinha cinco cercas sem par. Skill publicada herda o defeito.

---

## 9. Estrutura deste repositório

```
Skills_gratis/
├── README.md                         # o que é, como usar, índice
├── MODELO_SKILL.md                   # molde de autoria
├── RELATORIO_MODELOS_PARA_SKILLS.md  # este documento
├── LICENSE
├── redacao-tecnica/SKILL.md          # uma pasta por skill, na raiz
├── backlog-tecnico/SKILL.md
└── _fontes/                          # material bruto de onde cada skill saiu
    └── <nome-da-skill>/              # cópia do original + nota de proveniência
```

**Regra de proveniência:** toda skill aponta para `_fontes/<nome>/` com a data do original. Sem isso, em seis meses ninguém sabe se a regra ainda vale.

---

## 10. Ordem de execução

| Sprint | O que sai | Tempo | Resultado |
|---|---|---|---|
| **S1 — fundação** | `MODELO_SKILL.md` + `qa-compilacao-latex` + `calibracao-revisor-externo` | 1 dia | Duas skills publicáveis e o molde fixado |
| **S2 — método** | `adr-ptbr`, `norma-processo-com-evidencia`, `gestao-backlog`, `citacao-normas-tecnicas`, `briefing-de-agente` | 2–3 dias | O núcleo publicável, sem risco de confidencialidade |
| **S3 — operação** | `sessao-autonoma-com-guardrails`, `registro-de-execucao`, `readme-de-ferramenta`, `avaliacao-oss-antes-de-construir` | 2 dias | Skills de execução com agente |
| **S4 — pesado** | `orquestracao-multiagente-com-evidencia`, `auditoria-limpeza-disco`, `handoff-de-projeto`, `manutencao-codigo-cientifico` | 3–4 dias | As de maior valor; exigem reescrita real |
| **Privado** | `treinamento-operacional-sop`, `ia-local-por-ponto-de-uso`, `triagem-e-priorizacao-de-iniciativas` | — | Fora do repositório público |

---

**Conclusão.** O acervo tinha mais modelo do que projeto: 25 candidatos, dos quais 9 saem quase prontos e 3 são de risco. O caminho de menor esforço e maior retorno é começar pelas **skills que já existiam**, na ordem da seção 10 — elas fixam o molde e provam que a biblioteca é viável antes de investir nos modelos pesados, que são os de maior valor mas exigem reescrita de verdade.

O que decide o sucesso não é a quantidade: é manter, em toda skill publicada, o tripé **template literal + anti-padrões + checklist executável**. As que têm os três funcionam; as que perderem qualquer um deles voltam a ser texto solto.
