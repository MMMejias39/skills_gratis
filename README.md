# skills_gratis

Coleção de [skills do Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
gratuitas e de uso livre — extraídas de projetos reais, generalizadas para
funcionar em qualquer repositório, não só no projeto de origem.

## O que é uma skill aqui

Cada pasta é uma skill independente no formato padrão de skills (um
`SKILL.md` com frontmatter `name`/`description` e o corpo em Markdown com as
instruções). A `description` é o que o agente usa para decidir quando carregar
a skill sozinho — escreva a sua tarefa normalmente e ele carrega a skill certa
quando o contexto bate.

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

A skill fica disponível na próxima vez que o Claude Code listar as skills do
projeto — não precisa reiniciar nada além da sessão.

## Skills disponíveis

| Skill | Para quê |
|---|---|
| [`redacao-tecnica`](./redacao-tecnica/SKILL.md) | Escrever ou revisar prosa e equacionamento num documento LaTeX longo e numerado (livro técnico, relatório, manual, tese) — numeração/citação de equações, figuras e tabelas, aspas, estrutura de capítulo, veracidade de referências, critério de elaboração de exercícios. |
| [`backlog-tecnico`](./backlog-tecnico/SKILL.md) | Levantar, priorizar e fechar itens de backlog em qualquer projeto técnico (código ou redação) sem acumular status congelado nem aceitar achado de revisor externo sem verificar a causa. |
| [`qa-compilacao-latex`](./qa-compilacao-latex/SKILL.md) | Verificar um documento LaTeX antes de entregar — compilação em passes suficientes, leitura correta do log (inclusive quando a codificação esconde o resultado), baseline de overfull, inspeção visual das páginas alteradas com `pdftoppm` e auditoria do PDF como artefato (texto extraído, metadados, outline). |
| [`calibracao-revisor-externo`](./calibracao-revisor-externo/SKILL.md) | Consumir um relatório de revisão externa (outra IA, colega, linter) sem engolir o erro do revisor — quatro padrões de erro, verificação da causa na fonte primária, medição da extensão real e livro de calibração por fonte. |

## Documentos de método

| Arquivo | O que é |
|---|---|
| [`MODELO_SKILL.md`](./MODELO_SKILL.md) | Molde de autoria: como escrever uma skill que não vire ensaio. Frontmatter, sete regras de autoria, template literal, anti-padrões e checklist final. |
| [`RELATORIO_MODELOS_PARA_SKILLS.md`](./RELATORIO_MODELOS_PARA_SKILLS.md) | Auditoria de um acervo pessoal: 25 modelos que viraram candidatos a skill, com origem, fusões necessárias, riscos e ordem de execução. Serve de roteiro para quem quiser auditar o próprio acervo. |

## O que faz uma skill funcionar

O tripé que separa uma skill de um texto solto:

1. **Template literal** — o formato a preencher, em bloco de código, não a descrição do formato.
2. **Anti-padrões numerados** — cada um com a consequência concreta que já causou.
3. **Checklist final executável** — comando ou observável, nunca "revise com atenção".

E a regra que sustenta as três: **toda regra carrega a falha que a motivou**. Regra sem o porquê é opinião.

O molde completo está em [`MODELO_SKILL.md`](./MODELO_SKILL.md).

## Plano

| Sprint | Skills | Estado |
|---|---|---|
| S1 | `qa-compilacao-latex`, `calibracao-revisor-externo` | publicado |
| S2 | `adr-ptbr`, `norma-processo-com-evidencia`, `briefing-de-agente`, `citacao-normas-tecnicas` | a fazer |
| S3 | `sessao-autonoma-com-guardrails`, `registro-de-execucao`, `readme-de-ferramenta` | a fazer |
| S4 | `orquestracao-multiagente-com-evidencia`, `auditoria-limpeza-disco`, `handoff-de-projeto` | a fazer |

O catálogo completo, com origem e nota de cada candidato, está no
[relatório de auditoria](./RELATORIO_MODELOS_PARA_SKILLS.md).

## Origem

As skills daqui nasceram como convenções documentadas ao longo de várias
sessões de trabalho em projetos reais — um livro/coleção técnica em LaTeX com
implementações de referência em código, entre outros — e foram generalizadas
aqui, sem os nomes e detalhes específicos daqueles projetos, para serem
reaproveitadas em qualquer outro.

## Contribuindo

Duas regras:

- **Só conteúdo autoral.** Nada copiado de repositório de terceiro sem licença compatível.
- **Só método, não domínio.** Skills que descrevem operação de empresa, cliente ou contrato não entram aqui — publicar o método serve a todos; publicar o domínio expõe terceiros.

## Licença

MIT — use, copie, modifique e redistribua livremente. Ver [`LICENSE`](./LICENSE).
