---
name: sessao-autonoma-com-guardrails
description: Template de fila autônoma com item verificável e guardrail explícito, os oito guardrails e diário de ciclo que permite retomar — disciplina de sessão autônoma de agente em projeto técnico. Carregar ANTES de deixar um agente trabalhando sozinho por várias horas, ou antes de montar a fila de trabalho autônomo.
---

# Sessão autônoma com guardrails

Revisado em: 2026-11-30

Método extraído de três documentos de um projeto de gestão de iniciativas — a fila de trabalho autônomo, o diário de sessão e a legenda de estado do backlog — escritos durante sessões noturnas autorizadas. A falha que o motivou: um item que ainda esperava decisão entrou na fila e o agente decidiu no lugar do autor — a decisão chegou depois como "não era isso"; junto, "implementei" sem comando e saída foi aceito como resultado. O histórico de por que cada regra existe fica na proveniência; aqui vai a regra em forma acionável.

Deixar um agente trabalhando sozinho é uma transferência de confiança, não de autoridade. O que torna a sessão autônoma segura não é a capacidade do agente: é a **fila só conter o que já foi decidido** e o **guardrail impedir o que não é dele**.

**Escopo negativo:** esta skill define *como operar* trabalho autônomo — não decide o que é prioritário no produto nem substitui o julgamento de quem autoriza. O formato do item de backlog e o critério de pronto por tipo de item estão em `backlog-tecnico`.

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

## 3. A regra e a anatomia do item

> **A fila só contém itens cuja decisão já foi tomada e cujo critério de pronto é objetivo. O que exigir escolha nova entra em "aguardando decisão" e não é executado.**

Essa é a linha que impede o agente de virar dono do produto por omissão. Um item sem "pronto quando" verificável não é item de execução: é conversa.

- **O item nasce em `backlog-tecnico`:** o `Gap (evidência de hoje)`, a verificação e a prioridade vêm de lá — esta skill não os redefine, só acrescenta os campos de operação autônoma.
- **Quatro campos de operação antes de rodar, quatro depois, além do `Gap` herdado.** O "antes" — pronto quando, por que agora, risco, guardrail — é o contrato do item; o "depois" — entregue, resultado verificado, efeito colateral, commit — é a prova de que ele fechou. Escrever os dois no mesmo formulário impede que a verificação seja inventada depois, olhando o resultado.
- **"Pronto quando" é condição observável** — comando, saída, arquivo — nunca "melhorar X".
- **"Guardrail aplicável" aponta um dos oito da seção 6**; se nenhum incide, escreva `nenhum`, porque campo em branco parece esquecimento.
- **Sem "resultado verificado", o item não fechou** — mesmo que o código exista.

## 4. Template — cabeçalho da fila e item

```markdown
## Fila — <período autorizado>
- **Guardrails em vigor:** os oito da seção 6 — decisão, dado, segredo, dependência, autorização, porquê no commit, parar na segunda falha, `main` sincronizada.
- **Aprovação:** <direta | relatada por sessão-par, via <quem>> — fora dela: <o que não autoriza>.

### <ID>. <Título curto>
- **Gap (evidência de hoje):** <comando> → <resultado>.
- **Pronto quando:** <condição objetiva e observável — comando, saída, arquivo>.
- **Por que este agora:** <o que ele desbloqueia ou o risco que remove>.
- **Risco:** baixo | médio | alto — <o que pode quebrar>.
- **Guardrail aplicável:** <um dos oito da seção 6, ou `nenhum`>.
- **Entregue:** <artefato e caminho — preencher só ao fechar o item>.
- **Resultado verificado:** <número, saída, teste — com o comando usado>.
- **Efeito colateral:** <bom ou ruim; "nenhum" é resposta válida, "não sei" não é>.
- **Commit:** <hash> — <mensagem: o porquê>.
```

O mesmo item preenchido, depois de executado:

```markdown
### 12. Padronizar o cabeçalho do relatório
- **Gap (evidência de hoje):** `grep -c '^## ' rel/relatorio.md` → 3 cabeçalhos fora do padrão.
- **Pronto quando:** `npm run lint` sai com código 0 e a contagem de seções do relatório não muda.
- **Por que este agora:** destrava a revisão de conteúdo do relatório.
- **Risco:** baixo — só formatação; conteúdo intocado.
- **Guardrail aplicável:** nenhum.
- **Entregue:** `rel/relatorio.md`, seção 1.
- **Resultado verificado:** `npm run lint` → exit 0; seções 14 → 14.
- **Efeito colateral:** nenhum arquivo fora de `rel/`.
- **Commit:** `a1b2c3d` — padroniza cabeçalho para a revisão automática.
```

## 5. O que não entra na fila

Uma tabela de bloqueio explícito, com a pergunta exata pendente. Ela é o outro lado da disciplina: mostra que a autonomia foi exercida dentro do limite.

```markdown
| Item | Pergunta pendente (uma, concreta) |
|---|---|
| <item> | <a decisão que só o autor pode tomar> |
```

Se a resposta não cabe em uma linha, a pergunta ainda não está formulada. Aprovação de segunda mão — relatada por uma sessão-par, não pelo autor — entra na fila marcada como `relatada no cabeçalho` e **não** autoriza agir: sem a marca, ela vira fato na sessão seguinte.

## 6. Os oito guardrails

Violar um guardrail é pior que não entregar.

1. **Não tomar decisão** de produto, preço, licença ou escopo.
2. **Não remover dado**, nem `reset --hard`, nem push forçado — a sessão autônoma não tem como pedir desculpa: o histórico é o único registro de um item que ainda pode falhar.
3. **Não commitar segredo**, `.env`, banco ou artefato de build — o que entra no Git continua no histórico depois de removido, e a sessão seguinte herda o vazamento.
4. **Não instalar dependência nova** sem necessidade comprovada — dependência nova muda o ambiente em que a verificação foi medida, e o "verde" do ciclo anterior deixa de valer.
5. **Não mexer em autorização** sem teste que prove a correção — permissão errada falha em silêncio: passa no teste manual e só aparece quando alguém fica bloqueado ou exposto.
6. **Todo commit explica o porquê**, não só o quê.
7. **Falhou duas vezes → parar** e registrar em "aguardando decisão".
8. **Deixar `main` local e remoto sincronizados** ao fim do ciclo.

## 7. O ciclo, o diário e o status

1. **Ler antes de agir:** fila, diário e `git log` — o estado real, não o que o diário de ontem dizia.
2. **Escolher o próximo item** pela ordem da fila; se mudar a ordem, registrar o motivo.
3. **Medir a linha de base** antes de mexer: contagem, teste, comportamento atual.
4. **Executar** o item.
5. **Verificar** com o comando do "pronto quando" — e comparar com a linha de base.
6. **Commitar** com mensagem que explica o porquê.
7. **Registrar no diário** o ciclo.
8. **Decidir se para:** falhou duas vezes, ou bateu no guardrail → parar e registrar.

```markdown
### Ciclo <N> — <AAAA-MM-DD>, <hora>
- **Linha de base:** <número medido e hora, antes de mexer>.
- **Feito:** <o que foi entregue, com caminho>.
- **Por que este item primeiro:** <o critério>.
- **Resultado verificado:** <comando → saída>.
- **Efeito colateral:** <o que mudou fora do escopo planejado>.
- **Commit:** <hash> — <mensagem>.
- **Como rodar de novo:** <comando e pré-requisitos>.
- **Próximo:** <item>.
```

**"Como rodar de novo" é obrigatório.** Diário que não permite reproduzir o ciclo é narrativa, não registro.

Ao retomar, "como estamos?" — quatro itens, nesta ordem, lendo o diário, a fila e o `git log`:

1. **O que foi entregue** — com verificação, não com intenção.
2. **O que saiu da fila** — item e commit.
3. **O que está pendente** — o que ficou aberto e por quê.
4. **O que precisa de decisão** — a pergunta concreta, com quem decide.

## 8. Anti-padrões — o que já custou tempo

1. **Fila com item que ainda espera decisão.** O agente decide no lugar do autor, e a decisão chega depois como "não era isso".
2. **Item sem "pronto quando".** Não há como fechar — e o que não fecha fica eternamente quase pronto.
3. **Registrar intenção como resultado.** "Implementei" sem comando e saída é declaração de fé.
4. **Continuar depois de falhar duas vezes.** A terceira tentativa costuma piorar o estado.
5. **Commit que descreve o quê e não o porquê.** O próximo ciclo relê e não entende a decisão.
6. **Deixar `main` divergente ao fim do ciclo.** O ciclo seguinte começa sobre estado ambíguo.
7. **Aceitar aprovação de segunda mão como definitiva.** Sem a marca `relatada` no cabeçalho da fila, ela vira fato.
8. **Sessão que "está indo bem".** Status sem número é o prenúncio do ciclo que não entregou.

## 9. Antes de declarar pronto

1. Cada item fechado tem **Resultado verificado:** com comando e saída — não com adjetivo.
2. Todo `Commit:` do diário traz hash e uma frase de porquê depois do travessão.
3. Cada bloco de ciclo do diário tem os dois registros: `awk '/^### Ciclo/{if (n != "" && !(c && v)) print "ciclo sem par: " n; n=$0; c=0; v=0} /^- \*\*Commit:\*\*/{c=1} /^- \*\*Resultado verificado:\*\*/{v=1} END{if (n != "" && !(c && v)) print "ciclo sem par: " n}' <diario>` sai vazio.
4. O cabeçalho da fila enumera os oito guardrails e a autorização: `grep -c 'Guardrails em vigor' <fila>` = 1 e `grep -c 'Aprovação:' <fila>` = 1.
5. Todo item da fila tem guardrail preenchido: `grep -c 'Guardrail aplicável:' <fila>` é igual a `grep -c '^### ' <fila>`.
6. A tabela de "aguardando decisão" tem uma pergunta concreta por linha.
7. A linha de base aparece no diário com número e hora, antes de cada mudança.
8. `git fetch` e então `git rev-list --count origin/main..main` e `git rev-list --count main..origin/main` retornam `0` e `0`.
9. O status "como estamos?" responde os quatro itens, cada um com número.

> Skills irmãs, em ordem de carregamento: `backlog-tecnico` — o item nasce lá, com o par Gap × Verificação e a prioridade; esta skill só acrescenta os campos de operação autônoma; `registro-de-execucao` — quando o item executado for ação irreversível, a prova segue aquele formato; `orquestracao-multiagente-com-evidencia` — quando esta sessão é um dos agentes de um fluxo maior.
