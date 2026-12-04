---
name: monitoramento-de-acervo
description: Ficha de métrica de acervo digital (definição, fonte, comando reproduzível, limiar, periodicidade, última coleta) mais checklist de saúde separado de adoção — monitoramento de biblioteca digital. Carregar ANTES de montar ou revisar um painel de monitoramento, ou antes de publicar qualquer número sobre o acervo.
---

# Monitoramento de acervo com métrica reproduzível

Revisado em: 2026-11-29

Extraído de três documentos do mesmo projeto de biblioteca digital: um painel de métricas de vaidade, um instantâneo de linha de base e o manual de um dashboard que recebe número por `POST`. As regras vêm de três falhas reais: número digitado à mão indistinguível de número coletado, meta publicada no mesmo formato da medição e painel verde sem um único indicador de link vivo ou de licença verificada.

**Escopo negativo:** esta skill cobre medir e reportar, não divulgar o acervo nem decidir a política de licença. Cada vermelho que a coleta revelar vira item em `backlog-tecnico` — carregue aquela skill depois desta, não dentro desta.

## 1. Use quando / Não use quando

- **Use quando** for montar ou revisar um painel de monitoramento, fechar relatório periódico ou responder "o acervo está crescendo?" com número.
- **Use quando** alguém pedir uma contagem ("quantos idiomas temos?", "quantas cópias?") que vai aparecer em documento ou decisão.
- **Não use quando** o objetivo é peça de divulgação: número de alcance em texto de chamada não é métrica de saúde — nesse caso, mantenha número fora da peça.
- **Não use quando** o dado é depoimento ou história de uso — isso é caso qualitativo, registrado com data e origem, não linha de painel.

## 2. Entradas / pré-requisitos

- Acesso de leitura à fonte de cada métrica: API do repositório, árvore de arquivos versionada, manifesto do catálogo, serviço de busca.
- Uma coleta anterior com a mesma definição — a linha de base. Se não existir, a primeira coleta que você fizer *é* a linha de base: declare isso no campo `linha_de_base`.
- Um lugar versionado para o resultado (arquivo de coletas ou banco), separado do painel que renderiza.
- Se faltar a fonte de uma métrica, não a substitua por estimativa: publique `não medido` e leve o item ao backlog.

## 3. Métrica de vaidade e métrica de saúde em colunas separadas

- **Adoção mede atenção; saúde mede acervo.** Stars, forks, clones, visitas, menções e upvotes dizem que alguém viu. Links vivos, cópias por obra, cobertura de idiomas e itens sem licença verificada dizem se o que foi visto ainda existe.
- **Nunca as duas famílias na mesma tabela.** O painel de origem abria com stars, forks, clones e issues como seção principal, enquanto sua linha de base — contagem de arquivos, commits, tamanho do repositório — não tinha nenhum indicador de link vivo ou de licença. Resultado possível: tudo verde com metade do catálogo inacessível.
- **Todo painel tem uma linha de saúde visível sem rolagem.** Se o número grande ocupa o topo, ele é o que será lido — e adoção não é o critério de "está tudo bem".
- **Saúde primeiro no relatório.** Ordem: links mortos, itens sem licença verificada, cópias abaixo de duas por obra, idiomas declarados sem conteúdo; adoção depois, rotulada como adoção.

## 4. Todo número nasce com definição, linha de base e data

- **Uma métrica = uma definição escrita.** "Idiomas" tinha duas no mesmo projeto: 20 pastas estruturadas e 5 idiomas com conteúdo traduzido. Duas definições, dois nomes, duas linhas — nunca uma palavra só.
- **Linha de base datada, com a mesma definição da coleta atual.** Sem ela não existe "cresceu": existe número solto, e a variação pode ser só mudança de régua.
- **Número sem coleta reproduzível não é evidência.** O documento listava metas ("esperado no mês 1: faixa de clones") no mesmo bloco e formato visual do valor medido; quem lê depois não distingue previsão de observação.
- **Meta tem campo próprio, com a palavra no nome** (`meta_mes_1`), e nunca é somada, comparada ou citada como resultado.

## 5. O painel lê a fonte, não a memória de quem mediu

- **Quem coleta escreve; ninguém digita.** O manual do dashboard ensinava `POST /api/metrics/update -d '{"github_stars": 10}'` para "simular" stars. A partir daí o painel exibe dez stars indistinguíveis de dez stars reais, e a série histórica fica contaminada sem marca de origem.
- **Um coletor versionado por métrica.** Script no repositório, executado por agendador, que consulta a API ou o arquivo e grava valor + horário da coleta. Chamada de escrita à mão é incidente, não rotina.
- **O horário exibido é o da coleta, não o do render.** O timestamp vinha da resposta do servidor, sem vínculo com um registro de coleta datado; sem esse vínculo, "atualizado agora" pode significar número de três semanas atrás.
- **Campo derivado declara a fórmula e a série.** Uma taxa de crescimento publicada sem fórmula nem série de origem é número inventado com cara de cálculo.
- **Escrita no painel exige controle de origem.** Dashboard sem autenticação aceita qualquer valor de qualquer pessoa; se ele for público, publique só o que o coletor escreveu.

## 6. Limiar declarado antes do número

- **Toda métrica carrega três faixas numéricas e a ação de cada uma.** Exemplo de formato aceitável, do próprio acervo: stars por semana em verde acima de 5, amarelo de 1 a 5, vermelho em 0 — com a ação "aumentar divulgação" em amarelo.
- **Limiar se escolhe antes da coleta.** Faixa definida depois de ver o número é racionalização; escreva a faixa na ficha e não a reescreva para fechar relatório.
- **Limiar sem coleta é cor de opinião.** A tabela de alertas do projeto cobria acessos por dia, menções e ranking de busca — e, para essas três, a coleta era abrir um painel ou uma busca à mão: nada que outro agente pudesse reexecutar e obter o mesmo número.
- **Vermelho de saúde bloqueia divulgação; vermelho de adoção pede divulgação.** São ações opostas, e por isso não compartilham tabela.

## 7. Adoção não compra licença nem ética

- **Nenhum número de adoção autoriza integrar item de licença incerta.** Licença incerta é tratada como proibida até confirmação: o item entra na contagem `itens_sem_licenca_verificada` e fica fora do acervo, por mais que o painel esteja crescendo.
- **Cópia adormecida não substitui o link original.** A cópia só é servida se o original morrer; logo `link_vivo` é pré-requisito de `copias_por_obra`, e contar cópia sem verificar o original mede estoque, não preservação.
- **Fonte citada com autor, URL e data de verificação.** Item sem URL original e sem data de verificação é contado como sem licença verificada, não como "provavelmente livre".
- **Adoção não justifica apagar origem nem simular gente.** Identidade falsa ou fonte omitida para inflar alcance são falhas de ética que nenhuma métrica compensa.

## 8. Template — ficha de uma métrica

```markdown
métrica: <nome curto e único; mudou a definição, muda o nome>
família: <saúde | adoção>
definição: <o que conta e o que não conta, em uma frase>
unidade: <contagem | % | MB | dias>
fonte: <API, arquivo versionado ou consulta — onde o dado mora de fato>
comando: <comando copiável que imprime o número, rodando do zero>
limiar_verde: <valor ou faixa>   ação: <o que fazer>
limiar_amarelo: <faixa>          ação: <o que fazer>
limiar_vermelho: <valor ou faixa> ação: <o que fazer>
periodicidade: <diária | semanal | mensal>
linha_de_base: <valor> em <AAAA-MM-DD>
ultima_coleta: <valor> em <AAAA-MM-DDTHH:MM:SSZ>
coletor: <script versionado que gerou o número | manual: nome de quem mediu, com data>
```

## 9. Anti-padrões — o que já custou tempo

1. **Relatar número sem o comando que o reproduz** — o manual do painel ensinava a injetar valor à mão (`POST` com um número qualquer); depois disso a série histórica não distingue observado de simulado, e ninguém consegue refazer a conta.
2. **Comparar coletas com definições diferentes** — 20 pastas de idioma contra 5 idiomas com conteúdo; o "crescimento" de 300% é de régua, não de acervo, e a linha de base vira ficção.
3. **Comemorar stars com metade dos links morta** — adoção na seção principal, nenhuma URL do catálogo aberta: o relatório fecha verde com obras inacessíveis, porque nenhum dos números medidos era capaz de detectar link morto.
4. **Publicar meta no lugar do observado** — "esperado no mês 1: 100–500 clones" tabulado igual a medição; o relatório do mês 1 passa a repetir a previsão e ninguém percebe que não houve coleta.
5. **Contar arquivo como conteúdo** — `find ... -name "*.md" | wc -l` mede arquivos: cabeçalho vazio, rascunho e capítulo traduzido contam igual, e o número sobe sem o acervo melhorar.
6. **Deixar o limiar para depois de medir** — faixa escolhida sobre o número observado transforma alerta em justificativa; nenhum vermelho é declarado.

## 10. Antes de declarar pronto

1. `grep -c '^comando:' ficha.md` é igual a `grep -c '^métrica:' ficha.md` — toda métrica tem comando.
2. `grep -c 'ultima_coleta:' ficha.md` é igual ao mesmo total — todo número tem data de coleta.
3. Reexecute cada `comando` da ficha; o valor impresso tem de bater com `ultima_coleta`. Divergiu, a coleta nova é a verdadeira e a antiga ganha nota.
4. Links vivos por obra: `xargs -n1 -P8 curl -sL -o /dev/null -w '%{http_code} %{url_effective}\n' < urls.txt | awk '$1<200 || $1>=400' | wc -l` deve ser 0, ou a lista vira backlog.
5. Cópias por obra: `jq -r '.obras[] | "\(.id) \(.copias|length)"' manifesto.json | awk '$2 < 2'` deve sair vazio; cada linha é obra de cópia única.
6. Itens sem licença verificada: `jq '[.itens[] | select(.licenca_verificada != true)] | length' catalogo.json` — o valor entra no relatório e os ids ficam fora do acervo.
7. Cobertura de idiomas com a definição declarada: `find idiomas -type f -name '*.md' -size +0c | awk -F/ '{print $2}' | sort -u | wc -l`, e ao lado `find idiomas -mindepth 1 -maxdepth 1 -type d | wc -l` como a outra definição, com nomes distintos.
8. Painel lendo a fonte: `curl -s http://127.0.0.1:3000/api/metrics | jq '{timestamp, github}'` — o `timestamp` é igual ao da última coleta, não ao de agora.
9. Nenhuma escrita manual no painel: `grep -rn 'metrics/update' --include='*.sh' --include='*.mjs' --include='*.py' .` lista só coletores versionados.
10. Adoção fora da seção de saúde: `grep -n 'stars\|clones\|visitas\|menções' relatorio.md` não retorna linha dentro do bloco de saúde.

## 11. Exemplo aplicado

Duas fichas reais do acervo de origem: uma métrica de saúde com linha de base observada e uma ainda não medida — o `não medido` é a resposta correta, não um número estimado.

```markdown
métrica: idiomas_com_conteudo
família: saúde
definição: idiomas com ao menos um arquivo traduzido não vazio; pasta estruturada vazia não conta
unidade: contagem
fonte: árvore de idiomas versionada no repositório
comando: find idiomas -type f -name '*.md' -size +0c | awk -F/ '{print $2}' | sort -u | wc -l
limiar_verde: >= 5   ação: manter tradutores ativos por idioma
limiar_amarelo: 3-4  ação: recrutar tradutor no idioma que caiu
limiar_vermelho: <= 2 ação: parar divulgação multilíngue até recuperar cobertura
periodicidade: mensal
linha_de_base: 5 em 2026-10-09 (zh, hi, ar, ru, ja — observado no documento-fonte, antes de o comando existir)
ultima_coleta: 5 em 2026-10-09T23:14:46Z
coletor: manual: curadoria do acervo — comando acima ainda não versionado

métrica: links_vivos_por_obra
família: saúde
definição: fração de obras do catálogo cuja URL original responde 2xx/3xx na data da coleta
unidade: %
fonte: lista de URLs originais do catálogo
comando: xargs -n1 -P8 curl -sL -o /dev/null -w '%{http_code} %{url_effective}\n' < urls.txt | awk '$1<200 || $1>=400' | wc -l
limiar_verde: 0 links mortos   ação: seguir
limiar_amarelo: 1-5            ação: ativar cópia adormecida e registrar
limiar_vermelho: > 5           ação: congelar divulgação e restaurar original
periodicidade: semanal
linha_de_base: não medido
ultima_coleta: não medido
coletor: (a criar) coletor semanal versionado
```

Nota do exemplo: os 20 idiomas estruturados do instantâneo de linha de base **não** são esta métrica — são `idiomas_estruturados`, com comando próprio (`find idiomas -mindepth 1 -maxdepth 1 -type d | wc -l`). Manter as duas juntas numa linha só foi como a linha de base passou a exibir duas populações diferentes com o mesmo nome.
