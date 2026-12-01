---
name: licoes-aprendidas-do-git-log
description: Método de reconstrução de lições e decisões a partir do histórico git — inventário de commits, tags e reverts, separação obrigatória entre observação e inferência, mapa N:M entre bloco e commit, e registro que retifica sem apagar o que já circulou. Carregar ANTES de escrever changelog, ADR retroativa ou post-mortem colhido do log de commits, ou antes de corrigir um registro histórico que outras pessoas já leram.
---

# Reconstruir lições e decisões a partir do histórico git

Revisado em: 2026-11-30

Estas regras vêm de um repositório que mantinha três registros do próprio
passado: um changelog com origem, verificação e commit por bloco; um arquivo de
resultados negativos com as tentativas descartadas e os números que as
descartaram; e notas de sessão que envelhecem. Os três discordavam entre si —
documento dito sincronizado cujo artefato tinha outro tamanho, item listado como
pendente e já entregue, contagem de testes citada meses depois como se fosse de
hoje. A falha que gerou o método foi tratar um desses registros como prova do
estado do código: registro é fonte datada, com autor e interesse.

**Escopo negativo:** cobre *ler o histórico e escrever o registro*. Não define
convenção de mensagem de commit nem fluxo de publicação, e não substitui ler o
código ou rodar a suíte quando a pergunta é o estado atual. Lição que vira
decisão: carregue `adr-ptbr`; que vira trabalho: `backlog-tecnico`.

## 1. Use quando / Não use quando

- **Use quando** for explicar por que uma decisão foi tomada e a resposta só
  existe no repositório: changelog, ADR retroativa, post-mortem, handoff.
- **Use quando** herdar um repositório e precisar saber o que já foi tentado,
  abandonado ou corrigido sem apagar o que já circulou.
- **Não use quando** a pergunta for "como o código está agora" (leia o código e
  rode a suíte) ou quando o objetivo for arrumar a história, que a seção 8
  proíbe: o log diz o que alguém achou que mudou.

## 2. Entradas / pré-requisitos

- **Clone com histórico completo** (sem `--depth`, sem espelho achatado): clone
  raso perde as tentativas abandonadas, que são o material mais caro. Histórico
  linearizado se declara na primeira linha.
- **Acesso de leitura apenas.** Tag, branch, revert e rebase exigem pedido
  explícito de quem é dono do repositório.
- **Lista de releases** (`git tag --list`) e o artefato versionado à mão, para
  conferir contagem e versão na fonte, não no documento anterior.
- **Faltando sha para uma afirmação, a entrada nasce com "sem sha"** — preencher
  por semelhança de título é o erro que o resto da skill impede.

## 3. Inventário antes de interpretar

- **Leia a cronologia real** — `git log --reverse --format='%h %ad %s'
  --date=short` — e o que não está na linha principal com
  `git log --all --graph --decorate --oneline`.
- **Comece pelos reverts** (`git log --grep='revert' -i --format='%h %s'`): um
  revert é lição já paga. O reflog é a memória do resto: `git reflog --date=iso`.
- **Resolva a tag para o commit antes de citá-la:** `git rev-list -n1 <tag>`
  pode devolver commit que não é HEAD nem o mais recente.
- **`git show --stat` é resumo; o diff é a evidência** — e `git show -w <sha>`
  separa mudança real de reformatação, que esconde qual linha carregava a
  decisão.

## 4. Observação × inferência — cada frase com etiqueta

- **Toda entrada tem dois blocos separados: "o que o repositório mostra" e "o
  que eu concluo".** Misturar transforma palpite em fato na primeira leitura.
- **A mensagem de commit é alegação, não observação.** Um commit que diz
  "corrige" pode só ter renomeado variável; "quem escreveu queria…" só entra com
  fonte datada — caso contrário é inferência, com nível de confiança.
- **Observação só vale se distinguir os dois resultados possíveis.** Teste que
  inicializa o valor com zero não separa "escreveu zero" de "não escreveu" — foi
  assim que um diagnóstico "não funciona" foi publicado, errado em três pontos.
- **Registre a previsão junto do resultado.** Sem a hipótese escrita na época não
  há como saber se o desfecho a confirmou — e previsões confiantes que acertaram
  o alvo mas superestimaram o peso ficam invisíveis.

## 5. Bloco de trabalho × commit: relação N:M

- **Não force um commit por entrada, e cite o sha de cada parte com o que ela
  carrega.** Um sha pode carregar duas entregas e uma entrega dois commits;
  assumir 1:1 perde metade do rastro e inventa agrupamento.
- **Separe "entregue" de "publicado".** Commit local, push e tag são três
  estados distintos; "publicado" apoiado só no commit é falso.
- **Feche o bloco no mesmo commit que alinha versão, manifesto e registro.**
  Versão marcada depois, ou aplicada retroativamente a commits antigos, cria um
  intervalo em que o repositório mente sobre si mesmo.
- **Só feche o que está fechado.** Decisão pendente e medida não feita ficam com
  o identificador e a palavra "aberto"; tirá-las do backlog apaga o lembrete.

## 6. Datação da evidência

- **Verificação antiga não se promove a verificação de hoje.** Datas e testes de
  um bloco antigo são o que foi registrado **na época**; escreva "não
  reexecutado" quando for o caso — quem descobre sozinho a diferença perde a
  confiança no documento inteiro.
- **Número sem data e sem sha vira folclore.** "A suíte tem 103 testes" foi
  verdade num instante; se a contagem de hoje é outra, o erro é do registro.
- **Versão medida em checkout separado atribui ao código uma diferença que era
  do ambiente** — compare no mesmo momento e no mesmo ambiente.

## 7. Retificação e resultado negativo

- **Corrija por acréscimo datado, nunca editando o parágrafo antigo.** Apagar a
  conclusão anterior esconde que ela existiu, e quem leu a primeira versão nunca
  encontra a retratação.
- **Retificação nomeia o que estava errado, um a um.** "O registro estava errado
  em três pontos" é o que salva o caso: configuração não consultada, layout
  trocado, marcador que não provava escrita. Correção vaga não evita a recaída.
- **Diga o que a retificação muda e o que não muda, e guarde o caminho
  descartado com o sha e o número que o condenou.** O veredito pode ficar de pé
  e só a magnitude mudar; publicar apenas o que deu certo falsifica a taxa real.

## 8. Fronteira de permissão — não reescrever a história

- **Nada de `rebase`, `amend`, `filter-branch`, `cherry-pick` em histórico já
  compartilhado, nem `push --force`, sem pedido explícito.** O sha é a chave que
  registros, issues e mensagens citam; reescrever invalida tudo que aponta nele.
- **Marco se marca com tag nova no commit certo, não com história arrumada** —
  criar a tag no commit verificado, após autorização, e nunca reescrever para o
  commit "ficar" na versão desejada.
- **Leitura não deixa rastro; escrita exige o "sim" na hora.** Entrada assinada
  por outra pessoa é retificada com quem retificou e por quê.

## 9. Template — a entrada do registro

```markdown
## <ID do bloco> — <lição ou decisão em uma linha>
- **Commits:** `<sha-curto>` (<data ISO>, "<mensagem literal>")
  <+ `<sha2>` — o que este carrega que o primeiro não carrega>
- **Observação** *(o que o repositório mostra)*:
  - mudança: <arquivos tocados e o que mudou, factual, uma frase>
  - estado medido: `<comando>` → `<saída resumida>` em <AAAA-MM-DD>
- **Inferência** *(o que concluo)*: <causa ou motivo atribuído>
  - confiança: <alta | média | baixa> — base: <diff | teste | relato | nada>
- **Verificação na época:** <o que foi executado> em <AAAA-MM-DD>
  — <reexecutado em <AAAA-MM-DD> | **não reexecutado**>
- **Decisão:** <o que ficou valendo> — efeito: <mantido | revertido | parcial>
- **Descartado:** `<sha ou branch>` — condenado por <número ou observação>
- **Em aberto:** <pergunta sem resposta e o que faltaria medir>
- **Fonte:** <commit | mensagem | documento datado | relato de quem decidiu>
```

## 10. Anti-padrões — o que já custou tempo

1. **Escrever a história a partir de `git log --oneline`.** Título é a versão de
   quem commitou, não o que o diff fez; o registro herda o erro e o propaga.
2. **Apresentar verificação antiga como atual.** O leitor conclui que a suíte
   passou agora; quando quebra, a suspeita cai na mudança seguinte.
3. **Forçar um commit por bloco.** Dois blocos no mesmo sha: o segundo perde o
   rastro; um bloco em dois commits: a entrada cita metade da mudança.
4. **Corrigir o registro editando o parágrafo.** Some a evidência de que a
   conclusão mudou, e a retratação não chega a quem leu a versão anterior.
5. **Registrar só o que deu certo.** A taxa de sucesso fica falsificada e os
   becos sem saída são retentados com o mesmo custo.

## 11. Antes de declarar pronto

1. Cada sha citado existe: `git cat-file -t <sha>` devolve `commit`, e
   `git log -1 --format='%h %ad %s' --date=iso-strict <sha>` confere data e
   mensagem. Nenhum órfão:
   `for s in $(grep -oE '[0-9a-f]{7,40}' <registro>); do git cat-file -e "$s" || echo "órfão: $s"; done`.
2. Cada entrada tem as etiquetas **Observação** e **Inferência**, e toda
   inferência traz nível de confiança; `grep -nE 'provavelmente|deve ter|queria'
   <registro>` não devolve nenhuma linha fora de inferência.
3. Toda linha de verificação traz data e comando; as não reexecutadas dizem
   **não reexecutado**: `grep -c 'não reexecutad' <registro>` bate com o número
   de entradas históricas.
4. `git rev-list -n1 <tag>` devolve o commit que a entrada nomeia, e
   `git log --grep='revert' -i --format='%h %s'` — cada revert aparece no
   registro com o número que o condenou.
5. Contagem, versão ou tamanho citados foram medidos no artefato nesta sessão;
   `git status --porcelain` só mostra o arquivo de registro, e nenhum commit,
   tag ou branch foi criado sem pedido explícito.
