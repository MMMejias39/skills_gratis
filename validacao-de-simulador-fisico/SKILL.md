---
name: validacao-de-simulador-fisico
description: Checklist de validação de simulador físico ou termodinâmico contra gabarito e invariantes — cenário de referência congelado, tolerância declarada por grandeza, paridade entre implementações, baseline de regressão numérica e roteiro de diagnóstico para "o número bate mas a física não". Carregar ANTES de aceitar que uma mudança no modelo está correta, ou antes de atualizar qualquer número de referência do gabarito.
---

# Validação de simulador físico contra gabarito e invariantes

Revisado em: 2026-11-30

Estas regras vêm de um simulador de processos com motor termodinâmico próprio e uma cadeia de referência auditada, onde o número de referência valia como contrato. O que falhou não foi a equação — foi a prova: um balanço fechado em 0,0000% foi aceito como demonstração de conservação por duas sessões, e um valor de referência foi ajustado para o teste passar. Nos dois casos o simulador continuou errado e o relatório continuou verde.

**Escopo negativo:** esta skill trata de *verificação* — cenário, tolerância, paridade, regressão e diagnóstico. Ela não define o modelo termodinâmico, as equações de estado nem as correlações de projeto: essas vêm do documento técnico do modelo. Também não substitui revisão de engenharia do resultado.

## 1. Use quando / Não use quando

- **Use quando** for alterar termo, unidade, separador, correlação ou qualquer caminho que produza número de saída num simulador físico ou termodinâmico.
- **Use quando** alguém afirmar "o resultado bate com o gabarito" e for preciso decidir se isso é evidência ou coincidência.
- **Use quando** existirem duas implementações do mesmo equipamento e nenhum teste que as compare.
- **Não use quando** o sintoma for falha de execução, build ou ambiente: isso é "não rodou", não desvio numérico — trate pelo erro real (seção 7, último item).
- **Não use quando** a mudança for refatoração sem efeito em número de saída; o custo do baseline não se paga.

## 2. Entradas / pré-requisitos

- **O cenário de referência escrito:** pressão, temperatura, composição, vazão e condição de contorno do caso âncora. Se não existe, ele é o primeiro entregável — não o último.
- **O gabarito com a origem de cada número** (cálculo manual, ferramenta externa, literatura, medição). Número sem origem é número herdado.
- **Invariantes que valem para qualquer caso:** soma de frações, balanço global, fechamento de energia, coerência de fases.
- **Acesso à execução do código na versão que produziu o número:** commit, compilador, data.
- Se faltar a origem do gabarito, **não compense com tolerância larga** — trate o número como suspeito até ter referência independente.

## 3. Cenário de referência — congele o caso antes de medir

- **O cenário é dado de entrada, não parâmetro implícito.** Caso que depende do default do código não é referência: o default muda e o baseline muda junto, sem ninguém tocar no modelo.
- **Fixe a definição da grandeza, não só o nome.** O mesmo rótulo pode ser base mássica ou molar, dissolvido ou livre, volume padrão ou volume real. Número igual com definição diferente é outro número — foi assim que um indicador de água no óleo foi lido na base errada e passou por válido.
- **Fixe as condições de referência** (T e P da densidade padrão) junto do cenário. Vazão volumétrica sem base declarada não é comparável entre sessões.
- **Congele a unidade de cada entrada e de cada saída, e onde fica a conversão.** SI interno com saída em unidade de engenharia é correto; o teste é que precisa comparar na mesma unidade, senão o desvio medido é de conversão, não de física.
- **Registre a proveniência do binário** — commit, versão de compilador e data da execução, ao lado do número. Um número medido com binário mais antigo que as fontes não é o número do código atual, e essa foi a origem de uma sessão inteira de comparação inválida.

## 4. Tolerância declarada — antes de medir, por grandeza

- **Toda grandeza comparada tem tolerância escrita, com tipo (absoluta ou relativa) e valor.** Sem isso "bate" é opinião: uma temperatura de saída bate com desvio de 0,0001 e bate com desvio de 0,3 na mesma frase.
- **A tolerância vem da precisão da referência, não da saída atual.** Definir tolerância depois de ver o resultado não é validação, é fotografia. Se o gabarito tem uma casa decimal, a tolerância não pode ser mais fina que isso.
- **Grandeza que cruza zero não aceita tolerância relativa.** Fração de vapor, fração de água e vazão de fase ausente passam por zero; relativa estoura ou vira divisão por zero. Use absoluta nesses casos.
- **Grandeza derivada (potência, eficiência, consumo) acumula erro das entradas — declare tolerância mais larga e diga por quê.** Aplicar à potência do compressor a mesma tolerância da temperatura reprova modelo correto e aprova modelo que acerta um único ponto.
- **Separe tolerância de arredondamento de tolerância de modelo.** A primeira é de exibição (~1e-6 relativo); a segunda é de engenharia. Confundir as duas faz o teste cobrar do modelo uma precisão que a referência não possui.

## 5. Paridade entre implementações

- **Duas implementações da mesma grandeza exigem teste que as compare no mesmo estado de entrada.** Caminhos paralelos sem teste de equivalência divergem em silêncio: a única coberta pela suíte continua verde e a que roda em produção continua errada.
- **Declare a formulação de cada lado antes de comparar.** Se uma usa corte de solubilidade e a outra resolve o equilíbrio completo, paridade exata é impossível por desenho — compare só o domínio onde ambas valem e registre a divergência esperada.
- **Paridade não prova correção: prova consistência.** Duas implementações copiadas da mesma fórmula concordam e erram juntas. Paridade impede divergência; não valida a física.
- **Não apague a implementação "que não é usada" sem saber quem a usa nos testes.** Módulo fora do caminho de produção pode ser exatamente o que a suíte cobre — remover o não usado pode remover a única prova existente.

## 6. Regressão numérica — o baseline é o contrato

- **Baseline registrado no repositório**, com data, commit, compilador e valores em precisão cheia. Número redescoberto a cada sessão é número perdido.
- **Compare todas as grandezas do relatório, não só a manchete.** Um caso pode preservar a vazão de óleo e mudar a carga do compressor; validar pela manchete aprova a regressão.
- **Compare antes de formatar.** Vírgula decimal contra ponto decimal, e casas fixas, produzem discrepância que não existe — e, no sentido oposto, escondem deriva abaixo da última casa exibida.
- **Varra a variável independente, não só o ponto âncora.** Casamento no ponto com inclinação ou ótimo errado é o defeito mais comum: rode a varredura na faixa declarada, com passo registrado, e confira a forma da curva — monotonias e posição do extremo.
- **Mudança de compilador, biblioteca ou plataforma que move só os últimos dígitos não é regressão física**, é ordem de soma. Regenere o baseline declarando o motivo em vez de caçar física na aritmética.
- **Número de referência só muda com justificativa física registrada.** Alterar o gabarito porque o código mudou inverte a relação: o teste passa a documentar o defeito.

## 7. Quando o número bate e a física não bate

O gabarito é testemunha, não prova. Percorra na ordem — cada item já explicou um "acerto" falso:

1. **Unidade e base da grandeza.** Confirme que o valor comparado é a mesma quantidade física, na mesma base e na mesma condição de referência (seção 3).
2. **Balanço que fecha por construção.** Fechamento de 0,0000% costuma ser resíduo das mesmas equações que deveriam fechá-lo: prova consistência interna, não conservação. Cruze com um caminho de cálculo independente.
3. **Limite declarado lido como defeito.** Corte de solubilidade, solução ideal, fase suprimida: se o caso está fora do domínio de validade, o desvio é esperado e o defeito é do cenário. Limitação declarada não é bug; limitação não declarada é.
4. **Insensibilidade ao estímulo.** Perturbe a entrada em 10% e veja a saída responder na direção e na ordem de grandeza certas. Resposta travada indica valor preso em constante, corte ou caminho morto — não modelo bom.
5. **Caso âncora sem vizinhança.** Faça a varredura (seção 6) e recalcule um ponto por outro método. Bater em trinta pontos de uma curva errada é possível; bater na derivada, não.
6. **A referência é que está errada.** Se o cálculo independente, o limite termodinâmico e a sensibilidade apontam para outro valor, o suspeito passa a ser o gabarito. Discuta a referência antes de mexer no modelo, e registre a decisão.
7. **Falha de ambiente disfarçada de número.** Compilação que não sobe, shim quebrado, sistema de arquivos somente leitura, primeira compilação sem rede: tudo isso produz "não rodou", não "deu outro número". Diagnostique pelo erro real, não pela explicação herdada em documentação — a explicação herdada já culpou a toolchain por uma falha de ambiente.

## 8. Template — ficha de validação

```markdown
## Validação de <grandeza> — <modelo/equipamento> v<versão>
- Cenário: <caso> · entrada P=<...> T=<...> composição=<...> vazão=<...>
- Condições de referência: <T_ref, P_ref> · unidade interna <...> · unidade de saída <...>
- Proveniência: commit <hash> · compilador/ferramenta <versão> · executado em <AAAA-MM-DD>
- Origem do gabarito: <cálculo manual | ferramenta externa | literatura | medição> — <onde>

| Grandeza | Unidade | Referência | Calculado | Tolerância (abs/rel) | Veredito |
|---|---|---|---|---|---|
| <...> | <...> | <...> | <...> | <...> | OK / difere <...> |

- Invariantes: <soma de frações = 1 ± <...>> · <balanço molar < <...>> · <balanço de energia < <...>>
- Paridade: <impl A> × <impl B> no mesmo estado — <dentro da tolerância | divergência esperada <...>%: <motivo>>
- Varredura: <variável> de <...> a <...>, passo <...> — <N> pontos · extremo em <...> · monotonia <...>
- Física além do número: <cálculo independente do ponto P> · <sensibilidade +10% na entrada> · <limite respeitado>
- Limitações que o caso toca: <...>
- Número de referência alterado? <não | sim — justificativa física: ...>
```

## 9. Anti-padrões — o que já custou tempo

1. **Ajustar o gabarito para o teste passar.** O valor deixa de representar a física e passa a representar o código; o erro vira contrato e ninguém mais o encontra.
2. **Definir a tolerância depois de ver a saída.** Não é validação, é fotografia do estado atual — inclusive dos erros atuais.
3. **Teste que compara duas cópias do mesmo dado.** Constante no código espelhada num arquivo de dados, com igualdade exata, aprova a si mesma; pior, editar a cópia que não está no caminho de produção não muda número nenhum e consome a sessão.
4. **Validar com binário anterior às fontes.** O número medido não é do código que você acabou de alterar, e a comparação inteira é inválida.
5. **Aceitar balanço 0,0000% como prova de conservação.** Resíduo por construção fecha sempre; duas sessões podem ser gastas procurando o erro que o número escondia.
6. **Validar só o ponto âncora.** Casamento no ponto com derivada, monotonia ou ótimo errados passa — e o simulador falha na faixa operacional.
7. **Comparar valores formatados.** Vírgula contra ponto cria discrepância inexistente; casas fixas escondem deriva real.
8. **Confiar na contagem de testes ou no baseline escritos na documentação.** A doc deriva: um README declarava 7 testes onde o código tinha 30, e um guia culpava a toolchain por uma falha de ambiente. Conte e meça no código.
9. **Deixar implementação paralela sem teste de equivalência.** Só a coberta pelos testes evolui; a outra apodrece sem sinal.

## 10. Antes de declarar pronto

1. A ficha de validação tem uma linha por grandeza, todas com tolerância e veredito — nenhuma coluna vazia.
2. `<comando de teste> invariantes` verde: soma de frações, balanço global e fechamento de energia dentro dos limiares declarados.
3. `git rev-parse --short HEAD` e a versão do compilador no cabeçalho da ficha coincidem com os do binário que gerou os números.
4. O teste de paridade está na suíte e **falha** quando você injeta, numa das implementações, um desvio **maior que a tolerância declarada** para aquela grandeza, no tipo dela (absoluta ou relativa, seção 4) — a mesma injeção **abaixo** da tolerância deve passar. Sem esse par, o teste pode estar só verde por construção.
5. A varredura rodou na faixa declarada, com passo registrado, e todos os pontos da curva foram conferidos — não só os extremos.
6. Um ponto do cenário foi recalculado por caminho independente e o valor está na ficha.
7. `git log -p -- <arquivo do gabarito>` mostra justificativa física em toda alteração de número de referência, ou não mostra alteração nenhuma.
8. O caso declarado está dentro do domínio de validade: nenhuma limitação conhecida do modelo é violada por ele.

> Skill irmã: `backlog-tecnico` — divergência que não se resolve na sessão vira item com par Gap/Verificação, não observação solta no relatório.
