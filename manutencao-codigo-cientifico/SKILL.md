---
name: manutencao-codigo-cientifico
description: Método e checklist de manutenção de código científico reproduzível — ambiente travado, dados e binário rastreáveis por hash, testes numéricos com tolerância declarada, resultados negativos registrados e fronteira explícita entre pesquisa e produção. Carregar ANTES de retomar um projeto científico parado há meses, ou antes de promover um protótipo de pesquisa a código de produção.
---

# Manutenção de código científico reproduzível

Revisado em: 2026-11-30

Estas regras vêm de manter por muitos meses código que produz número — motor de simulação, kernel numérico, planilha de cálculo que virou aplicação — passando por mãos diferentes. O que quebrou nunca foi a equação: um ambiente remontado de memória deu outro resultado e ninguém sabia se o modelo tinha mudado; um arquivo de dados editado fora do controle de versão moveu a saída sem uma linha de código alterada; uma figura publicada saiu de um binário mais antigo que as fontes; um caminho já medido e derrotado foi tentado de novo porque a derrota não estava escrita em lugar nenhum; e um protótipo foi promovido a produção só porque morava na mesma pasta do caminho estável — que herdou a dependência experimental dele.

**Escopo negativo:** esta skill cobre a *higiene do repositório que produz o número* — ambiente, dados, tolerância, registro negativo e fronteira pesquisa/produção. Ela não valida a física contra um cenário de referência (isso é `validacao-de-simulador-fisico`), não define protocolo de medição de desempenho (é `medicao-gpu-com-evidencia`) e não prioriza trabalho (é `backlog-tecnico`).

## 1. Use quando / Não use quando

- **Use quando** retomar um projeto científico parado há semanas ou meses e precisar decidir se o número de hoje é comparável ao de antes.
- **Use quando** o repositório misturar protótipo, código estável e resultado no mesmo lugar, sem dizer o que é o quê.
- **Use quando** alguém pedir para "rodar de novo" um resultado e não houver registro de como ele foi produzido.
- **Não use** quando a pergunta for "a física está certa" — carregue `validacao-de-simulador-fisico`; aqui o teste numérico protege contra regressão, não contra equação errada.
- **Não use** para publicar número de tempo, potência ou energia — o protocolo é `medicao-gpu-com-evidencia`.

## 2. Entradas / pré-requisitos

- **Histórico de commits usável** e uma decisão escrita sobre o que é fonte e o que é artefato derivado.
- **Um arquivo de lock por ecossistema** (linguagem, gerenciador de pacotes, toolchain) — ou a decisão registrada de não travar, com o motivo e a consequência sobre o número.
- **O caso de referência numérico**, com a origem de cada valor: cálculo manual, ferramenta externa, literatura ou medição.
- **Um lugar declarado para resultados negativos** — arquivo do repositório, não conversa nem memória de quem estava na sessão.
- Se faltar o lock, **gere-o e commite antes de qualquer outra mudança**: sem ele o próximo número não é comparável ao anterior.

## 3. Ambiente travado — o número é do ambiente, não do código

- **Commite o lockfile e trate-o como fonte.** Ambiente que instala "a última versão" move o resultado entre sessões sem uma linha alterada; a diferença aparece como se fosse física e consome a sessão inteira.
- **O ambiente se reconstrói por comando, não por memória.** Ambiente que só existe na máquina de origem não é ambiente, é estado daquela máquina. Mantenha um comando único de bootstrap, testado em diretório limpo.
- **Trave a toolchain, não só as bibliotecas.** Compilador ou runtime diferente desloca os últimos dígitos por ordem de soma e arredondamento; sem isso, uma deriva de sexta casa decimal vira caça a um erro de modelo que não existe.
- **Registre o binário que produziu o número, não só o código.** Executável deixado de um build anterior parece novo e responde pelo commit errado: uma figura publicada assim atribuía o resultado a código que o binário não continha. Se não for recompilar, escreva que não recompilou.
- **Instalação não pode ser implícita no comando de execução.** Script que instala e roda no mesmo passo esconde a diferença entre "código quebrado" e "ambiente incompleto" — e a falha de rede na primeira compilação já foi registrada como defeito do projeto.
- **Rode em diretório limpo antes de confiar no resultado.** "Funciona aqui" descreve o seu cache, não o repositório.
- **Declare o que é necessário além do lock:** serviço, porta, GPU, variável de ambiente. Pré-requisito implícito é a causa mais comum de "não reproduz".

## 4. Dados versionados — o que o código lê é fonte, não anexo

- **Todo arquivo que o código lê entra no controle de versão.** Dado que só existe no disco do autor torna o código irreproduzível e o resultado irrecuperável; "está no backup" não é versionamento.
- **Identifique a versão do dado por hash, não por nome.** `resultado_final.csv` e `resultado_final_v2.csv` ficam ambíguos na semana seguinte. O hash no registro de execução é o que amarra o número ao dado.
- **Dado espelhado: edite o lado que o código lê — e escreva qual é o lado mestre.** Constante no código com cópia em arquivo de dados, comparadas por igualdade exata, significa que editar a cópia fora do caminho de produção não muda nenhum número: já se gastou uma sessão inteira mexendo num arquivo sem efeito.
- **Saída e artefato derivado não entram; o script que os gera entra.** Gerado versionado conflita a cada sessão, esconde o diff do gerador e faz o artefato passar por fonte — pior, editá-lo à mão é apagado pela próxima regeneração.
- **Dado grande ou restrito entra por ponteiro:** hash, origem e como obter. Se não se consegue reobter, não é dado do projeto — é dependência do disco de outra pessoa.
- **Segredo nunca entra, desde o primeiro commit.** Chave que chega ao histórico fica no histórico, mesmo depois de removida.

## 5. Testes numéricos com tolerância declarada

- **Nenhum teste numérico existe sem tolerância escrita, com tipo (absoluta ou relativa) e valor.** Sem isso "bate" é opinião — o mesmo resultado "bate" com desvio 1e-4 e com desvio 0,3 na mesma frase. O critério para escolher o valor está em `validacao-de-simulador-fisico`; aqui a regra é que a tolerância precede a comparação.
- **Invariante primeiro, valor depois.** Soma que não fecha ou balanço que não conserva invalida o caso; comparar valor num cenário inválido mede lixo com precisão.
- **Prove que o teste falha antes de confiar nele.** Injete um desvio conhecido (1e-2) numa grandeza comparada e veja o teste ficar vermelho; verde nunca visto vermelho pode estar comparando duas cópias do mesmo dado.
- **Valor de referência só muda com justificativa física no commit.** Ajustar o número porque o código mudou inverte a relação: o teste passa a documentar o defeito, e a regressão fica invisível para sempre.
- **Teste rápido e determinístico fica na suíte; varredura longa fica em script separado.** Suíte de minutos ensina o time a ignorar vermelho, e aí nenhum vermelho significa nada.
- **Registre o baseline no repositório, com data, commit e precisão cheia.** Número redescoberto a cada sessão é número perdido.

## 6. Resultados negativos registrados

- **Derrota é resultado e vai para o arquivo.** Caminho medido e derrotado que só existe na conversa é repetido pela pessoa seguinte, que gasta a mesma sessão para chegar à mesma conclusão.
- **Cada entrada responde cinco coisas:** o que foi tentado, em que condições, qual valor saiu, contra o que perdeu e por quê.
- **Código rejeitado fica em pasta de experimentos, com o motivo escrito.** Apagar a variante perde a evidência de que o caminho foi tentado; mantê-la no caminho estável contamina o estável. A pasta é o que separa as duas coisas.
- **Número não medido não vira ganho, e ruído não recebe crédito.** Efeito menor que a dispersão entra como "indistinguível", nunca como melhoria.
- **Derrota parcial também: o que ganhou em um eixo e perdeu em outro entra na mesma linha.** "Mais rápido e mais caro" é resultado; escolher o eixo depois de ver o número é trocar o objetivo no meio.

## 7. Pesquisa × produção — a fronteira tem nome

- **A fronteira é estrutural: pasta, pacote, crate ou módulo — não um acordo verbal.** Protótipo na mesma pasta do estável acaba importado, e o estável passa a depender dele; a partir daí remover o experimento quebra a produção, e o experimento fica para sempre.
- **Código experimental pode usar atalho; código estável não.** Atalho, caminho não seguro ou dependência exótica ficam do lado experimental, e a adoção é uma decisão registrada — não um efeito colateral de morar na mesma árvore.
- **Dependência experimental não vaza para o caminho estável.** Ferramenta de comparação com lock próprio, fora do workspace, mantém o build estável reproduzível; quando ela entra, a dependência transitiva dela passa a ser sua.
- **Promoção é um commit declarado, com os testes do destino rodando.** Copiar e colar do experimento pula as verificações que protegiam o experimento, e o código chega à produção sem a prova que o tornava confiável.
- **Documentação não é fonte do estado do ambiente.** Guia que descreve outro ambiente, outra contagem de testes ou outra causa de falha é pior que ausência de guia porque encerra a investigação cedo; corrija o texto na mesma mudança em que descobriu a divergência.

## 8. Template — ficha de reprodução

```markdown
## Ficha de reprodução — <projeto> — <AAAA-MM-DD>

- **Commit:** <hash> · árvore: <limpa | suja — o quê>
- **Ambiente:** <linguagem> <versão travada> · lock: <arquivo> · bootstrap: `<comando único>`
- **Toolchain:** <compilador/runtime + versão> · pinado: <sim | não — declarado por quê>
- **Pré-requisitos externos:** <serviço, porta, dispositivo, variável de ambiente>
- **Dados de entrada:** <arquivo> · sha256 `<hash>` · origem: <...> · lado mestre: <...>
- **Caso de referência:** <nome> · origem do valor: <cálculo manual | ferramenta | literatura | medição>
- **Comando do resultado:** `<comando>` · duração <...> · rede: <só na instalação | necessária na execução>
- **Teste numérico:** <teste> · grandezas e tolerâncias: <grandeza> <abs|rel> <valor>
- **Mutação provada:** desvio de 1e-2 em <grandeza> → teste vermelho: <sim | não>
- **Resultados negativos:** <arquivo> · entradas novas nesta sessão: <N>
- **Fronteira pesquisa/produção:** <pasta estável> × <pasta experimental> · promoções: <nenhuma | descrever>
- **Não verificado:** <o que ficou fora>
```

## 9. Anti-padrões — o que já custou tempo

1. **Remontar o ambiente de memória e chamar de reprodução.** O número muda, a causa é invisível, e a sessão vai embora procurando física na aritmética.
2. **Deixar o lock fora do controle de versão.** O gerenciador "resolve" sozinho, a versão transitiva muda e o resultado antigo deixa de reproduzir sem nenhuma alteração rastreável.
3. **Editar o arquivo de dados que não está no caminho de produção.** Nenhum número se move, a sessão inteira se perde e o defeito continua exatamente onde estava.
4. **Tolerância escolhida depois de ver a saída, ou igualdade exata para evitar a decisão.** A primeira fotografa o erro atual; a segunda reprova toda mudança de arredondamento e obriga a regerar o gabarito.
5. **Ajustar o valor de referência quando o teste fica vermelho.** O teste passa a documentar o defeito, e a regressão seguinte atravessa sem aviso.
6. **Guardar resultado negativo na conversa.** A equipe seguinte repete o caminho derrotado com o mesmo custo e a mesma conclusão.
7. **Protótipo e produção no mesmo diretório.** O estável importa o experimental, e o experimental nunca mais pode ser removido.
8. **Versionar o artefato gerado e editá-lo à mão.** A próxima regeneração apaga a correção, e ninguém descobre antes da entrega.
9. **Confiar no que a documentação diz do ambiente.** Guia defasado já culpou a toolchain por falha de ambiente e declarou uma contagem de testes que o código não tinha; a investigação termina cedo e no lugar errado.

## 10. Antes de declarar pronto

1. `git status --porcelain` — vazio, ou cada alteração explicada na ficha.
2. `sha256sum <dados de entrada>` registrado na ficha e igual ao da execução que produziu o número.
3. Bootstrap em diretório limpo: `<comando de instalação>` sai com 0 a partir do lock, e `<comando de teste>` roda sem rede depois dele.
4. `git ls-files | grep -Ei '\.(env|pem|key)$|secret|credential'` sai vazio.
5. Teste numérico verde, e a mutação de 1e-2 em uma grandeza comparada o deixa vermelho.
6. `git log --oneline -5 -- <arquivo de referência>` mostra justificativa em toda alteração de valor de referência.
7. O arquivo de resultados negativos tem uma entrada por caminho abandonado nesta sessão, com data, condições, valor e motivo.
8. `grep -rn '<pacote-experimental>' <pasta-estável>` sai vazio — nenhum import da pesquisa no caminho de produção.
9. Nenhum artefato derivado versionado sem o script que o gera ao lado: `git ls-files <pasta-de-saida>` sai vazio.

> Skill irmã: `validacao-de-simulador-fisico` para o critério de tolerância e a prova de que o modelo está certo; `medicao-gpu-com-evidencia` quando o número for de desempenho. Divergência que não se resolve na sessão vira item de `backlog-tecnico`, não observação solta no relatório.
