# skills_gratis

Skills gratuitas e de uso livre para agentes de código — extraídas de projetos
reais, generalizadas para funcionar em qualquer repositório.

**13 skills** · licença MIT · em construção ativa

---

## Comece por aqui

Se você está…

| Situação | Skill |
|---|---|
| escrevendo ou revisando prosa, equação, figura ou referência num documento LaTeX longo | [`redacao-tecnica`](./redacao-tecnica/SKILL.md) |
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
| [`redacao-tecnica`](./redacao-tecnica/SKILL.md) | você escreve ou revisa prosa e equacionamento num documento LaTeX longo e numerado (livro, relatório, manual, tese) | convenções de numeração e citação de equações, figuras e tabelas, aspas, estrutura de capítulo, veracidade de referências e critérios de exercício |
| [`qa-compilacao-latex`](./qa-compilacao-latex/SKILL.md) | você vai declarar pronta uma mudança em `.tex` ou entregar um PDF gerado por LaTeX | checklist de compilação, baseline de overfull, inspeção visual das páginas alteradas com `pdftoppm` e auditoria do PDF como artefato (texto extraído, metadados, outline) |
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

## O que faz uma skill funcionar

O tripé que separa uma skill de um texto solto:

1. **Template literal** — o formato a preencher, em bloco de código, não a descrição do formato.
2. **Anti-padrões numerados** — cada um com a consequência concreta que já causou.
3. **Checklist final executável** — comando ou observável, nunca "revise com atenção".

E a regra que sustenta as três: **toda regra carrega a falha que a motivou**.
Regra sem o porquê é opinião.

## Qualidade

Toda skill daqui passa pelo mesmo checklist antes de ser publicada. Os itens
que mais mudam o resultado:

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
├── redacao-tecnica/SKILL.md
├── backlog-tecnico/SKILL.md
├── qa-compilacao-latex/SKILL.md
├── calibracao-revisor-externo/SKILL.md
├── adr-ptbr/SKILL.md
├── norma-processo-com-evidencia/SKILL.md
├── briefing-de-agente/SKILL.md
├── citacao-normas-tecnicas/SKILL.md
├── sessao-autonoma-com-guardrails/SKILL.md
├── registro-de-execucao/SKILL.md
├── readme-de-ferramenta/SKILL.md
├── orquestracao-multiagente-com-evidencia/SKILL.md
├── auditoria-limpeza-disco/SKILL.md
├── MODELO_SKILL.md                    # como escrever uma skill
├── RELATORIO_MODELOS_PARA_SKILLS.md   # catálogo de 25 candidatos
├── _fontes/                           # proveniência de cada skill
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

## Origem

As skills daqui nasceram como convenções documentadas ao longo de várias sessões
de trabalho em projetos reais — um livro/coleção técnica em LaTeX com
implementações de referência em código, entre outros — e foram generalizadas
aqui, sem os nomes e detalhes específicos daqueles projetos, para serem
reaproveitadas em qualquer outro.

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
