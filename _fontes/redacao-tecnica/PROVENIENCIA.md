# Proveniência — `redacao-tecnica`

- **Origem:** convenções de redação técnica acumuladas em sessões de trabalho num projeto privado de documentação técnica (livro/coleção em LaTeX com texto extenso, equações numeradas por seção e exercícios resolvidos).
- **Generalizada em:** 2026-11-30.
- **O que foi retirado na generalização:** nomes de arquivos, capítulos, seções e do projeto-fonte; números de equação, figura e tabela do documento original (substituídos por marcadores genéricos, como `Equação <cap>.<n>`); nomes de scripts internos, alvos de geração e caminhos absolutos; referências a marcas de autoria específicas.
- **O que foi acrescentado aqui:** as seções "Use quando / Não use quando" e "Entradas / pré-requisitos"; o template literal de equação, figura e exercício; os anti-padrões com consequência; o checklist final em forma de comando/observável, restrito às convenções desta skill, com compilação, log e render delegados a `qa-compilacao-latex`; e a composição explícita com `qa-compilacao-latex`, `backlog-tecnico` e `citacao-normas-tecnicas`.
- **Risco de desatualização:** baixo a médio — as regras de numeração e `\eqref{}` dependem do preâmbulo do documento (não de versão de pacote), mas orientações de `babel`/`fancyhdr`/`booktabs` podem mudar com versões novas da distribuição TeX e merecem conferência no preâmbulo real.
