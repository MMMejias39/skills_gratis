---
name: registro-de-execucao
description: Documento de prova para ação irreversível já autorizada e executada — medição antes e depois, o que foi removido com "como repor", o que permaneceu, verificações e o que não foi feito. Carregar ANTES de apagar, mover, migrar ou reinstalar em massa, ou antes de declarar concluída uma operação destrutiva.
---

# Registro de execução

Revisado em: 2026-11-30

Toda operação destrutiva autorizada termina em dois artefatos: o resultado e a **prova** do resultado. O segundo é o que falta na maioria das execuções — e é o único que permite responder, semanas depois, "o que exatamente saiu daqui e o que você deixou de propósito?".

**Escopo negativo:** esta skill trata do *documento de registro*, a prova que fecha a execução. A análise, o plano por risco, a autorização e a medição são de `auditoria-limpeza-disco`, que aponta para cá como o artefato final de cada execução: **carregue-a antes desta** e volte aqui só depois de executar. Para o que o registro revelar como pendência, `backlog-tecnico` vem depois.

## 1. Use quando / Não use quando

- **Use quando** apagar, mover, migrar, reinstalar ou rebaixar de forma irreversível — em qualquer volume.
- **Use quando** a operação já foi autorizada e executada, e alguém vai querer conferir depois.
- **Não use** para ação reversível e trivial: um registro desproporcional deixa de ser lido.
- **Não use** antes da autorização: o registro documenta execução, não substitui o pedido — para pedir, planejar e autorizar, `auditoria-limpeza-disco`.

## 2. Entradas / pré-requisitos

- A **medição de antes**, feita antes da ação, com data e hora — o protocolo está em `auditoria-limpeza-disco`.
- A ferramenta usada e se houve elevação de privilégio.
- O critério de "descartável" de cada item removido, e como ele volta.
- Acesso ao ambiente depois, para medir o estado final.
- Se faltar alguma, escreva **não medido** com o motivo; nunca preencha por estimativa.

## 3. Intenção não é resultado

Um log de exclusão diz o que **foi pedido** para apagar. Ele não diz o que saiu do disco. Os dois divergem com frequência: limite de lixeira, arquivo em uso, caminho duplicado, permissão negada. Por isso o registro exibe os dois números que o protocolo mediu e verifica o efeito — não a intenção.

**Corolário:** se o "depois" não fechar, isso é achado do registro, não detalhe a arredondar. A explicação pode vir do protocolo; a omissão, nunca.

## 4. Os sete blocos

| Bloco | Responde |
|---|---|
| **Cabeçalho** | quando, quem pediu, o quê, com que ferramenta e privilégio |
| **Antes → depois** | o número medido dos dois lados, com hora |
| **O que saiu** | item, tamanho e **como repor** |
| **O que ficou** | inventário do que permaneceu, de propósito |
| **Como repor** | passos numerados para voltar ao estado anterior |
| **Verificação** | o que foi conferido depois, e o resultado |
| **Observações** | o que poderia ter saído e não saiu; por que a medição variou |

## 5. Como preencher cada linha

- **Verbo de efeito, no passado, com número.** "Removidos 1.842 arquivos de cache, 28,1 GiB" — não "limpeza realizada". A segunda frase vale igual para 10 MB e para 10 TB.
- **Número com unidade, hora e instrumento na mesma linha.** "28,1 GiB às 10:05, lidos com `df`" é conferível; "bastante espaço" não é.
- **Toda afirmação tem a linha de evidência correspondente** — o comando e a saída em Verificação, ou "não medido" com o motivo. Sem isso, o registro é declaração.
- **O que ficou entra com tamanho e motivo.** "Preservado porque é a única cópia" é argumento; "preservado" sozinho não prova que o escopo foi respeitado.
- **Caminho relativo ao escopo do cabeçalho.** "Cache de pacotes", não o caminho completo: o documento circula fora da máquina.

## 6. Template

```markdown
# Execução — <operação>

- **Data/hora:** AAAA-MM-DD HH:MM
- **Solicitação:** <quem pediu> — "<o pedido, entre aspas>"
- **Método:** <ferramenta> · <elevação usada, se houve>
- **Preservado:** <o que foi explicitamente mantido>

## Antes → depois

| Métrica | Antes (HH:MM) | Depois (HH:MM) | Diferença |
|---|---|---|---|
| <espaço / contagem / versão> | | | |

## O que saiu

| Item | Tamanho | Critério de descartável | Como repor |
|---|---|---|---|
| <item> | <GB> | <de onde se sabe que é reposto> | `<comando ou link>` |

## O que ficou (de propósito)

```text
<árvore resumida com tamanho>
```

## Como repor

1. <passo> — `<comando>`
2. <passo>

## Verificação pós-execução

- `<comando>` → `<saída>`
- Reconcilie o ganho: <medição> × <o esperado> — <explicação da diferença>

## Observações

- <o que poderia ter sido removido e não foi, e por quê>
- <variação de medição causada por atividade de fundo>

> Nenhuma credencial, token ou senha aparece neste documento.
```

## 7. Regras do registro

- **O que esta skill não reescreve:** medir no mesmo instrumento, reconciliar o ganho, exigir prova de outra cópia e manter segredo fora do documento são invariantes de `auditoria-limpeza-disco` — o registro consome o resultado delas e não abre uma segunda versão da regra.
- **"Como repor" é por item, com comando testado.** Um comando genérico no fim não ajuda quando só um item precisa voltar.
- **Verificação é comando + saída, não adjetivo.** "Conferido" não se audita; a listagem que mostra o alvo ausente, sim.
- **Uma operação, um registro.** Três execuções no mesmo arquivo contaminam o "como repor" de uma com o da outra.
- **O registro não julga a decisão.** Ele diz o que foi decidido e por quem; se valia a pena é assunto do relatório-mãe.

## 8. Anti-padrões — o que já custou tempo

1. **Registrar intenção como resultado.** O log diz "deletado"; o arquivo está lá. Já aconteceu em escala — milhares de caminhos "removidos" e ainda no disco.
2. **Ganho escrito antes de medir.** O número vira expectativa e ninguém confere depois.
3. **Medir sem hora.** A variação de fundo é confundida com resultado da ação.
4. **"Repor" sem passos.** Quem precisa do arquivo de volta não tem por onde começar.
5. **Omitir o que ficou.** O inventário do que permaneceu é o que prova que a operação respeitou o escopo.
6. **Colar credencial no documento.** Transforma o registro em vazamento permanente.
7. **Não verificar depois.** Sem verificação, o registro é declaração — e declaração não se audita.
8. **Registro redigido de memória, dias depois.** O número vira lembrança e o "como repor" vira invenção; o documento perde a única qualidade que tinha, que era ser conferível.

## 9. Antes de declarar pronto

1. Os sete blocos estão presentes — cabeçalho e seis seções, na ordem do template: `grep -nE '^## ' registro.md` lista `Antes → depois`, `O que saiu`, `O que ficou`, `Como repor`, `Verificação pós-execução` e `Observações`.
2. Nenhum placeholder sobrou: `grep -nE '<[^>]+>' registro.md` sai vazio.
3. Duas medições com hora: `grep -oE '\((0[0-9]|1[0-9]|2[0-3]):[0-5][0-9]\)' registro.md | wc -l` retorna pelo menos 2.
4. Nenhuma célula de tabela vazia: `awk -F'|' '$1=="" && $NF=="" && NF>=5 {for(i=2;i<NF;i++) if ($i ~ /^[[:space:]]*$/) print NR": coluna "i}' registro.md` sai vazio — o filtro `NF>=5` restringe o teste a linhas de tabela com 3+ colunas, sem tocar na árvore `|--` do bloco "O que ficou".
5. Todo item removido tem comando de reposição: `awk -F'|' '$1=="" && $NF=="" && NF>=6 && $5 ~ /^[[:space:]]*$/ {print NR}' registro.md` sai vazio — `NF>=6` exige 4+ colunas, então só a tabela "O que saiu" é varrida e a mesma árvore `|--` não vira achado.
6. A verificação traz comando e saída: `awk '/^## Verificação/,/^## Observações/' registro.md | grep -c '→'` retorna pelo menos 1.
7. Nenhum valor de segredo: `grep -inE '(senha|token|api[_-]?key|secret)[[:space:]]*[:=]' registro.md` sai vazio.
8. O ganho foi reconciliado e a diferença tem linha de explicação: `awk '/^## Observações/{f=1;next} f && /^- /{n++} END{print n+0}' registro.md` retorna pelo menos 1.

> Skills irmãs: `auditoria-limpeza-disco` — carregue antes, é o protocolo que mede, autoriza e explica o ganho; `backlog-tecnico` — carregue depois, quando um achado do registro virar item com par Gap/Verificação.
