---
name: briefing-de-agente
description: Os dois artefatos para instruir um agente num projeto — o documento de contexto que ele lê ao retomar e o prompt de delegação em quatro blocos — com regras contra contexto envelhecido e escopo ambíguo. Carregar ANTES de escrever ou atualizar o arquivo de instruções de um projeto para agentes, ou antes de delegar uma tarefa longa a um agente.
---

# Briefing de agente

Revisado em: 2026-11-29

Um agente só é tão bom quanto o briefing que recebe. Há dois artefatos diferentes, e confundi-los é a causa mais comum de retrabalho: o **documento de contexto** que o agente lê antes de agir e o **prompt de delegação** que ele recebe para uma tarefa específica.

**Escopo negativo:** esta skill trata de *como instruir* um agente. Convenções de conteúdo do projeto (redação, código, arquitetura) vivem nas skills do domínio.

## 1. Use quando / Não use quando

- **Use quando** um projeto vai ser retomado por várias sessões de agente e o contexto precisa sobreviver entre elas.
- **Use quando** for delegar um levantamento ou uma tarefa longa a um agente — especialmente se ele tiver contexto próprio.
- **Não use** para uma pergunta pontual de uma linha: o briefing custa mais que a resposta.
- **Não use** para escrever a política de colaboração de um time humano — o artefato é outro.

## 2. Entradas / pré-requisitos

- O estado atual **verificado**: o que existe, o que funciona, o que está quebrado.
- Os comandos de verificação do projeto (build, teste, lint) — sem eles a regra "verifique antes de declarar pronto" não é executável.
- As proibições reais: o que o agente não pode tocar, apagar, publicar ou instalar.

## 3. Os dois artefatos

| | **Documento de contexto** | **Prompt de delegação** |
|---|---|---|
| Vive | em arquivo, no repositório | na mensagem que inicia a tarefa |
| Responde | "como é trabalhar neste projeto" | "o que fazer nesta tarefa e o que já está feito" |
| Dura | até ser atualizado | uma tarefa |
| Erro típico | envelhecer sem data | repetir trabalho já feito |

## 4. Template A — documento de contexto

```markdown
# CONTEXTO — <projeto>

## 1. Propósito deste arquivo
Leia por inteiro antes de propor qualquer alteração. Resume o projeto, as
convenções, o estado atual e a postura esperada de colaboração.

## 2. Visão geral
O que é, para quem, e qual é o objetivo declarado.

## 3. Estrutura
Árvore comentada. Marque explicitamente o que NÃO pode ser tocado sem pedido.

## 4. Postura de trabalho e ética de colaboração
- Leia o contexto antes de agir; não reinvente convenções já estabelecidas.
- Questione proposta ruim com evidência; respeite a decisão final do autor.
- Verifique antes de declarar pronto: <comandos da seção 6 — Convenções técnicas>.
- Não faça commit ou push sem pedido explícito.
- Diff mínimo e focado; limpeza oportunista não é bem-vinda.
- Dúvida de escopo → perguntar, não assumir.
- Autoria: a direção e as decisões finais são do autor; o agente não exige coautoria.

## 5. Nomes canônicos — e o que NÃO é nome canônico
| É o nome | Já foi nome | Situação |
|---|---|---|
| <nome atual> | <nome antigo> | removido em AAAA-MM-DD; se aparecer, é resto |

## 6. Convenções técnicas
Comandos, ambientes, caminhos. Aponte as skills que devem ser carregadas antes
de mexer em cada área — não copie o conteúdo delas aqui.

## 7. Estado atual — verificado em AAAA-MM-DD
Números e fatos com fonte: contagem, versão, o que está quebrado.

## 8. Pendências abertas
Lista numerada, cada uma com onde está o detalhe.

## 9. O que fazer ao retomar
1. Ler este arquivo e <outros>.
2. `git status` e `git log --oneline -10` — nunca confiar em número citado de memória.
3. Carregar <skill> antes de mexer em <área>.
4. Rodar <verificação>.

Última atualização: AAAA-MM-DD — estado conferido contra os arquivos do
repositório, não contra registros anteriores.
```

## 5. Template B — prompt de delegação em quatro blocos

```markdown
Você é "<papel>", <função> do time. Trabalhe em português (Brasil).

# CONTEXTO JÁ LEVANTADO (não refaça)
- Ambiente: <SO, ferramentas, versões>.
- Workspace: <caminho>; escrita permitida apenas em <...>.
- Fatos já medidos: <números com fonte e arquivo onde estão>.
- Artefatos existentes que NÃO devem ser alterados: <lista>.

# REGRAS
- <proibição absoluta — ex.: nunca apagar, mover ou modificar arquivo do usuário>.
- <método preferido e o que evitar — ex.: use System.IO; não use WMI>.
- <o que fazer se algo essencial estiver bloqueado: registrar e avisar>.

# ENTREGÁVEIS em <pasta>/
1. `<arquivo1.csv>` — <colunas e a pergunta que responde>.
2. `<relatorio.md>` — <seções obrigatórias>.
3. <resumo final>: <números-chave + caminhos>.

# IMPORTANTE
O usuário quer <objetivo em uma frase>. Priorize <critério: confiabilidade,
evidência, ação prática>. Não invente: se não conseguiu medir, diga. Avise
imediatamente se <condição crítica>.
```

**Por que quatro blocos, nesta ordem:** o contexto impede o retrabalho caro; as regras impedem o dano; os entregáveis impedem a ambiguidade ("um relatório" para cada agente é um formato diferente); o bloco final dá o critério para decidir sozinho quando a tarefa sair do script.

## 6. Regras que fazem os dois funcionarem

- **Data tudo.** Documento sem data envelhece em silêncio e vira mentira útil.
- **Verifique contra arquivo, não contra memória.** Contagem, hash e versão citados de memória já ficaram defasados por semanas num contexto que se dizia atualizado.
- **Diga o que NÃO é o nome canônico.** Agente que encontra um resto com nome antigo vai trabalhar nele.
- **"Não refaça" só funciona com os fatos já dados.** Sem os números no briefing, o agente refaz o levantamento — e às vezes com número diferente.
- **Proibição é absoluta e concreta.** "Cuidado ao apagar" não é regra; "nunca apague, mova ou modifique arquivo do usuário" é.
- **Entregável tem nome de arquivo.** Sem nome, cada agente inventa um caminho.
- **Aponte a skill, não copie a skill.** Contexto que duplica o conteúdo de uma skill cria duas versões que divergem.

## 7. Anti-padrões — o que já custou tempo

1. **Documento de contexto sem data.** O agente confia nele e trabalha sobre estado de duas semanas atrás.
2. **Repetir instruções que o agente descobre sozinho.** Ruído que esconde a parte que importa.
3. **Delegar sem "não refaça" e sem os fatos.** O levantamento caro é feito de novo, às vezes com resultado divergente.
4. **Entregável vago.** "Um relatório com os achados" produz formatos incomparáveis entre agentes.
5. **Proibição vaga.** O agente interpreta; a interpretação é onde o arquivo do usuário se perde.
6. **Dois documentos de contexto divergentes** para o mesmo projeto. Consolide num só, com o outro apontando para ele.
7. **Briefing que descreve o projeto mas não diz o que verificar.** "Verifique antes de declarar pronto" sem os comandos é decoração.

## 8. Antes de declarar pronto

1. O documento de contexto tem **data de verificação** no rodapé.
2. Todo número citado nele foi conferido contra o repositório **nesta** atualização.
3. A seção de nomes canônicos diz o que **não** é nome canônico.
4. A postura de trabalho inclui as três regras de ouro: ler antes de agir, verificar antes de declarar pronto, nada de commit sem pedido.
5. O prompt de delegação tem os **quatro blocos** e, no primeiro, fatos já medidos com fonte.
6. Todo entregável tem **nome de arquivo** e formato.
7. As proibições são absolutas e concretas.
8. Nenhuma skill foi copiada para dentro do briefing — está apontada pelo nome.

> Skill irmã: `backlog-tecnico` — o que ficar pendente no briefing vira item de backlog com par Gap/Verificação, não parágrafo solto.
