---
name: sessao-autonoma-com-guardrails
description: Disciplina para um agente trabalhar sem supervisão — fila só com itens já decididos, anatomia de item verificável, guardrails que impedem decisão indevida e diário de ciclo que permite retomar. Carregar ANTES de deixar um agente trabalhando sozinho por várias horas, ou antes de montar uma fila de trabalho autônomo.
---

# Sessão autônoma com guardrails

Revisado em: 2026-11-29

Deixar um agente trabalhando sozinho é uma transferência de confiança, não de autoridade. O que torna a sessão autônoma segura não é a capacidade do agente: é a **fila só conter o que já foi decidido** e o **guardrail impedir o que não é dele**.

**Escopo negativo:** esta skill define *como operar* trabalho autônomo. Ela não decide o que é prioritário no produto, nem substitui o julgamento de quem autoriza.

## 1. Use quando / Não use quando

- **Use quando** for deixar um agente executando por horas, de madrugada ou em várias sessões paralelas.
- **Use quando** for montar a fila que uma sessão autônoma vai consumir.
- **Não use** para uma tarefa única e curta: o custo de montar fila e diário não se paga.
- **Não use** quando o trabalho ainda exige escolha de produto a cada passo — nesse caso a sessão não é autônoma, é assistida.

## 2. Entradas / pré-requisitos

- **Uma fila de itens já decididos**, cada um com critério de pronto objetivo.
- O estado real do repositório: `git status`, `git log` recente, o que está verde e o que está quebrado.
- Os comandos de verificação do projeto — sem eles, "testado" é adjetivo.
- Autorização explícita para o período, com o que está **fora** dela.

## 3. A regra que sustenta tudo

> **A fila só contém itens cuja decisão já foi tomada e cujo critério de pronto é objetivo. O que exigir escolha nova entra em "aguardando decisão" e não é executado.**

Essa é a linha que impede o agente de virar dono do produto por omissão. Um item sem "pronto quando" verificável não é item de execução: é conversa.

## 4. Anatomia de um item executável

```markdown
### <ID>. <Título curto>
- **Pronto quando:** <condição objetiva e observável — comando, saída, arquivo>.
- **Por que este agora:** <o que ele desbloqueia ou o risco que remove>.
- **Risco:** baixo | médio | alto — <o que pode quebrar>.
- **Guardrail aplicável:** <qual dos oito, se algum>.
```

Depois de executado, o item passa a ter:

```markdown
- **Entregue:** <artefato, caminho>.
- **Resultado verificado:** <número, saída, teste — com o comando usado>.
- **Efeito colateral:** <bom ou ruim; "nenhum" é resposta válida, "não sei" não é>.
- **Commit:** <hash> — <mensagem: o porquê>.
```

**Sem "resultado verificado", o item não fechou** — mesmo que o código exista.

## 5. O que não entra na fila

Uma tabela de bloqueio explícito, com a pergunta exata pendente. Ela é o outro lado da disciplina: mostra que a autonomia foi exercida dentro do limite.

```markdown
| Item | Pergunta pendente (uma, concreta) |
|---|---|
| <item> | <a decisão que só o autor pode tomar> |
```

Se a resposta não cabe em uma linha, a pergunta ainda não está formulada.

## 6. Os oito guardrails

Violar um guardrail é pior que não entregar.

1. **Não tomar decisão** de produto, preço, licença ou escopo.
2. **Não remover dado**, nem `reset --hard`, nem push forçado.
3. **Não commitar segredo**, `.env`, banco ou artefato de build.
4. **Não instalar dependência nova** sem necessidade comprovada.
5. **Não mexer em autorização** sem teste que prove a correção.
6. **Todo commit explica o porquê**, não só o quê.
7. **Falhou duas vezes → parar** e registrar em "aguardando decisão".
8. **Deixar `main` local e remoto sincronizados** ao fim do ciclo.

## 7. O ciclo

1. **Ler antes de agir:** fila, diário e `git log` — o estado real, não o que o diário de ontem dizia.
2. **Escolher o próximo item** pela ordem da fila; se mudar a ordem, registrar o motivo.
3. **Medir a linha de base** antes de mexer: contagem, teste, comportamento atual.
4. **Executar** o item.
5. **Verificar** com o comando do "pronto quando" — e comparar com a linha de base.
6. **Commitar** com mensagem que explica o porquê.
7. **Registrar no diário** o ciclo.
8. **Decidir se para:** falhou duas vezes, ou bateu no guardrail → parar e registrar.

## 8. O diário

```markdown
### Ciclo <N> — <AAAA-MM-DD>, <hora>
- **Feito:** <o que foi entregue, com caminho>.
- **Por que este item primeiro:** <o critério>.
- **Resultado verificado:** <comando → saída>.
- **Efeito colateral:** <o que mudou fora do escopo planejado>.
- **Commit:** <hash> — <mensagem>.
- **Como rodar de novo:** <comando e pré-requisitos>.
- **Próximo:** <item>.
```

**"Como rodar de novo" é obrigatório.** Diário que não permite reproduzir o ciclo é narrativa, não registro.

## 9. Como responder "como estamos?"

Quatro itens, nesta ordem, lendo o diário, o backlog e o `git log`:

1. **O que foi entregue** — com verificação, não com intenção.
2. **O que saiu do backlog** — item e commit.
3. **O que está pendente** — o que ficou aberto e por quê.
4. **O que precisa de decisão** — a pergunta concreta, com quem decide.

## 10. Proveniência da aprovação

**Aprovação relatada por sessão-par não é aprovação direta para agir — mas também não deve ser esquecida.** Registre o estado com honestidade:

| Marca | Significado |
|---|---|
| ✅ | feito, com commit e verificação |
| 🟡 | aprovado por outro, sem confirmação direta |
| 🔵 | investigado, sem aprovação |
| ❌ | não funciona |

## 11. Anti-padrões — o que já custou tempo

1. **Fila com item que ainda espera decisão.** O agente decide no lugar do autor, e a decisão chega depois como "não era isso".
2. **Item sem "pronto quando".** Não há como fechar — e o que não fecha fica eternamente quase pronto.
3. **Registrar intenção como resultado.** "Implementei" sem comando e saída é declaração de fé.
4. **Continuar depois de falhar duas vezes.** A terceira tentativa costuma piorar o estado.
5. **Commit que descreve o quê e não o porquê.** O próximo ciclo relê e não entende a decisão.
6. **Deixar `main` divergente ao fim do ciclo.** O ciclo seguinte começa sobre estado ambíguo.
7. **Aceitar aprovação de segunda mão como definitiva.** Sem registrar que é de segunda mão, ela vira fato.
8. **Sessão que "está indo bem".** Status sem número é o prenúncio do ciclo que não entregou.

## 12. Antes de declarar pronto

1. Cada item fechado tem **resultado verificado** com comando e saída.
2. Todo commit fechado tem hash no diário e mensagem com o **porquê**.
3. Os oito guardrails estão escritos na fila, não na memória.
4. A tabela de "aguardando decisão" está atualizada, com pergunta concreta por item.
5. Nenhum item foi executado sem "pronto quando" objetivo.
6. A linha de base foi medida **antes** de cada mudança.
7. `main` local e remoto estão sincronizados.
8. O status "como estamos?" responde os quatro itens, com números.

> Skill irmã: `backlog-tecnico` — a fila é um backlog com decisão já tomada; o formato do item vem de lá.
