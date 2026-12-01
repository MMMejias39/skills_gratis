---
name: citacao-normas-tecnicas
description: Ficha de citação normativa e checklist de verificação — escopo, edição/emenda e condição de validade de cada norma, especificação, regulamento ou referência técnica citada, sem inventar. Carregar ANTES de inserir uma citação normativa no texto, ou antes de aceitar que um limiar "vem da norma".
---

# Citação de normas e referências técnicas

Revisado em: 2026-11-30

Uma citação normativa errada é pior que nenhuma: empresta autoridade a um número que a norma não sustenta. Os três defeitos abaixo são os que aparecem de verdade — e os três passam desapercebidos porque **o número da norma é real**.

**Escopo negativo:** esta skill trata da *veracidade e do escopo* da citação normativa e entrega a ficha que os torna verificáveis. Formatação de referências, estilo de bibliografia e chaves de citação ficam fora desta skill. A veracidade geral da referência — citar de memória, copiar por proximidade, número sem fonte — está em `redacao-tecnica` §6; aqui essas regras não são repetidas, só apontadas.

## 1. Use quando / Não use quando

- **Use quando** for citar norma, especificação, código ou regulamento num texto técnico.
- **Use quando** aparecer no texto um limiar, classe ou método atribuído a uma norma.
- **Não use** para referência bibliográfica comum (artigo, livro): o risco é outro — use `redacao-tecnica`.
- **Não use** para documentação de API de biblioteca: é referência de software, com versionamento próprio.

## 2. Entradas / pré-requisitos

- O texto da norma (ou a página oficial do organismo emissor), **na versão vigente**.
- A data da consulta.
- O trecho exato que fundamenta o que você vai escrever — cláusula, tabela ou classe.

Sem acesso ao texto, você não tem citação: tem menção. Menção não sustenta número.

## 3. Os três defeitos que a citação normativa costuma ter

| Defeito | Como aparece | Como se corrige |
|---|---|---|
| **Escopo errado** | A norma existe, é vigente e **não cobre** o seu equipamento ou caso. O clássico: uma família de normas de vibração cuja parte aplicável **exclui explicitamente** o tipo de máquina do texto, e o limiar genérico entra mesmo assim. | Declarar o escopo da norma e dizer **por que** o seu caso está dentro. Se não estiver, o limiar precisa vir de outra fonte — contrato, fabricante ou linha de base da própria máquina. |
| **Edição ou emenda faltando** | A norma foi emendada; citar sem a emenda cita um texto que não está mais em vigor. Exemplo de forma correta: `ISO 1217:2009/Amd 1:2016`. | Verificar a edição vigente **e** a existência de emenda na data do texto; citar a emenda junto. |
| **Valor da aplicação apresentado como regra da norma** | O número veio da **sua** condição de projeto, não da norma. Exemplo típico: uma norma define **classes** de pureza, e o texto cita um ponto de orvalho único como se fosse exigência universal. | Declarar a classe, o ponto de medição e a condição de pressão/temperatura — ou assumir que é requisito da aplicação, não da norma. |

**Regra que cobre os três:** a norma responde "o que a norma exige"; o seu texto responde "o que eu exijo". Não confunda as duas vozes.

## 4. Como verificar — cinco passos

1. **Identifique com precisão**: sigla, número, ano, emenda, título oficial. Se o título oficial não bate com o que você lembra, pare.
2. **Confirme a vigência**: a edição está em vigor? Foi substituída? Há emenda posterior?
3. **Leia o escopo** — a seção "Scope"/"Objeto" — e decida explicitamente: meu caso está dentro, fora ou parcialmente dentro.
4. **Localize a cláusula** que sustenta o número. Se o número não está na norma, ele não é da norma.
5. **Declare a condição** em que o número vale: método, ponto de medição, pressão, temperatura, classe.

## 5. Template — ficha de citação normativa

```markdown
## Ficha de citação — <sigla número:ano>

- **Título oficial:** <como está na capa>
- **Emenda:** <sigla/ano | nenhuma> · **Edição vigente em:** <AAAA-MM-DD>
- **Substitui / é substituída por:** <norma anterior ou posterior, se houver>
- **Escopo declarado:** <o que a norma cobre>
- **Meu caso no escopo?** sim | não | parcial — justificativa: <por quê>
- **Fonte alternativa (se fora do escopo):** <contrato | fabricante | linha de base | não se aplica>
- **O que eu uso:** <cláusula/tabela/classe literal | requisito da aplicação>
- **Condição de validade declarada no texto:** <método, ponto de medição,
  pressão, temperatura, classe>
- **Fonte consultada:** <URL oficial | edição impressa> em <AAAA-MM-DD>
```

No texto final, a citação deve permitir ao leitor responder sozinho: *qual norma, qual edição, qual cláusula, em que condição vale.*

## 6. Anti-padrões — o que já custou tempo

Anti-padrões da faceta normativa. Os anti-padrões gerais de veracidade de referência — citar de memória, copiar por proximidade, número sem fonte — estão em `redacao-tecnica` §6 e não são repetidos aqui.

1. **Citar a família e não a parte aplicável.** A parte que cobre o seu caso pode ser justamente a que exclui o seu equipamento — o limiar genérico entra e a norma passa a "exigir" o que o escopo dela nega.
2. **Limiar universal sem dono.** Um valor único de vibração, pureza ou folga apresentado como regra geral, quando depende de classe, contrato ou linha de base — noutro ponto de medição o número não vale e a conclusão não se sustenta.
3. **Citar edição substituída.** A norma mudou e o texto continua na versão anterior — pior quando a mudança foi justamente no ponto citado, porque a conferência na edição vigente não acha o número.
4. **Citar a edição sem a emenda.** `ISO 1217:2009` sem `/Amd 1:2016` aponta para um texto que não contém o que o parágrafo afirma, e a ficha não registra qual texto foi lido.

## 7. Antes de declarar pronto

1. Há uma ficha por norma citada: `grep -c '^## Ficha de citação' <fichas>.md` é igual ao número de normas distintas no texto.
2. `Título oficial`, `Edição vigente em` e `Emenda` estão preenchidos; sem emenda, o campo diz `nenhuma`, não fica em branco.
3. `Meu caso no escopo?` responde `sim`, `não` ou `parcial` e traz a justificativa; `não` ou `parcial` exige `Fonte alternativa` preenchida com contrato, fabricante ou linha de base.
4. Cada limiar do texto aparece em `O que eu uso` com cláusula, tabela ou classe; limiar sem cláusula está marcado ali como requisito da aplicação.
5. `Condição de validade declarada no texto` nomeia método, ponto de medição, pressão/temperatura e classe.
6. `Fonte consultada` traz URL oficial ou edição impressa **e** a data `AAAA-MM-DD` da consulta.

> Skill irmã: `redacao-tecnica` — veracidade geral da referência, inclusive citar de memória e número sem fonte (§6). Para transformar uma correção normativa em item de trabalho, use `backlog-tecnico`.
