# Proveniência — `backlog-tecnico`

- **Origem:** projeto técnico privado de longa duração — documento numerado
  em LaTeX com aplicações de referência em linguagens diferentes e um
  repositório com changelog e marcos próprios. O trabalho atravessou dezenas
  de sessões com agentes e pessoas diferentes, e o backlog era o único artefato
  que deveria dizer o que ainda faltava.
- **Falhas reais que geraram as regras:** itens continuavam marcados como
  "pendente"/"nada implementado" muito depois de resolvidos, porque a linha de
  status só era escrita na criação e ninguém a revisitava; e um relatório de
  auditoria externa (produzido por outra IA) foi tratado como escopo fechado —
  o checklist inteiro foi implementado antes de alguém verificar que o
  diagnóstico apontava o sintoma, não a causa.
- **Generalizada em:** 2026-11-30.
- **O que foi retirado na generalização:** nome do projeto e dos seus volumes,
  das aplicações e dos módulos; domínio técnico do documento e das máquinas;
  identificadores de item, de decisão e de backlog; nomes de arquivo e
  caminhos absolutos; hashes, etiquetas, contagens e números de página; nomes
  de pessoas, de fontes externas de revisão e qualquer dado de contato.
- **O que foi acrescentado aqui:** a regra de invocação na `description`; as
  seções "Use quando / Não use quando" e "Entradas / pré-requisitos"; o
  checklist "Antes de declarar pronto" com comandos executáveis; a forma dos
  anti-padrões com consequência concreta; a citação ordenada das skills irmãs
  (`calibracao-revisor-externo`, `adr-ptbr`, `redacao-tecnica`,
  `handoff-de-projeto`); e a data de revisão no corpo.
- **Risco de desatualização:** baixo no núcleo — "verificar antes de listar",
  par Gap × Verificação e separação entre item executável e decisão em aberto
  não dependem de ferramenta. Médio nos exemplos de comando (`grep -c`,
  `git status --porcelain`, `git log -1`), que variam com o projeto e com o
  ambiente — reconfira-os contra o repositório em uso antes de copiar.
