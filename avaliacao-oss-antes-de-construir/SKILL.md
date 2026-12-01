---
name: avaliacao-oss-antes-de-construir
description: Ficha de avaliação e decisão para uma dependência open source — licença e transitivas, manutenção do publicado versus HEAD, superfície de integração exercitada, custo de fork, supply chain do instalador e veredito datado. Carregar ANTES de adicionar uma dependência open source ao projeto, ou antes de criar um fork dela para construir por cima.
---

# Avaliação de dependência open source antes de construir por cima

Revisado em: 2026-11-30

Estas regras vêm da leitura de duas ferramentas de terceiros que estavam prestes a virar base de produto: um framework `0.x` e uma CLI local de análise. Os quatro quase-acidentes que as motivaram: o config de exemplo sem seção obrigatória, que matava o import, e a camada de tools que falhava calada — ambos tratados em `configuracao-de-agente-com-falha-fechada`; um checkout cujo remote principal era o próprio fork, tornando "quanto estamos à frente do upstream" irrespondível; e uma rotina de setup que se oferecia para instalar runtime, gerenciador de pacotes e engines alheias ao projeto. O tema comum: **decisão tomada sobre o README, não sobre o artefato**.

**Escopo negativo:** esta skill cobre *avaliar e decidir* sobre uma dependência. Não cobre revisão de qualidade interna do código, benchmark de desempenho, redação de README nem assessoria jurídica; o desenho de config fechado fica em `configuracao-de-agente-com-falha-fechada`. Para registrar o veredito no formato de decisão da casa, use `adr-ptbr` — carregue junto ao preencher a ficha. Para transformar achados em trabalho, `backlog-tecnico`.

## 1. Use quando / Não use quando

- **Use quando** for introduzir biblioteca, CLI, framework ou daemon de terceiros como dependência de um projeto que já tem usuários.
- **Use quando** for criar um fork e construir por cima, ou quando o código já foi vendorizado e ninguém sabe quanto custa mantê-lo.
- **Use quando** uma dependência surpreender em produção e for preciso saber se o problema é de versão, de contrato ou de manutenção.
- **Não use quando** a pergunta for "o código é bom" — isso é revisão de código, com outro método e outro tempo.
- **Não use quando** o candidato não for aberto: sem upstream, licença e fork, o que existe é contrato de fornecedor.

## 2. Entradas / pré-requisitos

- **A necessidade escrita em uma frase, com o que a peça tem de fazer.** Sem isso a avaliação vira "essa ferramenta é boa", que não decide nada.
- **Acesso de leitura ao repositório e ao registro de pacotes** — clone com histórico, não `--depth 1`; o que não dá para inspecionar não entra na ficha. Clone raso quebra a medição: com `--depth 1`, a contagem lê um único commit, `git describe --tags` responde `No names found` quando não há tag alcançável no histórico — repositório sem tag ou HEAD depois da última —, e `git diff <upstream>...HEAD` falha por falta de merge-base. Se o clone já nasceu raso, `git fetch --unshallow --tags` a partir de um remote com histórico completo; se `git rev-parse --is-shallow-repository` continuar `true`, re-clone do upstream completo antes de medir.
- **Um ambiente descartável** (container ou VM) para exercer instalação e primeiro uso. Avaliação que só leu README não autoriza adoção.
- **Um lugar durável para a ficha**, versionado junto do projeto. Ficha em conversa ou em memória de sessão se perde e a decisão é refeita do zero.
- Se faltar o ambiente descartável, o item entra como **não exercitado** e a conclusão para em "adotar com pin", nunca em "adotar".

## 3. Licença e o que vem junto

- **Licença do pacote não é licença da árvore.** A varredura feita só no diretório principal deixou de fora submódulos opcionais, dependências vendorizadas e binários embarcados — que só aparecem no checkout recursivo. Percorra a closure inteira e registre uma linha por componente.
- **Binário embarcado tem termo próprio, muitas vezes pior que o do wrapper.** Um invólucro aberto pode carregar engine comercial com licença de demonstração presa a cada máquina: o produto herda a restrição sem que nenhum arquivo da raiz avise.
- **Leia a licença da versão que você vai adotar, não da HEAD.** Licença muda entre releases; o veredito precisa nomear a versão em que foi lida, senão a primeira atualização o invalida em silêncio.
- **Registre o efeito prático, não o nome da licença.** "Distribuir, linkar, uso comercial, patente, obrigação de publicar alteração" — e quem decide sobre cada um. Nome de licença sem consequência é opinião com aparência de análise.

## 4. Manutenção: o publicado, não o HEAD

- **O veredito é sobre uma versão, não sobre um repositório.** Um caso real: o campo de versão do manifest dizia a última release, o HEAD estava mais de cem commits à frente e a discussão de comportamento usava trechos que não estavam em nenhuma das duas. Registre tag, commit e data de release, e diga qual dos dois você exercitou.
- **Contagem de commits não mede manutenção.** A métrica mais comum — `rev-list --left-right --count origin/main...HEAD` — devolveu zero contra zero porque o `origin` era o próprio fork; o número media a si mesmo. Meça o que interessa: intervalo entre releases, data do último release da série que você adota e existência de branch de manutenção.
- **Versão `0.x` ou sem tag é declaração de instabilidade, não detalhe de numeração.** Trate a API como mutável e conte com reescrita de integração a cada minor — ou escolha um pin que você controla.
- **Sinal de abandono é a resposta a issue de segurança e de corretude**, não a frequência de commit. Anote a data do último conserto relevante e a idade das issues abertas sobre a superfície que você vai usar.
- **Número lido hoje tem prazo de validade.** Toda contagem e data entra na ficha com a data da leitura e com o comando que a produziu, para ser reconferida na revisão seguinte em vez de rediscutida.

## 5. Superfície de integração: o contrato que você vai acoplar

- **Exercite o caminho documentado numa instalação limpa antes de estimar esforço.** O caminho que a documentação aponta não é necessariamente o que funciona: no caso de origem, o example do guia morreu no import e o que funcionava era outro arquivo. A mecânica do conserto está em `configuracao-de-agente-com-falha-fechada`; aqui o que se registra é que o caminho foi exercitado e onde falhou.
- **Conte os pontos de acoplamento com nome e arquivo:** entry points, schema de configuração, formato de entrada e saída, mecanismo de extensão, e diretórios que o próprio projeto rotula como experimentais. Superfície marcada como experimental e sem cobertura contava como estável no dimensionamento — é dívida herdada no primeiro dia.
- **Capacidade que falha em silêncio não entra no dimensionamento.** A camada de tools remotas não conectou, o log registrou, o processo engoliu e o agente seguiu sem ela. Critério único para os dois casos: subsistema declarado obrigatório que não sobe derruba o processo com código de saída diferente de zero; capacidade opcional que não sobe é contada no resumo de boot e não pode ser usada para dimensionar o escopo. A regra de falha fechada está em `configuracao-de-agente-com-falha-fechada`.
- **Separe o que é fonte do que é gerado.** Saídas ignoradas pelo versionamento (catálogo, skill empacotado, JSON de conformidade) são regeneradas e sobrescrevem edição manual. O comando de regeneração é pré-requisito da avaliação, não descoberta da primeira crise.
- **Declare o que não foi exercitado.** Toda afirmação que veio do README e não do uso entra na ficha na coluna "não exercitado" — a diferença entre as duas colunas é o risco que você está aceitando.

## 6. Custo de fork

- **Registre o upstream como remote antes de forkar.** No caso de origem, `origin` apontava para o fork e não havia upstream configurado: a divergência real ficou impossível de calcular, e o `rev-list` contra o próprio fork respondeu sempre zero. Um comando para provar depois vale menos que um remote certo antes.
- **Distinga patch em fonte de patch em gerado.** Cada correção aplicada em diretório gerado precisa ser reaplicada a cada regeneração. Conte os arquivos gerados que você pretende tocar e multiplique pela frequência de regeneração — esse é o custo recorrente do fork.
- **Escolha o ponto de patch mais estável.** Extensão oficial custa pouco a cada rebase; arquivo central muito tocado custa a cada release. Com um upstream que faz mais de cem commits entre releases, patch no núcleo é compromisso de tempo integral disfarçado de ajuste.
- **O fork herda submódulos e pré-requisitos externos.** Módulos de terceiros não inicializados no checkout continuam sendo código que o fork passa a distribuir; engines externas "traga a sua" continuam sendo licença e instalação de cada usuário.
- **Vendorizar é fork sem histórico.** Copiar o código para dentro do projeto perde upstream, licença e procedimento de atualização. Se for inevitável, registre commit de origem, licença e o passo a passo de atualização junto do código copiado.

## 7. Supply chain do instalador

- **Instalador de dependência não administra o host.** Rotina de setup que se oferece para instalar runtime, gerenciador de pacotes ou engine de terceiro age fora do escopo do projeto. A regra aceitável: aditivo, idempotente, com backup, mostrando o diff e pedindo aprovação antes de escrever — instalar software alheio é decisão separada, com dono.
- **Script de ciclo de vida roda com o seu usuário.** Instalação que dispara `postinstall` ou build arbitrário escreve onde o processo escreve. Instale primeiro num ambiente descartável e observe o que mudou fora do diretório do projeto.
- **A unidade de pin é a versão exata mais o hash do lockfile**, não o intervalo. Faixa de versão é promessa de que a próxima release é compatível — promessa que ninguém no projeto de origem assinou.
- **Pré-requisito oculto é dívida de instalação.** Daemon de container, engine comercial, chave de registry: o que não está no manifest vira falha na máquina de outra pessoa, meses depois. Declare cada um e teste a ausência.
- **Segredo que o instalador pede tem lugar e permissão.** Chave de engine, token de registro: fora do versionamento, coberto por regra de ignore na própria pasta, sem eco em log nem em mensagem de erro.

## 8. Template — ficha de avaliação e decisão

```markdown
## Avaliação de dependência — <nome> — <AAAA-MM-DD>

### Alvo e versão
- Necessidade (uma frase): <para que a peça entra>
- Versão avaliada: <tag> · commit <hash> · release <AAAA-MM-DD>
- Exercitado: <release | HEAD | nenhum> — em <container | VM | host>
- Pin proposto: <versão exata> · lockfile <arquivo> · hash <hash>

### Licença
| Componente | Versão/commit | Licença | Efeito prático |
|---|---|---|---|
| <pacote> | <tag> | <SPDX> | <distribuir? comercial? publicar alteração?> |

- Binários embarcados / engines de terceiro: <lista + termo>
- Decisão pendente de: <jurídico | produto | nenhuma>

### Manutenção (medida em <AAAA-MM-DD>)
- Última release: <AAAA-MM-DD> · releases em 12 meses: <N>
- Commits desde a última release: <N> · upstream: <remote> · divergência: <N à frente>
- Issues abertas na superfície usada: <N> · último conserto relevante: <AAAA-MM-DD>
- Branch de manutenção da série: <sim/não>

### Superfície de integração
- Entry points: <N> — <arquivos>
- Config: <schema> · obrigatórios: <campos>
- Extensão: <hook/plugin | nenhuma> · diretórios experimentais: <lista>
- Gerado vs. fonte: <dirs gerados> ← <comando de regeneração>
- Não exercitado: <lista>

### Fork
- Ponto de patch escolhido: <extensão | núcleo | arquivo>
- Arquivos a tocar: <N> (<N em gerado>) · rebase estimado: <por release>
- Submódulos herdados: <N + licença> · deps externas: <lista>

### Supply chain
- Instalador escreve fora do prefixo: <não | o quê> · pede aprovação: <sim/não>
- Scripts de ciclo de vida: <nenhum | revisados: ok/risco>
- Pré-requisitos não declarados: <lista>

### Veredito
- Decisão: <adotar | adotar com pin | fork | vendorizar | rejeitar>
- Custo aceito: <patch recorrente | rebase por release | nada>
- Revisar em: <AAAA-MM-DD> · o que reabre a decisão: <condição observável>
```

## 9. Exemplo aplicado

```markdown
## Avaliação de dependência — CLI de análise estática — 2026-11-30
- Necessidade: inspecionar binários de terceiros sem código, com laudo citável.
- Versão avaliada: tag 2.4.1 · commit 9f3c1ab · release 2026-09-08 · exercitado: nenhum
- Pin proposto: 2.4.1 · lockfile package-lock.json · hash 8f14e45fceea
- Licença: principal MIT (distribuir com aviso); 5 módulos de terceiros não inicializados — licença pendente, bloqueia vendorização
- Manutenção: 2 releases em 12 meses · mais de cem commits à frente da última
- Upstream: não configurado → divergência desconhecida · último conserto relevante: após a tag
- Superfície: 1 entry point · config com 3 seções obrigatórias · extensão por plugin · 1 diretório experimental
- Gerado vs. fonte: catálogo e pacote ← um comando de geração, ainda a executar
- Não exercitado: instalação, primeiro uso, plugins
- Fork: patch no plugin (não no núcleo) · rebase a cada release · 5 submódulos herdados
- Deps externas: engine comercial por conta do usuário
- Supply chain: instalador escreve fora do prefixo (runtime e engine) e pede aprovação · scripts revisados · pré-requisitos não declarados: engine externa, daemon de container
- Veredito: adotar com pin, condicionado a exercitar a instalação em ambiente descartável; custo aceito: rebase a cada release
- Revisar em: 2027-02-28 · reabre se o upstream passar uma release sem correção de segurança
```

## 10. Anti-padrões — o que já custou tempo

1. **Avaliar o repositório e não a versão.** A decisão passa a valer para código que nunca foi publicado: o comportamento descrito não está na release que será instalada, e ninguém descobre até o bug aparecer em produção.
2. **Usar contagem de commits como sinal de saúde.** Com o remote apontando para o próprio fork, a métrica comparou o fork consigo mesmo e deu zero; a conclusão saiu de um número que não media o upstream.
3. **Ler só o `LICENSE` da raiz.** Submódulos, dependências vendorizadas e binários embarcados trazem termos próprios — um invólucro aberto sobre engine comercial embarca a restrição junto, e a descoberta acontece na revisão de distribuição.
4. **Estimar a integração pelo README.** O caminho documentado pode não ser o que funciona: no caso de origem, o example do guia derrubou o processo no import e o conserto era um segundo arquivo que só existia no repositório — o esforço foi cotado sobre um caminho que nunca rodou.
5. **Dimensionar contando com capacidade que falha calada.** A camada opcional não conectou, o log registrou e o processo seguiu: a integração foi planejada sobre tools que nunca carregaram.
6. **Forkar antes de configurar o upstream.** Sem remote de referência a divergência é desconhecida para sempre; o custo de rebase é estimado no escuro e o fork envelhece sem ninguém notar.
7. **Deixar o instalador da dependência administrar o host.** Runtime, gerenciador de pacotes e engines instalados por rotina de terceiro viram estado invisível: a máquina de outra pessoa não reproduz a sua.
8. **Guardar a avaliação na conversa.** Sem ficha versionada, a próxima pessoa refaz a análise inteira ou — pior — decide por memória de que ela já foi feita.

## 11. Antes de declarar pronto

1. A ficha existe versionada no repositório e `grep -n '<' <ficha>` sai vazio — nenhum placeholder sobrou.
2. `git log -1 --format='%H %cs'` e `git describe --tags` transcritos na ficha, dizendo qual dos dois foi exercitado — o `describe` só vale com o histórico completo verificado no item 3.
3. `git remote -v` mostra o upstream além do fork; com o clone não raso (`git rev-parse --is-shallow-repository` = `false`), `git fetch <upstream> --tags` e `git rev-list --left-right --count <upstream>/<branch>...HEAD` registrado com a data da leitura.
4. Varredura de licença na closure: `find <árvore> -maxdepth 3 \( -iname 'LICEN*' -o -iname 'COPYING*' \)` — uma linha na tabela por componente, incluindo os binários embarcados com o termo que os acompanha. O `find` só vê o que está no disco: submódulo não inicializado tem diretório vazio e nenhuma licença visível, então enumere com `git submodule status` (as linhas que começam com `-`) e confira `git config -f .gitmodules --get-regexp 'submodule\..*\.path'`, marcando cada um como licença pendente.
5. Instalação em ambiente descartável, com marcador de tempo criado antes: `find <home> -newer <marcador> -not -path '<prefixo do projeto>*'` sai vazio — nada foi escrito fora do prefixo.
6. O primeiro uso documentado passa sem passo não documentado; subsistema declarado obrigatório indisponível sai com código diferente de zero; capacidade opcional indisponível aparece contada no resumo de boot — nenhuma das duas falha em silêncio.
7. `git diff <upstream>...HEAD --stat` mostra patch apenas em fonte e nunca em diretório gerado — o merge-base exige o histórico completo do item 3; ou o comando de regeneração reproduz o patch com um passo registrado.
8. O pin está na ficha como versão exata mais hash do lockfile, e não como intervalo.
9. A ficha termina em veredito explícito, data de revisão e a condição observável que reabre a decisão.

> Skills irmãs: `adr-ptbr` para o registro formal da decisão, `backlog-tecnico` para o trabalho que a avaliação abriu, `configuracao-de-agente-com-falha-fechada` para a mecânica de config fechado, segredos e falha silenciosa. Nada de instalar, forkar ou vendorizar por conta própria: a ficha propõe, quem pediu decide.
