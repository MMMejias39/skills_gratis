---
name: handoff-de-projeto
description: Pacote de passagem de bastão de um projeto — template de sete blocos com estado medido e o comando de cada número, decisões com porquê e sintoma de reintrodução, pendências separadas em decisão pendente × trabalho pronto, armadilhas, comandos e critério de retomada em quatro verificações. Carregar ANTES de encerrar uma sessão num projeto que outra pessoa ou outro agente vai retomar, ou antes de assumir um projeto a partir de anotações deixadas por sessão anterior.
---

# Passagem de bastão de projeto

Revisado em: 2026-11-30

Extraído de um projeto técnico longo (documento numerado, aplicações de referência e um repositório com versão e marco próprios) que trocou de sessão de trabalho dezenas de vezes. A falha recorrente não era perder código: era **perder a confiança no documento de estado**. Um registro dizia 87 páginas quando o artefato tinha 94; outro afirmava uma codificação de arquivo que a inspeção dos bytes desmentia; o documento de contexto tinha virado crônica de centenas de linhas, onde o leitor levava minutos para descobrir o que estava aberto. O pacote de passagem existe para que a próxima sessão comece executando, não arqueologizando.

**Escopo negativo:** esta skill define o *pacote entregue na transição*. Ela não é o diário cronológico do projeto (esse continua existindo, atualizado sob demanda e apendado) nem o documento permanente de instruções para agentes — para esse, carregue `briefing-de-agente`. Item que fica aberto é escrito no formato de `backlog-tecnico`; decisão difícil de reverter é registrada como `adr-ptbr`. Aqui só se aponta para eles.

## 1. Use quando / Não use quando

- **Use quando** encerrar uma sessão, uma sprint, um prazo ou um período de dedicação e outra pessoa (ou outro agente) assume o projeto.
- **Use quando** retomar um projeto parado há semanas e as anotações existentes não dizem o que fazer no primeiro dia.
- **Use quando** o projeto tiver mais de um documento de estado que possam divergir entre si.
- **Não use** para registro histórico do que aconteceu — isso é changelog, e ele não é reescrito.
- **Não use** como documento de instruções permanente: postura, proibições e convenções estáveis vão para o briefing do agente, que é lido em toda sessão.

## 2. Entradas / pré-requisitos

- Um checkout que dê para inspecionar **agora** — o estado do handoff é medido nesta passagem, não herdado do handoff anterior.
- Os comandos de verificação do projeto: build, teste, contagem de artefato, status de versão. Sem eles, "estado verificado" é adjetivo.
- Acesso ao registro cronológico e ao changelog, para **colher** o que é aberto e **não repetir** o que já fechou.
- Se faltar o comando que produz um número, escreva o número como desconhecido e a linha como pendência de medição. Número inventado custa mais caro que lacuna declarada.

## 3. Estado medido, não lembrado

- **Todo número carrega o comando que o produziu.** `pdfinfo` para páginas, `jq 'length'` para catálogo, `grep -c` para contagem em fonte, `git log -1` para o commit. Sem o comando, o número não é auditável e a próxima sessão chega a outro valor sem saber por quê.
- **O método de contagem faz parte do número.** Contar só a anotação de teste mais comum subestimou a suíte real em 18 casos, porque havia duas famílias de anotação; uma árvore de backup duplicada dobrou a contagem de artefatos (36 em vez de 18). Registre o caminho e o padrão exatos, não só o total.
- **Meça o artefato, não o relato.** O documento de estado vizinho é fonte de pistas, nunca de números: dois registros internos divergiam sobre o mesmo conjunto (87 e 94 páginas para o mesmo PDF) e a divergência passou despercebida por semanas.
- **Versão declarada × estado real do repositório são duas linhas.** O arquivo de versão pode dizer um marco que não está fechado, e a etiqueta do marco pode não apontar para o commit atual. Escreva as duas coisas e diga qual é o próximo marco, mesmo que ainda sem número.
- **Declare o que não foi verificado.** Inspeção somente de leitura não é build verde. Uma linha explícita ("build, testes e servidores não executados nesta passagem") impede que a próxima sessão presuma sucesso e descubra o contrário no meio de uma alteração.

## 4. Decisão com porquê e com sintoma de reintrodução

- **Toda decisão que um recém-chegado vai querer "simplificar" precisa de uma linha "não reintroduza".** Recursos que falham sem mensagem de erro — um comando de seção que renderiza desalinhado, uma opção de pacote que aborta a compilação, um pacote que precisa vir antes de outro no preâmbulo — são exatamente os que a próxima sessão remove por parecerem ruído.
- **A linha tem a forma: decisão → falha observada → ação proibida → sintoma.** Sem o sintoma, a proibição é folclore; com ele, quem tropeçar de novo reconhece o defeito na hora.
- **Registre o que já foi descartado e por quê.** O caminho abandonado evita que a próxima sessão o redescubra como ideia nova e gaste o mesmo tempo nele.
- **Separe decisão de convenção.** Convenção (como se escreve, como se nomeia) vive na skill de domínio ou no briefing, apontada pelo nome; o handoff guarda o que muda o rumo do projeto.
- **Decisão pendente não é decisão.** Ela é pendência com dono (seção 5) — e o handoff não pode deixá-la no meio das decisões fechadas, senão o próximo leitor a toma como resolvida.

## 5. Pendência com dono, em duas filas

- **Duas filas explícitas: decisão pendente e trabalho pronto.** Uma espera uma pessoa; a outra espera execução. Misturadas, o agente começa a executar o que não foi decidido — e o fechamento do marco fica parado esperando uma autorização que ninguém pediu.
- **Cada linha responde quatro perguntas:** o que falta, quem decide ou executa, o que bloqueia, e qual é a verificação que fecha. "Revisar o capítulo X" não é item: não tem dono nem critério.
- **Só entra o que está aberto.** Item concluído sai do handoff e fica no changelog, com data e verificação. Handoff que acumula fechado vira cópia do histórico e perde a única função: dizer o que fazer agora.
- **Pendência sem dono tem prazo de validade curto.** Um item que atravessa três passagens sem dono deve ser decidido (fazer, cancelar ou virar decisão explícita) — não repassado de novo.
- **O handoff diz qual item é o primeiro.** Lista priorizada é resposta; lista ordenada alfabeticamente é tarefa de leitura.

## 6. Armadilhas — as que custaram uma sessão cada

- **Formato de entrada diferente do resto do sistema.** Uma fonte de desenho em unidade arbitrária, sem normalização, gerou uma peça mil vezes maior que a cena, engolindo a figura inteira. Sintoma: proporção absurda, sem erro de execução.
- **Convenção de eixo trocada não dá erro — dá resultado errado.** Uma ordem cíclica de coordenadas em que o eixo do meio é o intruso: o desenho sai plausível e falso. Armadilha para quem for "generalizar" uma função que já funciona.
- **Caractere que o pacote de idioma torna ativo.** Aspas retas em texto corrido viraram *shorthand* que engoliu o espaço seguinte; o defeito só apareceu no render. A regra de proibição fica registrada, com a ocorrência contada.
- **Notação usada antes de ser apresentada.** Um símbolo que só aparecia num exercício, nunca no capítulo, passou por revisão porque ninguém procurava por aquilo. Armadilha de revisor, não de autor.
- **Artefato derivado editado à mão.** A regeneração seguinte apaga a correção sem aviso; o handoff precisa dizer qual arquivo é gerado e qual é a fonte.
- **Oclusão e ordenação aproximada em biblioteca de desenho 3D.** Geometria que atravessa outra peça produz oclusão errada; encostar pela superfície resolve. Sem esse registro, a próxima sessão refaz a mesma tentativa.

## 7. Comandos que o próximo executa

- **Os comandos vão prontos, não descritos.** "Compile como de costume" não é instrução; o número de passagens, o diretório e a verificação que fecha vão escritos.
- **Um comando por verificação, com o resultado esperado ao lado.** "3 passagens, 0 referências indefinidas, 0 rótulos duplicados" — não "verifique o log".
- **Inclua o comando de comparação com este handoff.** A primeira coisa que a próxima sessão faz é remedir as grandezas da seção 1 do pacote e comparar; divergência significa que o pacote venceu antes de ser usado.
- **Sem caminho absoluto de máquina.** Caminho relativo à raiz do projeto sobrevive a mudança de máquina; o absoluto vira armadilha no primeiro dia de outra pessoa.

## 8. Critério de retomada

Quatro verificações observáveis, na ordem. Elas existem para que a retomada dure uma hora, não uma manhã.

1. **Leitura na ordem declarada** — o próprio handoff diz o que ler depois dele (briefing, skill de domínio da área a mexer).
2. **Estado do repositório** — `git status --porcelain` e `git log -1` conferidos contra a **seção 1 do pacote** (tabela e comando que produziu cada número).
3. **Remedição** — repetir os comandos da **seção 1 do pacote**; qualquer número diferente é divergência registrada **antes** de trabalhar, não descoberta no meio.
4. **Primeiro item** — atacar o item indicado; parar e perguntar se aparecer a condição de parada escrita no handoff (decisão pendente, autorização exigida, artefato que não pode ser tocado).

**O handoff é reescrito, não apendado.** Diário cresce para baixo; pacote de passagem é substituído por inteiro a cada transição, mantendo só o que ainda é verdade. Um handoff com histórico dentro já é um diário com outro nome.

## 9. Template — pacote de passagem de bastão

```markdown
# Passagem de bastão — <projeto> — AAAA-MM-DD

> Estado medido nesta data por <papel>. Executado: <build|teste|contagem>.
> NÃO verificado: <servidores, testes, medições que ficaram só na leitura>.

## 1. Onde estamos (medido agora)
| Grandeza | Valor | Comando que produziu |
|---|---|---|
| <páginas / itens / testes / artefatos> | <valor> | `<comando exato>` |
| Versão declarada | <vX.Y.Z> | `cat VERSION` |
| Marco fechado × próximo marco | <tag → commit> · <próximo marco, mesmo sem número> | `git tag --points-at HEAD` |
| Commit atual | <hash curto> <data> <assunto> | `git log -1` |

## 2. Decisões que não se reabrem sem sintoma
- **D-01 — <decisão em uma frase>.** Falha observada: <defeito e onde apareceu>.
  Não reintroduza <ação/opção/recurso> sem <sintoma que denuncia o retorno>.

## 3. Aberto
**Decisão pendente** (espera <papel>)
- <ID> — o que falta decidir: <...>. Bloqueia: <...>. Fecha quando: <critério>.

**Trabalho pronto** (espera execução)
- <ID> — dono: <papel>. Verificação que fecha: `<comando>`. Detalhe em <arquivo>.

## 4. Armadilhas (cada uma já custou uma sessão)
- <sintoma que se vê> → <causa> → <como evitar>.

## 5. Comandos
    # verificação mínima — esperado: <resultado>
    <comando 1>
    <comando 2>

## 6. Critério de retomada
1. Ler: este arquivo, <briefing>, <skill de domínio>.
2. `git status --porcelain` e `git log -1` — comparar com a seção 1.
3. Remedir a seção 1. Divergiu? Este handoff venceu: atualize antes de trabalhar.
4. Primeiro item: <ID>. Pare e pergunte se <condição de parada>.

## 7. O que vence primeiro
- <afirmação que envelhece> — vence em <evento/data>; reconfira com `<comando>`.
```

## 10. Anti-padrões — o que já custou tempo

1. **Herdar número em vez de remedir.** Dois documentos internos divergiam sobre o tamanho do mesmo artefato; o leitor confiou no mais antigo e a correção custou uma sessão de auditoria.
2. **Número sem o comando.** Método de contagem diferente produz total diferente para a mesma árvore — e a partir daí ninguém sabe qual dos dois números é o certo.
3. **Handoff escrito como crônica.** O documento de contexto cresceu para centenas de linhas de histórico; descobrir o que estava aberto exigia ler o fim. Estado presente e história têm lugares diferentes.
4. **Decisão sem sintoma de reintrodução.** A sessão seguinte "simplificou" a solução, reintroduziu o recurso defeituoso e gastou o dia redescobrindo a causa.
5. **Pendência sem dono.** Item atravessa semanas idêntico, sempre "em aberto", e a análise é refeita do zero por quem pega.
6. **Declarar verificado o que só foi lido.** A próxima sessão presume build verde; o erro aparece no meio de uma alteração não relacionada.
7. **Deixar a contradição entre documentos escondida.** Duas fontes de verdade para o mesmo fato e o próximo leitor escolhe a errada por sorte.
8. **Handoff sem primeiro item e sem condição de parada.** A retomada vira releitura completa do projeto, e o agente avança em cima de decisão que ainda não existe.

## 11. Antes de declarar pronto

1. Todo número da seção 1 do pacote tem ao lado o comando que o produziu e foi executado **nesta** passagem.
2. A linha "NÃO verificado" existe e nomeia o que não rodou.
3. Toda decisão com risco de releitura tem a forma decisão → falha → ação proibida → sintoma.
4. As pendências estão em duas filas separadas e cada linha tem dono e verificação de fechamento.
5. A seção 3 do pacote só tem linha aberta: cada entrada tem dono e verificação de fechamento; nenhuma descreve trabalho concluído.
6. Nenhum caminho absoluto de máquina no texto: `grep -nE '(^|[^[:alnum:]])/(home|Users)/' <handoff>.md` sai vazio (e nenhum comando começa com `/`).
7. A data do topo é a de hoje e o documento foi **reescrito**: `grep -nE '^#+ *Atualiza' <handoff>.md` sai vazio, e o diff da passagem mostra linhas substituídas, não um bloco novo no fim.
8. Os quatro passos da seção 6 do pacote têm comando ou arquivo nomeado — quem nunca viu o projeto consegue executá-los sem perguntar nada.

> Skills irmãs: `briefing-de-agente` (documento de instruções permanente, lido em toda sessão), `backlog-tecnico` (formato do item aberto, com par Gap/Verificação) e `adr-ptbr` (decisão difícil de reverter). Carregue-as em vez de reescrever o conteúdo delas aqui.
