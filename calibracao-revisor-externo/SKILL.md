---
name: calibracao-revisor-externo
description: Como tratar achados de um revisor externo (outra IA, outra pessoa, linter) antes de aceitá-los como escopo — verificar a causa na fonte primária, medir a extensão real e manter um livro de calibração por fonte. Carregar ANTES de transformar um relatório de revisão externa em item de backlog ou em mudança de código, texto ou documento, ou antes de implementar uma correção sugerida por alguém que revisou o seu trabalho.
---

# Calibração de revisor externo

Revisado em: 2026-11-30

Estas regras vêm de sessões de revisão de um projeto privado de documentação técnica, em que pareceres de outro modelo, de pessoas e de linters foram conferidos um a um na fonte primária. A falha que as motivou foi aceitar uma correção de revisor que atacava o sintoma e errava a causa: o custo só apareceu depois, dentro do artefato, com a autoridade de "alguém revisou".

Um revisor externo — outro modelo de IA, um colega, uma ferramenta de lint — é um **ponto de partida**, nunca um **escopo fechado**. A diferença entre os dois é uma verificação na fonte primária antes de agir.

**Escopo negativo:** esta skill trata de *como consumir* um achado externo. Ela não diz o que fazer com o item já confirmado — para isso, `backlog-tecnico` (par Gap/Verificação). Não substitui a revisão de conteúdo do artefato.

## 1. Use quando / Não use quando

- **Use quando** chegar um relatório de revisão: parecer de outro modelo, comentários de um revisor humano, saída de linter, auditoria automática.
- **Use quando** alguém disser "o revisor apontou X" e você estiver a um passo de implementar X.
- **Não use quando** o achado for de um teste automatizado com falha reproduzível e causa já localizada — aí é depuração, não calibração.
- **Não use** para revisar o seu próprio trabalho: aí falta justamente o distanciamento que dá valor ao revisor externo.

## 2. Entradas / pré-requisitos

- O relatório do revisor, **com o texto original** (não o resumo que alguém fez dele).
- Acesso à fonte primária que ele cita ou pressupõe: o arquivo, a norma, a especificação, a documentação da dependência.
- Meio de reproduzir o sintoma: comando, teste, trecho, página.

Se faltar o **relatório original**, peça a citação literal a quem o encaminhou: um resumo perde justamente o trecho que seria conferido. Se faltar **acesso à fonte primária**, o achado fica **inconclusivo** — registre-o assim (seção 6) e não implemente; pedir acesso é parte do trabalho, adivinhar não é.

## 3. Regra central

**Verifique a causa, não só o sintoma — e verifique antes de implementar, nunca depois.**

Um revisor pode acertar que existe um problema e errar completamente **por que** ele existe. Implementar a correção proposta sem reconferir a causa propaga o erro do revisor para dentro do artefato, com a autoridade de "alguém revisou".

## 4. Os quatro padrões de erro

Calibrar a expectativa por tipo de achado diz onde gastar verificação.

| Padrão | Como aparece | O que fazer |
|---|---|---|
| **Acerta o sintoma, erra a causa** | A correção proposta ataca o lugar errado. Exemplo real: recomendou reforçar a codificação de entrada para um problema de ligaduras — os pacotes já estavam no preâmbulo, a causa era outro pacote ausente. | Aceitar resolve o sintoma superficialmente e mascara o defeito de fundo. Achado só fecha com causa demonstrável. |
| **Subestima a extensão** | Encontra **uma** instância real e não faz varredura. | Rodar a varredura da mesma classe antes de fechar; a extensão relatada quase sempre difere da real. |
| **Falso positivo** | Aponta problema inexistente — falta de contexto: convenção do projeto, decisão deliberada anterior, diferença de versão. | Confirmar na fonte primária antes de "corrigir" o que já estava certo. Custa uma consulta; implementar custa retrabalho. |
| **Achado normativo/factual** | Cita norma, especificação ou fato externo verificável. É o caso mais confiável — **se** a citação for primária. | Decisão de calibração: com fonte primária, é o tipo que menos verificação exige. Para conferir a citação em si, carregue `citacao-normas-tecnicas` — a verificação completa mora lá. |

**Não calibre por marca, calibre por tipo de achado.** Um revisor fraco acerta em norma e erra em causa raiz; o inverso também acontece. A calibração é por classe, e é isso que o livro da seção 6 registra.

## 5. Processo

1. **Nunca implementar direto da palavra do revisor.** Leia o achado como hipótese, não como fato.
2. **Reproduza o sintoma você mesmo** — mesmo comando, mesmo trecho, mesmo comportamento — antes de aceitar que existe.
3. **Pergunte "por quê" uma vez a mais do que o revisor perguntou.** Se ele parou no sintoma, continue até a causa raiz verificável.
4. **Rode a varredura sistemática da mesma classe de defeito**, não só a instância apontada.
5. **Registre a calibração na hora** (seção 6). Sem registro, a próxima sessão paga a mesma verificação de novo.
6. **Só então vira item de backlog** — com o par Gap/Verificação de `backlog-tecnico`, nunca o texto do revisor copiado e colado.

## 6. Livro de calibração por fonte

O que converte esta skill de princípio em instrumento: uma tabela acumulada, por fonte, que diz **quanto confiar naquele tipo de achado**. Ela se atualiza a cada achado verificado — inclusive quando o revisor acerta.

O livro mora num **arquivo único e versionado do projeto**, não no chat nem na memória do agente:

- `calibracao-revisores.md` na raiz do repositório (ou no diretório de docs do projeto, se já houver um).
- Se o arquivo não existir, crie-o com o cabeçalho da tabela e a primeira linha verificada; a próxima sessão encontra e continua.

Regras de uso:

- **Uma linha por par (fonte, tipo de achado)** — não uma linha por relatório. Relatório é evento datado; calibração é taxa por classe, e só a taxa decide quanta verificação dar ao próximo achado daquele tipo.
- **Só entra o que foi verificado na fonte primária.** Achado não conferido não calibra nada.
- **"Verificado em" com data** — calibração envelhece junto com o modelo e com a ferramenta.
- **Divergência é informação, não erro:** dois revisores apontando coisas diferentes sobre o mesmo código também é calibração.

## 7. Template — ficha do achado e livro de calibração

```markdown
## Ficha de achado — <ID curto>
- Fonte: <revisor humano | modelo X | linter Y> · em AAAA-MM-DD
- Texto original (citação): "<trecho literal do relatório>"
- Sintoma reproduzido: <comando/trecho/página> → <resultado observado>
- Causa verificada: <arquivo:linha | norma § | saída do teste> → <causa real>
- Veredito: confirmado com a causa do revisor | confirmado com OUTRA causa |
  falso positivo | inconclusivo
- Extensão real: <N ocorrências; varredura: comando usado>
- Encaminhamento: <item de backlog com par Gap/Verificação> | <encerrado>
```

```markdown
## Livro de calibração
| Fonte | Tipo de achado | Acertou | Errou | Calibração (confiança) | Verificado em |
|---|---|---|---|---|---|
| <fonte> | sintoma + causa | <n> | <n> | <alta em sintoma, baixa em causa — verificar causa sempre> | AAAA-MM-DD |
| <fonte> | normativo | <n> | <n> | <alta: citação primária confere nas verificações feitas> | AAAA-MM-DD |
| <fonte> | extensão | <n> | <n> | <baixa: subestima; varrer sempre por conta própria> | AAAA-MM-DD |
```

## 8. Anti-padrões — o que já custou tempo

1. **Implementar a correção sugerida sem reproduzir o sintoma.** É o erro que o revisor cometeria, agora com sua assinatura.
2. **Fechar "1 ocorrência corrigida" sem varredura da classe.** O resto do problema fica pendente e invisível.
3. **Descartar achado por desconfiança da fonte.** Confiança é por tipo de achado; descartar sem verificar é o mesmo erro ao contrário.
4. **Reconferir a citação normativa de memória, dentro desta skill.** A verificação de citação é de `citacao-normas-tecnicas` — carregue-a; a segunda versão da regra, escrita aqui, ficou mais pobre e tende a divergir da primeira.
5. **Não registrar a calibração.** A mesma verificação cara volta na sessão seguinte, e a confiança na fonte nunca melhora.
6. **Colar o texto do revisor no backlog.** "Corrigir X apontado na revisão" não tem Gap nem Verificação — não é item executável.
7. **Confundir "o revisor concordou comigo" com "está certo".** Concordância não é verificação.

## 9. Antes de declarar pronto

1. Todo achado aberto tem **sintoma reproduzido** registrado, ou está marcado como "não reproduzido".
2. Todo achado confirmado tem **causa verificável** com `arquivo:linha` ou citação primária — não uma explicação.
3. A **varredura da classe** foi rodada e o número de ocorrências reais está no registro.
4. O veredito diz explicitamente se a causa do revisor se confirmou, se era **outra** causa, ou se é falso positivo.
5. O **livro de calibração** foi atualizado com data, no arquivo definido na seção 6.
6. Nada foi encaminhado ao backlog sem o par Gap/Verificação.

> Skills irmãs: `backlog-tecnico` — todo achado confirmado entra lá como item com par Gap/Verificação, nunca como a frase do revisor. `citacao-normas-tecnicas` — carregue ao conferir um achado normativo; a verificação de escopo, edição e emenda está lá, não aqui.
