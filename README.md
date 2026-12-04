# skills_gratis

Skills gratuitas e de uso livre para agentes de código — extraídas de projetos
reais, generalizadas para funcionar em qualquer repositório.

**31 skills** · licença MIT · em construção ativa

---

## Comece por aqui

Se você está…

| Situação | Skill |
|---|---|
| escrevendo ou revisando prosa, equação, figura ou referência num documento LaTeX longo | [`redacao-tecnica`](./redacao-tecnica/SKILL.md) |
| escrevendo um exercício resolvido, exemplo numérico ou estudo de caso num capítulo técnico | [`exercicios-resolvidos`](./exercicios-resolvidos/SKILL.md) |
| a um passo de declarar pronto um `.tex` ou de entregar um PDF a alguém | [`qa-compilacao-latex`](./qa-compilacao-latex/SKILL.md) |
| com um backlog que não anda, não fecha ou acumula status congelado | [`backlog-tecnico`](./backlog-tecnico/SKILL.md) |
| diante de um parecer de revisor externo e prestes a implementar o que ele pediu | [`calibracao-revisor-externo`](./calibracao-revisor-externo/SKILL.md) |
| tomou uma decisão difícil de reverter e, num ano, ninguém vai lembrar por quê | [`adr-ptbr`](./adr-ptbr/SKILL.md) |
| vai publicar um processo e precisa que ele seja auditável, não uma declaração de intenções | [`norma-processo-com-evidencia`](./norma-processo-com-evidencia/SKILL.md) |
| vai retomar um projeto com um agente, ou delegar uma tarefa longa a ele | [`briefing-de-agente`](./briefing-de-agente/SKILL.md) |
| vai citar uma norma e o número precisa se sustentar | [`citacao-normas-tecnicas`](./citacao-normas-tecnicas/SKILL.md) |
| vai deixar um agente trabalhando sozinho por horas | [`sessao-autonoma-com-guardrails`](./sessao-autonoma-com-guardrails/SKILL.md) |
| acabou de apagar, mover ou reinstalar em massa e precisa da prova | [`registro-de-execucao`](./registro-de-execucao/SKILL.md) |
| vai publicar uma ferramenta própria e não quer responder sempre a mesma pergunta | [`readme-de-ferramenta`](./readme-de-ferramenta/SKILL.md) |
| vai desenhar vários agentes que decidem algo com consequência real | [`orquestracao-multiagente-com-evidencia`](./orquestracao-multiagente-com-evidencia/SKILL.md) |
| vai liberar espaço no disco e não quer apagar a única cópia de algo | [`auditoria-limpeza-disco`](./auditoria-limpeza-disco/SKILL.md) |
| vai medir desempenho ou energia em GPU e o número precisa se sustentar | [`medicao-gpu-com-evidencia`](./medicao-gpu-com-evidencia/SKILL.md) |
| vai declarar validado um simulador físico ou termodinâmico | [`validacao-de-simulador-fisico`](./validacao-de-simulador-fisico/SKILL.md) |
| vai substituir som, tema ou fonte do sistema e precisa poder reverter | [`asset-de-sistema-com-reversao`](./asset-de-sistema-com-reversao/SKILL.md) |
| vai distribuir ou depurar um AppImage no Linux | [`launcher-appimage-linux`](./launcher-appimage-linux/SKILL.md) |
| vai configurar um framework de agente para outra pessoa rodar | [`configuracao-de-agente-com-falha-fechada`](./configuracao-de-agente-com-falha-fechada/SKILL.md) |
| vai regerar uma figura que entra em documento ou entrega | [`figura-regeneravel-com-hash`](./figura-regeneravel-com-hash/SKILL.md) |
| vai reconstruir decisões e lições a partir do histórico git | [`licoes-aprendidas-do-git-log`](./licoes-aprendidas-do-git-log/SKILL.md) |
| vai adotar uma dependência open source ou construir por cima dela | [`avaliacao-oss-antes-de-construir`](./avaliacao-oss-antes-de-construir/SKILL.md) |
| vai passar um projeto para outra pessoa ou outro agente | [`handoff-de-projeto`](./handoff-de-projeto/SKILL.md) |
| vai manter código de pesquisa que precisa reproduzir resultados | [`manutencao-codigo-cientifico`](./manutencao-codigo-cientifico/SKILL.md) |
| vai copiar para o acervo um documento, imagem ou base de terceiro | [`triagem-de-licenca-para-acervo`](./triagem-de-licenca-para-acervo/SKILL.md) |
| vai dizer que um acervo está preservado, ou publicar um número sobre ele | [`preservacao-3-2-1`](./preservacao-3-2-1/SKILL.md) · [`monitoramento-de-acervo`](./monitoramento-de-acervo/SKILL.md) |
| está catalogando item novo num acervo que outras pessoas também alimentam | [`catalogacao-descentralizada`](./catalogacao-descentralizada/SKILL.md) |
| vai abrir a tradução de um idioma novo num acervo multilíngue | [`traducao-colaborativa`](./traducao-colaborativa/SKILL.md) |
| vai batizar um projeto, ferramenta ou protocolo — ou renomear algo já publicado | [`nomenclatura-mnemonica`](./nomenclatura-mnemonica/SKILL.md) |
| vai auditar um modelo que decide algo com consequência | [`auditoria-de-ia-candidata`](./auditoria-de-ia-candidata/SKILL.md) |

## O que é uma skill aqui

Cada pasta é uma skill independente no formato padrão: um `SKILL.md` com
frontmatter `name`/`description` e o corpo em Markdown com as instruções. A
`description` é o que o agente usa para decidir quando carregar a skill sozinho
— escreva a sua tarefa normalmente e ele carrega a skill certa quando o
contexto bate.

O formato é o mesmo adotado pelo
[Claude Code](https://docs.claude.com/en/docs/claude-code/overview) e por outros
agentes que leem `SKILL.md` — não há nada específico de um host aqui.

## Skills disponíveis

| Skill | Carrega quando… | Entrega |
|---|---|---|
| [`redacao-tecnica`](./redacao-tecnica/SKILL.md) | você escreve ou revisa prosa e equacionamento num documento LaTeX longo e numerado (livro, relatório, manual, tese) | convenções de numeração e citação de equações, figuras e tabelas, aspas, estrutura de capítulo e veracidade de referências |
| [`exercicios-resolvidos`](./exercicios-resolvidos/SKILL.md) | você vai escrever ou revisar exercício resolvido, exemplo numérico ou estudo de caso num capítulo | bloco de exercício com dados, unidade e conclusão, fechamento pergunta↔resposta, seis anti-padrões e checklist de conferência |
| [`qa-compilacao-latex`](./qa-compilacao-latex/SKILL.md) | você vai declarar pronta uma mudança em `.tex` ou entregar um PDF gerado por LaTeX | checklist de compilação, baseline de overfull, inspeção visual das páginas alteradas com `pdftoppm` e auditoria do PDF como artefato (texto extraído, metadados, outline) — mais a verificação exaustiva do artefato entregue, em qualquer formato |
| [`backlog-tecnico`](./backlog-tecnico/SKILL.md) | você vai escrever, revisar ou fechar item de backlog em projeto técnico, de código ou de redação | template de item com par **Gap × Verificação**, critério de prioridade, anti-padrões e rotina de fim de sessão |
| [`calibracao-revisor-externo`](./calibracao-revisor-externo/SKILL.md) | chega um relatório de revisão (outra IA, colega, linter) e você está a um passo de implementar o que ele pediu | quatro padrões de erro de revisor, verificação da causa na fonte primária, medição da extensão real e livro de calibração por fonte |
| [`adr-ptbr`](./adr-ptbr/SKILL.md) | você vai registrar, substituir ou contestar uma decisão de arquitetura | template de seis seções, regras de numeração e supersessão, os cinco campos que impedem a ADR de virar ata e checklist de qualidade |
| [`norma-processo-com-evidencia`](./norma-processo-com-evidencia/SKILL.md) | você vai publicar, revisar ou auditar um processo com fases, gates e evidência | separação definição × execução, trilhas em vez de trilhos, requisitos com evidência de conformidade, versionamento e templates de ficha, gate e auditoria |
| [`briefing-de-agente`](./briefing-de-agente/SKILL.md) | você vai escrever o arquivo de instruções de um projeto para agentes, ou delegar uma tarefa longa | documento de contexto datado e prompt de delegação em quatro blocos, com as regras contra contexto envelhecido e escopo ambíguo |
| [`citacao-normas-tecnicas`](./citacao-normas-tecnicas/SKILL.md) | você vai citar norma, especificação ou código num texto técnico | três defeitos de citação (escopo, edição/emenda, valor da aplicação como regra), processo de verificação e ficha de citação normativa |
| [`sessao-autonoma-com-guardrails`](./sessao-autonoma-com-guardrails/SKILL.md) | você vai deixar um agente trabalhando sem supervisão por horas | regra da fila já decidida, anatomia de item verificável, oito guardrails, diário de ciclo e a resposta a "como estamos?" em quatro itens |
| [`registro-de-execucao`](./registro-de-execucao/SKILL.md) | uma ação irreversível já foi autorizada e executada | medição antes → depois com hora, o que saiu com "como repor", inventário do que ficou, verificação e reconciliação do ganho |
| [`readme-de-ferramenta`](./readme-de-ferramenta/SKILL.md) | você vai publicar ou revisar o README de uma CLI, script ou projeto de hardware | estrutura mínima, dois templates (software e hardware) e as duas seções que quase todo README não tem: problemas comuns e limitações |
| [`orquestracao-multiagente-com-evidencia`](./orquestracao-multiagente-com-evidencia/SKILL.md) | você vai desenhar um fluxo de vários agentes que produz decisão com consequência | os dez guardrails contra alucinação, contrato de adaptador com evidência literal, score aberto e ciclo de validação com especialista humano |
| [`auditoria-limpeza-disco`](./auditoria-limpeza-disco/SKILL.md) | você vai investigar o que ocupa um disco ou planejar liberar espaço | protocolo de doze passos: somente leitura, reconciliação da medição, faixas de risco, protocolo de movimentação com hash duplo e prova antes/depois |
| [`medicao-gpu-com-evidencia`](./medicao-gpu-com-evidencia/SKILL.md) | você vai medir desempenho/energia em GPU e o número precisa se sustentar | descoberta do adaptador, clock travado, joules, baseline, repetição e registro de incerteza |
| [`validacao-de-simulador-fisico`](./validacao-de-simulador-fisico/SKILL.md) | você vai declarar validado um simulador físico/termodinâmico | cenário-gabarito, tolerância declarada, invariantes, paridade entre implementações e regressão |
| [`asset-de-sistema-com-reversao`](./asset-de-sistema-com-reversao/SKILL.md) | você vai substituir um asset do sistema (som, tema, fonte) | backup datado, hash antes/depois, autostart, prova sem logout e reversão |
| [`launcher-appimage-linux`](./launcher-appimage-linux/SKILL.md) | você vai distribuir ou depurar um AppImage no Linux | extração idempotente, libs, locale, GLX híbrido, exec e diagnóstico de falha silenciosa |
| [`configuracao-de-agente-com-falha-fechada`](./configuracao-de-agente-com-falha-fechada/SKILL.md) | você vai configurar um framework de agente para outra pessoa rodar | validação no import, schema obrigatório, sandbox, allowlist de tools e segredos |
| [`figura-regeneravel-com-hash`](./figura-regeneravel-com-hash/SKILL.md) | você vai regerar figura/plot que entra em documento ou entrega | backend headless, seed, dpi, hash do binário e inspeção visual |
| [`licoes-aprendidas-do-git-log`](./licoes-aprendidas-do-git-log/SKILL.md) | você vai reconstruir decisões e lições a partir do histórico | leitura de commits/diffs/tags, separação observação × inferência e registro datado |
| [`avaliacao-oss-antes-de-construir`](./avaliacao-oss-antes-de-construir/SKILL.md) | você vai adotar dependência open source ou construir por cima | licença, manutenção, superfície de integração, custo de fork, supply chain e decisão registrada |
| [`handoff-de-projeto`](./handoff-de-projeto/SKILL.md) | você vai passar um projeto para outra pessoa ou outro agente | pacote de sete blocos: estado medido, decisões, pendências, armadilhas, comandos e critério de retomada |
| [`manutencao-codigo-cientifico`](./manutencao-codigo-cientifico/SKILL.md) | você vai manter código de pesquisa que precisa reproduzir resultados | ambiente travado, dados versionados, testes numéricos com tolerância e resultados negativos |
| [`auditoria-de-ia-candidata`](./auditoria-de-ia-candidata/SKILL.md) | um modelo será auditado, certificado ou reauditado antes de decidir algo com consequência | ficha de auditoria com sete casos obrigatórios, veredito com evidência literal por caso, regra "menor dúvida = rejeição" e registro público de rejeição |
| [`triagem-de-licenca-para-acervo`](./triagem-de-licenca-para-acervo/SKILL.md) | um item de terceiro vai entrar no acervo, ou uma cópia guardada vai ser servida ao público | ficha de triagem em três faixas (incerteza cai na proibida), regra do arquivo adormecido, citação com autor/URL/data e checklist de integração |
| [`catalogacao-descentralizada`](./catalogacao-descentralizada/SKILL.md) | você vai catalogar item novo, auditar um índice em circulação ou decidir se o item pode ser espelhado | ficha de metadados em YAML no topo do item, índice derivado e replicado, cinco rotas de busca sem posição paga e taxonomia sem dono |
| [`preservacao-3-2-1`](./preservacao-3-2-1/SKILL.md) | uma obra vai ser publicada, ou alguém pergunta "isto está preservado?" | registro de espelhos (obra → três cópias → mídia → jurisdição → data → estado), formatos abertos, verificação semestral e a distinção entre link morto e HTTP 403 |
| [`monitoramento-de-acervo`](./monitoramento-de-acervo/SKILL.md) | você vai montar ou revisar um painel, ou publicar qualquer número sobre o acervo | ficha de métrica com comando reproduzível, saúde separada de adoção, limiar declarado antes da coleta e linha de base datada |
| [`traducao-colaborativa`](./traducao-colaborativa/SKILL.md) | um idioma novo entra na fila de tradução, ou um idioma vai ser marcado como traduzido/revisado | bloco de estado por idioma, fila por alcance com um idioma por vez, piso de qualidade em cinco campos e os três rótulos de estado |
| [`nomenclatura-mnemonica`](./nomenclatura-mnemonica/SKILL.md) | um projeto, ferramenta ou protocolo vai ser batizado, ou o nome atual será trocado | matriz de candidatos (critério → candidato → nota → observação), desempate declarado antes das notas, ficha de decisão datada e custo de renomear |

## Como usar

**Numa sessão do Claude Code, num projeto qualquer:**

```bash
# dentro do repositório onde você quer usar a skill
mkdir -p .claude/skills
cp -r /caminho/para/skills_gratis/<nome-da-skill> .claude/skills/
```

Ou, se preferir manter só um clone deste repositório e linkar:

```bash
ln -s /caminho/para/skills_gratis/<nome-da-skill> .claude/skills/<nome-da-skill>
```

A skill fica disponível na próxima vez que o agente listar as skills do
projeto — não precisa reiniciar nada além da sessão.

**Em agentes que descobrem `SKILL.md` no disco**, o diretório de skills é o do
projeto (`.dsh/skills`, `.agents/skills`) ou o do usuário (`~/.dsh/skills`,
`~/.agents/skills`). Basta copiar a pasta da skill para um deles: a descoberta é
por diretório, com `<nome>/SKILL.md` na raiz do diretório de skills — aninhar
mais um nível não é lido.

## O que faz uma skill funcionar

O tripé que separa uma skill de um texto solto:

1. **Template literal** — o formato a preencher, em bloco de código, não a descrição do formato.
2. **Anti-padrões numerados** — cada um com a consequência concreta que já causou.
3. **Checklist final executável** — comando ou observável, nunca "revise com atenção".

E a regra que sustenta as três: **toda regra carrega a falha que a motivou**.
Regra sem o porquê é opinião.

## Qualidade

Toda skill daqui passa pelo mesmo checklist antes de ser publicada. O critério
é binário: **nota 10/10 em auditoria independente** (os onze itens do
`MODELO_SKILL.md`) — nenhuma skill é publicada com defeito material pendente.
O que não fecha 10 fica em revisão privada até o reparo, e só entra depois de
nova auditoria. Os itens do checklist que mais mudam o resultado:

- frontmatter só com `name` e `description`, e a `description` termina em
  **`Carregar ANTES de …, ou antes de …`** com duas ações concretas — é o que
  faz o agente carregar a skill na hora certa;
- seções **"Use quando / Não use quando"** e **"Entradas / pré-requisitos"**,
  para o agente decidir sem reler a `description`;
- pelo menos um template literal, pelo menos três anti-padrões com consequência
  e um checklist final só com comandos e observáveis;
- nenhum caminho absoluto, nome de projeto de origem ou dado de terceiro no
  texto.

O molde completo, com os onze itens, está em
[`MODELO_SKILL.md`](./MODELO_SKILL.md).

## Estrutura

```
skills_gratis/
├── <nome-da-skill>/SKILL.md                    # uma pasta por skill pública
├── MODELO_SKILL.md                             # como escrever uma skill
├── RELATORIO_MODELOS_PARA_SKILLS.md            # catálogo de 25 candidatos
├── _fontes/<nome-da-skill>/PROVENIENCIA.md     # de onde veio e o que foi cortado
└── LICENSE
```

## Documentos de método

| Arquivo | O que é |
|---|---|
| [`MODELO_SKILL.md`](./MODELO_SKILL.md) | Molde de autoria: frontmatter, sete regras, template literal, anti-padrões e checklist executável. |
| [`RELATORIO_MODELOS_PARA_SKILLS.md`](./RELATORIO_MODELOS_PARA_SKILLS.md) | Auditoria de um acervo pessoal: 25 modelos que viraram candidatos a skill, com origem, fusões necessárias, riscos e ordem de execução. Serve de roteiro para quem quiser auditar o próprio acervo. |

## Roadmap

O catálogo tem 25 candidatos; estes são os próximos. Detalhe de origem e nota
de cada um no [relatório de auditoria](./RELATORIO_MODELOS_PARA_SKILLS.md).

| Sprint | Skills | Estado |
|---|---|---|
| S1 | `qa-compilacao-latex`, `calibracao-revisor-externo` | **publicado** |
| S2 | `adr-ptbr`, `norma-processo-com-evidencia`, `briefing-de-agente`, `citacao-normas-tecnicas` | **publicado** |
| S3 | `sessao-autonoma-com-guardrails`, `registro-de-execucao`, `readme-de-ferramenta` | **publicado** |
| S4 | `orquestracao-multiagente-com-evidencia`, `auditoria-limpeza-disco` | **publicado** |
| S5 | `medicao-gpu-com-evidencia`, `validacao-de-simulador-fisico`, `asset-de-sistema-com-reversao`, `launcher-appimage-linux`, `configuracao-de-agente-com-falha-fechada`, `figura-regeneravel-com-hash`, `licoes-aprendidas-do-git-log`, `avaliacao-oss-antes-de-construir`, `handoff-de-projeto`, `manutencao-codigo-cientifico` | **publicado** |
| S7 | `exercicios-resolvidos` (divisão de `redacao-tecnica`; a verificação do artefato entregue passou para `qa-compilacao-latex`) | **publicado** |
| S6 | `auditoria-de-ia-candidata`, `triagem-de-licenca-para-acervo`, `catalogacao-descentralizada`, `preservacao-3-2-1`, `monitoramento-de-acervo`, `traducao-colaborativa`, `nomenclatura-mnemonica` | **publicado** (fora do catálogo dos 25 — vêm de acervo digital, ver `_fontes/`) |

## Origem

As skills daqui nasceram como convenções documentadas ao longo de várias sessões
de trabalho em projetos reais — um livro/coleção técnica em LaTeX com
implementações de referência em código, entre outros — e foram generalizadas
aqui, sem os nomes e detalhes específicos daqueles projetos, para serem
reaproveitadas em qualquer outro.

As sete skills de acervo digital (auditoria de modelo, triagem de licença,
catalogação, preservação, monitoramento, tradução e nomenclatura) saíram de
outro acervo: os documentos de método de uma biblioteca digital comunitária, de
licença CC0. O que era decisão daquele projeto virou caso de exemplo ou lacuna
explícita, nunca recomendação.

A `_fontes/` guarda a proveniência de cada skill: de onde veio e o que foi
retirado na generalização.

## Contribuindo

Duas regras:

- **Só conteúdo autoral.** Nada copiado de repositório de terceiro sem licença compatível.
- **Só método, não domínio.** Skills que descrevem operação de empresa, cliente ou contrato não entram aqui — publicar o método serve a todos; publicar o domínio expõe terceiros.

Contribuição é bem-vinda no formato do [`MODELO_SKILL.md`](./MODELO_SKILL.md).
Uma skill que não passe no checklist é mais útil como *issue* do que como PR.

## Contribuidores

Ver [`CONTRIBUTORS.md`](./CONTRIBUTORS.md) — o mantenedor e o agente que
participou da auditoria do acervo, do molde de autoria e das primeiras skills.

## Licença

MIT — use, copie, modifique e redistribua livremente. Ver [`LICENSE`](./LICENSE).
