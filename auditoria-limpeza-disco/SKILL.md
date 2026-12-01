---
name: auditoria-limpeza-disco
description: Protocolo para diagnosticar, planejar e executar liberação de espaço — análise somente leitura, reconciliação da medição, faixas de risco, prova antes e depois e documento de execução. Carregar ANTES de planejar ou executar qualquer limpeza, movimentação ou exclusão em massa, ou antes de acreditar em um relatório de espaço.
---

# Auditoria e limpeza de disco

Revisado em: 2026-11-30

A análise é **somente leitura**; a execução é **separada, autorizada e medida**; e o resultado só é aceito com **evidência de antes e depois**. O que quase sempre falta é o meio: a reconciliação que explica a conta e a prova que confirma o efeito.

**Escopo negativo:** esta skill cobre diagnóstico e liberação de espaço em uma máquina ou volume. Ela não decide política de retenção de dados da organização, nem substitui ferramenta oficial de gestão de storage.

## 1. Use quando / Não use quando

- **Use quando** for investigar o que ocupa um disco, ou planejar liberação de espaço.
- **Use quando** alguém entregar um relatório de espaço e você precisar saber se ele se sustenta.
- **Não use** para apagar um arquivo específico e identificado: é operação pontual, não auditoria.
- **Não use** como substituto do `registro-de-execucao` — ele é o artefato final de cada execução; esta skill é o protocolo inteiro.

## 2. Entradas / pré-requisitos

- Acesso de **leitura** ao volume, e a decisão explícita de não hidratar/baixar arquivo durante a análise.
- A unidade de medida que o sistema do usuário mostra (GiB × GB decimal) — a diferença muda a tabela.
- Diretório de trabalho para artefatos, **fora do volume analisado**.
- Autorização de quem responde pela máquina, registrada com nome e hora.

## 3. Os treze passos

| Passo | O que faz | Evidência que produz |
|---|---|---|
| **P0** | Declarar escopo, modo e o que **não** será tocado — em uma linha, com caminhos exatos | Escopo + exclusões + unidade de medida |
| **P0.5** | Perguntar **quem mais está mexendo nisto** — outro job, sincronização, backup | Lista de concorrentes e janela de exclusão |
| **P1** | Medir o baseline: capacidade, livre, usado, arquivos, pastas; top consumidores em níveis | Números com data/hora e host |
| **P2** | **Reconciliar** a medição: somar o medido + o estimado e explicar o residual | Percentual do usado explicado |
| **P3** | Diagnosticar dependências **antes** de agir (sincronização, índice, serviço) | Evidência de fluxo, não "está aberto" |
| **P4** | Classificar a confiança do que é redundante | Rótulo por grupo: verificado / provável / teto |
| **P5** | Classificar o risco em faixas | Mapa de risco, não lista de alvos |
| **P6** | Montar o plano em fases e cenários | Ordem obrigatória + "livre depois" por cenário |
| **P7** | Fixar o nível de agressividade e o que sobrevive | Inventário do que fica + "como repor" |
| **P8** | Pré-requisitos de execução, antes do primeiro delete | Checklist assinado |
| **P9** | Executar medindo antes e depois | Delta medido, com hora e segundos |
| **P10** | Verificar depois | Alvo ausente, sem resíduo, preservação argumentada |
| **P11** | Registrar a prova e atualizar o relatório-mãe | Documento de execução + anexo de evidência |

**P2 é o passo que quase todos pulam.** O usado do sistema nunca fecha com a soma das pastas: cachê do sistema de arquivos, slack de cluster, cópias por hardlink (que **superestimam**), arquivos parcialmente presentes e pastas sem permissão (que **subestimam**). Explique cada parcela e feche com veredito — "X% do usado foi medido de forma explicada". Sem isso, o relatório parece incompleto e ninguém confia no plano.

## 4. Confiança do que é redundante

Três níveis, **nunca misturados** no mesmo número:

| Nível | Como se prova | Rótulo obrigatório |
|---|---|---|
| **Verificado** | hash integral, só em arquivo presente localmente | "verificado por hash" |
| **Provável** | nome + tamanho exatos, sem baixar | "provável; não verificado por hash; não foi baixado" |
| **Teto teórico** | qualquer arquivo de mesmo tamanho | "teto teórico" — **não é plano de ação** |

Desperdício = `(n − 1) × tamanho`, mantendo **uma cópia por grupo**. Escreva a regra de qual cópia manter — preservar bibliotecas e pastas de evento; remover cópias de pasta de trabalho, sufixos de cópia e nomes automáticos quando existe o original.

## 5. Faixas de risco

| Faixa | Critério | Exemplo |
|---|---|---|
| **Seguro** | cache que se regenera sozinho | temporários, cache de gerenciador de pacotes |
| **Baixo risco, confirmar** | reinstalável ou recuperável de outra fonte | instaladores antigos, instalação anterior do sistema |
| **Mover, não apagar** | sai do disco, continua existindo | modelos, mídia, arquivo histórico |
| **Decisão do usuário** | trade-off real de desempenho ou conveniência | arquivo de paginação, hibernação |
| **Não mexer manualmente** | só ferramenta própria ou administrador | armazenamento de componentes do sistema |

A faixa **"mover, não apagar"** é a que permite liberar volume sem decidir nada irreversível. Ela deve vir antes de qualquer opção destrutiva.

## 6. A variante "mover" — protocolo próprio

1. Calcular o **hash local** da origem.
2. Enviar ao destino.
3. Conferir que o **tamanho remoto é idêntico** ao local.
4. Baixar de volta do destino e comparar **hash remoto × local**.
5. **Só se o hash bater**, apagar a origem.
6. Registrar em **manifesto retomável**, com comando que **pula o que já está feito**.

Preserve a estrutura de pastas no destino. Manifesto, log e fila em arquivos separados. Segredo nunca entra no relatório nem no manifesto.

## 7. Invariantes

1. **Analisar ≠ executar.** Dois documentos, dois momentos, dois nomes.
2. **Nunca apagar sem prova de que existe outra cópia** — hash para local, índice do cliente para nuvem. Sem prova, é **única cópia**.
3. **"Liberar espaço" é uma exclusão disfarçada** — só em pasta comprovadamente sincronizada.
4. **Lixeira também é exclusão** — e conta em quota; depois de limpar, esvaziar.
5. **Ganho medido, não estimado.** O número que vale é o da leitura do volume antes e depois.
6. **Toda diferença é explicada, não arredondada.**
7. **O que não foi feito é declarado.**

## 8. Template — ficha de auditoria

Um bloco por área auditada. A mesma ficha serve ao diagnóstico e, preenchida com o delta, ao documento de execução: campo sem evidência fica **explicitamente vazio ou "não medido"**, nunca estimado.

```markdown
# Ficha de auditoria — <área, volume ou categoria>

## Escopo (P0 / P0.5)
- Ponto de montagem: <caminho> · host: <host> · unidade: <GiB|GB>
- Modo: <análise somente leitura | execução autorizada>
- Dentro do escopo: <caminho> · Fora: <caminho>
- Autorização: <quem responde pela máquina> · <AAAA-MM-DD HH:MM>
- Concorrentes: <outro job | sincronização | backup | nenhum> · janela: <...>

## Baseline (P1)
- Capacidade <n> · livre <n> · usado <n> · arquivos <n> · pastas <n> — medido em <AAAA-MM-DD HH:MM> com <comando>
- Top consumidores: <caminho> <n>; <caminho> <n>; <caminho> <n>

## Reconciliação (P2)
| Parcela | Tamanho | Como foi medido / por que não fecha |
|---|---|---|
| Medido no escopo | <n> | <comando> |
| Residual | <n> | <hardlink, slack, permissão negada, arquivo parcial> |
| **Usado explicado** | **<n>%** | veredito: <fecha \| não fecha, e por quê> |

## Alvos (P4 / P5 / P6)
| Grupo | Caminho | Tamanho | Confiança | Risco | Ação |
|---|---|---|---|---|---|
| <id> | <caminho absoluto> | <n> | <verificado por hash \| provável \| teto teórico> | <seguro \| baixo, confirmar \| mover \| decisão do usuário \| não mexer> | <apagar \| mover para <destino>> |

## Pré-requisitos de execução (P8) — checklist assinado
- [ ] Caminho absoluto conferido · [ ] Nenhum processo usando · [ ] Elevação obtida · [ ] Só a categoria prevista
- Autorizado por: <quem responde pela máquina> · <AAAA-MM-DD HH:MM> · janela: <início–fim> · fora do escopo: <caminho>

## Execução (P9 / P10)
- Livre antes <n> às <HH:MM:SS> · depois <n> às <HH:MM:SS> · delta <n>
- Alvo ausente: <sim/não> · resíduo do mesmo tipo: <encontrado/não>
- Preservado: <o que ficou> · Como repor: <fonte ou comando>
- Não foi feito: <pendência declarada | nada>

## Prova (P11)
- Evidência: <log, hash ou listagem> · Anexado em: <RELATORIO_FINAL.md>
```

**Onde os artefatos ficam** — diretório de trabalho fora do volume analisado. **Padronize o nome do documento de prova:** `EXECUCAO-<AAAA-MM-DD>-<alvo>.md`, sempre — documento de execução com quatro nomes diferentes não é encontrável.

```
<projeto>/
├── analise/RELATORIO_FINAL.md     síntese + plano em fases + riscos + limitações
├── analise/<area>/RESUMO_<X>.md   medição e reconciliação daquela área
├── analise/<area>/PLANO_<x>.md    plano por níveis + "como repor" + comandos
├── analise/<area>/EXECUCAO-<AAAA-MM-DD>-<alvo>.md   documento de prova (P11)
├── dados/*.csv                    top_level, big_files, inventário, manifesto
└── anexo no RELATORIO_FINAL.md    ação → liberado → evidência + pendências
```

## 9. Anti-padrões — o que já custou tempo

1. **Confiar em log de limpeza anterior sem conferir o disco.** O log registra a intenção; o disco registra o efeito — e os dois divergem com mais frequência do que se supõe.
2. **Apagar ou desidratar a única cópia.** Arquivo fora do índice de sincronização é única cópia, mesmo que a pasta pareça sincronizada.
3. **Chamar heurística de "verificado".** Nome+tamanho é provável; só hash é verificado.
4. **Automatizar descarte de "duplicata" por nome.** Já apagou peça que não era duplicata porque o nome coincidia.
5. **Usar a Lixeira como quarentena.** Ela tem limite por volume e descarta silenciosamente o excedente — use pasta de quarentena.
6. **Dois jobs disputando os mesmos arquivos.** Recompressão e transferência simultâneas corrompem a medição e o resultado.
7. **Atribuir a si mesmo o resultado de sessão concorrente.** O ganho foi do outro job; o relatório precisa dizer isso.
8. **Medir "livre" uma vez e usar o número o dia inteiro.** O espaço livre varia com atividade de fundo — meça no instante de cada execução.

## 10. Antes de declarar pronto

1. Escopo, modo e exclusões declarados; **nada foi hidratado** na análise.
2. Medição com **data/hora e host**; unidade de medida explícita.
3. Reconciliação fechada: residual explicado e **percentual do usado justificado**.
4. Pastas não medidas listadas, com o motivo (acesso negado, em uso, caminho longo).
5. Todo grupo de duplicados tem rótulo de confiança — nenhum "verificado" sem hash.
6. Todo alvo tem faixa de risco; as opções destrutivas vêm **depois** das reversíveis.
7. Checklist de execução cumprido: caminho absoluto, nenhum processo usando, elevação, só a categoria prevista.
8. Delta medido antes e depois, com hora e segundos, e reconciliação do ganho.
9. Verificação pós-execução feita — inclusive de resíduos do mesmo tipo.
10. Documento de execução no padrão de nome, com `autorizado por` e timestamp, anexado ao relatório-mãe.

> Skill irmã: `registro-de-execucao` — o artefato P11 desta skill segue aquele molde. Para transformar um achado da análise em trabalho, `backlog-tecnico`.
