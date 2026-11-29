---
name: adr-ptbr
description: Registro de decisão arquitetural (ADR) em português — template de seis seções, regras de numeração e supersessão, e os campos que impedem a ADR de virar ata de reunião. Carregar ANTES de registrar uma decisão de arquitetura, ou antes de reabrir, substituir ou contestar uma decisão antiga.
---

# Registro de decisão arquitetural em português

Revisado em: 2026-11-29

Uma ADR existe para responder, daqui a um ano, **por que** o sistema está assim — e o que já foi descartado. Ela não é ata de reunião, nem changelog, nem documento de projeto: é uma decisão por arquivo, com o espaço de opções que a produziu.

**Escopo negativo:** esta skill define *formato e disciplina de registro*. Ela não decide nada por você nem substitui a análise técnica de cada opção.

## 1. Use quando / Não use quando

- **Use quando** uma decisão for difícil de reverter: escolha de base, protocolo, dependência, licença, modelo de dados, arquitetura de módulo.
- **Use quando** alguém perguntar "por que isso é assim?" e a resposta não estiver escrita em lugar nenhum.
- **Não use quando** a decisão for reversível e barata — um `README` ou a mensagem do commit já cobre.
- **Não use** para registrar tarefa, bug ou plano: ADR é decisão, não backlog.

## 2. Entradas / pré-requisitos

- O problema concreto que obriga a decidir, com **fatos e números** — não a impressão de que "seria bom".
- Pelo menos **duas** opções reais, com o que se ganha e o que se perde em cada uma.
- Quem decide, e a data.

Se não há duas opções, não há decisão: há registro de escolha única. Nesse caso, registre como nota, não como ADR.

## 3. Regras do índice

1. **Arquivo em `docs/decisoes/NNNN-titulo-curto.md`** — quatro dígitos, sequência, nunca reutilizados.
2. **Estado explícito**: `proposta`, `aceita`, `substituída por NNNN`, `rejeitada`.
3. **Uma ADR = uma decisão.** *Se tem "e" no título, são duas.* "Escolher X e migrar para Y" são duas decisões com prazos diferentes.
4. **Nunca apague uma ADR** — inclusive as que se mostraram ruins. Escreva uma nova que a substitua; o estado da antiga aponta para a nova.
5. **O número é do registro, não da qualidade**: uma ADR rejeitada continua numerada e no histórico.

## 4. Template canônico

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
```

## 5. Os cinco campos que separam uma ADR boa de um registro burocrático

O template acima é o mínimo. As ADRs que envelhecem bem acrescentam:

| Campo | Por que vale |
|---|---|
| **"O que precisa ser decidido"** antes das opções, com tabela candidato × prós × contras | mostra o espaço de escolha, não só o vencedor; permite discordar depois com argumento |
| **Alerta técnico** com mitigação **ordenada** e **limiar numérico de reversão** | transforma risco em gatilho verificável: "se passar de ~1 falso positivo por hora, trocar" |
| **"Fato descoberto na prática"** | registra o que só se soube executando — e que teria mudado a decisão se fosse sabido antes |
| **"Impactos a propagar"** como checklist com arquivo nomeado | fecha o laço: a decisão vira tarefa, não fica só no documento |
| **Data + "fechada em"** e tabela decisão → impacto | separa quando começou de quando concluiu; liga a decisão ao artefato que ela mudou |

**A recomendação vem com justificativa, não só com o veredito.** "Escolhemos A" ensina pouco; "escolhemos A porque custa 30% menos que B e o time já conhece a ferramenta" permite reavaliar quando essas premissas mudarem.

## 6. Anti-padrões — o que já custou tempo

1. **Título com "e".** Duas decisões num arquivo: quando uma é revertida, a outra fica com estado errado.
2. **ADR sem opções consideradas.** Vira ata: registra o que foi escolhido, não o que foi descartado — e a próxima pessoa reabre a discussão do zero.
3. **Contexto com opinião em vez de números.** "A performance é insuficiente" não permite avaliar a decisão depois.
4. **Editar uma ADR aceita para "corrigir".** Reescreve a história. Gere uma substituta.
5. **Apagar a ADR que deu errado.** O valor está justamente em lembrar que foi tentado.
6. **Decisão em parágrafo.** Sem frase imperativa, o leitor não sabe o que ficou decidido.
7. **Risco sem limiar de reversão.** "Ficar de olho" não é gatilho; "se X passar de N, reverter" é.
8. **Impactos sem arquivo nomeado.** "Atualizar a documentação" não é impacto propagável.

## 7. Antes de declarar pronto

1. O título é `NNNN — …` e contém **uma** decisão (sem "e").
2. Data, estado e decisores preenchidos.
3. O contexto tem fatos, restrições e números verificáveis.
4. Há pelo menos **duas** opções, cada uma com pró **e** contra.
5. A decisão está em **uma frase imperativa**.
6. As consequências cobrem os três registros: fica mais fácil / mais difícil / precisa ser revisto.
7. Se a decisão tem risco detectável, o alerta traz mitigação ordenada e **limiar numérico**.
8. Os impactos a propagar são checklist com arquivo nomeado.
9. Se substitui outra, o estado da antiga aponta para o NNNN novo — e a antiga continua no repositório.

> Skill irmã: `backlog-tecnico` — os "impactos a propagar" viram itens de backlog com par Gap/Verificação.
