---
name: medicao-gpu-com-evidencia
description: Checklist de medição de desempenho e energia em GPU com evidência — confirmar o adaptador que abriu de fato, prender o clock, medir joules como integral de potência e separar efeito de ruído com baseline, repetição e testes negativos. Carregar ANTES de publicar qualquer número de desempenho ou de energia de GPU, ou antes de comparar duas configurações no mesmo benchmark.
---

# Medição de GPU com evidência

Revisado em: 2026-11-30

Estas regras vêm de sessões de medição de desempenho e energia em kernels de GPU, nas quais números já publicados foram rastreados até a causa real: adaptador diferente do pretendido, clock dinâmico, janela de energia curta demais ou overhead do host. **Certificar que o código roda na GPU certa, com o estado certo, é parte da medição** — não é configuração de ambiente. O registro de por que cada regra existe está nas tabelas de resultados do projeto de origem; aqui ela aparece em forma acionável.

**Escopo negativo:** esta skill cobre *o protocolo de medição e a evidência que ele deixa*. Ela não ensina a otimizar kernel, não define a API da GPU e não escolhe a carga — assume que a variante e a base já estão implementadas.

## 1. Use quando / Não use quando

- **Use quando** for publicar número de tempo, potência, energia ou eficiência de um workload de GPU.
- **Use quando** um resultado novo for bom demais, não reproduzir, ou divergir de uma medição anterior.
- **Não use** para medir CPU pura, I/O ou latência de rede — nesses casos o instrumento é outro e o par potência × tempo não se aplica.
- **Não use** para justificar a escolha de algoritmo antes de existir medição: esta skill mede, não decide.

## 2. Entradas / pré-requisitos

- GPU exposta e driver funcional, com a API de computação listando o dispositivo.
- Uma ferramenta que **enumere adaptadores** (nome, tipo, `vendor:device`) e imprima qual foi escolhido.
- Sensor de energia: contador acumulado (joules) ou potência instantânea com refresh conhecido; elevação de privilégio se o contador exigir.
- Binário **reconstruído do commit sob teste**, com hash e data de build.
- Baseline ocioso da máquina, medido na mesma sessão e no mesmo estado térmico.
- Se faltar sensor de energia: o registro diz "não medido". Não estime joule por TDP — TDP é envelope térmico, e o número estimado sai plausível e falso.

## 3. Identificar o adaptador que abriu de fato

- **Enumere e registre o dispositivo, não o nome comercial.** Módulo de driver carregado não significa dispositivo exposto: é combinação comum o módulo estar ativo, o nó de dispositivo ausente e a API cair silenciosamente no adaptador integrado ou num rasterizador por software. O número então é de outra GPU — já foi publicado resultado ~6× mais lento atribuído ao código errado.
- **Confirme `vendor:device` e o tipo (discreta, integrada, software), não o rótulo.** Rótulo vem do driver, muda com a versão e não distingue o dispositivo pretendido de um substituto.
- **Exija que a aplicação imprima o adaptador escolhido.** Fallback dentro de framework — biblioteca de runtime ausente, variável de ambiente não exportada — mantém código de saída 0 e produz medição crível na CPU.
- **Se a enumeração não lista o dispositivo pretendido, pare.** Meça depois de resolver a exposição; "na melhor disponível" não é a medição pedida.

## 4. Fixar o estado do dispositivo

- **Prenda o clock antes de comparar.** Boost dinâmico faz a mesma variante render números diferentes; sem clock preso, a comparação entre A e B mede o governor térmico, não o código.
- **Construa a ferramenta antes de elevar privilégio.** A elevação serve só para o comando de fixação; binário gerado com privilégio muda dono e permissões e contamina o próximo passo da medição.
- **A fixação pode não ser suportada.** Limite de potência recusado em notebook é comum; nesse caso declare o clock como **não controlado** e trate a dispersão como parte do resultado.
- **Sinal que mata o processo pode deixar a trava.** A sessão seguinte mede com clock preso sem saber e compara contra um número de clock livre. Registre o comando de soltura e leia o estado antes de cada bloco.
- **Ordem fixa e resfriamento.** Medir GPU depois de outra carga quente infla o **tempo** até 3×; com o clock derrubado o joule não acompanha o tempo, então a grandeza que se move é tempo — fixe a ordem (base, variante, base), o intervalo e a temperatura no início de cada repetição.
- **Cabeçalho guarda o estado:** versão do driver, limite de potência, clock observado, temperatura e horário.

## 5. Energia — janela, integração e custo marginal

- **Energia é integral de potência no tempo, não potência instantânea.** `J = Σ P·Δt` sobre a janela; reportar watt como se fosse joule é erro de unidade que sobrevive à revisão porque os dois números têm a mesma ordem de grandeza.
- **A janela precisa ser várias vezes o refresh do sensor.** Sensor de ~100 ms com janela curta amostra o pico ou o vale; use janela de segundos e **descarte amostras de energia zero** — zero significa "sensor não amostrou", não "consumo nulo".
- **Subtraia a base ociosa medida no mesmo estado.** Se a base for instável, use a energia **total** e declare que é total; base inventada é pior que ausência de base.
- **A potência é da placa inteira** — memória, ventoinhas, regulação — e não do kernel. Compare variantes na mesma placa; joule absoluto não se compara entre máquinas.
- **Custo marginal para processo externo.** A energia total inclui a partida do runtime. Meça com dois tamanhos de carga e tome a diferença; o intercepto é overhead, não trabalho.
- **Tempo e energia divergem.** Uma variante pode ficar mais rápida gastando menos, outra mais rápida gastando mais (já houve +11% de tempo com +34% de energia na mesma mudança). Reporte os dois na mesma tabela; declarar "mais rápido" quando o critério era joule troca o objetivo no meio do caminho.

## 6. Ruído, baseline e repetição

- **Meça a base na mesma sessão.** Número de outra sessão ou de outra máquina não é baseline; é referência histórica e precisa ser rotulado como tal.
- **Repita N ≥ 5 e reporte mediana com dispersão** (desvio, IQR ou min–max). Efeito menor que a dispersão não existe e não recebe crédito.
- **Teste A/A é obrigatório.** Rode a mesma configuração duas vezes: a diferença apurada é o piso de ruído. Se o "ganho" for da ordem do A/A, não há ganho.
- **Efeito abaixo de ~20% não sai de cronômetro de parede.** Para esse tamanho, use timestamp na própria GPU ou aumente a carga até o efeito crescer.
- **Overhead do host distorce eficiência.** Framework pode passar ~30% do tempo com a GPU ociosa; energia por operação (J/operação) alta então significa "faz pouco" — a convenção é sempre **menor é melhor**, a mesma do template. Meça o overhead e subtraia, ou amortize com carga maior.

## 7. Testes negativos e validade

- **Controle positivo:** uma configuração sabidamente pior (execução em CPU, clock rebaixado) precisa aparecer como pior. Se não aparecer, o arranjo não detecta efeito e nenhum resultado dele vale.
- **Registre a expectativa antes de abrir o cronômetro.** A predição sai do modelo de custo — escalonamento ideal do tamanho da carga, extrapolação dos dois tamanhos medidos na §5 ou limite conhecido do recurso — e fica datada na ficha; expectativa escrita depois do número não é predição, é ajuste.
- **Valide a saída antes de cronometrar.** Caminho não suportado pela API pode devolver zeros e render "speedup" recorde — já foi a origem de resultado perfeito e incorreto. Compare o resultado com uma referência numérica e declare a tolerância.
- **Velocidade impossível é bug de correção**, não descoberta: trate como falha até provar o contrário.
- **Um teste que não deveria diferir e diferiu** aponta para estado do dispositivo, cache ou ordem de execução — investigue antes de reportar o outro resultado.

## 8. Template — ficha de medição

```markdown
## Medição — <variante> × <base>

- **Commit:** <hash> · binário reconstruído: <sim|não> · sha256: <hash> · build em <data/hora>
- **Adaptador:** <nome> · <vendor:device> · <discreta|integrada|software> · API: <...>
- **Driver:** <versão> · **Clock:** <fixo em X MHz | dinâmico> · **Limite:** <W>
- **Sensor:** <contador | potência, refresh X ms> · base ociosa <W> em <data/hora>
- **Carga:** <forma e tamanho> · **Repetições:** <N> · **Ordem:** base, variante, base
- **Temperatura:** <°C no início de cada repetição>

| Métrica | Base (mediana) | Variante (mediana) | Δ % | Dispersão | Veredito |
|---|---|---|---|---|---|
| Tempo (ms) | | | | | |
| Energia (J) | | | | | |
| Eficiência (J/operação) | | | | | |

- **A/A:** <Δ entre duas execuções idênticas> → piso de ruído.
- **Controle positivo:** <config pior conhecida> mediu <valor>.
- **Previsto × medido:** <expectativa registrada em data/hora> → <medido>; desvio explicado por <...>.
- **Derrotas na mesma tabela:** <variante que perdeu em joule>.
- **Não verificado:** <o que ficou fora>.
```

## 9. Anti-padrões — o que já custou tempo

1. **Reportar o número sem confirmar o adaptador.** O dispositivo cai no integrado ou no rasterizador de software e o resultado vira ficção ~6× mais lenta, atribuída ao código errado.
2. **Comparar A e B com clock dinâmico.** A diferença é térmica; o ganho desaparece na sessão seguinte e ninguém sabe por quê.
3. **Cronometrar antes de validar a saída.** Caminho não suportado devolve zeros, rende speedup recorde e o resultado incorreto já foi publicado.
4. **Integrar potência numa janela menor que o refresh do sensor.** Amostra o pico e infla o joule, ou pega zero e joga a medição fora.
5. **Medir uma vez e chamar de resultado.** Sem repetição não há como separar efeito de ruído; ruído recebe crédito.
6. **Publicar só o vencedor.** Derrota e resultado negativo ficam fora; a equipe seguinte repete o caminho que já falhou.
7. **Medir fora de ordem, GPU depois de CPU.** O estado térmico herdado infla o tempo até 3× — e, com o clock derrubado, joule não acompanha tempo.
8. **Estimar joule pelo TDP.** Número plausível, falso, e impossível de auditar depois.

## 10. Antes de declarar pronto

1. `lspci -nn | grep -Ei 'vga|3d|display'` e a enumeração da ferramenta mostram o adaptador pretendido, com `vendor:device` no cabeçalho.
2. `sha256sum <binário>` e data do build conferem com o commit sob teste; binário mais antigo que o código não entra.
3. Clock igual entre base e variante — `nvidia-smi -q -d CLOCK,POWER,TEMPERATURE` ou equivalente do backend — e nenhuma trava herdada de sessão anterior.
4. Janela de energia ≥ 5× o refresh do sensor e nenhuma amostra zero no cálculo.
5. Teste A/A registrado, com Δ menor que o efeito declarado.
6. Controle positivo mediu pior; sem isso, o arranjo é inválido.
7. Expectativa datada, registrada antes da medição, comparada com o medido e desvio explicado.
8. Tabela com base, variante, Δ%, dispersão, joule e derrotas; nenhum número de outra sessão usado como base.
9. Saída validada contra referência numérica, com tolerância declarada, antes do tempo.
10. O que não foi medido está escrito como "não medido"; nenhum joule estimado por TDP.

> Skill irmã: `readme-de-ferramenta` — quando esses números vão para o README de uma ferramenta, a estrutura de publicação e a seção de **limitações explícitas** estão lá; a unidade e as ressalvas de cada número continuam sendo regra desta skill. Para transformar um resultado negativo em item de trabalho, use `backlog-tecnico`.
