---
name: registro-de-execucao
description: Documento de prova para ação irreversível já autorizada e executada — medição antes e depois, o que foi removido com "como repor", o que permaneceu, verificações e o que não foi feito. Carregar ANTES de apagar, mover, migrar ou reinstalar em massa, ou antes de declarar concluída uma operação destrutiva.
---

# Registro de execução

Revisado em: 2026-11-29

Toda operação destrutiva autorizada termina em dois artefatos: o resultado e a **prova** do resultado. O segundo é o que falta na maioria das execuções — e é o único que permite responder, semanas depois, "o que exatamente saiu daqui e o que você deixou de propósito?".

**Escopo negativo:** esta skill trata do *documento de registro*. A análise, o plano por risco e a autorização que precedem a execução são de outro lugar — aqui se registra o que efetivamente aconteceu.

## 1. Use quando / Não use quando

- **Use quando** apagar, mover, migrar, reinstalar ou rebaixar de forma irreversível — em qualquer volume.
- **Use quando** a operação já foi autorizada e executada, e alguém vai querer conferir depois.
- **Não use** para ação reversível e trivial: um registro desproporcional deixa de ser lido.
- **Não use** antes da autorização: o registro documenta execução, não substitui pedido.

## 2. Entradas / pré-requisitos

- A **medição de antes** — feita antes da ação, com data e hora.
- A ferramenta usada e se houve elevação de privilégio.
- O critério de "descartável" de cada item removido, e como ele volta.
- Acesso ao ambiente depois, para medir o estado final.

## 3. Intenção não é resultado

Um log de exclusão diz o que **foi pedido** para apagar. Ele não diz o que saiu do disco. Os dois divergem com frequência: limite de lixeira, arquivo em uso, caminho duplicado, permissão negada. Por isso o registro mede **os dois lados**, antes e depois, e verifica o efeito — não a intenção.

E antes de qualquer exclusão em massa: **exija prova de outra cópia**. "Eu ia apagar" não é prova; hash conferido na cópia é.

## 4. Os sete blocos

| Bloco | Responde |
|---|---|
| **Cabeçalho** | quando, quem pediu, o quê, com que ferramenta e privilégio |
| **Antes → depois** | o número medido dos dois lados, com hora |
| **O que saiu** | item, tamanho e **como repor** |
| **O que ficou** | inventário do que permaneceu, de propósito |
| **Como repor** | passos numerados para voltar ao estado anterior |
| **Verificação** | o que foi conferido depois, e o resultado |
| **Observações** | o que poderia ter saído e não saiu; por que a medição variou |

## 5. Template

```markdown
# Execução — <operação>

- **Data/hora:** AAAA-MM-DD HH:MM
- **Solicitação:** <quem pediu> — "<o pedido, entre aspas>"
- **Método:** <ferramenta> · <elevação usada, se houve>
- **Preservado:** <o que foi explicitamente mantido>

## Antes → depois

| Métrica | Antes (HH:MM) | Depois (HH:MM) | Diferença |
|---|---|---|---|
| <espaço / contagem / versão> | | | |

## O que saiu

| Item | Tamanho | Critério de descartável | Como repor |
|---|---|---|---|
| <item> | <GB> | <de onde se sabe que é reposto> | `<comando ou link>` |

## O que ficou (de propósito)

```text
<árvore resumida com tamanho>
```

## Como repor

1. <passo> — `<comando>`
2. <passo>

## Verificação pós-execução

- `<comando>` → `<saída>`
- Reconcile o ganho: <medição> × <o esperado> — <explicação da diferença>

## Observações

- <o que poderia ter sido removido e não foi, e por quê>
- <variação de medição causada por atividade de fundo>

> Nenhuma credencial, token ou senha aparece neste documento.
```

## 6. Regras de medição

- **Meça antes e depois, no mesmo instrumento.** Número de ferramentas diferentes não é comparação.
- **Hora em cada medição.** Espaço em disco muda por atividade de fundo; sem hora, a diferença não é atribuível à sua ação.
- **Reconcilie o ganho.** Se você esperava 50 GB e liberou 40, a diferença tem causa — lixeira, arquivo em uso, sobreposição de caminhos. "Não sei" é achado, não rodapé.
- **"Como repor" é por item.** Um comando genérico no fim não ajuda quando só um item precisa voltar.
- **Segredo fica fora.** Se a operação envolveu credencial, o registro diz *que existia*, nunca o valor.

## 7. Anti-padrões — o que já custou tempo

1. **Registrar intenção como resultado.** O log diz "deletado"; o arquivo está lá. Já aconteceu em escala — milhares de caminhos "removidos" e ainda no disco.
2. **Ganho escrito antes de medir.** O número vira expectativa e ninguém confere depois.
3. **Medir sem hora.** A variação de fundo é confundida com resultado da ação.
4. **"Repor" sem passos.** Quem precisa do arquivo de volta não tem por onde começar.
5. **Omitir o que ficou.** O inventário do que permaneceu é o que prova que a operação respeitou o escopo.
6. **Colar credencial no documento.** Transforma o registro em vazamento permanente.
7. **Não verificar depois.** Sem verificação, o registro é declaração — e declaração não se audita.
8. **Apagar sem prova de outra cópia.** O registro não conserta irreversibilidade; ele só documenta.

## 8. Antes de declarar pronto

1. Cabeçalho com data/hora, solicitação, método e privilégio.
2. Medição de **antes** e de **depois**, com o mesmo instrumento e hora em cada uma.
3. Todo item removido tem **como repor**.
4. Inventário do que permaneceu, com tamanho.
5. Passos de reposição numerados e executáveis.
6. Verificação pós-execução com comando e saída.
7. Ganho reconciliado — e a diferença explicada, se houver.
8. Nenhuma credencial, token ou senha no documento.

> Skill irmã: `backlog-tecnico` — o que este registro revelar como pendência vira item com par Gap/Verificação.
