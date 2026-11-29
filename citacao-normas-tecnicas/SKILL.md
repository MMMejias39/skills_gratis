---
name: citacao-normas-tecnicas
description: Como citar norma, especificação e referência técnica sem inventar — verificar escopo, edição e emenda, declarar a condição de medição e registrar a fonte de todo número. Carregar ANTES de inserir uma citação normativa no texto, ou antes de aceitar que um limiar "vem da norma".
---

# Citação de normas e referências técnicas

Revisado em: 2026-11-29

Uma citação normativa errada é pior que nenhuma: empresta autoridade a um número que a norma não sustenta. Os três defeitos abaixo são os que aparecem de verdade — e os três passam desapercebidos porque **o número da norma é real**.

**Escopo negativo:** esta skill trata da *veracidade e do escopo* da citação. Formatação de referências, estilo de bibliografia e chaves de citação são de `redacao-tecnica`.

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
- **Emenda:** <sigla/ano, se houver> · **Edição vigente em:** <AAAA-MM-DD>
- **Substitui / é substituída por:** <norma anterior ou posterior, se houver>
- **Escopo declarado:** <o que a norma cobre>
- **Meu caso no escopo?** sim | não | parcial — justificativa: <por quê>
- **O que eu uso:** <cláusula/tabela/classe literal>
- **Condição de validade declarada no texto:** <ponto de medição, pressão,
  temperatura, método>
- **Fonte consultada:** <URL oficial | edição impressa> em <AAAA-MM-DD>
```

No texto final, a citação deve permitir ao leitor responder sozinho: *qual norma, qual edição, qual cláusula, em que condição vale.*

## 6. Anti-padrões — o que já custou tempo

1. **Citar de memória.** "Parece familiar" já produziu título fabricado e norma citada sem a emenda que o conteúdo pressupunha.
2. **Copiar o número por proximidade de contexto.** Estava perto de outra citação válida e entrou sem verificação própria.
3. **Citar a família e não a parte aplicável.** A parte que cobre o seu caso pode ser justamente a que exclui o seu equipamento.
4. **Limiar universal sem dono.** Um valor único de vibração, pureza ou folga apresentado como regra geral, quando depende de classe, contrato ou linha de base.
5. **Citar edição antiga.** A norma mudou e o texto continua citando a versão anterior — pior quando a mudança foi justamente no ponto citado.
6. **Norma sem emenda.** O texto pressupõe um conteúdo que só existe na emenda.
7. **Fonte secundária apresentada como primária.** Um resumo, um blog ou outra norma que cita a norma não é a norma.
8. **Número no texto sem qualquer fonte.** Se não há `[n]`, nota ou link, o leitor não tem como conferir.

## 7. Antes de declarar pronto

1. Toda norma citada tem **número + ano + emenda** (quando existir).
2. O escopo foi lido e a inclusão (ou exclusão) do seu caso está **justificada no texto**.
3. Todo limiar atribuído a norma tem **cláusula de origem**; os que não têm estão marcados como requisito de aplicação, contrato ou fabricante.
4. A condição de validade — medição, classe, pressão, temperatura — está declarada junto ao número.
5. A edição vigente foi confirmada na data da escrita, com a data da consulta registrada.
6. Nenhum número normativo aparece no texto sem apontar para a sua fonte.
7. Nenhuma citação foi escrita de memória: todas têm ficha ou referência verificável.

> Skill irmã: `redacao-tecnica` — chaves de citação, bibliografia e estilo das referências. Para transformar uma correção normativa em item de trabalho, use `backlog-tecnico`.
