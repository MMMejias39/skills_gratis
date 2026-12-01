---
name: adr-ptbr
description: Registro de decisão arquitetural (ADR) em português — template de seis seções, regras de numeração, supersessão e os campos que impedem a ADR de virar ata de reunião. Carregar ANTES de registrar uma decisão de arquitetura, ou antes de reabrir, substituir ou contestar uma decisão antiga.
---

# Registro de decisão arquitetural em português

Revisado em: 2026-11-30

Método extraído de um índice de decisões e de oito ADRs reais de um projeto de robótica. As três falhas que custaram tempo lá: **ADR sem opções consideradas** virou ata — registrou o vencedor e não o descartado, e a discussão reabriu do zero; **a ADR aceita foi editada para "corrigir"**, e o documento deixou de explicar por que o sistema mudou; **risco sem limiar de reversão** — "ficar de olho" não é gatilho, e sem número o risco nunca é reavaliado. As regras abaixo são essas falhas em forma acionável.

**Escopo negativo:** esta skill define *formato e disciplina de registro*. Ela não decide nada por você nem substitui a análise técnica de cada opção. Os "impactos a propagar" viram itens de backlog em `backlog-tecnico` — carregue-a depois de fechar a ADR; as regras de item e de prioridade ficam lá, não aqui.

## 1. Use quando / Não use quando

- **Use quando** uma decisão for difícil de reverter: escolha de base, protocolo, dependência, licença, modelo de dados, arquitetura de módulo.
- **Use quando** alguém perguntar "por que isso é assim?" e a resposta não estiver escrita em lugar nenhum.
- **Não use quando** a decisão for reversível e barata — um `README` ou a mensagem do commit já cobre.
- **Não use** para registrar tarefa, bug ou plano: ADR é decisão, não backlog.

## 2. Entradas / pré-requisitos

- O problema concreto que obriga a decidir, com **fatos e números** — não a impressão de que "seria bom".
- Pelo menos **duas** opções reais, com o que se ganha e o que se perde em cada uma.
- Quem decide, e a data.
- Se faltar a segunda opção, não há decisão: registre como nota, não como ADR.

## 3. Regras do índice

1. **Arquivo em `docs/decisoes/NNNN-titulo-curto.md`, quatro dígitos, sequência nunca reutilizada.** O caminho fixo faz do índice a fonte da verdade; e o número é a referência que "substituída por NNNN" usa — reciclar um número faz o ponteiro apontar para outro assunto e a cadeia de decisões deixa de ser rastreável.
2. **Estado explícito**: `proposta`, `aceita`, `substituída por NNNN`, `rejeitada`. Sem o campo, o leitor não sabe se a ADR ainda vale — e a saída barata vira editar a aceita para "corrigir", que é a falha que a supersessão existe para evitar.
3. **Uma ADR = uma decisão.** Teste de reversão independente: se reverter uma parte não derruba a outra, são duas decisões com prazos diferentes. O "e" no título é pista, não prova — "adotar o formato no banco e na API" é uma decisão só.
4. **Nunca apague uma ADR** — inclusive as que se mostraram ruins. Escreva uma nova que a substitua; o estado da antiga aponta para a nova.
5. **O número é do registro, não da qualidade**: uma ADR rejeitada continua numerada e no histórico.

## 4. Supersessão — quando a decisão antiga muda de estado

- **Discordar ou reverter gera ADR nova, não edição.** A antiga conserva contexto, opções e decisão como foram escritos; só o campo **Estado** envelhece.
- **Atualize o estado da antiga na mesma alteração que cria a nova** — `substituída por NNNN` — e diga no contexto da nova que ela substitui a NNNN. Link de um lado só deixa a cadeia quebrada.
- **`rejeitada` não é `substituída`**: rejeitada nunca valeu; substituída valeu e mudou. Confundir as duas apaga a informação de que aquilo já esteve em uso.
- **Só substitua com motivo registrado**: a ADR nova repete o contexto e as opções e mostra o que mudou de fato — fato novo, número novo ou premissa que caiu.
- **O número da substituída não volta** para a nova; a sequência continua avançando.

## 5. Conteúdo mínimo — contexto, opções, decisão, consequências

- **Contexto com fato, restrição e número.** "A performance é insuficiente" não se confirma nem se refuta depois: a decisão fica inavaliável. Registre a métrica, o limite e a data da medição.
- **Duas opções reais, com pró e contra.** Opção descartada sem contra é venda, não registro — e é o que faz a próxima pessoa reabrir a discussão do zero.
- **Decisão em uma frase imperativa**: "Adotamos X para Y, porque Z." Sem ela, o leitor não sabe o que ficou decidido.
- **Consequências nos três registros** — fica mais fácil / mais difícil / precisa ser revisto. O último leva *o que, quando e com que sinal*, senão nunca é revisitado.

## 6. Os cinco campos que separam uma ADR boa de um registro burocrático

O template da seção 7 já traz dois deles (alerta técnico e impactos a propagar); os outros três são acréscimo:

| Campo | Por que vale |
|---|---|
| **"O que precisa ser decidido"** antes das opções, com tabela candidato × prós × contras | mostra o espaço de escolha, não só o vencedor; permite discordar depois com argumento |
| **Alerta técnico** com mitigação **ordenada** e **limiar numérico de reversão** | transforma risco em gatilho verificável: "se passar de ~1 falso positivo por hora, trocar" |
| **"Fato descoberto na prática"** | registra o que só se soube executando — e que teria mudado a decisão se fosse sabido antes |
| **"Impactos a propagar"** como checklist com arquivo nomeado | fecha o laço: a decisão vira tarefa, não fica só no documento |
| **Data + "fechada em"** e tabela decisão → impacto | separa quando começou de quando concluiu; liga a decisão ao artefato que ela mudou |

**A recomendação vem com justificativa, não só com o veredito.** "Escolhemos A" ensina pouco; "escolhemos A porque custa 30% menos que B e o time já conhece a ferramenta" permite reavaliar quando essas premissas mudarem.

## 7. Template canônico

```markdown
# NNNN — Título da decisão

- **Data:** AAAA-MM-DD
- **Estado:** proposta | aceita | substituída por NNNN | rejeitada
- **Decisores:** papéis ou pessoas

## Contexto
O que obriga uma decisão agora. Fatos, restrições e números — não opinião.

## Opções consideradas
1. **Opção A** — prós / contras
2. **Opção B** — prós / contras

## Decisão
Uma frase imperativa: "Adotamos X para Y, porque Z."

## Consequências
- **Fica mais fácil:** ...
- **Fica mais difícil:** ...
- **Precisa ser revisto:** <o que, quando, com que sinal>

## Alerta técnico
<!-- Só se houver risco detectável; sem risco, apague a seção. -->
- **Risco:** <o que pode dar errado, com o sintoma observável>
- **Mitigação, em ordem:** 1) ... 2) ...
- **Limiar de reversão:** se <métrica> passar de <N>, reverter para <Opção B>

## Impactos a propagar
- [ ] `<arquivo nomeado>` — <o que muda nele>
```

## 8. Anti-padrões — o que já custou tempo

1. **Título que esconde duas decisões com prazos diferentes.** "Escolher X e migrar para Y" são duas: reverter a migração deixa a escolha com estado errado. O teste é a reversão independente, não a conjunção "e".
2. **ADR sem opções consideradas.** Vira ata: registra o que foi escolhido, não o que foi descartado — e a próxima pessoa reabre a discussão do zero.
3. **Contexto com opinião em vez de números.** "A performance é insuficiente" não permite avaliar a decisão depois.
4. **Editar uma ADR aceita para "corrigir".** Reescreve a história. Gere uma substituta.
5. **Apagar a ADR que deu errado.** O valor está justamente em lembrar que foi tentado.
6. **Decisão em parágrafo.** Sem frase imperativa, o leitor não sabe o que ficou decidido.
7. **Risco sem limiar de reversão.** "Ficar de olho" não é gatilho; "se X passar de N, reverter" é.
8. **Impactos sem arquivo nomeado.** "Atualizar a documentação" não é impacto propagável.

## 9. Antes de declarar pronto

1. O título é `NNNN — …` e identifica **uma** decisão pelo teste de reversão independente — não pela conjunção "e".
2. Data, estado e decisores preenchidos.
3. O contexto tem fatos, restrições e números verificáveis.
4. Há pelo menos **duas** opções, cada uma com pró **e** contra.
5. A decisão está em **uma frase imperativa**.
6. As consequências cobrem os três registros: fica mais fácil / mais difícil / precisa ser revisto.
7. Se a decisão tem risco detectável, o alerta traz mitigação ordenada e **limiar numérico**; sem risco, a seção foi removida — o checklist não cobra o que o template não pede.
8. Os impactos a propagar são checklist com arquivo nomeado.
9. Se substitui outra, o estado da antiga aponta para o NNNN novo — e a antiga continua no repositório.
10. Todo arquivo do índice tem estado: `grep -L '^- \*\*Estado:\*\*' docs/decisoes/*.md` sai vazio.
11. Nenhum número repetido: `ls docs/decisoes/ | cut -d- -f1 | sort | uniq -d` sai vazio.
12. Nenhum nome fora do padrão: `ls docs/decisoes/ | grep -Ev '^[0-9]{4}-[a-z0-9-]+\.md$'` sai vazio.

## 10. Exemplo aplicado

```markdown
# 0007 — Persistir a fila de trabalho em SQLite

- **Data:** 2026-11-12
- **Estado:** aceita
- **Decisores:** arquitetura, operação

## Contexto
O deploy reinicia o processo 2–3× por dia e a fila em memória perde pendentes: 41 tarefas
reenfileiradas à mão em duas semanas. Volume de ~3 mil itens/dia, pico de 20/min.

## Opções consideradas
1. **SQLite no host** — zero infraestrutura nova; escrita serializada, um escritor por vez.
2. **Broker gerenciado** — concorrência alta; custo mensal e mais um serviço para operar.

## Decisão
Adotamos SQLite para a fila, porque o pico de 20 itens/min cabe com folga e o time já opera backup do banco.

## Consequências
- **Fica mais fácil:** reenfileirar item perdido vira um `select`.
- **Fica mais difícil:** inspeção manual da fila exige ferramenta de SQLite.
- **Precisa ser revisto:** se o pico passar de 120 itens/min por três dias seguidos.

## Alerta técnico
- **Risco:** writer lock no pico; sintoma é latência de escrita acima de 500 ms.
- **Mitigação, em ordem:** 1) fila única de escrita; 2) WAL habilitado; 3) broker.
- **Limiar de reversão:** escrita acima de 500 ms por 10 min em três dias seguidos → migrar para a Opção B.

## Impactos a propagar
- [ ] `deploy/entrypoint.sh` — criar e checar o arquivo do banco no start.
- [ ] `docs/operacao/backup.md` — incluir o arquivo da fila no backup.
```

> Skill irmã: `backlog-tecnico` — os "impactos a propagar" viram itens de backlog com par Gap/Verificação.
