# Proveniência — `qa-compilacao-latex`

- **Origem:** convenções de QA de compilação LaTeX documentadas ao longo de sessões de trabalho num projeto privado de documentação técnica (livro/coleção em LaTeX com implementações de referência em código).
- **Generalizada em:** 2026-11-29.
- **Revisada em:** 2026-11-30, contra o `MODELO_SKILL.md` (frontmatter, seções obrigatórias, checklist executável e proveniência). Nesta revisão, a busca de acento no log passou de `grep -a` para `iconv` guiado por `file -i` — `-a` só força modo texto e não converte codificação; entraram o exemplo aplicado do baseline, com valores ilustrativos (os números do baseline original seguem fora), e o porquê das varreduras de label e de convenção.
- **O que foi retirado na generalização:** nomes de arquivos e de projeto, números de baseline do documento original, nomes de scripts internos.
- **O que foi acrescentado aqui:** a seção de auditoria do PDF como artefato (texto extraído, metadados, outline), a ressalva de que a extração de texto gera falso positivo, e as seções "Use quando / Não use quando" e "Entradas / pré-requisitos".
- **Risco de desatualização:** baixo — o núcleo é o par log × render, que não depende de versão de pacote.
