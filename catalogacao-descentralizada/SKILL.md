---
name: catalogacao-descentralizada
description: Ficha de metadados em texto puro, regra de índice replicado e checklist de verificação de links vivos — catalogação de acervo aberto sem curador central. Carregar ANTES de catalogar um item novo no acervo, ou antes de auditar um índice que já está em circulação.
---

# Catalogação descentralizada — ficha em texto puro, índice replicado, busca sem patrocínio

Revisado em: 2026-11-29

Extraído de um desenho de catalogação para um acervo que replicava documentos e ainda assim não deixava ninguém achar nada: replicação, hash e histórico funcionavam, e a informação continuava "perdida no ar". Esta skill cobre ficha, índice, busca, taxonomia e rotulagem; não cobre replicação, hash nem espelhamento — a parte de espelho e de cópia adormecida está em `preservacao-3-2-1`, e a de licença em `triagem-de-licenca-para-acervo`. Carregue esta primeiro; aquelas, ao decidir onde o item passa a viver.

## 1. Use quando / Não use quando

- **Use quando** for catalogar um item novo (documento, artigo, dado, código, acervo) num acervo colaborativo.
- **Use quando** precisar auditar ou regenerar um índice que já circula, ou decidir se um item pode ser espelhado, somente citado ou recusado por licença.
- **Não use quando** a pergunta for espelho, cópia adormecida ou conferência de hash — isso é `preservacao-3-2-1`.
- **Não use quando** o acervo for privado, com taxonomia oficial fechada e curador único: aqui o tema é vocabulário acordado, e misturar os dois modelos produz duas versões do mesmo item.

## 2. Entradas / pré-requisitos

- O item, ou uma referência estável para ele: URL original, identificador e, quando existir, DOI.
- Vocabulário de temas corrente, versionado, com uma linha por termo e a data da última alteração.
- Autor ou instituição responsável, com o nome como está na fonte, e a data em que a fonte foi conferida.
- Se faltar licença, marque `licenca_status: incerta` e trate como proibido espelhar; permissão não se presume por omissão.
- Se faltar URL original, o item não entra: só aceite registro com link vivo ou com a fonte declarada (papel, acervo offline, contato institucional).

## 3. Ficha em texto puro — YAML no topo, legível por humano e por máquina

- **A ficha mora no topo do próprio item, em YAML, nunca dentro de um banco.** Editor de texto lê, planilha importa, script parseia. Ficha que só existe numa plataforma deixa de existir no dia em que a plataforma muda de termos.
- **Um campo por linha, nome estável, sem abreviação criativa.** O nome do campo é contrato: `TIT`, `TITULO` e `title` no mesmo acervo não exportam e quebram a geração do índice.
- **Mapeie os nomes para Dublin Core e exporte por CSV/OAI-PMH.** Campo sem correspondência em padrão aberto costuma ser campo inventado, e campo inventado não sobrevive à troca de ferramenta.
- **Toda ficha carrega autor/instituição, URL original e data de verificação.** A cópia de preservação pode dormir; o crédito e o link original, não. Citar a fonte é prática do acervo mesmo quando a licença não exige.
- **Licença é campo de valor fechado, com status ao lado.** `CC0`, `CC-BY`, `CC-BY-SA`, `dominio-publico`, `mista`, `reservado`, `incerta`; "ver no site" não é valor, é a ausência do dado com aparência de preenchimento.

## 4. Índice replicado, não banco central

- **O índice é derivado das fichas, nunca fonte primária.** Gere-o por script a partir das fichas; índice editado à mão deriva delas em semanas e passa a afirmar sobre o item o que a ficha não diz.
- **Texto puro separável e versionado.** CSV/TSV cabe em anexo, pendrive, impressão e diff; qualquer pessoa sugere uma linha e cada versão nova recebe nome novo, sem sobrescrever a anterior.
- **O índice também carrega URL original e data de verificação, coluna a coluna.** Quem lê só o índice — e quase todo mundo lê só o índice — precisa chegar ao item sem abrir a ficha.
- **Qualquer pessoa cataloga o próprio item e sugere catalogação do alheio: sugere, não sobrescreve.** Sem catalogador central, a adição não trava; a sugestão entra no histórico e o ID permanece.
- **ID é imutável e não reutilizado.** Reindexar, renomear título ou corrigir tema não troca o ID — trocar ID quebra relacionamento, citação e hash de uma vez.

## 5. As cinco rotas de busca — todas gratuitas, nenhuma patrocinada

- **Toda busca precisa funcionar por título, por tema, por autor/fonte, por data e por texto livre.** São cinco rotas, e nenhuma pode depender de infraestrutura central: rota que exige serviço próprio elimina quem está offline, e o leitor sem internet é caso real, não hipótese.
- **`grep -ri "<termo>" <pasta>` cobre a rota mais cara com custo zero.** Funciona em terminal, offline e em qualquer sistema; é a última rota que sobra quando todo o resto cai.
- **Nenhuma rota aceita posição paga ou patrocinada disfarçada de resultado.** Ordenação que mistura pago com orgânico transforma o acervo em vitrine: o item de licença aberta some da primeira página e a pessoa deixa de confiar até nos resultados bons.
- **Nenhuma rota cobra por conteúdo que já é de todos.** Cobrar por domínio público contradiz a razão de o acervo existir; se o acesso depender de camada paga de terceiro, registre isso no campo de licença em vez de esconder atrás do link.
- **Toda rota devolve o item com autor, URL original e data de verificação.** Resultado sem esses três campos é link solto, e link solto não é citação.

## 6. Tema é vocabulário acordado, não hierarquia imposta

- **O tema é lista aberta de termos, versionada; ninguém é dono de um tema.** A árvore é visão gerada a partir do vocabulário, não estrutura de armazenamento: se a hierarquia for o armazenamento, mover um tema reescreve o acervo e o item deixa de ser achável no caminho antigo.
- **Um tema principal por item; tema secundário e tags são livres.** Tema principal único evita que o mesmo item apareça em cinco lugares e fragmente a contagem de cada tema.
- **Declare as facetas em que a busca filtra** — tema, tipo, idioma, qualidade, região/contexto — e não abra faceta que ninguém mantém: faceta com campo vazio é ruído no filtro.
- **Rotulagem colaborativa com consenso frouxo: qualquer pessoa sugere tag, relacionamento ou resumo melhor, e nada é apagado.** O peso de uma tag é o número de pessoas distintas que a adicionaram, não o número de cliques.
- **O limiar de promoção fica declarado no cabeçalho do índice** (uma tag vira oficial ao atingir o número combinado de sugestões distintas); abaixo do limiar, fica como sugestão comunitária. Mudar o limiar gera versão nova do índice, nunca edição silenciosa.
- **Discordância se registra, não se apaga.** Histórico append-only é o que permite revisar a rotulagem depois sem perder quem discordou da oficialização.

## 7. Template

```yaml
# --- ficha do item (topo do próprio arquivo, YAML puro) ---
id: <slug-estavel, nunca reutilizado>
titulo: "<título completo, como está na fonte>"
autor_instituicao: "<pessoa(s) ou instituição responsável — não use 'autoria própria' se não for>"
url_original: "<URL da fonte, sem encurtador>"
data_verificacao: <AAAA-MM-DD>   # data em que o link foi aberto e conferido
licenca: <CC0 | CC-BY | CC-BY-SA | dominio-publico | mista | reservado | incerta>
licenca_status: <clara | restritiva | incerta>   # incerta => proibido espelhar
idioma: <pt | en | es | multi | nao-declarado>
tipo: <artigo | livro | dado | codigo | ferramenta | acervo | guia | outro>
tema_principal: <um termo do vocabulário corrente>
tema_secundario: [<termo>, <termo>]
tags: [<tag sugerida>, <tag sugerida>]
descricao: "<uma linha, até 200 caracteres>"
resumo: "<parágrafo, até 500 caracteres>"
hash_sha256: "<hash da cópia, quando houver cópia>"
versao: "<versão ou edição declarada pela fonte>"
fonte_de_consulta: "<onde a fonte foi consultada: link, papel, acervo offline>"
relacionados: [<id>, <id>]
qualidade: <verificado | revisado | pendente | contestado>
catalogado_por: <pessoa ou coletivo>
sugestoes_abertas: [<tag a promover>, <relacionamento proposto>]
```

## 8. Anti-padrões — o que já custou tempo

1. **Catálogo que só existe dentro de uma plataforma.** Os termos dela viram os termos do acervo; quando a plataforma restringe o acesso — foi o que aconteceu com o empréstimo digital do Internet Archive depois da decisão judicial de set/2024, sem recurso — o catálogo inteiro perde o chão de uma vez, e não há cópia para reverter.
2. **Campo de licença vago ("aberto", "ver no site", "proprietário?").** Ninguém decide entre espelhar, citar e recusar; o item entra no bloco aberto por omissão e depois tem de sair sob reclamação, ou é descartado sem precisar.
3. **Índice que exige curador único para aceitar linha.** A fila trava, alguém abre índice paralelo e os dois passam a discordar sobre o mesmo ID — um diz `reservado`, o outro `CC0` — e quem chega depois não sabe qual vale.
4. **Ficha só com link de espelho, sem URL original.** A cópia adormecida vira fonte aparente, o crédito ao autor desaparece e o leitor cita o espelho como se fosse o original.
5. **Hierarquia de temas com dono.** Item que não cabe na árvore é marcado no tema errado ou fica fora; o filtro devolve resultado errado com aparência de completo.
6. **Busca com resultado pago misturado ao orgânico.** A ordenação deixa de significar relevância e a lista inteira perde credibilidade, inclusive os itens que estavam certos.

## 9. Antes de declarar pronto

1. Toda ficha tem os três campos de crédito: `grep -L '^url_original:' metadados/*.yaml`, `grep -L '^autor_instituicao:' metadados/*.yaml` e `grep -L '^data_verificacao:' metadados/*.yaml` saem os três vazios.
2. As fichas parseiam: `python3 -c "import yaml,glob;[yaml.safe_load(open(f)) for f in glob.glob('metadados/*.yaml')]"` termina sem traceback.
3. Nenhum valor de licença vago: `grep -nEi '^licenca: *(aberto|ver no site|proprietário\?|desconhecid[ao])\s*$' metadados/*.yaml` sai vazio.
4. Links vivos: `while read -r u; do c=$(curl -s -o /dev/null -w '%{http_code}' -L --max-time 20 "$u"); case "$c" in 2*|3*) ;; *) echo "MORTO $c $u";; esac; done < <(grep -h '^url_original:' metadados/*.yaml | cut -d' ' -f2- | tr -d '"')` não imprime nada (código `000` é link morto, não link bom).
5. Nenhuma data de verificação no futuro: `awk -v h="$(date -I)" '/^data_verificacao:/{if($2>h) print "FUTURA",$0}' metadados/*.yaml` sai vazio.
6. O índice carrega as doze colunas combinadas: `head -1 INDICE.csv | grep -c 'ID,TITULO,AUTOR,DATA,TEMA,SUBTEMAS,HASH,TIPO,QUALIDADE,IDIOMA,URL_ORIGINAL,DATA_VERIFICACAO'` imprime `1`.
7. O índice bate com as fichas: `diff <(grep -h '^id:' metadados/*.yaml | cut -d' ' -f2 | sort) <(tail -n +2 INDICE.csv | cut -d, -f1 | sort)` sai vazio.
8. As cinco rotas acham um item conhecido (`internet-archive` neste exemplo): título (`grep -ril '^titulo:.*Internet Archive'`), tema (`cut -d, -f5 INDICE.csv | grep -i memoria-e-arquivo`), autor/fonte (`cut -d, -f3 INDICE.csv | grep -i 'Internet Archive'`), data (`cut -d, -f4 INDICE.csv | grep 2026`), texto livre (`grep -ril 'wayback' .`) — nenhuma das cinco sai vazia.
9. Nenhum vestígio de ordenação paga: `grep -niE 'patrocin|promovid|boost|impulsionad' INDICE.csv TAGS.csv gerar-indice.sh` sai vazio.
10. Toda tag oficial atinge o limiar declarado: com `L=` copiado da linha `# limiar=<n>` do cabeçalho de `TAGS.csv`, `awk -F, -v l="$L" 'NR>1 && $2<l {print "ABAIXO:",$0}' TAGS.csv` sai vazio.

## 10. Exemplo aplicado

```yaml
id: internet-archive
titulo: "Internet Archive (archive.org) — Wayback Machine, coleções digitais e Open Library"
autor_instituicao: "Internet Archive (organização sem fins lucrativos)"
url_original: "https://archive.org"
data_verificacao: 2026-10-02
licenca: mista          # obra a obra; verificar por item
licenca_status: incerta # logo: citar e linkar; espelhar só o que for comprovadamente aberto
idioma: nao-declarado
tipo: acervo
tema_principal: memoria-e-arquivo
tema_secundario: [preservacao-digital, emprestimo-digital]
tags: [wayback-machine, open-library, espelhos]
descricao: "Wayback Machine, coleções digitais e Open Library (empréstimo 1:1 de livros digitalizados)."
resumo: "Perdeu a apelação em Hachette v. Internet Archive (2º Circuito dos EUA, set/2024) e não recorreu; o modelo de empréstimo segue restrito. Reforça a necessidade de espelhos e de priorizar obras com licença aberta."
hash_sha256: ""
versao: "não declarada"
fonte_de_consulta: "catálogo de conhecimento aberto do acervo, verificado em 2026-10-02"
relacionados: [open-library]
qualidade: pendente
catalogado_por: "coletivo do acervo"
sugestoes_abertas: [declarar-licenca-por-item]
```

A mesma entrada no índice replicado — campos vazios onde a fonte não declara nada, nunca preenchidos por dedução:

```csv
ID,TITULO,AUTOR,DATA,TEMA,SUBTEMAS,HASH,TIPO,QUALIDADE,IDIOMA,URL_ORIGINAL,DATA_VERIFICACAO
internet-archive,"Internet Archive (archive.org)","Internet Archive",,memoria-e-arquivo,"preservacao-digital,emprestimo-digital",,acervo,pendente,,https://archive.org,2026-10-02
```
