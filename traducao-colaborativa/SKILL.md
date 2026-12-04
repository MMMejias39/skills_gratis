---
name: traducao-colaborativa
description: Bloco de estado por idioma com fila de prioridade, três caminhos de custo, piso de qualidade em cinco campos e checklist de conclusão — tradução colaborativa de acervo multilíngue. Carregar ANTES de abrir a tradução de um idioma novo, ou antes de marcar um idioma como traduzido ou revisado.
---

# Tradução colaborativa com piso de qualidade

Revisado em: 2026-11-29

Extraído de dois documentos do mesmo acervo multilíngue: o guia que prometia vinte idiomas em quinze minutos cada e o processo vivo do idioma, que registrava versão, data e validação pendente. A falha que estas regras corrigem: vinte pastas criadas, nenhum texto traduzido, e dois documentos discordando sobre o estado do mesmo idioma.
Não coberto aqui: a redação do texto no idioma-base (traduzir texto ruim só multiplica o defeito) e a política de licença e citação do acervo, que é regra separada; esta skill apenas impede que a tradução quebre o que já está declarado.

## 1. Use quando / Não use quando

- **Use quando** for abrir a tradução de um idioma que ainda só tem pasta, ou decidir qual idioma entra primeiro na fila.
- **Use quando** for fechar um idioma e declarar estado (`traduzido` ou `revisado`) em algum índice.
- **Não use quando** o trabalho for melhorar a redação do texto no idioma-base — nesse caso, `redacao-tecnica`.
- **Não use quando** a dúvida for sobre licença, crédito de fonte ou permissão de reuso — nesse caso, `triagem-de-licenca-para-acervo`.

## 2. Entradas / pré-requisitos

- Versão identificável do texto-fonte: nome do arquivo e versão ou data — sem isso não há como provar de que a tradução é cópia, nem detectar que ela envelheceu.
- Glossário fechado: os termos canônicos que atravessam o acervo e os blocos que ficam idênticos em todos os idiomas. Se não existir, feche-o no idioma-base antes do primeiro arquivo traduzido.
- Lista declarada dos arquivos que compõem um idioma mínimo — no acervo de origem, três (apresentação, primeiro uso, manifesto). O número muda por acervo: declare o seu e não o amplie no meio.
- Um único lugar onde o estado por idioma é escrito. Se já houver dois, escolha um como fonte e faça o outro apontar para ele.
- Se não houver revisor humano disponível, o idioma publica como `traduzido` — nunca como `revisado`.

## 3. Prioridade — feche um idioma por vez

- **Escreva a fila uma vez, numerada, e trate-a como compromisso.** O acervo de origem ordenou por alcance (chinês, hindi, árabe, russo, japonês) e declarou a fila em blocos. Reordenar é mudar escopo: registre com data, não decida de novo a cada dia.
- **Um idioma por vez, do primeiro ao último, até ter estado escrito.** Abrir vinte de uma vez produziu vinte pastas vazias: o mesmo esforço rende vinte idiomas a 20% e nenhum utilizável.
- **Não abra o próximo idioma antes de o anterior ter estado e pendências escritas.** "Estado escrito" não é "revisado" — um idioma `traduzido` com pendência declarada libera a fila; um idioma sem estado a bloqueia.
- **Prioridade é alcance, não facilidade.** Se a escolha for por quem está disponível hoje, chame isso de manutenção e mantenha a fila de alcance intacta — senão os idiomas de maior público nunca chegam.

## 4. Três caminhos, três custos — escolha antes de começar

- **Caminho A — máquina + revisão humana.** O guia-fonte declara 85–90% em minutos por arquivo. Aceitável na apresentação e no material de divulgação, com duas condições: glossário fechado e os cinco campos da seção 5 conferidos a mão.
- **Caminho B — tradutor dedicado.** Uma pessoa que conhece o idioma trabalha termo a termo, a partir do original ou de rascunho de máquina, no próprio ritmo. Custo em horas; aceitável quando há leitores para o idioma mas nenhuma comunidade nativa disponível — e o campo `revisor` continua `pendente`.
- **Caminho C — falante nativo.** Custo maior: o guia-fonte pede duas ou três pessoas para uma revisão de meia hora. Obrigatório quando o texto tem nuance cultural, quando o idioma é de comunidade com histórico de apropriação, ou quando o material é o primeiro contato do leitor com o projeto — aí máquina é rascunho, não entrega.
- **Registre o caminho no bloco de estado, não na memória.** Sem isso o próximo colaborador repete o trabalho no caminho mais caro, ou "melhora" saída de máquina achando que era revisão.

## 5. Piso de qualidade — declarado, não perfeito

- **Declare o piso com número e lista, no idioma-base.** O acervo de origem aceitava acima de 80% das palavras, significado geral correto e markdown intacto. Piso declarado é o que permite recusar um arquivo e o que tira a discussão do terreno do gosto.
- **Cinco campos nunca erram, em nenhum caminho: nome próprio, termo canônico, número, licença, link.** Um erro em qualquer um invalida o arquivo inteiro, mesmo com 95% do texto bom — número trocado vira informação falsa, link trocado quebra a fonte, licença trocada muda o direito de reuso.
- **Termo canônico já foi decidido; a tradução não decide de novo.** No acervo de origem, uma raiz inexistente nasceu de uma letra trocada e se propagou por vários arquivos. Achou o termo errado? A correção é no glossário, no idioma-base, datada — não no arquivo traduzido.
- **Bloco canônico atravessa a tradução sem ser traduzido.** Estrutura de comentário, identificador e chave ficam idênticos na letra; só o texto ao redor muda. Traduzir a chave deixa o documento procurando uma âncora que não existe.
- **Imperfeito publicado vence perfeito esperando — desde que o estado diga que é imperfeito.** A regra do acervo de origem era explícita: primeiro existir, depois refinar. O que não se admite é publicar imperfeito chamando de revisado.

## 6. Estado — estrutura criada, traduzida e revisada são três coisas

- **Só existem três rótulos: `estrutura-criada`, `traduzido`, `revisado`.** `estrutura-criada` é pasta e arquivos copiados com zero texto na língua-alvo; `traduzido` é texto na língua-alvo com o piso conferido; `revisado` é uma pessoa que lê o idioma e assina.
- **"Completo" não é estado — é o rótulo que esconde qual dos três é.** No acervo de origem, um documento marcava o mesmo idioma como "em tradução" e outro como "em estrutura, falta tradução", e nada dizia qual valia.
- **Tradutor automático não assina revisão.** O campo `revisor` recebe nome de pessoa que leu o texto na língua-alvo. Nome de ferramenta ali transforma `traduzido` em `revisado` falso; a ferramenta vai em `caminho`, nunca em `revisor`.
- **Toda mudança de estado leva data.** O processo do idioma registrava cada versão com data e o campo de validação em `pendente` — foi o que permitiu saber depois o que nunca tinha sido validado.
- **A tradução aponta para a versão da fonte.** Fonte nova com tradução apontando para versão antiga é divergência silenciosa: reabra a pendência de conferência antes de dizer que o idioma está em dia.

## 7. Template — bloco de estado de um idioma

```yaml
# um bloco por idioma, no lugar único de estado
idioma: <nome no próprio idioma (nome em português)> (<código>)
arquivo: <dir-idiomas>/<código>/<arquivo>
estado: <estrutura-criada | traduzido | revisado>
fonte: <arquivo-fonte> @ <versão ou data da fonte>
caminho: <maquina+revisao | tradutor-dedicado | falante-nativo>
revisor: <nome de quem leu na língua-alvo | pendente>
data: <AAAA-MM-DD da última mudança de estado>
pendencias:
  - <o que falta, com arquivo ou termo nomeado>
```

## 8. Anti-padrões — o que já custou tempo

1. **Traduzir a apresentação antes de fechar o glossário.** O termo canônico acaba decidido no meio da tradução, e os arquivos já publicados passam a divergir do seguinte — refazer custa mais do que teria custado fechar o glossário.
2. **Deixar idioma meio-traduzido sem estado.** A pasta existe e o índice diz "em tradução"; semanas depois ninguém sabe se falta um arquivo ou todos, e dois colaboradores traduzem o mesmo arquivo.
3. **Traduzir termo canônico do projeto.** Chave, identificador e nome próprio traduzidos quebram a âncora que mantém o significado igual em todos os idiomas: o texto fica bonito e o documento deixa de casar com o original.
4. **Deixar a ferramenta assinar a revisão.** `revisor:` com nome de tradutor automático fecha o ciclo sem ninguém ter lido; o idioma entra no índice como revisado e o erro de sentido só aparece no leitor.
5. **Abrir vinte idiomas no mesmo dia.** Produz vinte idiomas a 20% e nenhum terminado, e a fila por alcance nunca fecha o primeiro item.
6. **Copiar a estrutura e anunciar como idioma pronto.** Pasta com arquivos no idioma-base conta como progresso na contagem e como zero para o leitor — é a origem exata do "vinte idiomas com pasta pronta" sem tradução.

## 9. Antes de declarar pronto — checklist por idioma

1. `ls <dir-idiomas>/<código>/` lista exatamente os arquivos-base declarados e nenhum rascunho.
2. Blocos canônicos idênticos à fonte: `diff <(grep -oE '^[[:space:]]*\[[A-Za-z0-9_-]+:[^]]*\]' <fonte> | sort) <(grep -oE '^[[:space:]]*\[[A-Za-z0-9_-]+:[^]]*\]' <arquivo-traduzido> | sort)` sai vazio.
3. Números idênticos, como multiconjunto: `diff <(grep -oE '[0-9]+([.,][0-9]+)?' <fonte> | sort) <(grep -oE '[0-9]+([.,][0-9]+)?' <arquivo-traduzido> | sort)` sai vazio.
4. URLs idênticas e na mesma quantidade: `diff <(grep -oE 'https?://[^ )]+' <fonte> | sort) <(grep -oE 'https?://[^ )]+' <arquivo-traduzido> | sort)` sai vazio.
5. Licença presente e igual: `grep -c '<licença>' <fonte>` e `grep -c '<licença>' <arquivo-traduzido>` dão o mesmo número, maior que zero.
6. Estrutura markdown intacta: `grep -c '^#' <fonte>` e `grep -c '^#' <arquivo-traduzido>` dão o mesmo número.
7. Nenhuma ferramenta no campo revisor: `grep -inE 'revisor:.*(tradut|google|deepl|maquina|máquina|auto)' <arquivo-de-estado>` sai vazio.
8. Estado do bloco e estado do índice batem: `grep '<código>' <indice-de-idiomas>` mostra o mesmo rótulo do campo `estado`.
9. `grep -c 'estado: revisado' <arquivo-de-estado>` só dá resultado com `revisor:` preenchido com nome de pessoa no mesmo bloco.
10. `git status --porcelain` mostra mudança só na pasta do idioma, no índice e no arquivo de estado.
11. Commit sem rodapé de atribuição: `git log -1 --format=%B | grep -iE 'co-authored|generated|session:'` sai vazio.

## 10. Exemplo aplicado

```yaml
idioma: 中文 (chinês simplificado) (zh)
arquivo: idiomas/zh/README.md
estado: traduzido
fonte: README.md @ 2026-10-09
caminho: maquina+revisao
revisor: pendente
data: 2026-10-09
pendencias:
  - revisão por falante nativo de zh ainda não agendada
  - conferir os blocos canônicos com o item 2 do checklist
```

Por que este bloco está como `traduzido` e não como `revisado`: existe pasta, existe texto na língua-alvo e os cinco campos foram conferidos, mas ninguém que lê chinês assinou — então o estado é `traduzido` e a pendência nomeia o que falta. O índice de idiomas repete exatamente `traduzido`; se ele disser "em tradução" ou "completo", o item 8 do checklist falha.
