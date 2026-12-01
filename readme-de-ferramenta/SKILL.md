---
name: readme-de-ferramenta
description: Estrutura de README para ferramenta própria (CLI, script, projeto de hardware) que permita a outra pessoa instalar, usar e diagnosticar sem perguntar — com problemas comuns em sintoma→causa→ação e limitações explícitas. Carregar ANTES de escrever ou revisar o README de uma ferramenta, ou antes de publicar um repositório de uso próprio.
---

# README de ferramenta

Revisado em: 2026-11-29

O teste de um README é simples: **outra pessoa — ou outro agente — consegue instalar, usar e diagnosticar sem perguntar nada?** Se a resposta depende de você estar disponível, o README não terminou.

**Escopo negativo:** esta skill trata do README de *ferramenta em uso*, com comandos e sintomas. README de biblioteca com API extensa precisa de documentação de referência à parte; README de projeto de pesquisa precisa de outro recorte.

## 1. Use quando / Não use quando

- **Use quando** for publicar ou revisar o README de uma CLI, script, serviço ou projeto de hardware.
- **Use quando** alguém já perguntou duas vezes a mesma coisa sobre como rodar a sua ferramenta.
- **Não use** para documentação de API extensa: ali o artefato é referência, não README.
- **Não use** para `CONTRIBUTING` ou política de comunidade — são documentos distintos.

## 2. Entradas / pré-requisitos

- Os comandos reais, executados por você, com a **saída esperada** de cada um.
- Os erros que você já viu acontecer, com a causa e a ação que resolveu.
- As limitações conhecidas — inclusive as que dão vergonha de escrever.

## 3. A estrutura mínima

| Seção | Responde | Sem ela |
|---|---|---|
| **O que é e o que suporta** | em uma frase, o problema que resolve | o leitor não sabe se é para ele |
| **Requisitos** | versão de linguagem, sistema, dependência de hardware | "não funciona" vira o primeiro ticket |
| **Instalar / compilar** | comando copiável, do zero | cada pessoa inventa um caminho |
| **Uso** | cenários numerados, com saída real | a ferramenta parece mais difícil do que é |
| **Opções / formatos** | tabela com exemplo | o leitor descobre por tentativa |
| **Como funciona** | 3–5 passos do fluxo interno | ninguém consegue diagnosticar |
| **Problemas comuns** | sintoma → causa → ação | você responde a mesma pergunta para sempre |
| **Limitações** | o que **não** faz | a expectativa errada vira frustração |
| **Estrutura de arquivos** | onde fica o quê | manutenção começa com arqueologia |

## 4. Template A — CLI ou script

````markdown
# <nome> — <o que faz, em uma linha>

<2–3 linhas: que problema resolve e para quem.>

## Requisitos
- <linguagem/versão> · <sistema> · <hardware, se houver>

## Instalar
```bash
<comandos, do zero, copiáveis>
```

## Uso

**1. <cenário mais comum>**
```bash
<comando>
```
Saída esperada:
```text
<saída real, colada de uma execução de verdade>
```

**2. <segundo cenário>**
...

## Opções

| Opção | Padrão | O que faz |
|---|---|---|
| `-x` | | |

## Formatos de entrada/saída

| Formato | Exemplo |
|---|---|
| `<formato>` | `<exemplo real>` |

## Como funciona
1. <passo>
2. <passo>

## Problemas comuns

| Sintoma | Causa provável | Ação |
|---|---|---|
| <o que aparece> | <por quê> | <o que fazer> |

## Limitações
- Não faz <...>.
- <comportamento inesperado que é intencional>.

## Estrutura
```text
<árvore>
```
````

## 5. Template B — projeto de hardware

````markdown
# <nome do equipamento> — <o que monta ou controla>

## Aviso de escopo (leia antes de comprar)
<o que este projeto NÃO faz — a informação que evita a compra errada>

## Hardware

| Componente | Modelo/versão | Papel | Observação |
|---|---|---|---|

## O que já está configurado
- <configuração aplicada, com arquivo/comando que a reproduz>

## Ligação

| Pino do <A> | Pino do <B> | Sinal | Observação |
|---|---|---|---|

## Recriar do zero
1. <passo> — `<comando>`
2. ...

## Segurança
- <risco físico ou elétrico, e a proteção>
````

**Uma frase na seção de aviso vale mais que uma página de especificação:** "este modelo não faz X" evita a compra errada que nenhuma tabela de pinos conserta.

## 6. As duas seções que quase todo README não tem

- **Problemas comuns.** Três a cinco sintomas reais que você já viveu, com causa e ação. É a seção que mais economiza tempo de suporte — e a que quase ninguém escreve, porque exige admitir que a ferramenta falha.
- **Limitações.** O que a ferramenta não faz, e o que faz de propósito de um jeito que parece errado. Sem isso, o leitor interpreta limitação como defeito e abre issue.

## 7. Anti-padrões — o que já custou tempo

1. **README que só lista features.** Descreve o que existe, não como usar.
2. **Comando sem saída esperada.** O leitor não sabe se funcionou; a diferença entre silêncio e sucesso fica invisível.
3. **Exemplo que não roda.** Copiado de outra versão, com caminho que não existe — pior que não ter exemplo.
4. **"Consulte a documentação" circular.** O README manda para um documento que manda de volta.
5. **Sem limitações.** O leitor descobre o limite no pior momento.
6. **Sem pré-requisitos de versão.** Funciona na sua máquina, falha na do outro, e a causa parece outra.
7. **Hardware e software no mesmo bloco, sem separação.** Quem só quer o software lê a fiação inteira.
8. **Aviso de escopo depois da tabela de compra.** O aviso que evita a compra errada precisa vir antes.

## 8. Antes de declarar pronto

1. Alguém que nunca viu o projeto consegue **instalar e rodar** só com o README — se possível, teste com um agente sem contexto.
2. Todo comando tem **saída esperada** colada de uma execução real.
3. A tabela de **problemas comuns** tem no mínimo três sintomas que já aconteceram de verdade.
4. A seção de **limitações** lista no mínimo **três** itens que a ferramenta **não** faz, cada um dizendo o que o leitor deve usar no lugar.
5. Em projeto de hardware, o **aviso de escopo** está antes de qualquer recomendação de compra.
6. Os pré-requisitos incluem **versões**, não só nomes de dependência.
7. Nenhum caminho absoluto da sua máquina aparece como se fosse universal.
8. A estrutura de arquivos está descrita.

> Skill irmã: `qa-compilacao-latex` — para README que acompanha documento LaTeX, a verificação de render se aplica.
