---
name: exercicios-resolvidos
description: Bloco de exercício resolvido (enunciado, dados, unidade pedida, resolução, resposta) com o fechamento pergunta↔resposta e o checklist de conferência — exercício resolvido, exemplo numérico e estudo de caso em documento técnico. Carregar ANTES de escrever ou revisar um exercício resolvido, ou antes de entregar um capítulo com exercícios para revisão.
---

# Exercícios resolvidos: fechamento pergunta↔resposta

Revisado em: 2026-12-01

Regras extraídas de exercícios que passaram por revisão de prosa e chegaram ao
leitor com ferramenta que estreia na resolução, resposta diferente do pedido ou
conclusão que os números não sustentam. **Escopo negativo:** esta skill cobre o
exercício e a prosa didática que o acompanha; prosa, equação e figura do capítulo
estão em `redacao-tecnica` (carregue antes, se o exercício cita equação);
compilação e render, em `qa-compilacao-latex`.

## 1. Use quando / Não use quando

- **Use quando** escrever ou revisar exercício resolvido, exemplo numérico ou
  estudo de caso que entra num capítulo técnico.
- **Use quando** um exercício já publicado for apontado como confuso, e for
  preciso decidir se o defeito é do enunciado, da resolução ou da conclusão.
- **Não use** para prosa corrente, equação ou figura que não faz parte de um
  exercício — isso é `redacao-tecnica`.
- **Não use** para conferir se o PDF saiu legível — isso é `qa-compilacao-latex`.

## 2. Entradas / pré-requisitos

- O capítulo onde o exercício entra: é dele que vêm as ferramentas permitidas
  (equações citáveis, símbolos já definidos, produto pedido).
- A regra de numeração de equação vigente (`\numberwithin` e prefixo de label),
  para citar por `\eqref{}` sem escrever número à mão.
- O gabarito ou o valor esperado, quando existir — sem ele, "resposta exata" é
  o que você calculou, e não há com o que comparar.
- Se o capítulo ainda não tem a ferramenta que a resolução precisa, **pare**:
  ou o enunciado entrega o dado, ou a seção ensina a ferramenta antes.

## 3. Fechamento pergunta↔resposta — nada estreia na resolução

- **Toda ferramenta da resolução está no enunciado (dado, equação citada,
  produto pedido) ou foi ensinada no capítulo.** Ferramenta que aparece só na
  resolução é o sintoma de exercício que o leitor não conseguiria resolver.
- **Verificação objetiva:** para cada símbolo e cada `\eqref{}` da resolução,
  procure onde foi definido **antes** daquele ponto do documento. Se a primeira
  ocorrência é dentro da resolução, falta lastro.
- **A equação citada é a do capítulo, referenciada por `\eqref{}`** — reescrever
  a equação dentro do exercício cria duas versões que divergem na primeira
  correção.

## 4. Responda o que foi perguntado

- **Pedido um número, entregue aquele número, na unidade pedida.** Trocar a
  grandeza pedida pela que dá conta mais fácil é o defeito que passa despercebido,
  porque o texto continua coerente.
- **Aproximação entra como comentário depois da resposta exata**, nunca no lugar
  dela: o valor arredondado no lugar do exato impede quem confere de reproduzir.
- **Se o enunciado pede duas coisas, a resposta tem duas partes nomeadas** —
  resposta parcial apresentada como completa é erro de leitura, não de conta.

## 5. Enunciado sem redundância nem ambiguidade

- **Cada grandeza aparece uma vez, com o tipo certo** (escalar × vetor, valor ×
  variação) — repetir o mesmo dado com nomes diferentes faz o leitor procurar
  dois dados onde há um.
- **Todo termo técnico do enunciado é definido ali ou no capítulo**, na primeira
  ocorrência; termo que só o autor conhece transforma o exercício em adivinhação.
- **Unidade declarada no enunciado e repetida na resposta** — unidade que aparece
  só no meio da conta é a origem de resposta certa com grandeza errada.

## 6. Contas refeitas e conclusão que os números sustentam

- **Toda conta é refeita à mão, inclusive as dos comentários interpretativos.**
  Comentário não conferido é onde o número errado sobrevive, porque ninguém o
  trata como resultado.
- **A conclusão decorre do calculado:** nada de comparar grandezas incompatíveis
  nem concluir mais do que os números mostram.
- **A resolução não contradiz a prosa do capítulo** nem atribui o efeito à causa
  errada — contradição interna é o defeito mais caro, porque o leitor não sabe
  qual das duas versões vale.

## 7. Template — bloco de exercício

```latex
\textbf{Exercício <n> — <título curto>.}
Dados <a> = <valor> <unidade>, <b> = <valor> <unidade> e a
Eq.~\eqref{eq:<cap>-<n>}, determine <pedido>, em <unidade>.
\emph{Resolução.} <conta, com a equação citada uma única vez>; portanto
<resposta> = <valor exato> <unidade>.
% Só depois da resposta exata, se o documento usa aproximação:
% Aproximadamente <valor arredondado> <unidade>.
\emph{Conclusão.} <o que o número mostra — sem extrapolar>.
```

## 8. Anti-padrões — o que já custou tempo

1. **Ferramenta que estreia na resolução.** O exercício fica insolúvel com o que
   o capítulo entrega, e o leitor conclui que não entendeu o assunto.
2. **Trocar a grandeza pedida pela conveniente.** A resposta fica numericamente
   correta e não responde à pergunta; nenhuma revisão de conta pega isso.
3. **Aproximação no lugar da resposta exata.** Quem confere não reproduz o
   número e passa a desconfiar do resto do capítulo.
4. **Comentário interpretativo não conferido.** O erro mora no comentário, onde
   ninguém procura, e é citado depois como se fosse resultado.
5. **Conclusão maior que os números.** Comparação de grandezas incompatíveis
   rende afirmação forte sem sustentação — o defeito que sobrevive a revisor.
6. **Contradizer a prosa do capítulo.** Duas versões do mesmo efeito na mesma
   obra obrigam o leitor a escolher em qual acreditar.

## 9. Antes de declarar pronto

1. `grep -o '\\eqref{[^}]*}' <arquivo-do-capítulo> | sort -u` lista as equações citadas; cada uma tem `\label{eq:...}` em linha anterior — confira com `grep -n`.
2. Cada símbolo da resolução aparece antes do exercício: `grep -n '<símbolo>' <arquivo>` devolve primeira ocorrência com número de linha menor que a do enunciado.
3. A resposta traz a unidade que o enunciado pediu: confira o par pedido/resposta lado a lado.
4. Toda conta refeita: o valor exato bate com o gabarito; se não houver gabarito, recalcule do zero em vez de reler.
5. Nenhuma linha de resolução abre com aproximação: `grep -n '^\\s*\\approx' <arquivo>` sai vazio.
6. O enunciado define cada grandeza uma vez: `grep -c '<símbolo>' <bloco-do-enunciado>` devolve o número de usos previsto no template.
7. A conclusão cita apenas grandezas calculadas no exercício: nenhuma grandeza nova na última frase.
8. Houve equação nova no exercício? O checklist de `redacao-tecnica` roda também.

## 10. Exemplo aplicado

Exemplo ilustrativo — números escolhidos para mostrar o formato, não dados de
nenhum documento:

```latex
\textbf{Exercício 4 — velocidade média num trecho reto.}
Dados $d = 120$\,m e $t = 15$\,s, determine a velocidade média $v$, em m/s.
\emph{Resolução.} Com a Eq.~\eqref{eq:c2-7}, $v = d/t$; portanto
$v = 120/15 = 8$\,m/s.
\emph{Conclusão.} O móvel percorre 8 m a cada segundo, em média.
```

O que este bloco demonstra: o dado vem no enunciado (nenhuma ferramenta estreia
na resolução), a resposta traz a unidade pedida (m/s), e a conclusão não vai
além do que 8 m/s mostra — não afirma nada sobre aceleração ou trajetória.
